# sure-web-testing — invariant spec

> Status: specified (baseline 0.2.0; 0 hardened, 7 tested, 4 implemented, 21 specified — see §5)
> Owner: sure-web-testing owner agent · Version: 0.2.0 · License: MIT (declared in `pyproject.toml`; no root `LICENSE` file — see `OPEN-WEBTEST-012`)
> Depends on: Playwright `>=1.50` + Chromium; optional `google-genai>=1.0`, `openai>=1.0`; Python `>=3.11`
> Consumers: sure UI/e2e/visual/fidelity suites, the Thunderbird e2e, future Outlook and management-console tests
> Brain: `sure-web-testing` (`positronic_* --dir .` run from the project root). On 2026-11-30 `positronic_info` was available (profile `long_term`, embed `lexical`; Engram/lexical `ok`, BGE `down`, Llama `missing`); `positronic_recall` and `positronic_query(objects: true)` returned **0 results**. This spec is repo-first; the empty brain is recorded, not hidden.

## 1. Purpose

`sure-web-testing` is a persistent, step-by-step browser test harness: one
long-lived Playwright session plus an app-server supervisor, driven over an MCP
stdio server or an interactive CLI, with provider-neutral vision analysis on
top. It exists so an agent or human can act on a page, inspect DOM/console/
network state between actions, and attach visual and accessibility evidence
without restarting the browser or silently retrying. This spec fixes the
session/app-server lifecycle, the observable step and tool contract, vision
provenance and degradation, artifact/secret hygiene, and the compatibility
surface that consumers may depend on.

## 2. Non-goals

- Not a replacement for the `webapp-testing` skill's committed, re-runnable
  test-script generator. This part owns interactive sessions; script generation
  stays there.
- Not a general Playwright/Selenium replacement, a parallel browser farm, a
  remote browser service, or a multi-tenant execution environment. One MCP
  process = one client = one browser session.
- Not a vision benchmark or an accuracy oracle. A provider verdict is advisory
  evidence and can never substitute for a DOM, functional, or accessibility
  assertion.
- Not an accessibility certifier. It may collect a11y evidence; it must never
  claim WCAG conformance.
- Not a security scanner, credential store, secret manager, or PII processor.
  It must not retain secrets or PII beyond the scratch lifetime of a session.
- Not a trace recorder today: no trace artifact exists, and a screenshot or
  video is never proof of correctness on its own.
- Not a load/performance testing tool; timing numbers are diagnostics, not
  regression gates, unless a consumer records its own assertions.
- Not a CI runner. It may be driven from CI, but no workflow in this repository
  currently runs its tests (see `OPEN-WEBTEST-001`).

## 3. Owned state / forbidden state

| State | Owner | Notes |
|---|---|---|
| `BrowserManager` handles (`_playwright`, `_browser`, `_context`, `_page`) and `_session_id` | this part | In-memory, one active session per process. Must be released exactly once. |
| Console buffer `_console_logs`, network buffer `_network_requests` | this part | Session-scoped; must never outlive or cross a session. |
| Saved storage states `_states` and their temp files | this part | Contain cookies/localStorage; scratch and sensitive. |
| `ServerManager` registry, child process groups, temp log files | this part | One owner; process-group teardown; `atexit` in `server.main`. |
| Screenshots, video, and any future trace files | this part (producer) | Scratch only; never tracked source. |
| Tool surface (`ToolRegistry` names, params, `inputSchema`) and result envelope | this part | Public contract; see §4. |
| MCP wire behavior (`initialize`, `ping`, `tools/list`, `tools/call`, error codes) | this part | Public contract; see §4. |
| Vision provider selection and `VisionResult` (`provider`, `model`, `analysis`) | this part | Provider-neutral; provenance must be recorded. |
| `docs/`, `README.md`, `SKILL.md` public behavior statements | this part | Must not exceed tested reality. |
| `.positronic/` | project brain | Gitignored; never shipped, never deleted by this part. |
| Consumer test suites and their fixtures | consumers | This part supplies tools; it does not own their assertions or data. |
| App-under-test source tree | consumer | This part must never write artifacts into it. |
| Provider API keys, cookies, auth headers, PII | environment / consumer | Read-only env input; never logged, returned, or persisted unredacted. |

## 4. Public contracts

