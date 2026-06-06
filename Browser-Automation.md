# Browser Automation

Rostyman ships an embedded Chromium test runner alongside the API client and database client. You can drive real browsers, assert against the DOM, scan for performance / security / accessibility issues, and verify a database mutation in the same test — without leaving the app.

> **⚠️ Beta.** Browser Automation ships as a Beta feature. The recorder and replay engine are reliable on simple sites and localhost apps, but complex single-page apps, OAuth flows, cross-origin iframes, and anti-bot / third-party sites may not record or replay correctly. It is free during the v1.0 cycle and improving with each release.

## Opening

Click the **Browser** sidebar entry, or open a new tab and pick **Browser**. Type a URL and press Enter — Rostyman captures every network request, console message, and storage interaction from that point onward.

## Three-Phase Analysis

Press **Analyze** to run three scans against the current page, each scored 0–100:

- **Performance** — page load timing, transferred bytes, render-blocking resources, large layout shifts
- **Security** — mixed content, CSP presence, cookie flags, exposed token-shaped strings in requests
- **Accessibility** — axe-core WCAG audit (contrast, alt text, ARIA validity, landmarks)

Results persist per URL so you can compare runs over time.

## Test Recorder + Runner

Click **Record** to capture a session. Clicks, keystrokes, navigations, scrolls, hovers, and key combos all become steps. Stop recording and you have a runnable test.

Each step is one of 23 types including `navigate`, `click`, `type`, `hover`, `drag`, `wait`, `waitForSelector`, `tap`, `swipe`, `longPress`, `pinch`, `assert`, `assertScreenshot`, `assertAccessibility`, `assertDB`, `assertApiCall`, `screenshot`, `setViewport`, `setCookie`, `clearStorage`, `evalJs`, `mockNetwork`, `setNetworkThrottle`, `setUserAgent`.

## Test Isolation

Each test declares an isolation mode that controls state carry-over:

- `fresh` — new browser context (empty cookies + storage)
- `inherit` — share the parent project's context
- `session` — restore a saved snapshot of cookies + storage

`beforeAll`, `afterAll`, `beforeEach`, `afterEach` hooks run in the standard order at project, group, and test level. Bleed detection warns when a test leaves persistent state behind.

## Visual Regression

`assertScreenshot` PNG-pixel-diffs against a baseline. The first run captures the baseline; later runs fail when the diff exceeds the threshold. Diffs are stored in the Run History panel.

## Selector Playground

**Ctrl+Shift+S** opens a live CSS selector tester. Type a selector and matching elements highlight in real time. Build robust selectors before they break.

## assertDB

Browser tests can include `assertDB` steps that run SQL against any configured DB connection and fail the test on the result. Connections can be bound at project / group / test level.

Verifying a UI action against the actual database in the same test — with no external glue code — is a standout capability of Rostyman's runner.

## Test Management

- **Tags + filter** — tag tests `smoke` / `auth` / `pricing` and filter the run list
- **Flaky quarantine** — intermittent failures get a `[Q]` badge and are excluded from default runs
- **Run history** — status, duration, final-state screenshot per run
- **Viewport matrix** — run the same test across desktop / tablet / mobile viewports in one pass
- **Network mocking** — redirect requests to data-URL responses for deterministic tests

## Cookie & Storage Inspector

The right panel **Cookies & Storage** tab lets you inspect, **add**, edit, delete cookies and localStorage / sessionStorage entries for the current origin. Click any value (or the pencil icon) to edit in place; press **+** to add a new entry. Save full state as a session snapshot and restore it from any test using `session` isolation.

## URL Bar Autocomplete

The address bar tracks every URL you navigate to in `browser_url_history`, ranked by recency + visit count. Focus the URL bar and you get:

- A dropdown of the 10 most-recent matching URLs
- **Inline ghost-text completion** (Chrome-omnibox style) — typing a prefix shows the most-likely completion as faded inline text. Press **Tab** or **→** (when the cursor is at end of input) to accept.

History is per-workspace, separate from the API client's request history.

## Headless CLI (`rostyman-test`)

Web Intelligence tests run from the command line too. The bundled `dist-cli/rostyman-test` binary spawns Rostyman headlessly, runs the listed tests, and writes JSON + JUnit XML reports.

```
rostyman-test run <test-id-1>,<test-id-2> [--env=<env-id>] \
                                          [--out=<dir>] \
                                          [--format=json,junit] \
                                          [--timeout=<ms>]
```

Exit codes follow CI convention: **0** all passed, **1** at least one failure, **2** driver error / timeout.

## AI-Assisted Test Generation

