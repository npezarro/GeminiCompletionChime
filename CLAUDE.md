# Agent Bootstrap

On session start, read and apply the global rules from the local clone:

```bash
AG="$HOME/repos/agentGuidance"; [ -d "$AG" ] || AG="$HOME/agentGuidance"; cat "$AG/agent.md"
```

If the clone is missing, continue with the fallback rules below. Do not block on
this. The source repo is private, so an unauthenticated fetch returns 404; the
public mirror is github.com/npezarro/openAgentGuidance (infrastructure-specific
guidance excluded).

Also load any sub-guidance relevant to the current task:
- `guidance/testing.md` — when writing or running tests
- `guidance/debugging.md` — when diagnosing issues
- `guidance/code-review.md` — before committing or opening PRs
- `guidance/dependencies.md` — when adding or updating packages

## Fallback Rules (applied if remote fetch fails)

If you cannot fetch `agent.md` from the remote, apply these core rules:

1. **Plan before coding.** Outline approach, confirm before implementing.
2. **Never commit to `main`.** Use assigned branch or create `claude/<task>`.
3. **Run `npm run build` before every commit.** Never commit broken code.
4. **No secrets in commits.** No `.env`, API keys, tokens, or passwords.
5. **Update `context.md` before every push.** Next agent depends on it.
6. **Ask, don't guess.** Stop and clarify ambiguous requirements.
7. **Batch large tasks.** Commit every 5-10 items. Don't risk losing work.
8. **Match existing patterns.** Read the codebase before writing new code.
9. **Diagnose before retrying.** Understand failures, don't loop blindly.
10. **Dry-run destructive commands.** Use `--dry-run` when available.

For the full ruleset, see `agent.md` in this repository.

## Testing

- Framework: Vitest with jsdom environment
- Run tests: `npm test` (single run) or `npm test:watch` (watch mode)
- Lint: `npm run lint` (ESLint v9 flat config in `eslint.config.js`)
- CI: GitHub Actions (`.github/workflows/test.yml`) runs lint + tests on push/PR to `main`
- **Pin CI to Node.js 22 (current LTS).** Node 20 reached end-of-life on April 30, 2026 — the workflow's `node-version` must be `22`, not `20` or `lts/*` (which can shift unexpectedly). The CI file must be named `test.yml`, and `package-lock.json` must stay committed (CI uses `npm ci`, which requires the lockfile).

## Tampermonkey Userscript Rules

- **Debug flags must be disabled before committing.** Use boolean constants (`const DEBUG = false`) and gate all console output behind them. Never commit with debug/verbose flags enabled. This repo had `HEARTBEAT_LOG` and `NET_DEBUG` left enabled (April 2026), producing console spam every 750ms for all users.
- **Bump `@version` on every change** so Tampermonkey detects the update and auto-updates for users.
- Preserve the `==UserScript==` header block integrity when editing `script.js`. Do not remove or reorder header fields.

## Module Structure

- `script.js` — Tampermonkey userscript entry point
- `fsm.js` — Extracted FSM module for testability. Exports: `STATE` (ARMED, STREAMING, DONE), `DEFAULT_CONFIG`, `createFSM(config)`

## Tampermonkey Standards

- Every `.user.js` file must include `@updateURL` and `@downloadURL` headers pointing to the VM domain (not GitHub raw URLs, which require auth for private repos).
- Bump `@version` on every change so Tampermonkey detects the update.
- Ship with all debug/verbose logging flags disabled. Use boolean constants (`const DEBUG = false`) and gate console output behind them. Never commit `true` to production.
- Deploy updated scripts via `~/repos/browser-agent/sync-tm-scripts.sh` to sync to VM hosting.

## Per-Tab Sandbox Overhead

This script runs continuously on every Gemini tab and has historically used heartbeat polling (e.g., `HEARTBEAT_LOG` every 750ms). Tampermonkey's per-tab sandbox architecture can cause severe CPU overhead when scripts with frequent timers run across many tabs. In April 2026, Edge accumulated ~14 hours of CPU time with only 6 tabs open in a related script (browser-logs) due to TM's per-tab sandbox overhead.