| Contract | Version | Shape | Consumers |
|---|---|---|---|
| MCP transport | 0.2.0 | Newline-delimited JSON-RPC 2.0 over stdio | OpenCode v1/v2, Claude Code, Cursor |
| `initialize` | 0.2.0 | Echoes a supported date-string `protocolVersion` or newest; `serverInfo.name = sure-web-testing`, `version = 0.2.0` | all MCP clients |
| Methods | 0.2.0 | `initialize`, `ping`, `tools/list`, `tools/call`; notifications get no response | all MCP clients |
| Tool result envelope | 0.2.0 | `{status: "ok"\|"error", data?, error?}`; MCP wraps `data`/`error` as text `content` and sets `isError` on failure | agents, CLI |
| Browser tool surface | 0.2.0 | 32 tools: lifecycle, navigation, DOM, interaction, capture, console/network, state, 2 vision | CLI + MCP |
| App-server tools | 0.2.0 | 4 tools (`start_server`, `stop_server`, `list_servers`, `server_logs`), registered only when a `ServerManager` is passed; total 36 | MCP server |
| CLI commands | 0.2.0 | `launch`, `close`, `goto`, `screenshot`, `dom`, `click`, `fill`, `info`, `console`, `network`, `evaluate`, `highlight`, `clear`, `help`, `quit` | humans |
| Env config | 0.2.0 | `VISION_PROVIDER`, `VISION_API_KEY`, `VISION_MODEL`, `VISION_BASE_URL`, provider keys, `ALLOW_EVALUATE`, `BLOCK_FILE_URL`, `ALLOWED_SCREENSHOT_DIR` | operators |
| Error taxonomy | 0.2.0 (proposed codes) | Stable `code` + human message; see §7 | agents, consumers |
| Compatibility | 0.2.0 | Python `>=3.11`, Playwright `>=1.50`, MCP versions below; semver for tool/contract changes | consumers |

**Versioning rules.** A tool rename/removal, argument shape change, result
field removal, or protocol-version drop is a breaking change: bump at least the
minor version, publish a deprecation note, and keep the old name for one minor
release. Additive tools/fields are non-breaking. The CLI and MCP surfaces share
one version; `serverInfo.version` must equal `pyproject.toml` `version`.

**Tool counts are exact.** `build_registry(browser)` exposes **32** tools;
`build_registry(browser, server_manager)` exposes **36**. A stale test comment
says "29-tool surface" (`tests/test_appserver.py::test_server_tools_absent_without_manager`);
the code and README agree on 32/36. The count is part of the contract because
consumers enumerate `tools/list`.

## 5. Invariants

