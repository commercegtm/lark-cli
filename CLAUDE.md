# CLAUDE.md

This file gives Claude Code (and other AI assistants) the orientation needed to work effectively in this repository.

> **See also:** [`AGENTS.md`](./AGENTS.md) for the canonical build/test commands, pre-PR checklist, commit/PR conventions, and the code-convention rules ("structured errors", `vfs.*`, path validation, E2E test requirements). This file focuses on **codebase structure and architecture** — read both.

## Project Overview

`lark-cli` (module `github.com/larksuite/cli`, npm package `@larksuite/cli`) is the official CLI for the **Lark/Feishu Open Platform**, written in Go (1.23+). It is explicitly designed to be used by both humans and **AI agents** (Claude Code, Cursor, Gemini CLI, etc.) — every error message, output format, and flag is designed to maximize agent success rates (see AGENTS.md's "Who Uses This CLI").

It exposes a **three-layer command system**:

1. **Shortcuts** (`lark-cli <service> +<verb>`) — curated, agent/human-friendly commands with smart defaults, dry-run, table output (e.g. `lark-cli calendar +agenda`).
2. **API commands** (`lark-cli <service> <resource> <method>`) — auto-generated 1:1 mappings to ~100+ curated Lark OAPI endpoints, synced from platform metadata.
3. **Raw API** (`lark-cli api GET|POST|... <path>`) — generic HTTP wrapper covering all 2500+ Open Platform endpoints.

It also ships **24 Agent Skills** (`skills/`) — markdown playbooks that teach AI agents how to use the CLI for specific domains (calendar, IM, docs, sheets, etc.).

## Repository Layout

| Path | Purpose |
|------|---------|
| `main.go`, `main_authsidecar.go`, `main_noauthsidecar.go` | Entry points. Two build-tag variants: default build is a fail-closed guard against accidentally running without sidecar isolation when `LARKSUITE_CLI_AUTH_PROXY` is set; `//go:build authsidecar` variant activates the sidecar credential/transport providers. |
| `cmd/` | Cobra command tree — root command, flag parsing, command registration, strict-mode pruning |
| `cmd/root.go` | Root command: global flags (`--params`, `--data`, `--as`, `--format`, `--page-*`, `--dry-run`, `--jq`), help text, command tree assembly |
| `cmd/api/` | Generic `lark-cli api <METHOD> <path>` raw API command |
| `cmd/auth/` | `auth login/logout/status/check/scopes/list` — OAuth & device-code flows |
| `cmd/config/` | `config init/show/strict-mode` |
| `cmd/profile/` | Multi-profile management (`add/list/use/rename/remove`) |
| `cmd/schema/` | `schema` introspection command (params/body/response/identities/scopes per method) |
| `cmd/service/` | Auto-registered API commands generated from embedded OpenAPI metadata |
| `cmd/event/` | `lark-cli event` — WebSocket event subscription commands |
| `cmd/doctor/`, `cmd/update/`, `cmd/completion/` | Diagnostics, self-update, shell completion |
| `shortcuts/` | Domain shortcut implementations (`+verb` commands), one package per domain (calendar, im, docs, drive, sheets, slides, base, task, mail, wiki, vc, okr, contact, minutes, whiteboard, markdown, event) |
| `shortcuts/common/` | Shared shortcut framework: `types.go` (Shortcut struct, RuntimeContext), `runner.go` (execution pipeline) |
| `internal/cmdutil/` | `Factory` (DI container) — config, credential, HTTP/Lark clients, identity resolution |
| `internal/core/` | `CliConfig`/`MultiAppConfig` — multi-profile config load/save, `Identity`/`StrictMode` types |
| `internal/credential/` | Credential provider chain (extension providers → built-in keychain/env) |
| `internal/client/` | `APIClient` — `DoSDKRequest`, `DoStream`, pagination, retries |
| `internal/registry/` | Loads embedded + remote OpenAPI metadata (`meta_data.json`), service/method/scope lookups, multi-brand (Feishu/Lark) endpoint routing |
| `internal/cmdmeta/` | Per-command metadata: Domain, Risk (`read`/`write`/`high-risk-write`), supported Identities — used by policy engine, hooks, confirmation prompts |
| `internal/cmdpolicy/` | Strict-mode / policy enforcement, YAML-based rule loading (`internal/cmdpolicy/yaml/`) |
| `internal/output/` | JSON envelope output (`Envelope`/`ErrorEnvelope`), `output.Errorf`/`ErrValidation`/`ErrAuth`/`ErrWithHint`, `_notice` injection, content-safety scanning |
| `internal/event/` | Event bus daemon (per-AppID, Unix-socket IPC, WebSocket to Lark) powering `lark-cli event` and the `lark-event` skill — see `bus/`, `busctl/`, `consume/`, `protocol/`, `transport/` |
| `internal/auth/` | OAuth/device-code login flows |
| `internal/keychain/` | OS-native credential storage (Keychain/Credential Manager/Secret Service) |
| `internal/vfs/` | Filesystem abstraction — **use instead of `os.*`** for testability |
| `internal/validate/` | `validate.SafeInputPath` and other input-safety checks for untrusted CLI args |
| `internal/security/`, `internal/charcheck/` | Output sanitization, content-safety, terminal-injection protection |
| `internal/binding/` | Secret/value resolution helpers (e.g. `@file`/stdin input flags) |
| `internal/hook/` | Plugin hook dispatch (Before/After command hooks) |
| `internal/skillscheck/`, `internal/selfupdate/`, `internal/update/` | Skills-sync and binary self-update notices (`_notice.skills`, `_notice.update`) |
| `extension/platform/` | **Plugin SDK** — `Plugin` interface (Name/Version/Capabilities/Install), hook & policy `Registrar`, fail-open/fail-closed policy |
| `extension/platform/examples/` | Example plugins: `audit-observer` (logs every command), `readonly-policy` (restricts docs/im to read-only) |
| `extension/credential/` | Plugin-facing credential `Provider` interface; `extension/credential/env` (env-var provider), `extension/credential/sidecar` (sidecar isolation) |
| `extension/transport/` | Transport interceptors (e.g. `sidecar`) |
| `extension/fileio/` | File transfer provider abstraction (local FS by default) |
| `events/im/` | IM-specific event payload types/handlers |
| `sidecar/` | Sidecar server (credential isolation), `sidecar/server-demo/` |
| `skills/` | 24 Agent Skills shipped with the CLI (one dir per skill, see below) |
| `skill-template/` | Template/scaffold for authoring new skills |
| `scripts/` | Build/dev helper scripts: `fetch_meta.py` (pulls OpenAPI metadata), `check-doc-tokens.sh`, `skill-format-check/`, `issue-labels/`, `pr-labels/` |
| `tests/cli_e2e/` | End-to-end CLI tests (dry-run + live), one dir per domain |
| `.github/workflows/` | CI: `ci.yml` (build/vet/lint/unit/integration), `arch-audit.yml`, `skill-format-check.yml`, `release.yml`, label automation |

## Architecture

### Command dispatch (`cmd/root.go`)

The root Cobra command wires together: shortcut commands (mounted per-domain, prefixed `+`), auto-generated API commands (`cmd/service/`, sourced from `internal/registry`), `cmd/api` for raw calls, plus `auth`, `config`, `profile`, `schema`, `event`, `doctor`, `update`, `completion`. Strict mode (`internal/cmdpolicy`, `internal/core.StrictMode`) can prune the command tree to bot-only or user-only commands based on the active credential's supported identities.

### Factory / dependency injection (`internal/cmdutil/factory.go`)

Every command gets a `*Factory` with lazily-initialized, cacheable accessors: `Config()`, `HttpClient()`, `LarkClient()`, `Credential`, `IOStreams`, `Keychain`, `FileIOProvider`. Key responsibilities:

- `ResolveAs(ctx, cmd, flagAs)` — resolves effective identity (`--as` flag → `default-as` config → credential-hint auto-detect → fallback `bot`).
- `ResolveStrictMode(ctx)` / `CheckStrictMode(ctx, as)` — enforces bot-only/user-only modes from `Account.SupportedIdentities`.
- `NewAPIClient()` / `NewAPIClientWithConfig(cfg)` — builds `client.APIClient` (SDK + HTTP + credential).
- `RequireBuiltinCredentialProvider(ctx, command)` — blocks `auth`/`config` subcommands when an extension credential provider is active.

`internal/cmdutil/factory_default.go` wires the production factory; `cmdutil.TestFactory(t, config)` provides the test double.

### Shortcut framework (`shortcuts/common/`)

Each domain package (e.g. `shortcuts/calendar/shortcuts.go`) returns a slice of `Shortcut` structs (`types.go`), each declaring: Service/Command/Description, required Scopes (with identity-specific overrides), Risk level, AuthTypes, declarative Flags (supporting `Input` flags resolved from `@file` or `-`/stdin), and up to three hooks — `DryRun`, `Validate`, `Execute` — each receiving a `RuntimeContext` (config, cmd, factory, API client, Lark SDK client).

`runner.go`'s `runShortcut` pipeline: resolve identity → load config → pre-flight scope check → build `RuntimeContext` → resolve `Input` flags → `Validate` hook → `--dry-run` short-circuit via `DryRun` hook → confirm if `high-risk-write` → `Execute` hook → emit via `Out`/`OutFormat`.

**To add a new shortcut**: add a `Shortcut{}` entry to the relevant domain's `shortcuts.go`, implement its hooks, mount it, and add a dry-run E2E test under `tests/cli_e2e/dryrun/` (see AGENTS.md's E2E table for when live E2E is also required).

