# Caara

Caara is a Codex subagent bridge for running external code agents while Codex still speaks the
Responses-compatible subagent transport it already supports.

The current v1 implementation supports Claude Code through the Claude Agent SDK, Antigravity
through the `agy` CLI, and an always-available Diagnostic driver for smoke testing. Codex sends a
normal streaming `POST /v1/responses` request to Caara, Caara resolves
`model = "<external-agent>/<external-model>"`, starts or resumes the matching driver session, and
relays normalized runtime events back as OpenAI Responses SSE events.

## Current Behavior

Caara serves `POST /v1/responses` on `http://127.0.0.1:8787`.

Startup settings:

- `--config <path>` selects a YAML config file. Default:
  `${XDG_CONFIG_HOME:-$HOME/.config}/caara/config.yaml`.
- `--host <host>` sets the HTTP bind host. Default: `127.0.0.1`.
- `--port <integer>` sets the HTTP port. Default: `8787`.
- `--allow-dangerous-skip-permissions` enables request-level dangerous bypass modes. Default:
  disabled.

Supported request shape:

- `model`: required string in `<external-agent-kind>/<external-model>` form.
- `input`: required JSON value.
- `stream`: must be `true`.
- Codex identity headers and `x-codex-turn-metadata`: validated before driver code runs.
- Provider query parameters: passed as driver-owned options.

Implemented external agent kinds:

- `claude/*`: routed to the Claude Agent SDK driver.
- `agy/*`: routed to the Antigravity CLI driver.
- `diagnostic/*`: routed to the always-available Diagnostic driver.

For each valid streaming turn, Caara:

- decodes Codex turn identity and workspace context at the transport boundary
- resolves the requested model into an agent target
- prepares or loads a session binding keyed by external agent kind and Codex thread id
- starts or resumes an external agent session in the resolved working directory
- maps external agent output into normalized runtime events
- encodes runtime events as OpenAI Responses SSE frames
- persists updated session metadata after successful turns
- cancels in-flight driver work when the Codex response stream disconnects

Malformed requests, unsupported model strings, conflicting required identity, missing working
directory, invalid driver options, and unrecoverable driver failures fail explicitly.

## User Service And Operations

Caara can install itself as a per-user service on macOS and Linux. There is no root/system daemon
mode. The service runs a compiled single-file Bun executable from an installer-managed user-local
binary path, not `bun run start` and not a cloned repository.

Supported root commands:

```text
caara [--config <path>] [--host <host>] [--port <port>] [--allow-dangerous-skip-permissions]
caara install-service [--config <path>] [--host <host>] [--port <port>] [--allow-dangerous-skip-permissions] [--no-start] [--no-install-codex-roles] [--yolo]
caara uninstall-service [--purge]
caara status [--config <path>] [--host <host>] [--port <port>]
caara doctor [--config <path>] [--fix]
caara install-codex-roles [--config <path>] [--yolo] [target-dir]
caara uninstall-codex-roles [target-dir]
caara agent start (--prompt <text> | --prompt-file <path> | --stdin) --target <kind/model> --cwd <absolute-dir> [--session-id <id>] [--option <name=value>]... [--json]
caara agent wait <turn-id> [--timeout-millis <0..30000>] [--json]
caara agent cancel <turn-id> [--json]
```

Service install flow:

1. Run `bun run build:service` from the repository, or use a release artifact.
2. Run `dist/caara install-service`.
3. Caara copies the compiled executable to `${XDG_BIN_HOME:-$HOME/.local/bin}/caara`.
4. Caara creates or updates `${XDG_CONFIG_HOME:-$HOME/.config}/caara/config.yaml`.
5. Caara writes the platform service file and install receipt.
6. Caara runs `doctor --fix`.
7. Caara installs generated Codex roles for available real drivers unless
   `--no-install-codex-roles` is passed.
8. By default, Caara enables/starts the user service and polls `/health`.

The generated service invokes Caara with `--config <absolute-resolved-config-path>`, including
explicit `install-service --config <path>` values, so service restarts keep using the selected
config file without depending on a working directory.

`install-service --no-start` stops after writing the binary, config, service file, receipt, and
generated Codex roles. It does not run doctor, start the service, or verify health.

Portable delegation requires no repository checkout or separately installed web assets. The
compiled Caara binary contains the CLI HTTP adapter, diagnostic driver, and inline observation-page
HTML. Portable turn records and capability-protected observations use the Caara state directory
under `${XDG_STATE_HOME:-$HOME/.local/state}/caara`; service configuration remains under
`${XDG_CONFIG_HOME:-$HOME/.config}/caara`.

`install-service --no-install-codex-roles` opts out of role installation. `install-service --yolo`
turns on `allowDangerousSkipPermissions` in the service config and requests yolo generated roles so
driver permission-bypass query params line up with the process-level dangerous gate.

Platform service identity:

| Platform | Service id | Service file |
| --- | --- | --- |
| macOS launchd | `dev.caara` | `$HOME/Library/LaunchAgents/dev.caara.plist` |
| Linux systemd user | `caara.service` | `${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/caara.service` |

Default start commands:

```bash
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/dev.caara.plist"
launchctl enable "gui/$(id -u)/dev.caara"
launchctl kickstart -k "gui/$(id -u)/dev.caara"
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now caara.service
```

`caara status` resolves the same config/CLI settings as the server and probes `GET /health`.

### Portable Agent CLI

`caara agent start` requires `--target kind/model`, `--cwd /absolute/directory`, and exactly one
prompt source: `--prompt TEXT`, `--prompt-file PATH`, or `--stdin`. Prompt text is decoded as UTF-8,
preserved without trimming or shell evaluation, and limited to 1 MiB. Repeated driver options use
`--option name=value`; names must be unique. `--session-id` explicitly resumes a portable session.