| ID | Statement | Type | Enforcement | Evidence | Status |
|---|---|---|---|---|---|
| `WEBTEST-001` | At most one browser session per process; a second `launch` while one is active fails closed with `E_SESSION_ACTIVE` instead of overwriting handles. | safety | runtime | none — `OPEN-WEBTEST-002` | specified |
| `WEBTEST-002` | `close()` releases playwright, browser, context and page best-effort, is idempotent, and resets `session_id`, console/network buffers, highlights and saved states. | safety | runtime | none — `OPEN-WEBTEST-002` | specified |
| `WEBTEST-003` | Browser and app-server teardown runs on MCP disconnect, EOF and any exception path; a failed `launch` cleans the partially created playwright/browser objects. | safety | runtime | none — `OPEN-WEBTEST-002` | specified |
| `WEBTEST-004` | Every started app server is reaped as a process group (`SIGTERM`, then `SIGKILL` after 5 s) on `stop_server`, `stop_all`, and process exit. | safety | runtime + test | `tests/test_appserver.py::TestServerManager::test_stop_all_reaps_process_group`, `::test_start_ready_stop` (pass locally 2026-11-30) | tested |
| `WEBTEST-005` | Startup crash or readiness timeout returns an error within the declared timeout plus 5 s, includes the server-log tail, and leaves no half-started process. | safety | runtime + test | `tests/test_appserver.py::TestServerManager::test_readiness_timeout_kills_and_returns_log`, `::test_crash_on_startup_surfaces_log` (pass) | tested |
| `WEBTEST-006` | App-server names are unique among running servers; a duplicate or unknown name fails closed and names the known set. | contract | runtime + test | `tests/test_appserver.py::TestServerManager::test_duplicate_name_rejected`, `::test_stop_unknown_name` (pass) | tested |
| `WEBTEST-007` | App servers are loopback-only: readiness probes `127.0.0.1`, and a command that binds a non-loopback interface is rejected or explicitly reported, never silently accepted. | security | runtime | none — `OPEN-WEBTEST-003` | specified |
| `WEBTEST-008` | Every tool call emits one ordered step record (monotonic `seq` per session, tool name, redacted argument digest, status, duration, start/end time) retrievable by the consumer; no action is hidden from the record. | observability | runtime + test | none — `OPEN-WEBTEST-004` | specified |
| `WEBTEST-009` | No hidden retry: one tool call performs at most one user-visible action; a failure is returned as a failure and is never internally retried or converted to success. Playwright actionability waits are bounded by the declared timeout. | correctness | runtime + test | code has no retry loop; no test — `OPEN-WEBTEST-004` | implemented |
| `WEBTEST-010` | Correctness never depends on a fixed sleep: waits use an observable condition (selector state, URL, network/DOM predicate) with an explicit timeout; `networkidle` is a heuristic and cannot be the sole success signal. | determinism | runtime + test | none — `OPEN-WEBTEST-016` | specified |
| `WEBTEST-011` | `query_elements` reports truncation explicitly: when more than 50 elements match it returns `count` and `truncated: true`, never a silently shortened list. | observability | runtime + test | none — `OPEN-WEBTEST-004` | specified |
| `WEBTEST-012` | An unknown tool fails closed with `status: "error"` and stable `E_UNKNOWN_TOOL`; it never guesses a similar tool. | contract | runtime + test | `tests/test_tools.py::test_call_unknown_tool` (pass) | tested |
| `WEBTEST-013` | A failed `tools/call` sets MCP `isError: true` and carries the error text; a successful call never sets it. | contract | runtime + test | `src/server.py` `_handle_method` (code only) — `OPEN-WEBTEST-005` | implemented |
| `WEBTEST-014` | Unknown JSON-RPC methods return `-32601`; malformed JSON returns `-32700`; notifications receive no response; `ping` returns `{}`. | contract | runtime + test | `tests/test_server.py::test_ping`, `::test_unknown_method`, `::test_malformed_json`, `::test_notification_no_response` (pass) | tested |
| `WEBTEST-015` | `initialize` echoes a supported date-string protocol version when asked for one, answers the newest supported version otherwise, and never echoes an unsupported value such as `"0.1"`. | compat | runtime + test | `tests/test_server.py::test_initialize`, `::test_initialize_echoes_client_version`, `::test_initialize_unknown_version_does_not_echo` (pass) | tested |
| `WEBTEST-016` | Unknown, misspelled, extra or missing tool arguments fail closed with `E_INVALID_ARGS` before any browser/server side effect; extra arguments are never silently ignored and a missing key never leaks a raw `KeyError`. | contract | runtime + test | none — `OPEN-WEBTEST-005` | specified |
| `WEBTEST-017` | The tool surface is versioned: adding is non-breaking; renaming, removing or changing an argument requires a version bump, a deprecation window of at least one minor release, and updated `tools/list` evidence. | compat | CI + review | none — `OPEN-WEBTEST-005`, `OPEN-WEBTEST-013` | specified |
| `WEBTEST-018` | The CLI rejects an unknown command or malformed usage with a non-fatal message, never maps it to another command, and closes the browser on exit. | contract | runtime + test | `src/cli.py` (code only) — `OPEN-WEBTEST-017` | implemented |
| `WEBTEST-019` | A vision result records `provider`, effective `model`, the effective `prompt` (text or digest), and the raw response text; the chosen provider is never omitted or inferred only from defaults. | observability | runtime + test | none — `OPEN-WEBTEST-006` | specified |
| `WEBTEST-020` | An unknown vision provider fails closed with `E_VISION_PROVIDER`; provider selection uses only an explicit tool argument or `VISION_PROVIDER`, never a silent fallback to another provider. | contract | runtime + test | `tests/test_vision.py::TestVisionProvider::test_get_provider_invalid` (pass) | tested |
| `WEBTEST-021` | Vision unavailability degrades explicitly: missing SDK → `E_VISION_DEP` with an install hint; missing key → `E_VISION_AUTH` before any network call; provider error → `E_VISION_PROVIDER` with secrets redacted. It never fabricates a PASS. | safety | runtime + test | partial: `src/tools.py` ImportError branch; no key preflight — `OPEN-WEBTEST-007` | specified |
| `WEBTEST-022` | A vision verdict is advisory: it is labeled as a model opinion and never satisfies a functional, DOM, or accessibility assertion or a visual-regression threshold by itself. | correctness | review + test | none — `OPEN-WEBTEST-006` | specified |
| `WEBTEST-023` | Screenshots, video, traces, storage-state and server logs are written only under a scratch root outside the tracked tree; a returned path is absolute, inside that root, and a caller-supplied path cannot escape it. | security | runtime + test | none — `OPEN-WEBTEST-008` | specified |
| `WEBTEST-024` | Credentials and PII are redacted from URLs, console text, network entries, error messages, storage-state and server-log tails before return or persistence; API-key patterns and URL userinfo are covered. | security | runtime + test | only vision error-key redaction exists — `OPEN-WEBTEST-007`, `OPEN-WEBTEST-008` | specified |
| `WEBTEST-025` | Scratch artifacts have a declared retention: they are deleted at session close or after a bounded TTL unless the caller explicitly opts into retention; storage-state is never left behind by default. | data-hygiene | runtime + test | none — `OPEN-WEBTEST-008` | specified |
| `WEBTEST-026` | Console and network buffers are session-scoped: reset on `launch` and `close`, tagged with `session_id`, never return entries from a prior session, and are bounded by a documented maximum entry count. | data-hygiene | runtime + test | none — `OPEN-WEBTEST-009` | specified |
| `WEBTEST-027` | Console/network capture is metadata-only: no request/response bodies, no `Cookie`/`Authorization` headers; URL userinfo and query/fragment token values are redacted. | security | runtime + test | shape is metadata-only; URLs are raw — `OPEN-WEBTEST-009` | specified |
| `WEBTEST-028` | No credential appears in a URL or log: `goto` rejects or strips userinfo credentials, and logs/errors never contain a provider key; TLS verification is on by default, and self-signed acceptance is an explicit opt-in (`ignore_https_errors`), never silent. | security | runtime + test | none — `OPEN-WEBTEST-010` | specified |
| `WEBTEST-029` | `evaluate` is disabled unless `ALLOW_EVALUATE=true`; when disabled it returns `E_EVALUATE_DISABLED` and executes no script. | security | runtime + test | `src/browser.py::evaluate` (code only) — `OPEN-WEBTEST-015` | implemented |
| `WEBTEST-030` | Accessibility evidence is a distinct artifact from a screenshot or visual diff: it asserts role/accessible-name/label, keyboard reachability and focus per element with pass/fail; missing evidence is reported as "not assessed", never "pass". | correctness | runtime + test | no a11y tool exists — `OPEN-WEBTEST-011` | specified |
| `WEBTEST-031` | The URL scheme allowlist is closed by default: only `http`, `https`, `about` and `data` are allowed; `file://` requires an explicit opt-in flag, not an unset-variable default. | security | runtime + test | `src/browser.py::goto` allows `file://` unless `BLOCK_FILE_URL` is set — `OPEN-WEBTEST-010` | specified |
| `WEBTEST-032` | `save_state`/`load_state` round-trip the state they claim (cookies plus origin localStorage) or explicitly name the supported subset; loading an unknown state fails closed with `E_STATE_NOT_FOUND`. | contract | runtime + test | docs claim cookies+localStorage; code restores cookies only — `OPEN-WEBTEST-014` | specified |