### Registry & metadata (`internal/registry/`, `internal/cmdmeta/`)

`internal/registry/loader.go` loads embedded OpenAPI metadata (`internal/registry/meta_data.json`, generated by `scripts/fetch_meta.py` / `make fetch_meta`) plus optional remote overlays, and resolves multi-brand (Feishu vs Lark) endpoint hosts. `internal/cmdmeta` attaches Domain/Risk/Identity metadata to every command (inherited from parent commands), used by the policy engine, confirmation prompts, and plugin hook selectors.

### Output envelopes & errors (`internal/output/`)

All commands emit a JSON envelope on **stdout**: `Envelope{ok: true, data, meta, identity, notice, _notice}` on success or `ErrorEnvelope{ok: false, error: {type, message, code, hint, detail, console_url}, notice, _notice}` on failure. `RunE` functions must return errors via `output.Errorf` / `output.ErrValidation` / `output.ErrAuth` / `output.ErrWithHint` — never bare `fmt.Errorf` — because agents parse stderr/stdout JSON to decide next actions. Progress/warnings/hints go to **stderr**; only data goes to stdout. `_notice.update` and `_notice.skills` are injected here too (see AGENTS.md for opt-out env vars).

### Config & identity (`internal/core/config.go`)

`MultiAppConfig{CurrentApp, Apps: []AppConfig}` supports multiple profiles. `AppConfig{Name, AppId, AppSecret, Brand, DefaultAs, StrictMode, Users: []AppUser}`. Profiles are looked up by Name, then AppId, falling back to `Apps[0]`. `Identity` is `user` or `bot`; `StrictMode` (`off`/`bot`/`user`) constrains which identity-bound commands are exposed.

