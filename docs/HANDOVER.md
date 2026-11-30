# Handover — `sure-web-testing` invariant spec

> From: sure-master hub · To: `sure-web-testing` owner
> Project: `sure-web-testing` (this repository)
> Brain: `sure-web-testing` (profile `long_term`, embed `lexical`, uuid `969d9dc2-e86c-448c-988e-8c3f85a33062`)
> Wave: 4 · Status: handover complete

## Mission

Write the watertight invariant spec for the persistent browser/vision test
harness: explicit session and app-server lifecycle, ordered observable steps
with no hidden retries, a stable MCP/CLI contract that fails closed on unknown
tools/arguments, provider-agnostic vision with recorded provenance and explicit
degradation, scratch-only/redacted artifacts, session-scoped console/network,
deterministic selectors/timeouts, separate accessibility evidence, credential
hygiene, and compatibility.

## Brain-first

Run against the project-scoped brain only:

```js
tools.positronic_info({ dir: "." })  // run from the sure-web-testing project root
tools.positronic_recall({ dir: ".", text: "persistent browser session steps MCP vision artifacts accessibility" })
tools.positronic_query({ dir: ".", objects: true })
```

`positronic_info` reported the `sure-web-testing` brain (`long_term`,
`lexical`; Engram and lexical tiers `ok`, BGE `down`, Llama `missing`).
`recall` and `query(objects: true)` returned **0 results**. The spec was written
repo-first; the empty brain is recorded in both spec headers, not hidden.

## Research inputs

Read in full or sampled:

- `README.md`, `SKILL.md`, `AGENTS.md`, `pyproject.toml`, `.gitignore`
- `src/browser.py`, `src/tools.py`, `src/vision.py`, `src/appserver.py`,
  `src/server.py`, `src/protocol.py`, `src/cli.py`
- `tests/test_browser.py`, `test_appserver.py`, `test_tools.py`,
  `test_vision.py`, `test_server.py`, `test_protocol.py`, `test_cli.py`,
  `test_highlighting.py`, `conftest.py`
- `docs/vision-config.md`,
  `docs/superpowers/specs/2026-07-24-agentic-web-testing-design.md`
- `scripts/security_check.py`, `scripts/with_server.py`
- hub `spec/templates/PART-SPEC.md`, `spec/CROSS-CUTTING.md`, `spec/parts.yaml`,
  and the `sure-ui` spec/manifest/handover for shape consistency.

## What I did

1. Queried the project brain first (empty; recorded).
2. Audited the implementation against the 11 required invariant areas and
   checked for real enforcement/test evidence.
3. Ran only the non-browser test modules:
   `pytest tests/test_appserver.py tests/test_tools.py tests/test_server.py
   tests/test_protocol.py tests/test_vision.py tests/test_cli.py -q`
   → **46 passed** (2026-11-30). Browser tests were deliberately **not run**
   (constraint: no new browser run).
4. Wrote `docs/INVARIANTS.md` in the hub `PART-SPEC.md` shape with 32
   `WEBTEST-*` invariants, a public-contract table, error taxonomy, bounds,
   failure/degradation, security/data/licensing, compatibility, test plan,
   17 OPEN items, and a changelog.
5. Wrote `spec/invariants.yaml` with the same 32 entries (`id`, `title`,
   `statement`, `type`, `enforcement`, `evidence`, `status`, `failure`) plus
   `open_items` and `change_log`; validated it with `yaml.safe_load`.

No commit, no push, no browser launch, no screenshots/traces, no secrets or
internal hosts.

## Enforced vs specified

| Status | Count | Meaning |
|---|---|---|
| `tested` | 7 | Named local test(s) pass: app-server group reap/readiness/names, unknown tool, JSON-RPC errors, version negotiation, unknown vision provider. |
| `implemented` | 4 | Behavior is in code but has no test: no-retry loop, `isError`, CLI rejection, `evaluate` gate. |
| `specified` | 21 | Required by this spec; code is missing, partial, or contradicted. Includes all lifecycle teardown/one-session, step transcript, arg validation, vision provenance/auth, artifact containment/redaction/retention, session scoping, a11y, URL/TLS/file hygiene, state round-trip. |
| `hardened` | 0 | **No invariant is hardened.** There is no `.github/` workflow; local passes are not CI evidence. |

## Evidence gaps (largest first)

1. **No CI at all.** `sure-web-testing` has no `.github/` directory, so no
   invariant can meet the hub's `HUB-EVID-001`. Even the 7 `tested` rows are
   local-pass only.