### Invariant detail (load-bearing rows)

```yaml
id: WEBTEST-001
statement: >
  A BrowserManager owns at most one live Playwright session. launch() while
  _browser or _page is non-None must return E_SESSION_ACTIVE and leave the
  existing session untouched; it must not overwrite _playwright, _browser,
  _context or _page.
type: safety
enforcement:
  - BrowserManager.launch guards on an existing session before starting playwright
  - unit test launches twice and asserts the first session id survives
evidence:
  - tests/test_browser.py (new test) — OPEN-WEBTEST-002
status: specified
failure: E_SESSION_ACTIVE; no state change, first session remains usable
```

```yaml
id: WEBTEST-002
statement: >
  close() attempts page, context, browser and playwright teardown independently,
  so one failing handle does not strand the rest; it is idempotent (second call
  returns ok) and clears _session_id, _console_logs, _network_requests,
  _states and any injected highlight.
type: safety
enforcement:
  - try/finally per handle inside BrowserManager.close
  - unit test calls close twice and asserts all fields are None/empty
evidence:
  - tests/test_browser.py::test_launch_and_close (happy path only) — OPEN-WEBTEST-002
status: specified
failure: E_CLOSE_PARTIAL with the handle names that failed; handles are nulled
```

```yaml
id: WEBTEST-008
statement: >
  Each tool invocation appends exactly one record to a per-session transcript:
  {seq, tool, arg_digest, status, started_at, ended_at, duration_ms}. seq is a
  monotonic integer starting at 1 for a session. Secrets are not put in
  arg_digest. A transcript tool returns records in seq order and is the
  authoritative "what happened" evidence.
type: observability
enforcement:
  - ToolRegistry.call_tool wraps every handler and records before/after
  - transcript is cleared by launch/close and tagged with session_id
  - test asserts order, count and that a failing call is present
evidence:
  - none yet — OPEN-WEBTEST-004
status: specified
failure: E_TRANSCRIPT_UNAVAILABLE if recording is disabled; the call still runs
```