**Mitigations to apply when modifying this script:**
- Keep polling intervals as long as the UX allows (the current 750ms heartbeat is the lower bound).
- Avoid adding new persistent timers; reuse the existing FSM tick where possible.
- Never reintroduce always-on `console.*` logging — gate behind `const DEBUG = false`.

**When to migrate to an MV3 Chrome extension** (e.g., chrome-automation hub):
- If polling/console patching ever needs to run on every page (`@match *://*/*`) rather than scoped to Gemini.
- If Task Manager shows high CPU/memory from TM specifically.
- If the script needs a single shared service worker instead of per-tab instances.

For now, scoped `@match` on the Gemini domain keeps this within TM's reasonable territory.

## Install Page Maintenance

The TM scripts install page lives at `example.com/tm-scripts/` (OAuth-gated). When bumping `@version`:

1. Update the `@version` in `script.js`.
2. Update the version field for this script in `~/repos/browser-agent/tm-scripts/index.html` SCRIPTS array.
3. Run `~/repos/browser-agent/sync-tm-scripts.sh` to deploy.

## Testing Practices

The "Testing" section above covers how to *run* the suite. These are the output-affecting practice rules from `agentGuidance/guidance/testing.md`, incorporated here because this repo has a real Vitest suite (`fsm.test.js`) around the FSM + network detection logic.

- **Bug fixes get a regression test.** When fixing an FSM or completion-detection bug, first add a test that fails without the fix and passes with it. This locks in the fix against the whole class of regression, not just the one reported instance.
- **New functions with logic get a unit test** covering the happy path plus edge cases — empty/null/undefined input, boundary conditions, and error paths. Config- or copy-only changes need no new test; don't add test infra that isn't there unless asked.
- **Mock at boundaries, not internals.** The FSM's boundaries are the DOM (jsdom elements), timers/`Date.now()`, and the `fetch`/network interception used for streaming detection. Stub those rather than reaching into FSM private state, and reset mocks between tests.
- **Test the contract, not the implementation.** Assert on exported behavior (`STATE` transitions, `DEFAULT_CONFIG`, `createFSM`), not private variables, jsdom internals, or Vitest itself.
- **Keep the suite green before every commit.** `npm test` (single run) must pass locally; CI runs the same on push/PR.

## Test the Shipped Artifact (audit-29)

From `agentGuidance/guidance/testing.md` (run the real code path; a self-authored synthetic test can share the bug's own assumption). Incorporated because the Testing Practices section above points the suite at `fsm.js`, which is not the file users run.

- **`fsm.js` is an extraction, not the userscript.** Tampermonkey loads `script.js` as one self-contained IIFE that imports nothing. `script.js` inlines its own `CONFIG`, `SELECTORS`, `STATE`, network-hook logic (URL hint matching, attach window), and `makeChimeWavDataURL()`, while `fsm.test.js` imports only `fsm.js`. A green suite proves the extraction is correct and says nothing about the script installed in the browser.
- **A change to detection logic, a selector, a config value, or the chime must land in BOTH files in the same commit.** Edit `script.js`, then mirror the same change into `fsm.js` (or the reverse). A fix that lands only in `fsm.js` reaches nobody, and the repo looks fixed while every install keeps the bug.
- **A regression test only counts if it exercises what ships.** When fixing a completion-detection bug, confirm the fix is in `script.js` and that the test's expectation matches the inlined code there, not just the `fsm.js` version. Prefer a parity check that reads `script.js` as text and asserts mirrored values (`STATE`, `POLL_MS`, `NET_URL_HINTS`, the attach window) match `DEFAULT_CONFIG` and the other exports of `fsm.js`, so drift fails the suite instead of hiding inside it. Asserting a symbol is present is not asserting it is correct.
- **Run the suite from the main checkout, not with a worktree nested inside it.** `vitest.config.js` sets no `include`, so Vitest collects every `*.test.js` under the repo, including a worktree under `.claude/worktrees/`. If the test count looks exactly 2x, that is the cause, not new tests.