2. **Browser lifecycle is untested.** `tests/test_browser.py` covers happy-path
   launch/goto/screenshot but not second launch, idempotent close, partial-launch
   cleanup, or EOF teardown. `launch()` currently overwrites live handles and
   leaks the previous Playwright instance; `close()` is not idempotent-safe.
3. **Vision provenance/auth.** `VisionResult` records `provider`/`model`/
   `analysis` but not the prompt. A missing API key is not preflighted; the SDK
   call fails and is caught generically.
4. **Artifacts/security.** `screenshot(path)` accepts an uncontained path;
   `analyze_image` uses `realpath(...).startswith("/tmp")`, which accepts
   `/tmp-evil`; video is written to `./recordings` (CWD); storage-state and
   server logs persist in temp; no cleanup. Only vision error strings redact API
   keys. Console/network URLs are returned raw; no TLS or `file://` policy.
5. **No accessibility tool.** `WEBTEST-030` is entirely specified-only.
6. **No step transcript or argument validation.** Steps are only observable as
   separate calls; `query_elements` silently truncates at 50; extra arguments are
   ignored and a missing key surfaces a raw `KeyError` string.
7. **No license evidence.** `pyproject.toml` says MIT but there is no root
   `LICENSE` file; the hub records `license: TBD`.

## Artifact / security hygiene in this pass

- Only three tracked text files were created. No screenshot, trace, video,
  recording, log capture, cookie jar, or storage-state file was produced.
- No new browser run, so no temporary browser artifact exists from this pass.
- The spec uses synthetic examples only; no real hostnames, emails, keys, or
  PII. Provider keys appear only as masked patterns (`sk-*`, `AIza*`).
- `.positronic/` was not read from or written to beyond the brain tool calls;
  it remains initialized and gitignored. `.gitignore` already contained the
  brain ignore and `recordings/`; it was not edited by this pass (the
  pre-existing local modification to `.gitignore` was left untouched).
- No commit or push was made.

## Consumer assumptions

- **sure UI / e2e / visual / fidelity suites** drive the MCP server as a local
  stdio process, one session per process, and pin the package version because
  the tool surface is 32 (browser) or 36 (with app server).
- **Thunderbird e2e** may use `start_server`/`stop_server` and expects process
  groups to be reaped; it must supply its own fixtures and accept that
  `networkidle` is only a heuristic.
- **Future Outlook / management-console tests** must not treat a vision verdict
  as a functional or accessibility pass, and must keep artifacts out of their
  source trees.
- Consumers may rely on `status == "error"` today, but must **not** parse error
  message text until `OPEN-WEBTEST-005` lands stable codes.
- Consumers that need `file://` or self-signed TLS must opt in explicitly once
  `OPEN-WEBTEST-010` lands; today `file://` is allowed by default, which is the
  opposite of the target contract.

## Open questions

- Should `start_server` refuse non-loopback binds outright, or allow them only
  under an explicit `ALLOW_NON_LOOPBACK=true`? (Hub invariant says loopback-only;
  current probe only checks `127.0.0.1`.)
- Is a per-session step transcript an acceptable memory cost, or should it be
  opt-in with a bounded ring buffer?
- Should `analyze_screenshot` persist the screenshot for replay, or delete it
  immediately after encoding?
- Does any consumer depend on the current `networkidle` default, or can
  `goto`/`wait_for` move to condition-based waits without a breaking change?
- Is `save_state` intended to restore `localStorage` (docs claim it) or only
  cookies (code does)?
- Who owns the root `LICENSE` and the MIT/TBD reconciliation — this repo or the
  hub?

## Files changed

| File | Change |
|---|---|
| `docs/INVARIANTS.md` | New: 32-invariant part spec in `PART-SPEC.md` shape. |
| `spec/invariants.yaml` | New: machine-readable manifest with 32 invariants, 17 OPEN items, change log. |
| `docs/HANDOVER.md` | New: this handover and "what I did". |

Not changed: `src/`, `tests/`, `pyproject.toml`, `.gitignore`, `.positronic/`.
No commit, no push.

## Top 3 risks / gaps

1. **No CI and no browser-lifecycle tests** — zero invariants can be called
   hardened; the one-session/teardown guarantees are unproven and the current
   `launch()` can orphan the prior Playwright instance.
2. **Artifact/secret containment is not implemented** — caller-controlled
   screenshot paths, prefix-based `/tmp` checks, CWD-relative video, unredacted
   URLs/logs, and persistent storage-state mean a real run can leak PII/secrets
   or write outside scratch.
3. **Accessibility and vision provenance are absent** — there is no a11y
   evidence path at all, and vision does not record its prompt or preflight its
   key, so consumers cannot distinguish "not assessed"/"provider unavailable"
   from a genuine result.