```yaml
id: WEBTEST-016
statement: >
  ToolRegistry validates arguments against the declared params map before the
  handler runs. Missing required keys, unknown keys, wrong JSON types (for
  example timeout as a string) and empty required strings return
  E_INVALID_ARGS with the offending field; no KeyError or provider exception
  text reaches the client as the primary error.
type: contract
enforcement:
  - a shared validate_arguments(params_decl, arguments) used by call_tool
  - negative tests for missing, extra, wrong-type and empty arguments
evidence:
  - none yet — OPEN-WEBTEST-005
status: specified
failure: E_INVALID_ARGS with {field, expected}
```

```yaml
id: WEBTEST-019
statement: >
  VisionResult.to_dict() returns provider, model, prompt and analysis. prompt is
  the exact effective prompt sent (or its SHA-256 plus length when the caller
  opts into digest-only provenance). The provider name reported is the class
  actually invoked, not the requested alias.
type: observability
enforcement:
  - VisionResult carries prompt; both analyze handlers pass the effective prompt
  - test asserts prompt/provider/model for a mocked provider
evidence:
  - src/vision.py (provider/model only today) — OPEN-WEBTEST-006
status: specified
failure: E_VISION_PROVENANCE if the prompt cannot be recorded; the analysis is withheld
```

```yaml
id: WEBTEST-023
statement: >
  ARTIFACT_ROOT defaults to a per-process directory under the system temp dir
  (for example /tmp/sure-web-testing-<pid>/). screenshot(path), video output,
  future trace output, storage-state and server logs must resolve inside
  ARTIFACT_ROOT using os.path.commonpath, not a string prefix. A path outside
  the root returns E_PATH_DENIED before writing.
type: security
enforcement:
  - one scratch-root resolver used by every artifact writer
  - path containment test with "/tmp/../etc", "/tmp-evil" and an absolute escape
evidence:
  - none yet — OPEN-WEBTEST-008
status: specified
failure: E_PATH_DENIED; no file is written
```

```yaml
id: WEBTEST-024
statement: >
  Before returning or persisting, the harness redacts: URL userinfo
  (credentials in the authority component), query/fragment values whose key matches
  token|key|secret|password|auth|code|session, provider key patterns
  (sk-*, AIza*, JWT), Cookie/Authorization/Set-Cookie values, and obvious email
  addresses in server-log tails. Redaction is applied once in a shared helper,
  not per call site.
type: security
enforcement:
  - redact(text_or_url) helper with unit tests for each pattern
  - console/network/error/log tests use synthetic secrets and assert absence
evidence:
  - only tools.py error redaction exists — OPEN-WEBTEST-007, OPEN-WEBTEST-008
status: specified
failure: fail closed (E_REDACTION_FAILED) rather than return the unredacted value
```