### Credential providers (`internal/credential/`, `extension/credential/`)

A provider chain resolves account/token info: extension providers (env, sidecar) take priority over the built-in OS keychain (`internal/keychain/`). `extcred.Provider` (in `extension/credential/`) is the plugin-facing interface; `TokenSpec` distinguishes UAT (user access token) vs TAT (tenant access token).

### Plugin SDK (`extension/platform/`)

Plugins implement `Plugin{Name(), Version(), Capabilities(), Install(Registrar)}` and register **hooks** (Before/After command handlers, selectable by command/domain/risk via `internal/cmdmeta`) and/or **policy rules** (allow/deny by command pattern). Each hook/rule has a `FailurePolicy`: fail-open (warn + continue) or fail-closed (abort). Reference implementations live in `extension/platform/examples/` (`audit-observer`, `readonly-policy`) and must stay buildable (`make examples-build`).

### Event bus (`internal/event/`)

A per-AppID background daemon (`internal/event/bus/`) maintains a WebSocket connection to the Lark Open Platform and fans out events to local subscribers over Unix-socket IPC (`internal/event/transport/`). It starts on demand, exits after a 30s idle timeout, and uses an `alive.lock` file to prevent duplicate daemons. `internal/event/busctl/`, `busdiscover/`, `consume/`, `protocol/`, and `schemas/` provide control, discovery, consumption, and typed event schemas. This powers `lark-cli event` and the `lark-event` skill.