Start, wait, and cancel print concise human output by default. `--json` prints one versioned JSON
result with `schemaVersion: 1`. Exit statuses are: 0 completed, 10 accepted, 11 working, 20 failed,
21 cancelled, 64 invalid request, 66 unknown turn/session, 69 unavailable service, 70 target
failure, and 75 concurrency/cancellation conflict. Errors go to stderr; successful and nonterminal
results go to stdout. Agent automation should always pass `--json` and branch on both the typed
status and process exit status. There are no caller, lineage, or depth flags: Caara derives the
[delegation context](#delegation-context) from the calling process environment.
The real Claude portable smoke flow—resume, caller blindness, capability viewer, and reusable
cancellation—is documented in `docs/agents/smoke-prompts/cli-claude.md`.

The real Antigravity portable flow—resume, caller blindness, capability viewer, concurrency, and
conservative cancellation—is documented in `docs/agents/smoke-prompts/cli-antigravity.md`.
Bind-all hosts map to loopback probe targets: `0.0.0.0` becomes `127.0.0.1`, and `::` becomes
`::1`.

Health is intentionally shallow. `GET /health` returns HTTP 200 with:

```json
{ "status": "ok", "service": "caara" }
```

This only proves that Caara's HTTP router is live. It does not check Claude Code, Antigravity,
driver authentication, external-agent availability, session state, or future request success.

Default `install-service` waits up to 5 seconds for health, polling every 250ms. If verification
fails, output includes the last health error and a service-manager status hint, such as
`launchctl print gui/<uid>/dev.caara` or `systemctl --user status caara.service`.

`caara doctor` checks executable requirements declared by real external drivers. Claude declares
`claude`, Antigravity declares `agy`, and the Diagnostic driver is ignored for operator health
because it is not a real external capability. `doctor --fix` searches configured path prefixes,
inherited `PATH`, and built-in service defaults, then appends discovered non-default executable
directories to the config `path`. Missing optional drivers are reported with remediation hints.
Doctor and service install fail only when no real external driver is available.

The live `caara doctor` command also starts and completes a diagnostic portable turn through the
installed service, then loads its loopback capability viewer. Failure reports separate repair
prerequisites for installing/starting the user service and placing external-agent executables on the
service execution path. Default `install-service` runs the same portable check after service health
verification; `--no-start` intentionally cannot perform it.

`caara uninstall-service` unloads/stops the user service, removes the service manager file, removes
the installer-managed binary recorded in the install receipt, and removes the receipt. It preserves
config, state, sessions, and logs by default. `caara uninstall-service --purge` also removes the
entire Caara config and state directories, including portable turn records and observation data,
without removing sibling user-owned paths under the XDG roots. The viewer has no separate assets to
remove because its HTML is embedded in the installer-owned binary.

## Service Configuration

The service config is strict YAML. Supported top-level keys:

```yaml
host: 127.0.0.1
port: 8787
allowDangerousSkipPermissions: false
path:
  - /absolute/path/to/bin
logFile: /absolute/path/to/caara.log
delegation:
  maximumDepth: 3
```

Rules:

- CLI flags override YAML; YAML overrides built-in defaults.
- Missing default config is allowed and uses built-in defaults.
- Missing explicit `--config` fails.
- Malformed YAML, multi-document YAML, unknown keys, wrong types, empty `host`, invalid `port`,
  relative `path` entries, relative `logFile`, and a `delegation.maximumDepth` that is not an
  integer of at least 1 fail explicitly.
- Existing config is preserved by `install-service` unless explicit install flags update service
  settings. Install output says whether config was created, preserved, or updated.

Built-in defaults:

| Setting | Default |
| --- | --- |
| `host` | `127.0.0.1` |
| `port` | `8787` |
| `allowDangerousSkipPermissions` | `false` |
| `path` | `[]` |
| `logFile` | `${XDG_STATE_HOME:-$HOME/.local/state}/caara/logs/caara.log` |
| `delegation.maximumDepth` | `3` |

Non-loopback hosts are allowed but dangerous. Caara has no authentication layer. Binding to
`0.0.0.0`, `::`, or another non-loopback address can expose a code-agent bridge to the network and
should only be used in controlled setups such as containerized isolation with bind-mounted
workspaces. This posture also exposes portable-delegation endpoints and human observation pages.
Observation URLs are bearer capabilities: anyone who receives one can inspect that agent's
activity until retention expires it. Do not expose the viewer to an untrusted network.

## Delegation Context

Caara derives the delegation context of every Agent turn itself; callers never pass lineage or
depth. The context has two parts:

- the **immediate caller harness** (`claude`, `agy`, or `codex`), or none for a direct human,
  script, or raw HTTP call;
- the **delegation depth**: the number of Caara-spawned harnesses above the caller. Direct
  invocation is depth 0, and every harness Caara spawns runs at its caller's depth plus one.

Caara injects `CAARA_HARNESS=<spawned harness>` and `CAARA_DELEGATION_DEPTH=<depth + 1>` into the
Claude Agent SDK query environment, the `agy` process, and the `codex exec` process. Resumed
sessions derive the context again on each turn; it is never stored in session bindings.

The caller is derived at each boundary, in order:

| Boundary | Caara's marker (wins) | Verified native marker |
| --- | --- | --- |
| `caara agent` CLI and `caara agent-mcp` | `CAARA_HARNESS` and optional `CAARA_DELEGATION_DEPTH` in the process environment | `CLAUDECODE=1` (Claude Code Bash tool and MCP servers), `CODEX_THREAD_ID` (Codex shell commands) |
| Portable HTTP `POST /agent/turns` | `x-caara-harness` and `x-caara-delegation-depth` headers, sent by the CLI and MCP adapters | none: a call without the headers is direct |
| Responses `/v1/responses` | the same headers, forwarded by installed roles through `env_http_headers` | the required Codex subagent identity headers: the caller is Codex |

The service does not authenticate the `x-caara-*` headers: any local client can send them on the
portable or Responses route, and Caara cannot tell its own adapters from other request input. They
can only restrict a turn, never loosen it: omitting them gives a direct turn (no caller, depth 0),
which is already the most permissive policy state, and any accepted header value adds a caller
match or a higher depth. Bypassing the recursion protection therefore needs no header at all, the
same as running the CLI with `CAARA_HARNESS` unset.

Caara installs no MCP configuration. Claude Code gives MCP servers its full environment plus
`CLAUDECODE=1`, so the MCP adapter sees the caller and any Caara-injected depth. Codex gives stdio
MCP servers only an allowlist (`HOME`, `PATH`, `SHELL`, `USER`, `LANG`, `TERM`, `TMPDIR`, and similar):
neither `CODEX_THREAD_ID` nor `CAARA_*` reaches the server unless the MCP entry sets
`env = { CAARA_HARNESS = "codex" }` and `env_vars = ["CAARA_DELEGATION_DEPTH"]`, as the smoke
docs show. Without that configuration, a Codex MCP call is treated as direct: Codex → Codex is not
rejected, and a Caara-spawned Codex restarts the depth at 0.

A harness marker without a depth is depth 0 (installed Antigravity guidance sets only
`CAARA_HARNESS=agy`). A depth without a harness, an unknown harness, a non-canonical depth,
a malformed native marker, several distinct native markers with no Caara marker, or a Responses
`x-caara-harness` other than `codex` fails explicitly as an invalid request. Antigravity has no
verified native marker, so it relies on Caara's marker.

Before any executable or SDK query starts, the Agent Turn seam rejects:

- an immediate caller/target match (Claude → Claude, Antigravity → Antigravity, Codex → Codex),
  naming that harness's native subagents instead;
- a harness target once the incoming depth reaches `delegation.maximumDepth` (default 3: three
  harness entries are allowed, the fourth is rejected).

Repeated non-adjacent harnesses, such as Codex → Claude → Codex, are allowed. The Diagnostic
driver spawns no harness and is never limited.

## Service Execution Path And Logs

Config `path` contains user prefixes only; built-in defaults are computed and are not written into
config. Foreground server runs use:

```text
config path prefixes + inherited process PATH
```

Installed service runs set `CAARA_SERVICE=1` and use:

```text
config path prefixes + $HOME/.local/bin + /opt/homebrew/bin + /usr/local/bin + /usr/bin + /bin
```

This keeps service startup independent from transient interactive shell state while still allowing
`doctor --fix` to persist non-default executable directories needed by external drivers.

Caara owns its JSONL app log instead of relying on launchd or systemd stdout/stderr files. Default
location:

```text
${XDG_STATE_HOME:-$HOME/.local/state}/caara/logs/caara.log
```

Set `logFile` to an absolute path to override it. Rotation happens before app-owned runtime layers
initialize. The current fixed policy rotates at 10 MiB and retains 3 rotated files:
`caara.log.1`, `caara.log.2`, and `caara.log.3`.

## Release And Bootstrap Contract

Development build scripts:

```bash
bun run build:service
bun run build:service:all
bun run build:service:all --codesign-identity "Developer ID Application: Example"
```

Current-host output:

```text
dist/caara
dist/checksums.txt
```

Public release artifact names:

```text
dist/caara_<version>_darwin_arm64.tar.gz
dist/caara_<version>_linux_amd64.tar.gz
dist/caara_<version>_linux_arm64.tar.gz
dist/checksums.txt
```

`checksums.txt` uses conventional SHA-256 lines:

```text
<sha256>  <artifact-basename>
```

`--codesign-identity` is optional and applies only to macOS release artifacts in the `--all` build.
Linux artifacts are never codesigned by this script. macOS signing uses
`config/caara.entitlements.plist`; these Bun-required JIT entitlements must also be retained by any
external signing pipeline so the compiled JavaScript runtime exposes `SharedArrayBuffer`.

Release Please owns `package.json` version bumps, changelog, tags, GitHub releases, and release
notes. `package.json` remains `private: true`; npm publishing is intentionally deferred.

The release publish workflow runs from a published GitHub release or manual `workflow_dispatch` tag.
The tag must start with `v`; the workflow resolves `TAG` and `VERSION` once, then shares those
outputs with build, publish, and Homebrew jobs.

Initial public artifacts are Apple Silicon macOS, Linux x64, and Linux arm64. Intel macOS is not
part of the public contract. Each tarball contains:

```text
caara
README.md
LICENSE
```

The macOS job loads Apple signing and notary material through the 1Password service account token,
reads the App Store Connect key and Developer ID `.p12` payload with `op`, imports the certificate
into a temporary keychain, signs the bare `caara` executable, verifies the signature, submits a zip
to `notarytool`, and packages the notarized binary into
`caara_<version>_darwin_arm64.tar.gz`. Linux jobs build tarballs without macOS signing or
notarization commands.

The publish job uploads the three tarballs plus merged `checksums.txt` to the GitHub release with
`gh release upload --clobber`.

Manual tarball install contract:

1. Select the release asset for the host OS and CPU architecture.
2. Download that asset plus `checksums.txt`.
3. Verify the SHA-256 checksum.
4. Extract the tarball and place or execute the selected `caara` binary.
5. Run `caara install-service`, forwarding user install args.

Homebrew cask contract:

```bash
brew install --cask niieani/tap/caara
brew uninstall --cask caara
brew uninstall --cask --zap caara
```

The generated cask chooses the matching GitHub release tarball for Apple Silicon macOS, Linux x64,
or Linux arm64. It validates per-artifact checksums, installs the `caara` binary, and delegates
setup to `caara install-service` through an `installer script:` stanza. Normal uninstall delegates
to `caara uninstall-service` through an `uninstall script:` stanza, preserving config, state,
sessions, and logs. Both run the staged executable without sudo. The cask avoids
`postflight_steps`/`uninstall_preflight_steps` because Homebrew sandboxes those with a substitute
HOME and no launchd or systemd access. Zap maps to the Caara
config/state/log cleanup paths. The cask does not duplicate launchd or systemd service definitions.

The release workflow loads the Homebrew tap token from 1Password, rewrites `Casks/caara.rb` from the
release checksum manifest, validates Ruby syntax with `ruby -c`, commits only when the cask changed,
and pushes directly to `niieani/homebrew-tap`.

## Codex Turn Context

Codex turn context decoding is isolated from HTTP routing and driver logic. The decoder owns:

- Effect Schemas for Codex request headers, `client_metadata`, and `x-codex-turn-metadata`.
- JSON parsing for `x-codex-turn-metadata`.
- URL query parsing for provider query parameters.
- Duplicate-field invariants across headers, body metadata, and turn metadata.
- Working-directory candidate extraction.
- Explicit hard failures for missing or conflicting required Codex identity.

Decoded shape:

```ts
class CodexTurnContext extends Schema.Class("CodexTurnContext")({
  parentSessionId: Schema.String,
  threadId: Schema.String,
  turnId: Schema.String,
  parentThreadId: Schema.String,
  windowId: Schema.String,
  requestKind: Schema.Literal("turn"),
  subagentKind: Schema.String,
  originator: Schema.String,
  requestedModel: Schema.String,
  advisoryEffort: Schema.optional(Schema.Union([
    Schema.Literal("low"),
    Schema.Literal("medium"),
    Schema.Literal("high"),
    Schema.Literal("xhigh"),
  ])),
  sandboxPosture: Schema.Union([Schema.Literal("none"), Schema.Literal("enforced")]),
  workspacePaths: Schema.Array(Schema.String),
  cwdCandidates: Schema.Array(Schema.String),
}) {}
```

Required raw header shape:

```ts
const CodexRequestHeaders = Schema.Struct({
  "session-id": Schema.String,
  "thread-id": Schema.String,
  "x-client-request-id": Schema.String,
  "x-codex-parent-thread-id": Schema.String,
  "x-codex-turn-metadata": Schema.String,
  "x-codex-window-id": Schema.String,
  "x-openai-subagent": Schema.String,
  originator: Schema.String,
});
```

Required turn metadata shape:

```ts
const CodexTurnMetadata = Schema.Struct({
  installation_id: Schema.String,
  session_id: Schema.String,
  thread_id: Schema.String,
  turn_id: Schema.String,
  window_id: Schema.String,
  request_kind: Schema.Literal("turn"),
  parent_thread_id: Schema.String,
  subagent_kind: Schema.String,
  sandbox: Schema.String,
  workspaces: Schema.optional(Schema.Record(Schema.String, codexWorkspaceMetadataSchema)),
  turn_started_at_unix_ms: Schema.Finite,
});
```

Decoder invariants:

- Header `thread-id` must equal turn metadata `thread_id`.
- Header `session-id` must equal turn metadata `session_id`.
- Header `x-codex-parent-thread-id` must equal turn metadata `parent_thread_id`.
- Header `x-codex-window-id` must equal turn metadata `window_id`.
- Body `client_metadata.thread_id`, if present, must equal header `thread-id`.
- Body `client_metadata.turn_id`, if present, must equal turn metadata `turn_id`.
- Body `model` must be a non-empty string.
- Provider query parameters must not contain duplicate keys.

Real Codex has been observed to send `x-openai-subagent = "collab_spawn"` while turn metadata
contains `subagent_kind = "thread_spawn"`. Caara treats validated metadata as the durable subagent
kind and does not require that header to match metadata.

Codex-specific headers and `x-codex-turn-metadata` are the authoritative source for turn identity.
`client_metadata` is duplicate body-level context for validation, not route selection.

## Codex Advisory Signals

Caara decodes Codex-provided advisory signals at the transport edge and exposes them on
`AgentDriverTurn.codex` for driver-owned fallback mapping:

- `reasoning.effort` becomes optional advisory effort `low | medium | high | xhigh`.
- `x-codex-turn-metadata.sandbox` becomes sandbox posture `none` when the metadata value is
  `none`, otherwise `enforced`.

Advisory signals are not global Caara policy. Driver query params stay highest precedence for the
same behavior. For Claude, `query_params.effort` supersedes Codex advisory effort and remains the
way to request Claude-only `max`. For Antigravity, `query_params.sandbox` supersedes Codex sandbox
posture.

## Agent Target Selection

Caara selects the external agent target from `body.model`, not from the URL path. A single Codex
model provider can point at one Caara base URL, and each Codex custom agent can choose a different
`model` string.

Model specifier shape:

```text
<external-agent-kind>/<external-model>
```

Examples:

```text
claude/fable
claude/haiku
claude/sonnet
claude/opus
diagnostic/basic
diagnostic/activity
```

Caara core parses only the first `/`. The segment before it selects the external agent kind and its
driver. The rest is an opaque external model specifier passed to the driver as-is; Caara core does
not keep a model allow-list because external harnesses may add or expose arbitrary model names.
For Claude Code, `claude/fable` selects the Fable alias and `claude/claude-fable-5` selects the full
model name when the configured provider supports it. Unknown external agent kinds or model strings
without an agent-kind prefix fail explicitly.

Provider query parameters become driver options. Caara parses them generically and does not reserve
global option names or require option prefixes. The selected external agent kind scopes the option
names, so `effort` can mean different things for different drivers.

Selected target shape:

```ts
interface AgentTarget {
  readonly requestedModel: string;
  readonly externalAgentKind: string;
  readonly externalModelSpecifier: string;
  readonly rawDriverOptions: Record<string, string>;
}
```

## Current-Turn Input Normalization

Caara normalizes `body.input` once at the core transport-to-driver boundary before dispatching to
any external-agent driver. Real Codex Desktop subagent turns include mixed Responses input:

- Codex/developer instructions as a `developer` message.
- Repository instructions and `<environment_context>` as a setup `user` message.
- The actual managing-agent request as the current `user` message.

Drivers receive only the normalized current managing-agent user request. They do not parse or filter
raw Codex developer context, AGENTS.md prelude text, environment context, assistant history, or tool
output. A turn that contains only developer/prelude context fails explicitly instead of treating that
setup text as the delegated task. If the latest user-like message is Codex setup/prelude context,
normalization fails rather than falling back to an older user request.

Developer context and AGENTS/environment user context are intentionally ignored because external
code agents read repository instructions and environment through their own native harness when
started in the workspace. Duplicating that context in the delegated task prompt makes the prompt
noisy and can change the task semantics.

Driver-specific prompt mappers still own content validation after normalization. For example, a
driver may accept text and path-based files while explicitly rejecting unsupported current-turn
content.

## Driver Failure Semantics

Failures that should guide the spawning Codex agent are accepted turn failures, not transport
crashes. Caara streams them as SSE:

- terminal event: `response.failed`
- `response.status: "failed"`
- `response.error.code: "invalid_prompt"`
- `response.error.message: "Caara driver failed: <driver message>"`

Use `invalid_prompt` for Caara-facing request, prompt, configuration, option, startup, and expected
environment failures where retrying the same request cannot help. Examples include unsupported
driver option names, invalid option values, unsupported current-turn content, missing required
driver executables, unsupported external agent kinds, and core current-turn normalization failures.
Codex treats this code as nonretryable instead of provider high demand.

Use `server_error` only by explicit classification for true internal, operational, or retryable
driver failures. Caara has no default "missing code means server error" path for
`AgentDriverError`; driver code must choose the response error code intentionally.

Malformed transport input that is rejected before Caara accepts a turn remains an HTTP `400`
OpenAI-shaped `invalid_request_error`. Once a request has been accepted and target selection has
started, driver-bound failures should use SSE `response.failed`, not HTTP JSON `server_error`.

## Claude Agent SDK Driver

The Claude Agent SDK driver is one real external-agent driver in v1.

Driver options accepted from provider query parameters:

- `effort`
- `max_budget_usd`
- `tools`
- `additional_directories`
- `allowed_tools`
- `disallowed_tools`
- `include_partial_messages`
- `permission_mode`
- `activity`

Unsupported option names and invalid option values fail the turn explicitly.

`permission_mode` defaults to `dontAsk`. Accepted values are `auto`, `dontAsk`, and
`bypassPermissions`; interactive Claude SDK modes are rejected. When `bypassPermissions` is used,
the driver also sets the SDK's explicit dangerous-bypass opt-in. `bypassPermissions` is rejected
unless Caara was started with `--allow-dangerous-skip-permissions`.

For a first turn, the driver starts an SDK `query()` with a generated durable session id. For a
follow-up turn, it passes the stored Claude SDK resume cursor to `query()`. The prompt extractor
maps the core-normalized current user request into the Claude SDK prompt stream.

Current-turn input mapping:

- `input_text` becomes SDK text content.
- `input_image.image_url` becomes SDK image content for data URLs and HTTP(S) URLs.
- `input_file.file_path` / `input_file.path` becomes explicit workspace-file text when the path is
  addressable from the driver cwd.
- Opaque `file_id` content and unknown content item types fail explicitly.

Caara does not hand-build Claude CLI argv or parse Claude stdout for normal turns. Claude Agent SDK
messages are translated into Caara runtime events. Assistant text becomes `phase: "final_answer"`;
displayable reasoning stays on the reasoning-summary path; SDK tool, tool-result, task, and
progress activity becomes terse `phase: "commentary"` assistant messages by default. `activity=off`
keeps that activity lifecycle in relay logs while hiding commentary from the Codex-visible
Responses stream. Permission denials and terminal SDK results stay behind the driver/runtime
boundary. Terminal SDK failures become driver errors.

## Diagnostic Driver

The Diagnostic driver is a first-class Caara driver for smoke-testing Caara behavior without
invoking an external agent. It is always available on localhost and selected with
`model = "diagnostic/<scenario>"`.

Supported v1 scenario names:

- `diagnostic/basic`
- `diagnostic/reasoning`
- `diagnostic/activity`
- `diagnostic/fails-before-output`
- `diagnostic/fails-after-partial`
- `diagnostic/fails-invalid-request`
- `diagnostic/hangs-until-cancel`
- `diagnostic/recovery`
- `diagnostic/echo`

`diagnostic/basic` emits deterministic assistant output, persists an opaque Diagnostic driver
resume cursor, and returns distinct resumed output on follow-up turns for the same Codex thread.
Driver-owned options are bounded:

- `diagnostic_answer_text`
- `diagnostic_chunk_count`
- `diagnostic_delay_ms`

`diagnostic/activity` emits milestone-level assistant commentary messages with
`phase: "commentary"` followed by a final assistant message with `phase: "final_answer"`. It does
not emit Responses function-call, custom-tool, tool-output, custom-item, annotation, raw payload,
stdout, stderr, or JSON activity items. `diagnostic_activity=off` keeps the activity runtime
lifecycle in relay logs while hiding commentary from the Codex-visible Responses stream.

`diagnostic/echo` emits a deterministic final answer summarizing the normalized current user message
content received by the Diagnostic driver. Prior assistant/tool history is ignored by the shared
core normalizer before driver dispatch. The driver fails explicitly for unsupported, malformed, or
non-normalized current-turn content.

`diagnostic/recovery` emits Caara's standard lost-session recovery prompt as a final-answer
assistant message, records lost-continuity diagnostics, and updates the binding to a fresh
Diagnostic resume cursor. `diagnostic_fresh_start=failure` forces the unrecoverable failure path for
smoke testing.

`diagnostic/fails-invalid-request` is the reference smoke for Codex-readable nonretryable driver
failures. It streams `response.failed` with `error.code = "invalid_prompt"` and the deterministic
Diagnostic invalid-request message.

Unsupported Diagnostic option names, invalid option values, and unknown scenarios fail explicitly.
The retired simulator driver and `simulator_*` query options are not part of the public or test
interface.

## Session Directory

Caara persists a session binding keyed by external agent kind and Codex thread id. Codex thread id
is stable across follow-up turns for one subagent; parent session id is shared by multiple subagents
and is not a Caara session key. Requested model and driver options are mutable desired state for that
driver binding, not durable identity.

Session bindings live in Caara's user-state directory, not in the project repository. They contain
external session ids and runtime state that should survive Caara restarts but should not become
source-controlled project artifacts.

The session directory stores resume metadata only. Caara does not persist transcripts or event
replay state; durable external agents own their own conversation durability. Relay logs are
observability records, not a source of truth for resuming or replaying a session.

State directory resolution:

1. Use `CAARA_STATE_DIR` when set.
2. Else use `$XDG_STATE_HOME/caara`.
3. Else use `$HOME/.local/state/caara`.

Session directory path:

```text
<caara-state-dir>/sessions
```

Durable identity:

```ts
interface CaaraSessionKey {
  readonly externalAgentKind: string;
  readonly codexThreadId: string;
}
```

Session binding shape:

```ts
type ExternalSessionState =
  | { readonly _tag: "Durable"; readonly externalSessionId: string }
  | { readonly _tag: "Ephemeral" };

interface CaaraSessionBinding {
  readonly codexThreadId: string;
  readonly parentCodexSessionId: string;
  readonly externalAgentKind: string;
  readonly requestedModel: string;
  readonly externalModelSpecifier: string;
  readonly rawDriverOptions: Record<string, string>;
  readonly externalSession: ExternalSessionState;
  readonly cwd: string;
  readonly createdFromTurnId: string;
  readonly lastTurnId: string;
}
```

For an existing binding, incoming requested model and raw driver options are compared with the
persisted binding. If they differ, Caara passes desired target state and previous target state to the
driver.

Working-directory resolution:

1. Use persisted cwd for an existing Codex thread.
2. Else use the first path from `x-codex-turn-metadata.workspaces`.
3. Else use validated cwd candidates extracted from the body.
4. Else fail explicitly; external code agents need a working directory.

## Session Recovery

If Claude Code cannot resume the external session id stored in a binding, Caara keeps the Codex turn
flow alive when Claude Code can start a fresh external session. Caara updates the binding to the
fresh external session id and returns a normal assistant message asking the managing agent to provide
lost context and restate the question.

Recovery message:

```text
I lost the external agent session context. Remind me, what did we discuss prior to this message, restate any relevant context and your request.
```

This is a normal agent reply, not a transport error. Caara does not silently continue as if old
context were present.

If Claude Code can neither resume the stored session nor start a fresh session, Caara fails the turn
with an OpenAI-shaped transport error and leaves the existing binding unchanged for inspection.

## Turn Concurrency

Caara allows at most one in-flight turn per session key. Overlapping turns for the same
`{ externalAgentKind, codexThreadId }` are treated as a protocol anomaly.

Caara rejects the overlapping turn and logs a relay event with the session key, incoming turn id, and
already-running turn id. It does not queue the turn and does not drive one external agent session
concurrently.

## Turn Cancellation

If Codex disconnects the Responses SSE stream while a turn is in flight, Caara treats the disconnect
as turn cancellation. Caara asks the selected driver to cancel the current turn and logs the
cancellation with the session key, turn id, outcome tag, and session reusability.

The Claude Code driver sends `SIGINT` to the process. If the process exits within the cancellation
timeout, the driver reports `Interrupted` and keeps the session reusable. If the process does not
settle, the driver reports `Abandoned` with `sessionReusable = false`. Process-level failures during
cancellation report `Terminated`.

Turn abandonment means Caara stops relaying to Codex while the external harness may continue running.
This is not safe cancellation by itself. If abandoned work can mutate a durable external session in a
way Codex never observes, the driver marks the session not reusable so Caara does not resume into
hidden context.

## Driver Seam

Drivers expose one deep entrypoint for a Codex turn, not separate public start/resume/send lifecycle
operations.

Driver-facing turn shape:

```ts
interface AgentDriverTurn {
  readonly codex: CodexTurnContext;
  readonly target: AgentTarget;
  readonly prompt: AgentTurnInput;
  readonly cwd: string;
  readonly previousTarget: AgentTarget | undefined;
  readonly externalSession: ExternalSessionState | undefined;
}
```

Runtime events:

```ts
type AgentRuntimeEvent =
  | { readonly _tag: "ReasoningDelta"; readonly text: string }
  | { readonly _tag: "AssistantMessage"; readonly text: string };
```

Cancellation outcome:

```ts
type AgentCancellationOutcome =
  | { readonly _tag: "Interrupted"; readonly sessionReusable: true }
  | { readonly _tag: "Abandoned"; readonly sessionReusable: boolean }
  | { readonly _tag: "Terminated"; readonly sessionReusable: false };
```

Driver result:

```ts
interface AgentDriverTurnResult {
  readonly runtimeEvents: Stream.Stream<AgentRuntimeEvent, AgentDriverError>;
  readonly externalSession: ExternalSessionState;
  readonly cancel: () => Effect.Effect<AgentCancellationOutcome, never>;
}
```

Driver interface:

```ts
interface AgentDriver {
  readonly startOrResumeTurn: (turn: AgentDriverTurn) => Effect.Effect<AgentDriverTurnResult, AgentDriverError>;
}
```

The driver implementation owns process lifecycle and external agent session ids. The caller owns
target selection, Codex turn context decoding, session binding persistence, concurrency control, and
relaying normalized runtime events onto the Responses transport.

## Installed Codex Agent Roles

Installed Codex agent roles are Caara-managed generated role files intended for the user's global
Codex environment. They are distinct from this repository's checked-in smoke roles.

Commands:

```bash
caara install-codex-roles [target-dir]
caara install-codex-roles --yolo --config <path> [target-dir]
caara uninstall-codex-roles [target-dir]
```

Default target:

```text
${CODEX_HOME:-$HOME/.codex}/agents
```

An explicit `target-dir` is useful for project-local roles and verification runs. The installer
creates the target directory when needed.

Generated installed role files carry this marker:

```toml
# Generated by Caara. Do not edit directly.
# caara-generated-role = true
```

Role update rules:

- Caara writes only role names from its managed catalog.
- Unmarked same-name files cause a hard failure; Caara will not overwrite user roles.
- Marked files are regenerated around preserved `[model_providers.caara].query_params`.
- Every generated provider sets
  `env_http_headers = { "x-caara-harness" = "CAARA_HARNESS", "x-caara-delegation-depth" = "CAARA_DELEGATION_DEPTH" }`,
  so a Caara-spawned Codex forwards its [delegation context](#delegation-context) to Responses.
  Codex omits each header when its variable is unset.
- Marked roles for drivers that are no longer found are removed as stale.
- `uninstall-codex-roles` removes only marked Caara roles.

Driver detection depends on invocation context. Standalone `install-codex-roles` uses the invoking
shell path. `install-service` uses the resolved service execution path, including selected config
path prefixes and built-in service defaults.

Generated Claude roles when `claude` is available:

```text
caara-claude-haiku
caara-claude-sonnet
caara-claude-opus
caara-claude-fable
```

Generated Antigravity roles when `agy` is available:

```text
caara-agy-gemini-3-5-flash
caara-agy-gemini-3-1-pro
caara-agy-claude-sonnet-4-6
caara-agy-claude-opus-4-6
caara-agy-gpt-oss-120b
```

Safe roles are the default. They do not include repository smoke TMPDIR permissions, broad tool
grants, or dangerous permission-bypass query params.

Yolo mode is explicit and coupled:

- `install-service --yolo` writes `allowDangerousSkipPermissions: true` into the selected service
  config and installs yolo roles.
- Standalone `install-codex-roles --yolo --config <path>` fails unless that config already has
  `allowDangerousSkipPermissions: true`.
- Yolo Claude roles set `permission_mode = "bypassPermissions"`.
- Yolo Antigravity roles set `dangerously_skip_permissions = "true"`.
- Yolo Antigravity roles do not force `sandbox = "false"`; sandbox remains Codex-advisory/default
  unless the user preserves a custom query param.
- Switching yolo on or off updates only the driver-specific dangerous keys and preserves unrelated
  query params.

## Checked-In Codex Smoke Roles

The local Codex roles live at `.codex/agents/caara-claude.toml`,
`.codex/agents/caara-claude-fable.toml`, and `.codex/agents/caara-antigravity.toml`. Each role file
is self-contained: it includes both the agent config and the `[model_providers.caara]` provider
block.

The provider block is intentionally embedded in the role file because Codex validates role config
layers before merging project-level provider config.

Current local Claude role:

```toml
name = "caara-claude"
description = "Delegates to the local Caara Responses provider backed by Claude Code."
developer_instructions = "Use the local Caara Responses provider. Relay the provider response as-is."
model_provider = "caara"
model = "claude/haiku"
model_supports_reasoning_summaries = true

[model_providers.caara]
name = "Caara Responses"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
requires_openai_auth = false
request_max_retries = 0
stream_max_retries = 0
query_params = { additional_directories = "$TMPDIR", allowed_tools = "Write($TMPDIR/caara-panel/smoke/**),Edit($TMPDIR/caara-panel/smoke/**)", permission_mode = "dontAsk" }
env_http_headers = { "x-caara-harness" = "CAARA_HARNESS", "x-caara-delegation-depth" = "CAARA_DELEGATION_DEPTH" }
```

Current local Fable role:

```toml
name = "caara-claude-fable"
description = "Delegates to the local Caara Responses provider backed by Claude Code Fable."
developer_instructions = "Use the local Caara Responses provider with Claude Fable. Relay the provider response as-is."
model_provider = "caara"
model = "claude/fable"
model_supports_reasoning_summaries = true

[model_providers.caara]
name = "Caara Responses"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
requires_openai_auth = false
request_max_retries = 0
stream_max_retries = 0
```

Current local Antigravity role:

```toml
name = "caara-antigravity"
description = "Delegates to the local Caara Responses provider backed by Antigravity."
developer_instructions = "Use the local Caara Antigravity driver. Relay the provider response as-is."
model_provider = "caara"
model = "agy/gemini-3.5-flash"
model_supports_reasoning_summaries = true

[model_providers.caara]
name = "Caara Responses"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
requires_openai_auth = false
request_max_retries = 0
stream_max_retries = 0
```

`model_supports_reasoning_summaries = true` lets Codex serialize the current dynamic effort
selector to Caara as request body `reasoning.effort`. Do not add `model_reasoning_effort` unless a
role intentionally pins fixed effort; that setting overrides dynamic selector behavior.

`query_params` is a model-provider setting in Codex. Caara receives those parameters on the
`/v1/responses` request URL and treats them as driver options. Driver query params override
comparable Codex advisory signals.

Example with Claude Code options:

```toml
[model_providers.caara]
name = "Caara Responses"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
requires_openai_auth = false
query_params = { effort = "high", max_budget_usd = "1", permission_mode = "auto" }
```

Use `query_params.effort` for an explicit Claude effort override. It wins over Codex
`reasoning.effort`, and it is the only way to request Claude-only `max`.
Use `query_params.permission_mode = "bypassPermissions"` only when Caara was started with
`--allow-dangerous-skip-permissions`.
Use `query_params.additional_directories` to pass a comma-delimited list of absolute extra
directories to Claude Code. In `additional_directories`, `allowed_tools`, and `disallowed_tools`,
Caara expands only `$TMPDIR` and `${TMPDIR}`. Missing, empty, or relative `TMPDIR` fails
explicitly, and other shell-style placeholders such as `$HOME` fail explicitly. For Claude
permission rules, Caara expands TMPDIR only inside `Tool(...)` rule specifiers and converts absolute
filesystem rules to Claude's double-slash form, for example
`Edit($TMPDIR/caara-panel/smoke/**)` becomes `Edit(//var/.../T/caara-panel/smoke/**)`.
The checked-in `caara-claude` role uses this to allow only `Write` and `Edit` under
`$TMPDIR/caara-panel/smoke/**` while keeping `permission_mode = "dontAsk"`. The role adds the whole
process TMPDIR as Claude Code's extra filesystem root, so read/path visibility follows Claude Code's
additional-directory behavior; write/edit approval is still limited to the smoke subtree. It does not
pre-approve Bash; the documented smoke prompt passes an expanded absolute TMPDIR path so Claude Code
can create the file through `Write`.

Example with Antigravity options:

```toml
[model_providers.caara]
name = "Caara Responses"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
requires_openai_auth = false
query_params = { print_timeout_seconds = "7200", sandbox = "true" }
```

Use `query_params.print_timeout_seconds` for an explicit Antigravity print-mode wait. It accepts
integer seconds from `1` through `86400`. When omitted, Caara still passes `7200s` to `agy` instead
of relying on the CLI's `5m0s` default.
Use `query_params.effort` for an explicit Antigravity effort override. It accepts `low`, `medium`,
`high`, and `xhigh`; invalid values fail the turn explicitly. The query option wins over Codex
`reasoning.effort`.
Use `query_params.dangerously_skip_permissions = "true"` only when Caara was started with
`--allow-dangerous-skip-permissions`.

Known Antigravity installed-role slugs map effort to Antigravity display model names at turn time:

| Slug | Mapping |
| --- | --- |
| `gemini-3.5-flash` | low/medium/high map exactly; xhigh maps to High |
| `gemini-3.1-pro` | low maps to Low; medium/high/xhigh map to High |
| `gpt-oss-120b` | always maps to Medium |
| `claude-sonnet-4.6` | always maps to Thinking |
| `claude-opus-4.6` | always maps to Thinking |

Unknown Antigravity model specifiers pass through unchanged and do not receive effort mapping.

## Explicit Failure Modes

Caara prefers hard, user-readable failures over silent fallback:

- `install-codex-roles --yolo --config <path>` fails when the selected config lacks
  `allowDangerousSkipPermissions: true`.
- Generated role updates fail on unmarked same-name files, for example a hand-written
  `caara-claude-haiku.toml`.
- Doctor and service install fail when no real external driver executable is available.
- Turns targeting unavailable drivers fail at request time; role generation does not create roles
  for missing drivers.
- Invalid Claude or Antigravity `effort` query params fail before driver dispatch.
- Cask generation fails when any required release artifact checksum is missing or malformed, and
  the release workflow also runs `ruby -c` before pushing the tap update.
- Release publishing fails on invalid non-`v` manual tags, missing signing/notary/tap 1Password
  material, failed `codesign` verification, failed notarization, missing tarballs, checksum
  generation errors, or failed `gh release upload --clobber`.

## Effect Usage

The HTTP server is built on Effect v4 and `@effect/platform-bun`.

SSE framing uses Effect's native `effect/unstable/encoding/Sse` encoder. Tests decode streamed bytes
with the same Effect SSE decoder and validate payloads against
`@effect/ai-openai/OpenAiSchema.ResponseStreamEvent`.

## Validation

Primary checks:

```bash
bun run fmt
bun run lint
bun run typecheck
bun run test --run
```

Manual Codex subagent smoke testing is documented in `docs/agents/smoke-testing.md`.