```yaml
id: WEBTEST-026
statement: >
  launch() starts a new session_id and empties the console/network buffers;
  every entry carries session_id; get_console_logs/get_network_requests filter
  by the current session and cap at 10,000 console and 5,000 network entries
  (oldest dropped, with a dropped count). close() empties both buffers.
type: data-hygiene
enforcement:
  - buffer reset in launch and close
  - bounded deque with dropped counter
  - test launches, logs, relaunches, and asserts the old entries are absent
evidence:
  - none yet — OPEN-WEBTEST-009
status: specified
failure: E_SESSION_MISMATCH if a buffer entry lacks the live session id
```

```yaml
id: WEBTEST-030
statement: >
  A dedicated accessibility capture returns one record per checked element:
  {selector, role, accessible_name, label, keyboard_reachable, focus_visible,
  pass, reason}. It uses DOM/ARIA/keyboard evidence, never a screenshot. A
  consumer may attach the artifact to a report, but the harness never emits an
  overall "a11y pass" without per-assertion pass records.
type: correctness
enforcement:
  - new tool (for example check_accessibility) over DOM attributes and keyboard events
  - fixture page with a good and a bad control; both outcomes asserted
evidence:
  - none; no a11y tool exists — OPEN-WEBTEST-011
status: specified
failure: E_A11Y_UNAVAILABLE when the check cannot run; reported as "not assessed"
```

## 6. Bounds and concurrency

- **One session per process.** The MCP stdio loop serializes tool calls; there
  is no intra-session concurrency guarantee. Two MCP clients are two processes
  and must not share a browser.
- **App servers:** readiness poll default 30 s (per call, caller-overridable);
  stop escalation 5 s after `SIGTERM`; log tail capped at 16,384 bytes / 40
  lines; one server per name.
- **Interaction waits:** `click`/`fill`/`wait_for` default 10,000 ms;
  `get_text`/`get_attribute` hard-code 5,000 ms; `query_elements` inner
  evaluate 1,000 ms. `goto` defaults to `networkidle` (heuristic — see
  `WEBTEST-010`).
- **DOM queries:** `query_elements` caps results at 50 today (silent —
  `WEBTEST-011`). Full `get_dom` has no size cap; a caller can request an
  arbitrarily large page.
- **Buffers:** unbounded today (`WEBTEST-026` proposes 10,000 console / 5,000
  network). `save_state` files are unbounded in count and size.
- **Artifacts:** screenshot is base64-inlined into the response, so a large
  full-page capture is bounded only by memory. Video size is unbounded and
  controlled by the browser. `start_video` after `launch` only flips a flag —
  Playwright records at context creation — so video must be requested via
  `launch(record_video=true)` or the call is a no-op (`OPEN-WEBTEST-008`).
- **Reentrancy:** `ServerManager` is not thread-safe; it assumes the single
  stdio loop. Any future concurrent transport must add a lock before sharing it.

## 7. Failure and degradation

Current failures are free-text strings; the spec fixes stable codes. Until
`OPEN-WEBTEST-005` lands, consumers must treat `status == "error"` as the only
reliable signal and must not parse messages.

| Code | Trigger | Required behavior |
|---|---|---|
| `E_NO_SESSION` | tool called before `launch` / after `close` | error; no side effect |
| `E_SESSION_ACTIVE` | second `launch` while live | error; keep first session |
| `E_UNKNOWN_TOOL` | `tools/call` name not registered | `isError`, no handler run |
| `E_INVALID_ARGS` | missing/extra/wrong-type argument | `isError`, no side effect |
| `E_UNKNOWN_METHOD` (`-32601`) | unknown JSON-RPC method | JSON-RPC error |
| `E_PARSE` (`-32700`) | malformed JSON line | JSON-RPC error, loop continues |
| `E_INTERNAL` (`-32603`) | unexpected handler exception | JSON-RPC error, no traceback to client |
| `E_BLOCKED_SCHEME` | URL scheme not allowlisted | error; page unchanged |
| `E_EVALUATE_DISABLED` | `evaluate` without env opt-in | error; no script |
| `E_VISION_PROVIDER` | unknown provider or provider API failure | error; redacted message |
| `E_VISION_DEP` | provider SDK not installed | error with install hint |
| `E_VISION_AUTH` | provider key absent | error before network |
| `E_SERVER_DUPLICATE` | `start_server` reuses a live name | error; existing server untouched |
| `E_SERVER_UNKNOWN` | stop/logs an unknown name | error listing known names |
| `E_SERVER_START` | command cannot start | error with log tail |
| `E_SERVER_TIMEOUT` | port not ready within timeout | error with log tail, process killed |
| `E_STATE_NOT_FOUND` | `load_state` unknown name | error |
| `E_PATH_DENIED` | artifact path escapes scratch root | error; no write |
| `E_IMAGE_INVALID` | `analyze_image` non-PNG/JPEG | error |
| `E_A11Y_UNAVAILABLE` | a11y check cannot run | "not assessed", never pass |