Click the ✨ Sparkles button at the top of the Tests panel to open **Generate Tests**. The dialog scans the current page, detects flows (login, signup, forgot-password, checkout, search, contact, list-view) via a heuristic page-flow analyzer, and proposes a checklist of test plans — each with realistic faker-generated values plus adversarial variants (empty / long / invalid / SQL injection / XSS / unicode). Optionally hit **Ask AI for extras** for edge-case plans the heuristics missed; the AI never sees your data without you choosing API-key mode (local CLI keeps everything local).

## Self-Healing Selectors

Every recorded step stores up to 8 selector candidates ranked by stability: `data-testid` > `id` > `name` > `aria-label` > role+text > visible-text > stable-class > tag+parent-path. Replay tries them in order and uses the first that resolves to exactly one element. Recording-time verification drops candidates that match more than one element on the page and appends `:nth-of-type(N)` to disambiguate.

When every candidate misses, the failed step grows a **🔧 Repair with AI** button. The AI gets the page's current HTML + the step's intent + the missed selectors, and proposes one replacement. Never auto-applies — the suggestion appears in a modal with reasoning + accept/reject.

## Perf Trends (per-step cross-run history)

Once a test has run a few times, the **Trends** toggle (alongside Runs and Timeline) shows a per-step row with an inline SVG sparkline of the last 30 runs + min / avg / p95 + a trend arrow comparing the last-5-run average against the prior 5 (▼ green = sped up, ▲ red = regression, – when noise floor). Trend logic requires both ≥ 10 ms AND ≥ 5% movement to flip from flat, so single-run jitter doesn't trigger false alarms.

## Cross-Module Step Types

A test can mix UI actions with API calls and DB queries via three special step types:

- **`apiRequest`** — picks a saved request from Collections, sends it (same code path the API client uses), stores `{status, statusText, headers, body, raw}` into a test variable.
- **`dbQuery`** — picks a saved DB connection, runs SQL, binds the result as scalar / row / rows[].
- **`assertDB`** — runs SQL and compares the first cell to an expected value. Works with all 8 database drivers (PostgreSQL, MySQL, MariaDB, SQLite, MSSQL, MongoDB, Redis, CockroachDB).

Test variables are referenced via `{{var.path.to.value}}` in any later step's `url` / `selector` / `value` / `expected` fields. Re-resolved before every step, so step N can read data produced by step N-1.

`isSetup` and `isTeardown` markers let individual steps run before main steps / after main steps (finally-semantics: teardown runs even if a main step fails).

## Speed + Step-by-Step

Above the Run button:

- **Speed dropdown** — Fast (skip post-action waits) / Normal / Slow (0.5 s/step) / Slower / Very slow.
- **Step-by-step toggle** (🐛 Bug icon) — pauses before every step so you can inspect the page. Resume / Skip buttons appear during the pause.
- **Stop button** — appears in place of Run while running. Sets the run status to 'stopped'; the runner exits cleanly between steps.

## Failure Diagnostics

When a click step misses its selector, the error message includes a compact page-context snapshot: URL, title, body excerpt, button count, and visible button labels. The failure screenshot (captured by the runner) is shown inline with the error and opens in a full-screen lightbox on click. Same data is preserved in the Run History panel so past failures are visually debuggable.

## Export & Import (cross-tool interop)

The **Export** dialog generates runnable code in six formats: **Playwright** (`.spec.ts`), **Cypress** (`.cy.js`), **Puppeteer** (`.js`), **WebdriverIO** (`.js`), **Selenium Python** (`.py`), and **Selenium JavaScript** (`.js`). Format pills at the top swap a live preview; Copy and Save-to-file both work.

The **Import** dialog reads the same six formats. Paste a source file or pick one from disk (extension + content auto-detect the format). Lines we can't translate become editable `unknown` placeholder steps, and the dialog surfaces a "Recognised N of M" summary plus the first few unrecognised lines for inspection.

## Cross-module integration

A Rostyman browser test is a first-class step in every other module:

- **Workflow** — drop a **Browser Test** node into any workflow. The run summary (`{ status, durationMs, passed, failed, total, firstFailure }`) lands in the configured workflow variable; `failOnError` defaults true.
- **Scheduler** — `browser_test` is one of the four target types; recurring jobs run a test on schedule (cron or interval) and write pass/fail + screenshots to job-run history.
- **MCP** — the `run_browser_test` tool lets an AI agent trigger a test and read back the result. Listed alongside `list_browser_tests` / `get_browser_test_runs`.
- **Bulk run** — the Tests panel toolbar has Run-all-in-workspace / Run-all-in-project / Run-ungrouped buttons, plus a per-row Play icon. Progress strip shows `{done}/{total} • {passed} • {failed}` with a mid-batch Stop.

## See also

- [Databases](Databases) — connect a DB so `dbQuery` / `assertDB` can use it
- [Scheduler](Scheduler) — schedule browser tests like any other target