## Agent Skills (`skills/`)

Each skill is a directory containing a `SKILL.md` (frontmatter + workflows, restrictions, examples) and usually a `references/` folder with deep-dive markdown for specific tasks (e.g. `skills/lark-calendar/references/lark-calendar-schedule-meeting.md`). `skills/lark-shared/` is auto-loaded by all other skills (app config, auth, identity switching, scope management, security rules). `skill-template/` is the scaffold for new skills. `scripts/skill-format-check/` validates skill markdown structure/frontmatter and runs in CI (`.github/workflows/skill-format-check.yml`).

## Build, Test & Lint

See **AGENTS.md** for the authoritative commands and pre-PR checklist. Quick reference:

```bash
make build        # fetch_meta.py + go build
make unit-test    # go test -race ./cmd/... ./internal/... ./shortcuts/... ./extension/...
make vet          # go vet ./...
make fmt-check    # gofmt -l . must be empty
make examples-build  # ensures extension/platform/examples/* still compile
make integration-test  # go test ./tests/...
make test         # vet + fmt-check + unit-test + examples-build + integration-test
make gitleaks     # secret-leak scan (check-doc-tokens.sh + gitleaks)
```

Linting is `golangci-lint` v2 (`.golangci.yml`) — notable enabled linters: `depguard`, `forbidigo` (forbidden imports/calls — relevant to the `vfs.*`/`os.*` and error-handling conventions), `gocritic`, `bodyclose`, `nilerr`, `reassign`. CI runs lint with `--new-from-rev=origin/main` (only new findings on the diff matter).

## Conventions Quick Index

All detailed in **AGENTS.md** — summarized here for navigation:

- **Errors**: `output.Errorf`/`ErrWithHint`/`ErrValidation`/`ErrAuth` only, never bare `fmt.Errorf`, in `RunE`.
- **stdout = data (JSON envelope), stderr = everything else** (progress, hints, warnings).
- **Filesystem**: use `internal/vfs` instead of `os.*` (mockable in tests).
- **Path safety**: call `validate.SafeInputPath` before reading any CLI-supplied path.
- **Tests**: every behavior change needs a colocated `*_test.go`; use `cmdutil.TestFactory(t, config)` and `t.Setenv("LARKSUITE_CLI_CONFIG_DIR", t.TempDir())`.
- **E2E**: dry-run E2E (`tests/cli_e2e/dryrun/` or domain dir) required for every shortcut change; live E2E (`tests/cli_e2e/<domain>/`) required for new flows/behavior changes.
- **Commits/PRs**: Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`), fill `.github/pull_request_template.md`.
- **Never commit secrets** — `make gitleaks` before pushing if credentials/tokens are touched.