**Degradation rules.** A missing vision provider degrades the vision tool only;
browser tools keep working. A failed app server degrades the run to an error
with its log; it never leaves a half-started process. A failed screenshot
aborts `analyze_screenshot` rather than analyzing a stale image. No degradation
may turn an unverified claim into a pass.

## 8. Security, privacy, data classes, licensing

**Data classes handled.** URLs (may contain credentials/tokens), DOM text
(may contain PII), console messages, network metadata, screenshots/video (may
show PII), cookies/localStorage (secrets), app-server logs (may echo env
secrets), vision prompts/responses (sent to a third-party provider), and
process/host metadata.

**Rules.**

- API keys are read from the environment only; never accepted as tool
  arguments, never logged, never written to artifacts.
- Artifacts are scratch (`WEBTEST-023`) and redacted (`WEBTEST-024`); they are
  never committed. `.gitignore` already excludes `recordings/`,
  `playwright-report/`, `test-results/`, `.env` and `.positronic/`, but that is
  not a substitute for scratch-root containment.
- Default scheme allowlist is `http`, `https`, `about`, `data`; `file://` is
  currently allowed by default and must change (`WEBTEST-031`).
- TLS verification must stay on by default; self-signed acceptance is an
  explicit fixture opt-in, never a global default (`WEBTEST-028`).
- No telemetry is emitted by this project. Vision calls go to the configured
  provider; that is the only outbound network path owned here.
- Vision responses may contain PII; they are advisory output and must not be
  persisted into tracked files.
- `evaluate` is arbitrary same-origin JS and stays opt-in (`WEBTEST-029`).
- **License:** `pyproject.toml` declares MIT, but there is **no root `LICENSE`
  file** and the hub records `license: TBD`. The MIT claim is therefore not
  evidenced (`OPEN-WEBTEST-012`). Provider SDKs (Google GenAI, OpenAI) carry
  their own licenses; no third-party notices file is shipped.

## 9. Compatibility and migration

- **MCP:** speaks `2024-11-05`, `2025-03-26`, `2025-06-18`; echoes a requested
  supported version, otherwise answers `2025-06-18`. The v1-era `params` map is
  kept alongside JSON-Schema `inputSchema`; v1 clients that tolerated `"0.1"`
  cannot be supported because that was never a protocol version.
- **Runtime:** Python `>=3.11`; Playwright `>=1.50` with Chromium installed;
  vision extras `google-genai>=1.0`, `openai>=1.0`. No upper bounds are
  declared, so an SDK major release is untested until CI pins it
  (`OPEN-WEBTEST-013`).
- **Tool surface:** 32 browser/vision tools; 36 when app-server tools are
  registered. Consumers that hard-code a count or enumerate names must pin the
  package version.
- **Deprecation:** not yet implemented. The rule in `WEBTEST-017` (one minor
  release, changelog, updated `tools/list` evidence) applies to all public
  names, including CLI commands and env vars.
- **Migration:** renaming `agentic_web_testing` → `sure_web_testing` is complete
  in packaging; stale egg-info directories remain on disk but are gitignored.
  No data migration exists (all state is scratch).

## 10. Test plan

| Layer | Required for `hardened` | Today |
|---|---|---|
| Unit: lifecycle, arg validation, redaction, vision provenance | yes | partial (46 non-browser tests pass locally; browser tests not re-run in this pass) |
| Integration: stdio server, app-server start/stop/timeout, unknown tool/method | yes | tested (appserver/server/protocol/tools) |
| Browser: launch/close/second-launch/teardown, console/network scoping, screenshot path containment | yes | `tests/test_browser.py` exists but was **not run** in this spec pass (no new browser run allowed) |
| Negative/adversarial: path escape, URL userinfo, secret redaction, malformed args, provider failure | yes | mostly missing (`OPEN-WEBTEST-005/007/008/009/010`) |
| Accessibility: role/name/keyboard/focus fixtures | yes, for any a11y claim | absent (`OPEN-WEBTEST-011`) |
| Vision: mocked provider provenance and degradation | yes | provider selection tested; provenance/auth not |
| CI: the above on every push | yes | **no `.github/` workflow** (`OPEN-WEBTEST-001`) |
| Performance/load | no | out of scope |

`hardened` requires a green CI run of the named evidence, not a local pass.
This pass ran `pytest tests/test_appserver.py tests/test_tools.py
tests/test_server.py tests/test_protocol.py tests/test_vision.py
tests/test_cli.py -q` → **46 passed** (2026-11-30). Browser tests were
deliberately not run.

## 11. OPEN items

| ID | Question | Owner | Due |
|---|---|---|---|
| `OPEN-WEBTEST-001` | Add a CI workflow (`.github/workflows/ci.yml`) that runs the unit/integration suite, ruff, mypy and the negative/redaction tests; no workflow exists today, so no invariant can reach `hardened`. | operator | before any `hardened` claim |
| `OPEN-WEBTEST-002` | Add browser lifecycle tests: second `launch` rejection, idempotent `close`, partial-launch cleanup, teardown on EOF/exception, buffer/state reset. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-003` | Define loopback enforcement for `start_server` (detect non-loopback bind or refuse unless `ALLOW_NON_LOOPBACK=true`); test with a `0.0.0.0` fixture. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-004` | Design and implement the ordered step transcript (`seq`, arg digest, status, duration) plus explicit `query_elements` truncation fields; test ordering and failure recording. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-005` | Add argument validation with typed codes, stable `E_INVALID_ARGS`/`E_UNKNOWN_TOOL`, and a server test for `isError`; update the stale 29-tool comment to 32/36. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-006` | Record the effective vision prompt (text or digest) in `VisionResult`; label results advisory; test with a mocked provider. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-007` | Preflight provider key (`E_VISION_AUTH`), unify secret/PII redaction, and add synthetic-key tests for errors, URLs, console/network and logs. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-008` | Introduce a scratch root, replace `startswith` path checks with `commonpath`, clean artifacts on close/TTL, and stop writing video to `./recordings`. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-009` | Scope console/network to `session_id`, reset at launch, bound buffer sizes, and redact URL userinfo/query tokens. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-010` | Reject/strip userinfo URLs, make `file://` opt-in (remove the `BLOCK_FILE_URL` inversion), and add an explicit `ignore_https_errors` self-signed fixture. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-011` | Add a distinct accessibility evidence tool (role/name/label/keyboard/focus) with good/bad synthetic fixtures; never infer a11y from pixels. | operator | 0.4.0 |
| `OPEN-WEBTEST-012` | Add a root `LICENSE` (MIT) and a CI license check; reconcile the hub's `license: TBD`. | operator | before publish |
| `OPEN-WEBTEST-013` | Publish a compatibility/deprecation matrix (Python/Playwright/SDK upper bounds, tool-surface version, consumers) and pin it in CI. | operator | 0.3.0 |
| `OPEN-WEBTEST-014` | Make `save_state`/`load_state` round-trip cookies **and** origin localStorage, or narrow the docs and add `E_STATE_NOT_FOUND`. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-015` | Add a test that `evaluate` is refused with `E_EVALUATE_DISABLED` when `ALLOW_EVALUATE` is unset. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-016` | Replace `networkidle` defaults with condition-based waits (`wait_for` on selector/URL/response) and document the timeout for every action. | sure-web-testing owner | 0.3.0 |
| `OPEN-WEBTEST-017` | Add CLI contract tests for unknown command, malformed usage, and close-on-exit. | sure-web-testing owner | 0.3.0 |

## 12. Change log

| Date | Change | Version |
|---|---|---|
| 2026-11-30 | Initial watertight invariant spec at baseline 0.2.0: session/app-server lifecycle, ordered steps/no hidden retries, MCP/CLI contract and argument fail-closed, vision provenance/degradation, scratch/redaction/session-scoped artifacts, deterministic waits, distinct accessibility evidence, credential/TLS/file hygiene, compatibility and OPEN gaps. | 0.2.0 |
