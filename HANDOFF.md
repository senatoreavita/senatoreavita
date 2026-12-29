# Context handoff: StartUPlan business-plan rendering

_Last updated 2026-12-23 (21:16 UTC). Latest state: see "Phase 10 — built, merged and deployed" at the end._

## Branch state

| | web: `startuplan_web` | engine: `startuplan-core` |
|---|---|---|
| **`main`** | **`59d6eed` = 09 + block-id fix + PDF lock-down** (merged 2026-12-15) | **`8f29b02` = 09 stable** |
| 09 stable branch | `dashboard_2026_12_09` (`1a853c3`) | `session_2026_12_09` (`8f29b02`) |
| 14 work (kept, not on main) | `dashboard_2026_12_14` (`9decef0`) | `session_2026_12_14` (`798a916`) |
| **Today (`_15`) — all of 2026-12-15's work** | `dashboard_2026_12_15` (`cf5fddb`): main + phase 2 + **phase 5 complete** + MC tail fix + plan-currency formatting (`8802022`) + **plan-currency choice** (`cf5fddb`), not merged | `session_2026_12_15` (`0a40a24`): main + `/plan/verify` + MC histogram tail folding, not merged |
| `_16` / `_17` (misnamed, to delete) | `dashboard_2026_12_16` / `_17` (`3249b7e`): superseded — everything is on `_15` | `session_2026_12_16` / `_17` (`0a40a24`): identical to `_15` |

**Rule:** work only on the dated branches (`session_YYYY_MM_DD` for the engine, `dashboard_YYYY_MM_DD` for the web),
named with **today's date (UTC, `date -u`)**. The `_16`/`_17` branches were created by mistake on 2026-12-15 and
consolidated back onto `_15`; they could not be deleted from the session (HTTP 403) and should be deleted on GitHub.
Merge into `main` only when the user asks.

`main` was reset to 09 **on purpose** and stays there. The 14 work is kept whole on its
own branches above. Nothing has been lost.

## What the 14 branches contain

- **Web:** Phase-2 chart reuse (dashboard chart primitives in the plan), two-colour capex
  chart, gridline/line restyle, export-PDF crash fix, duplicate-block-id fix, plus the
  Paper-preview iframe/pagination work and Phase-1 table work.
- **Engine:** single two-colour capex chart (`798a916`) and a CAGR prose fix (`83190c1`).

## Fixes carried onto 09 (decided 2026-12-15)

- **Duplicate block ids (web): carried over.** The bug happens on 09: a stored plan with
  duplicate or empty block ids triggers React's "two children with the same key" warning
  and edits can hit the wrong block. `cfabab2` was cherry-picked cleanly onto
  `dashboard_2026_12_15` (`f837aa5`) and doesn't depend on the chart work. Tests: 839/839
  pass. A real server PDF export (15 pages, A4) renders correctly. **Waiting for approval
  to merge to main.**
- **Export-PDF crash (web): not carried over, not needed on 09.** `0bf5e8d` patches
  `collectChartCss.ts`, which exists only because of the Phase-2 chart work. The crash
  came from that file sending app CSS with relative `url()` to the server renderer. On 09
  the export CSS is only `pageCss` + `elementCss` with no relative `url()`, and a real
  server export succeeds. If chart reuse comes back, `0bf5e8d` must come with it.
- **Engine:** neither bug involves the engine. Engine block ids are deterministic
  (`<chapter>.b<n>`) and unique.

## PDF export lock-down (2026-12-15, `59d6eed` on `dashboard_2026_12_15`)

The server-side PDF render used to load whatever HTML the browser sent, in a Chromium
with full network access. A test payload made it send 13 outgoing requests. Now:
- every network request from the render page is blocked;
- fonts are bundled in `public/vendor/fonts/plan` (no Google Fonts);
- the HTML and CSS are sanitized before layout;
- size caps are tighter, exports are limited to 6 a minute, and each render has a
  45-second deadline.

The same attack now makes zero requests, and a real plan renders the same PDF in ~1.4 s.
**Local test:** the user ran the branch locally on 2026-12-15 and the export downloaded fine.
It needed `npm ci`, because `playwright-core` was missing from their `node_modules`.
Merged into `main` at the user's request on 2026-12-15 (fast-forward, not yet deployed).

**Still open:** the server prints HTML sent by the browser, so a user can alter their own
PDF's numbers. Fixing that needs server-side rendering from the stored plan (step 2 of the
plan).

## Phase 2 decisions (user, 2026-12-15)

- **D1, main PDF:** the **web plan PDF**. The engine's ReportLab PDF stays for the one-pager
  and the how-to-read guide until phase 9.
- **D5, failed verifier check:** export anyway, with a visible **DRAFT** mark and a short list
  of the open issues.
- **Style saving (revised by the user):** the style is **saved per project** on the server,
  so N projects mean N saved plan styles. Each project's export always uses that
  project's own style. A project with no saved style uses the default (Signal).
- **Switch-over:** the new server render is on by default behind a flag, and the old
  browser-sends-HTML path stays as a fallback until the end of phase 2.
- **Unchanged (from the roadmap):** keep Chromium + Paged.js on the server for now (D3). The
  separate PDF service (D4) comes in phase 3.

## Phase 2 built (2026-12-15, on the dated branches, NOT merged)

- **web `469eb3b`:** the export route builds the PDF on the server from the SAVED plan
  (document + inputs + project style, owner-checked), the engine model at the user's
  real tier, and the engine verifier. The browser sends no HTML.
  - Print page `/plan-print/<token>` (Server Component; Next 16 refuses
    `react-dom/server` in route handlers). One-time 256-bit token, 60 s, held in-process;
    the route fetches it over localhost (`PORT`).
  - DRAFT mark + notice page when the verifier flags the plan.
  - Style per project: `projects.plan_style` + `GET/PUT /api/plan/:id/style`.
  - Client flushes unsaved edits and a pending style change before exporting.
  - Own rate-limit buckets for export/style (all other routes share one per-user bucket).
  - Fix: tier-gated `null` statement lines crashed the plan tables on the lowest tier.
- **engine `cf109f1`:** `POST /plan/verify` (`core/report/verify_document.py`).
- **Checked:** 894 web tests, tsc, lint, `next build`; full engine suite (1,703 passed) + ruff;
  real chain with the engine (clean, tampered → DRAFT, Classic theme, tier_0) in about
  1–2 s per PDF; standalone production server renders 15 pages in 1.4 s.
- **Before it can run anywhere with real data:**
  1. Apply `supabase/migrations/20261215120000_project_plan_style.sql` in Supabase.
  2. Deploy the engine with `/plan/verify` (without it the PDF just has no DRAFT check).
  3. The web needs `SUPABASE_SERVICE_ROLE_KEY` and `ENGINE_EXTRACT_URL` (already used).
- **Follow-ups (same day):** `e7c595f` a missing/unmigrated style no longer blocks the
  export (default style used); `c1d2f6c` server-built plan PDFs are saved to My downloads
  (needs `DOWNLOADS_ENABLED=true`; flagged plans labelled "Draft").
- **Local test (user, 2026-12-15):** server export works (the user was given the `plan_style` SQL to run);
  the PDF appears in My downloads.
- **Fallback:** set both `PLAN_PDF_RENDER=client` and `NEXT_PUBLIC_PLAN_PDF_RENDER=client`
  to restore the old path. Remove that path at the end of phase 2.

## Phase 2 wrap-up + phase 5 step 1 (now on `_15`, NOT merged)

- **`0d23c96` phase 2 closed:** the old browser-HTML export path and its two flags are
  removed. The export body is only `{ lang }` (4 KB cap); export no longer needs the
  Paper view open.
- **`812115c` phase 5 step 1, one print theme:** `src/features/plan/print/printTheme.ts`
  resolves every colour, font and size (text, KPI tiles, tables, charts) from the
  project's style.
  - Presets are complete designs (Signal, Classic, Modern, Editorial, Corporate), stored
    as `preset` on the style. Each has its own validated chart palette, a table variant
    (banded / rules / stripes / ledger) and a KPI variant (tile / rule).
  - Old saved styles (no `preset`) are matched by fonts and filled from their preset.
  - `PlanChartSvg` was redrawn in points using the theme, following the chart-design
    rules (thin lines, rounded bar ends, hairline grids, text never in series colour).
    It uses `d3-scale` for axis ticks (new dependency).
  - The dividends chart is omitted when no dividend is planned.
- **Checked:** 915 web tests, tsc, lint, `next build`; all five presets rendered through
  the real PDF renderer (~1.4 s each, 22 pages).
- **Next in phase 5:** the cover variants and the "each chapter starts on a new page"
  option in the Style menu, the Style menu's preview swatches, and a visual review on
  three sample plans.

## Deploys

Nothing in either repo deploys from `main` automatically. Web builds by hand with
`gcloud builds submit --config cloudbuild.yaml`, and the engine with `gcloud run deploy`
(see `DEPLOY_CLOUD_RUN.md`). The engine's GitHub Actions only run tests and a secret
scan. A Cloud Build trigger set up in the GCP console wouldn't show in either repo.
That hasn't been checked yet.

## Gotchas for any further chart work

1. The Paper view uses a **filtered** subset of the CSS (`collectChartCss`), not the full
   stylesheet. Check how a chart looks by rendering it through that filter at A4 width.
   Harnesses that use the full CSS give misleading results.
2. `globals.css` is cached on incremental builds and in local dev. After CSS edits, run
   `rm -rf .next`, restart dev, and hard-reload (Cmd+Shift+R). The deployed Cloud Build is
   always a clean build.
3. On the 14 branch, chart reuse is on by default. `NEXT_PUBLIC_PLAN_CHARTS_REUSE=off`
   switches back to the old charts and `NEXT_PUBLIC_PLAN_PROJ_TABLES=off` to the old
   tables, with no code change.

## Monte Carlo distributions in the PDF (2026-12-15)

- The first preset samples were computed without sensitivity/Monte Carlo, so the risk chapter's NPV/IRR distributions and MC tables were missing from them. Re-rendered with a full MC run: all present in every preset.
- Found and fixed: a heavy-tailed IRR stretched the histogram axis (one bar held 94% of trials).
  - Engine (`0a40a24`): histogram bins span Tukey's far-out fences (Q1−3·IQR … Q3+3·IQR); extreme trials are folded into the end bins, flagged `open: "low"|"high"`. Display only; stats use every trial; normal-looking data unchanged.
  - Web (`08ed11e`): folded edges labelled "≥ x"/"≤ x", one-line note under the chart, markers beyond the range pinned to the edge with their real value.
- **Deploy order when merging:** engine first, then web (an old engine simply sends no `open` flags).
- Checks: web 919 tests, tsc, lint; engine 1705 passed.

## Phase 5 complete (2026-12-15)

- Web `f10eb17` on `dashboard_2026_12_16`:
  - Cover layouts (standard / colour band / centred) and "start each chapter on a new page", saved per project with the style. Preset defaults: Signal standard; Classic centred; Editorial centred + chapter breaks; Modern band; Corporate band + chapter breaks.
  - Style panel: Cover picker with thumbnails, chapter-break toggle, theme cards preview chart colours and table look.
  - A chapter with no data at the user's tier (e.g. Company Financial Plan on tier_0) shows a one-line note instead of a bare heading.
- Visual review on three plans: furniture (tier_3 + MC, Modern), café (tier_0, Classic), funded (tier_3 + MC, Corporate).
- Checks: web 930 tests, tsc, lint, production build.
- Currency (`3249b7e`): money now follows the plan's currency (`PlanOutput.currency`, EUR fallback) in the plan PDF, Paper/Screen charts and every `useFormatters()` consumer on the dashboard (via `CurrencyProvider` in `DashboardApp`). Still "€": the mobile screens' own helpers (`components/dashboard2/mobile/format.ts` etc.) and 11 strings in `messages/*.json`. The app has no currency choice yet (inputs carry none; `projects.currency` is inserted as EUR), so every web plan is EUR today.


## Currency (2026-12-15, on `dashboard_2026_12_15`, NOT merged)

- **Formatting** (`8802022`, from a separate session): money follows `PlanOutput.currency`
  via `PlanCurrencyProvider` / `usePlanCurrency` (`src/lib/planCurrency.tsx`) and
  `resolveCurrency` / `currencySymbol` in `src/lib/format.ts`. A parallel version
  (`3249b7e`, on the misnamed `_16`/`_17`) was dropped in favour of it.
- **Choice** (`cf5fddb`): "Plan currency" picker on the desktop and phone Overview
  (12 currencies, `src/lib/currencies.ts`). Saved with the project, sent to the engine
  as `locale`; relabels, never converts. Plans without a locale stay EUR. The engine
  needed no change. The watchlist cards and the phone screens' own money helpers
  (`useMobileMoney`) follow it too.
- Still "€" on purpose: subscription prices, the admin AI-cost page, the landing-page
  hero, and example text in the translation files.

## PDF review of the user's five exports (2026-12-15) — fixed

Web `dashboard_2026_12_15` `07b217b`; engine `session_2026_12_15` `8f933fd`.
1. Contents page numbers: anchor moved to the chapter heading. Fixed.
2. Draft page snippets keep figure values and quote the sentence with the gap. Fixed.
   Saved documents keep their old prose ("not modelled" CAGR) until regenerated.
3. Monte Carlo seed is now fixed by the plan and its ranges (plan id/timestamps
   excluded). Same plan → same P10/P90. The interactive /plan/montecarlo stays random.
4. Running header uses `string(chaptitle, start)`. Fixed.
5. Figures in prose read "€1,950,000"; letter codes (CHF) keep the space. The "space
   before comma" was only the chip padding in text extraction, not visible.
6./7. Wording: "Revenue of X in 2028, the first year of sales, grows to Y (Z CAGR)",
   "N earlier ramp years". Fixed. 8. Footer space after "·". Fixed.
9. Base above P90 is not a bug: the user's ranges lean to the downside. The chart now
   explains it in a note.
10. Covenant axis shows "×". "0.00×" in years with debt service but no cash is a real
    value, kept.
11. Δ ≥ ≤ ρ use a bundled Inter subset (`plan-symbols-wght-normal.woff2`). Fixed.
12. Sparse histogram tails fold into the edge bars; edge labels no longer collide. Fixed.
13. Lists of figures/tables move to the next page whole. Fixed.
Also fixed: driver-contribution bars show signed correlations (+1.00 / −0.04).
Note: Signal's mono labels use the system monospace font (DejaVu on the server, Menlo
on a Mac); not bundled.

## Second PDF review (2026-12-16)

All work stays on the `_15` branches at the user's request: engine `session_2026_12_15`
`8e4fef6`, web `dashboard_2026_12_15` `1339781`. The `_16`/`_17` branches on GitHub are
leftovers to delete (the session can't delete branches).
- Modern and Corporate printed in a system font (San Francisco on a Mac): the symbols
  face declared inside each family broke Manrope and Source Sans 3. The symbols are now
  their own family, "Plan Symbols", listed after each document font. All five styles
  embed only bundled fonts (JetBrains Mono now used for the mono labels too).
- "202 9": a 9-year payback chip was bound inside the year 2029, and the document check
  then reported "typed figures not in the model". Chips now match whole numbers only.
  Saved documents keep the split year until regenerated.
- Draft notes: "€399,633" (no space) and "1 typed figure" / "3 open items".

## Merged to main (2026-12-16, at the user's request)

Both `main` branches were fast-forwarded to the `_15` branches (no merge commits):
web `main` 59d6eed → `1339781`, engine `main` 8f29b02 → `8e4fef6`. Not deployed.
Before deploying: run `supabase/migrations/20261215120000_project_plan_style.sql` in
production Supabase, deploy the engine first (`/plan/verify`), then the web; set
`DOWNLOADS_ENABLED=true` if "My downloads" should be filled in production.

## Branch clean-up (2026-12-16)

`dashboard_2026_12_17` and `session_2026_12_17` deleted by the user; the discarded
currency version `3249b7e` is gone with them. Today's branches start from `main`:
web `dashboard_2026_12_16` = `1339781`, engine `session_2026_12_16` = `8e4fef6`.

## Phase 7: contract and PDF quality tests (2026-12-16)

On the dated branches, **not merged**: web `dashboard_2026_12_16` `24e5ddb`,
engine `session_2026_12_16` `0500d5d`. `main` unchanged (web `1339781`,
engine `8e4fef6`).

- **Engine** publishes `contracts/plan_document_contract.json` (block types,
  26 chart ids, 26 table bindings, 6 KPI ids, 13 chapters) and three sample
  bundles (`contracts/samples/{cafe,funded,factory}.json`) via
  `scripts/export_contract.py` (`--check` for freshness; tested).
- **Web** copies them with `npm run contract:sync` (`contract:check` to verify).
  `engineContract.test.ts` checks every engine id is known and rendered, and
  pins the blocks each sample skips on purpose (with reasons).
- **PDF tests** `npm run test:pdf` (needs Chromium): 3 samples x 5 styles through
  the real renderer; bundled fonts only, TOC/list page numbers, footers, blank
  pages, wording, figure/table lists. Factory pages compared to approved images
  in `tests/pdf/baselines` (Linux only; on a Mac set PLAN_PDF_VISUAL=1;
  `npm run test:pdf:update` rewrites them after a deliberate change).
- **Web CI** added: `.github/workflows/ci.yml` (tsc, unit tests, PDF tests).
- **Bugs the checks found, fixed:** FCF chart and "Free cash flow" row never
  printed (read from `ratios.cash_flow`); DSCR chart vanished when the loan is
  repaid early; "$ 0"-style spacing in unbound prose; engine sentences printing
  "not modelled" / "0 of grants" for facts a plan lacks.
- **Known gaps (pinned in the test):** `capacity_utilization` chart and the
  `model.funding.uses` table are placed by the engine but not built in the web.
- `sharp` is now a declared dependency, so run `npm ci` after pulling.

## Deployed to production (2026-12-16)

The user deployed `main` from Cloud Shell (project `startuplan-prod`, region
`europe-west1`):
- Engine `startuplan-engine` ← image `engine:8e4fef6` (built 13:04).
- Web `startuplan-web` ← image `web:1339781` (built 12:25), with `--memory 1Gi
  --timeout 120 --update-env-vars DOWNLOADS_ENABLED=true`. The previous live
  revision was `startuplan-web-00105-thh` (image `web:bb88d94`, 10 Dec): roll
  back to it with `gcloud run services update-traffic startuplan-web --region
  europe-west1 --to-revisions startuplan-web-00105-thh=100`.
- Confirmed live: the new plan sidebar (account panel) shows.
- Build values for the web are the same as build `57c73a2f` (see `gcloud builds
  describe 57c73a2f-9978-4c0d-8d19-7bb3c324a015 --format="yaml(substitutions)"`).
- Cloud Shell has two web clones: use `~/startuplan_web`; `~/StartUPlan_Web` is
  an old copy (6 Dec).
- Not deployed: phase 7 (`_16` branches) and its chart/wording fixes.

## Phase 3a built (2026-12-16) — versioned plan + saved simulation

Web `dashboard_2026_12_16` `145b123` (not merged). Engine unchanged for 3a
(`session_2026_12_16` `8f69fd0`, phase 7 only). Design: `docs/Phase3a_Versioned_Plan.pdf`.

- New tables (migration `20261216120000_plan_versions_and_simulations.sql`):
  `project_simulations` (one saved 10,000-trial run per project, no per-trial
  arrays, ~6 KB) and `plan_versions` (current version only: number, date, inputs,
  numbers + sensitivity + simulation). Written only by the server; users can read
  only their own rows.
- New route `/api/plan/:id/simulation` (GET saved run + fresh/out_of_date/none;
  POST run). Generate with `build: true` saves the next version; plan GET returns
  `planVersion`; the PDF prints the saved version, labelled "Version N".
- Dashboard: Run simulation saves the run; "Last run" line; charts greyed when
  inputs/setup change; trials fixed at 10,000. Mobile Risk screen unchanged.
- `DEV_ENGINE_DELAY_MS` (local only) mimics the slow live engine.
- Deviations from the design: the fingerprint is made in the web, not the engine;
  renaming the company marks the plan out of date; per-trial data is not stored,
  so the Cases inspector needs a run in the current session.
- Checks: 1,006 tests, 15 PDF checks, tsc, lint, production build; engine accepted
  the server's 10,000-trial request (same numbers as the compute path).
  Not tested: clicking through the app against Supabase (no database here).
- **Deploy order:** run the SQL migration, then the web. No engine change needed.

### Phase 3a fixes after local testing (2026-12-16)

Web `dashboard_2026_12_16` now at `1390e93` (not merged). The user confirmed locally
that the plan builds versions and the Paper view keeps its pages.
- `378b00e`: the red "version wasn't saved" line now says why (missing migration,
  engine too slow, save failed). Cause on the user's machine: the 3a SQL hadn't run.
- `ae869d1`: the "inputs changed" check compares what the plan means (through the
  app's model, empty values and stamps ignored, float noise rounded), so an unchanged
  plan re-saved by the dashboard no longer reads as changed.
- `1390e93`: finished Paper layouts (pages + Paged.js page-number rules) are kept in
  the browser's IndexedDB (last 6), so returning to the plan shows them at once; the
  Paper view waits for the saved style and inputs before laying out.

## Merged to main (2026-12-16, at the user's request) — phases 7 + 3a

Fast-forwards, no merge commits; CI green on both branches.
- Web `main` `1339781` → `1390e93` (= `dashboard_2026_12_16`).
- Engine `main` `8e4fef6` → `8f69fd0` (= `session_2026_12_16`).
Not deployed. Deploy order: run `20261216120000_plan_versions_and_simulations.sql`
in production Supabase, then the engine, then the web. Engine stays on 1 CPU.

### Web main → `355a4aa` (2026-12-16, at the user's request)

The user deployed engine `8f69fd0` and web `1390e93` (Cloud Run timeout 180 s); the
PDF export works live. The Paper view re-laid out on every return online (slow live
numbers → a number-less first layout that was never stored). `355a4aa` waits for the
numbers, pauses 400 ms before a fresh layout, and logs `[paper] stored layout …` to
the console. Web `main` fast-forwarded `1390e93` → `355a4aa`; needs a web rebuild and
redeploy (engine and database unchanged). Engine `main` = `session_2026_12_16` = `8f69fd0`.
- 2026-12-16: the user deployed web `355a4aa`; the Paper view keeps its pages on the
  live site. Live now: engine `8f69fd0`, web `355a4aa` (= main in both repos).

## Phase 6 started (2026-12-16) — step 1 done on `dashboard_2026_12_16`

Plan: `docs/Phase6_Pagination_Quality.pdf`. The user chose option (a) for step 4:
in Corporate/Editorial only long chapters start a new page.

- **Step 1, long tables (web `dfff52b`, not merged):** tables with more than 24
  rows (`.pp-fig--long`, `LONG_TABLE_MIN_ROWS` in `paperCss.ts`) split between
  rows. `src/features/plan/print/pagedHandlers.ts` (Paged.js `renderNode`
  handler, used by the Paper view and the server PDF via its source text)
  repeats the header row and caption marked "(continued)".
  Gotcha: Paged.js reads `break-inside` per rule and ignores a later override,
  so "avoid" rules must use `:not(.pp-fig--long)`.
  Paper layout cache key is versioned (`LAYOUT_VERSION` in `paperLayoutCache.ts`):
  bump it when layout code changes outside the CSS.
- New PDF check: long-table factory plan (60 cost lines, 45 staff roles) in all
  five styles — no row lost, repeated or clipped; every table part has a header.
- Still to do: a single row can end alone at the top of a page (step 3);
  steps 2–8.
- **Steps 2 + 3 (web `cac22fb`, not merged):** `onOverflow` in `pagedHandlers.ts`
  keeps ≥3 rows at the start of a continuation; a table that fits on one page
  splits only if half of it fits, else moves whole with the heading before it.
  `LONG_TABLE_MIN_ROWS` lowered 24 → 12 so statements' second year-range part
  fills half-empty pages (factory plan one page shorter in every style). Rows
  carry `data-ri`/`data-rows` (PlanTable). Gotcha: in `onOverflow` the
  `rendered`/`bounds` args don't locate the page reliably — the handler checks
  for laid-out siblings instead. PDF checks now fail on a lone heading, a table
  part under 3 rows, or a row below the page area. Baselines refreshed.
  `LAYOUT_VERSION` = 3. Remaining gaps are Editorial/Corporate chapter-per-page (step 4).
- **Step 4 (web `6dcdbc9`, not merged):** Corporate/Editorial (`chapterBreak`)
  start a chapter on a new page only if `estimateChapterHeight` (in
  `PlanPrintDocument.tsx`, pre-layout estimate in px; page text ≈ 935 px) is over
  half a page; shorter chapters flow and are kept whole (`.pp-chapter--keep`).
  This also covers step 5 (the note-only locked chapter no longer gets a page).
  Café 17→13 pages, funded 27→25, factory 28→27. New PDF check: no page under 25%
  full except contents/lists/last page. Style panel label: "Start long chapters
  on a new page". Next: step 6 (Capacity chart, Sources and uses table).
- **Step 6 (web `bb31c27`, not merged):** `model.funding.uses` is now drawn as
  "Uses of funds" (`usesOfFundsTable` in `resolveModel.ts`): each asset's initial
  purchase + "Working capital and operating cash" balance, summing to equity +
  grants + loan draws; footnote covers overspend / nothing raised. 2–3 column
  tables get a 50% label column (`.pp-fig--narrow`). Baselines refreshed.
  **`capacity_utilization` is NOT built: the engine models no capacity** (no
  input, no output series). Open decision for the user: add capacity to the
  engine, or drop the chart from `core/report/chapters.py` until it exists.
  Side finding: engine `core/engine/compute.py:771` writes product `unit` as
  `str(obj)` ("kind='unit' label=None"); the web doesn't display it.
- **Capacity decision (2026-12-16):** user said "leave it for now" — no engine
  change; `capacity_utilization` stays placed by the engine and silently skipped
  by the web (tracked in `engineContract.test.ts` NOT_BUILT). Capacity would be a
  new optional per-product input (max units/year); revisit as a separate task.
- **Steps 7 + 8 — phase 6 finished (web `959b32e` on `dashboard_2026_12_16`,
  not merged).** PDF checks (`tests/pdf/printQuality.test.tsx`) now cover, in all
  five styles: lone headings, table parts < 3 rows, rows below the page area,
  pages < 25% full (except contents/lists/last), and a long-table plan (factory +
  60 cost lines + 45 staff roles) with no row lost/repeated/clipped. Sample PDFs
  sent to the user for review. Only open item: the capacity chart (left for later).
  To ship: merge `dashboard_2026_12_16` → `main` (web only; engine unchanged since
  `8f69fd0`), rebuild + deploy the web. No SQL needed.

### Web main → `959b32e` (2026-12-16, at the user's request) — phase 6

Fast-forward `355a4aa..959b32e` (CI `test` green). Engine `main` unchanged (`8f69fd0`
= `session_2026_12_16`). Not yet deployed: the user rebuilds/redeploys the **web only**
(same substitutions, `--timeout 180`); no SQL, engine stays on 1 CPU.
- **Live-export review fixes (web `2961512` on `dashboard_2026_12_16`, not merged):**
  soft chapter break (a long chapter starts on the current page when that page is
  under 1/3 full — `pagedHandlers.ts` `SoftChapterBreak`), waterfall labels wrap
  onto two lines. Layout cache v4. All checks pass.
- 2026-12-16: at the user's request web `main` fast-forwarded `959b32e..2961512`
  (CI green). Not yet deployed — user rebuilds/redeploys the web only.

## Phase 3b — separate PDF service (2026-12-16, web `f46d549` on `dashboard_2026_12_16`, not merged)

D4 decided: option (a), a separate private Cloud Run service `startuplan-pdf`.
- `services/pdf-renderer/` (server, Dockerfile, cloudbuild.yaml, README with deploy steps).
- Shared render core `src/lib/pdf/renderCore.ts`: warm Chromium, context per export,
  cap 2 + queue 8, 45 s deadline, recycle after 200, `pdf_render` JSON log per export.
- Web: `PDF_SERVICE_URL` → service (ID token via `engineAuth.cloudRunBearer`; optional
  `PDF_SERVICE_SHARED_TOKEN`), fallback to in-process unless `PDF_SERVICE_FALLBACK=off`.
- Cache: `export_history.render_key` (migration `20261216180000_export_render_key.sql`),
  key = sha256(renderer, build SHA, lang, day, print payload). Fail-open. Header `X-Pdf-Cache`.
- Verified locally: service render = local render (27 pages, same text); 3 parallel
  exports queue; fallback when the service is down. No Docker daemon here, so the image
  itself was not built in this session. 1,033 unit tests, 20 PDF checks, build pass.
- Pre-existing, not from this work: `eslint` error in `src/lib/engineAuth.ts` (`useIdToken`
  name trips rules-of-hooks); CI doesn't run lint.
- 2026-12-16: at the user's request web `main` fast-forwarded `2961512..f46d549` (phase 3b,
  CI green). Engine unchanged (`8f69fd0`). Deploy steps: SQL render_key → build/deploy
  `startuplan-pdf` → invoker binding → rebuild web, deploy with `PDF_SERVICE_URL`.
- 2026-12-16: phase 3b deployed by the user and verified live. `startuplan-pdf` is private
  (`https://startuplan-pdf-fibbvtlv6a-ew.a.run.app`, 1 CPU / 2 GiB, min 0, max 3); web has
  `PDF_SERVICE_URL`. Logs: first export rendered by the service (36 pages, 22 s cold
  start), next 4 exports `pdf_cache hit=true`, no `pdf_service_fallback`. Note: the JSON
  log lines show only via `gcloud logging read … jsonPayload.event=…`, not `logs read`.

## Phase 4 — Paper view = the real PDF (2026-12-16, web `473e774` on `dashboard_2026_12_16`, NOT merged)

- `POST /api/plan/:id/preview` returns the same PDF as the download, inline, not
  kept in My downloads. Shared builder `src/lib/planPdfJob.server.ts` (download
  and preview) adds a per-instance memory cache (24 files / 96 MB) in front of the
  My-downloads cache; a download right after a preview is a hit and is still kept.
- `PdfPaperView` replaces the Paged.js Paper view (flag
  `NEXT_PUBLIC_PLAN_PAPER_PDF=off` restores it; also automatic when the preview
  route answers 503 `server_render_unavailable`). Browser PDF viewer in an iframe
  from a blob URL; CSP `frame-src 'self' blob:` added (tested in Chromium with the
  app's full CSP incl. `object-src 'none'` / `frame-ancestors 'none'`: works).
  Chapter jumps use `#nameddest=pp-<id>` (cover page 1, contents page 2) and reload
  the viewer (a fragment-only change doesn't move Chrome's viewer). Phones/iPad get
  "Open the PDF". Last PDF per project kept in IndexedDB for an instant first view.
- PDFs now have a title "<Company> — Business plan"; `RENDERER_VERSION` r2 (the
  PDF cache misses once). The PDF service accepts `title` — redeploy it to get the
  title on service renders; an old service ignores it.
- Checks: 1,048 unit tests (10 new component + 5 new route), 20 PDF checks, tsc,
  lint on changed files, production build. Not tested here: the full signed-in UI
  (needs the user's login) and Safari/Firefox (Chromium only here).
- To go live after the user's local test + merge: rebuild/deploy web, and rebuild/
  deploy `startuplan-pdf` for the title. No SQL.
- Still left in phase 4: remove the Paged.js browser view and the flag after a
  short trial (the polyfill stays in `public/vendor` — the server renderer uses it).
- **Safari fix (web `c532ed2`):** the user's local test showed the browser PDF
  viewer works in Chrome but is blank in Safari. Paper now draws the PDF with
  PDF.js 6.5.438 (legacy build; `src/features/plan/ui/PdfPages.tsx`), worker
  vendored at `public/vendor/pdfjs/` (test keeps it equal to the package). Lazy
  chunk ~500 KB, loaded only when Paper opens. Near-screen pages only; contents
  links clickable; chapter jumps by named destination; toolbar zoom works again.
  iframe, phone fallback and CSP `frame-src blob:` removed (CSP as before).
  Checked in Chromium (dev server, real CSP); Safari/Firefox to be confirmed by
  the user.

### Web main → `d4cb9c9` (2026-12-16, at the user's request) — phase 4
Fast-forward `f46d549..d4cb9c9`, CI green. Engine `main` unchanged (`8f69fd0`).
User tested locally: Chrome and Safari show the PDF pages; exported PDF checked
(36 pages, Signal, title set). To go live: redeploy web AND `startuplan-pdf`
(the service adds the PDF title). No SQL.
- 2026-12-16 ~20:35 UTC: the user deployed phase 4 — `startuplan-pdf` d4cb9c9
  (rev 00003-cct) and `startuplan-web` d4cb9c9. Paper view confirmed working
  on the live site. Live: web d4cb9c9, PDF service d4cb9c9, engine 8f69fd0.
  Next: phase 9 (consolidate exports) on new dated branches; later remove the
  Paged.js browser view + `NEXT_PUBLIC_PLAN_PAPER_PDF` flag.

## Phase 9 scope decision (2026-12-17)

User decided: **leave Excel as is** — no style link between the plan's PDF style
and the Excel workbook (engine keeps its own `classic` theme in
`core/exports/excel/themes.py`). PowerPoint follows the same choice. Phase 9 now
covers only: the engine's one-page summary / how-to-read guide look, and the
Export menu offering one business-plan PDF. Open decision: keep the engine
one-pager (restyled) or retire it.

## Phase 9 (2026-12-17) — on `dashboard_2026_12_17` (`73029d7`), not merged

- **Plan at a glance**: first page of the Executive Summary (funding and mix,
  use of funds, key figures, ability to repay, headline chart). Model numbers
  only; company line = founder's first sentence (skips "[To be provided]").
  `src/features/plan/print/PlanAtAGlance.tsx`.
- **Export menu**: "Business plan" now downloads the plan PDF
  (`/api/plan/[id]/pdf`, same file as Paper view); without a built plan it shows
  `exportPlanNotBuilt`. How-to-read guide hidden from the menu (API kept).
- Renderer version `r3`. PDF baselines updated. 1,060 unit tests, 20 PDF checks,
  tsc and production build pass. Engine branch `session_2026_12_17` unchanged.
- Not yet tested signed in on a local run (needs the user).

## Plan tier gating moved to the engine (2026-12-17)

- Engine `session_2026_12_17` `40c88ad`: `core/report/gates.py` owns which feature
  each chapter / chart / table / PDF download needs. `build_plan_document` writes
  no prose for chapters the tier lacks (Draft: Market & Competition, Company
  Financial Plan, Risk & Sensitivity). Contract v2 publishes `gates`.
- Web `dashboard_2026_12_17` `1a15d35`: `planGates.ts` reads the rules from the
  synced contract. GET `/api/plan/:id` redacts locked chapters' text for the
  caller's tier; PUT keeps stored locked chapters. Lock icon no longer hidden by
  long chapter titles.
- Earlier today on the same branch: `6a5ebc7` locks (Draft can't download the PDF,
  locked chapters/blocks show Upgrade), `1fed073` Export dialog checks the plan is
  built, `7b97434` chart key fix, `e93369d` export id fix.
- Not merged to main. Plans built at a lower tier need "Update business plan"
  after an upgrade to get the newly included text and numbers.
- 2026-12-17: user will test the tier locks (Draft → Plan/Bankable upgrade via a
  `manual_test` row in `tier_grants`) right before the beta deploy. `_17` branches
  stay unmerged until then or until the user asks.
- 2026-12-17 ~12:30 UTC: at the user's request, `main` fast-forwarded to the `_17`
  work: web `1a15d35`, engine `40c88ad` (CI green on both). Not yet deployed.
  Phase 9b (PowerPoint deck) starts on the `_17` branches.

## Phase 9b — business plan as a PowerPoint deck (2026-12-17)

On `dashboard_2026_12_17` (web `8f05740`) and `session_2026_12_17` (engine `abaf05b`); **not merged**.
- Engine `POST /plan/deck` (`core/exports/deck/`): native, editable PPTX — master/layouts and
  theme colours/fonts per style, native charts and tables, speaker notes, Draft mark. Gated by `export`.
- Web `src/features/plan/deck/buildDeckSpec.ts` decides the slides from the same saved plan
  version, resolvers, tier gates and draft verdict as the PDF; `POST /api/plan/:id/deck`
  (`src/lib/planDeckJob.server.ts`) calls the engine and keeps the file in My downloads.
- Export menu: PowerPoint now downloads this deck (`<Company>_Presentation.pptx`); it needs a
  built plan, like the PDF. The old engine `deck_builder.py` path is no longer called from the menu
  (retire it later).
- Deploy needs **both** engine and web (new engine endpoint).
- Pre-existing lint errors in `useDashboardModel.tsx` (7) are unchanged by this work.
- 2026-12-17: at the user's request, **main fast-forwarded** — web `main` = `32b6a02`
  (adds the plan screen's Export PPT button), engine `main` = `abaf05b`. CI green on both.
  Not deployed: deploy **engine first** (new `/plan/deck`), then web.
- 2026-12-17 ~13:50 UTC: user deployed engine `abaf05b` and web `32b6a02`; **Export PPT works
  on the live site**. PDF service left on `d4cb9c9` (no code change needed).

## Clean-up (2026-12-17)

On `dashboard_2026_12_17` (web `63d0ca2`) and `session_2026_12_17` (engine `b550cd2`); **not merged**.
- Web: removed the old in-browser Paper view (`PaperPreview`, `paperLayoutCache`,
  `NEXT_PUBLIC_PLAN_PAPER_PDF`); `/api/export` is Excel-only (pdf/pptx/guide → 410, no
  token metering there any more); the Export menu has no guide format. −640 lines.
- Engine: removed the old pitch deck (`core/exports/pptx`) and the how-to-read guide;
  `/plan/export` answers 410 for pptx/guide. −643 lines.
- **Still there, on purpose:** the engine's ReportLab business-plan PDF (`core/exports/pdf`,
  `/plan/export` format=pdf). Nothing in the web calls it any more, but the plan document
  (`core/report/facts.py`, `risk.py`, `risk_register.py`) and `core/ai/assistant.py` import its
  number formatting and `compute_metrics`. Retiring it = move those helpers to `core/report`
  first, then delete `core/exports/pdf` and its ~40 tests (a separate step).
- Deploy: either order (no new endpoints); web and engine are independent for this change.
- 2026-12-17: at the user's request, **clean-up merged** — web `main` = `63d0ca2`, engine
  `main` = `b550cd2` (fast-forward, CI green). Not deployed; either order is fine.

## Slides view — decision (2026-12-17)

User chose **option B**: a Slides view on the plan screen (next to Screen / Paper), drawn in the
browser from the same deck description as Export PPT. Not started yet — **build after phase 10** (user, 2026-12-18).
- One layout source: the engine publishes the slide grid + fonts per style in its contract
  (like the gates); web and PPTX use identical measurements.
- One content source: a cheap route returns the deck spec for the saved version (same gates,
  Draft mark; no engine call). Charts reuse `PlanChartSvg`; viewer reuses the Paper controls.
- Drift guard in CI only: LibreOffice converts the sample decks; compared with the browser
  drawing. 0 MB added in production. Estimate 3–4 days.
- Rejected for now: LibreOffice preview service (~300 MB, still approximate), Microsoft Graph
  conversion (plans leave to Microsoft), paid converters. Revisit A/D only if users upload
  their own PPTX.

## Cash-flow renames / Affordability analysis (2026-12-18)

Phase A (read-only investigation) reported. Decisions so far:
- **D1 — engine totals (approved):** the web stops computing cash-flow subtotals,
  net and cumulative rows (`ExportSection.tsx` ~150–195, mobile
  `StatementScreens.tsx` ~180–200) and shows the engine's totals instead
  (`matrix.cashflow_table` `net_cashflow` / `cum_cashflow`, series
  `net_project_cf` / `cum_project_cf`). Done as the **first step of Phase C**, with a
  test proving no figure changes before the tax/residual changes land.
- **D2 — plan chart captions (approved):** `free_cash_flow` → "Free cash flow
  (FCFF / FCFE)"; `cumulative_fcf` → "Cumulative cash after financing" (Phase C:
  "… after financing and tax"). No new project-cash-flow chart for now.
- **D3 — tax (decided, reverses the brief's "gains an Income tax paid line"):**
  the affordability table stays **pre-tax**; no tax line (row 12 dropped). Tax
  lives only in the Bankable financial statements. Labels say "(before tax)":
  title "Affordability analysis (before tax)", row 16 "Net cash flow after
  financing (before tax)", row 17 "Cumulative cash after financing (before
  tax)" — final wording in Phase B. Phase C = (1) engine totals, (2) residual.
- **D5 — terminal value (decided):** excluded from the affordability totals
  (net, cumulative, "cash at the end" card, Excel table 2 capex netting), **no memo
  line**. Stays in the project cash flow table, NPV and IRR.
- **Phase B done (labels only, no number changes), pushed to dated branches:**
  web `dashboard_2026_12_18` @ `64a6c0e` (29d2d67 EN, e698eb9 FR/IT/UK, 64a6c0e
  plan legend + PDF samples); engine `session_2026_12_18` @ `17f19df` (4b9d371
  translations + Excel labels together, 17f19df plan captions). Web 1,100 tests,
  test:pdf 20; engine 1,727. Not merged to main. Phase C waits for written approval.
- Still open: D4 which tiers see "Income tax
  paid" (statements tax is tier_2), D4 branch name (`session_20261218` vs existing
  `dashboard_2026_12_18` / `session_2026_12_18`). Engine has no Italian file.
- 2026-12-18 Phase C done (not merged to main): engine `session_2026_12_18`
  `af22e75`, web `dashboard_2026_12_18` `dc30c15`. The affordability analysis
  (after financing, before tax) excludes the terminal value; project cash flow,
  NPV, IRR, payback and ROI are bit-identical. Excel = engine checked by a
  LibreOffice recalc test (`tests/test_affordability_excel_parity.py`).
  Snapshots re-baselined in the same commit as the change, so each commit stays green.
  Checks: engine 1,735 passed; web 1,109 passed; test:pdf 20 passed.
- Found, not fixed (exists on main, separate task): the Excel workbook ignores
  `pre_operating_years` (revenue starts year 1, engine year 3 for factory) and
  rounds the residual share (50,000 → 45,000). Parity test avoids both.
- Not renamed (not in approved list): deck labels "Cumulative cash flow".
  Saved plans keep old captions until "Update business plan".
- 2026-12-18 follow-ups, both checked locally by the user:
  - web `dashboard_2026_12_18` `6a91d8d`: the "Terminal / Residual Value" line is
    hidden in the affordability table (desktop + mobile); project table keeps it.
  - engine `session_2026_12_18` `8cd7299`: Excel affordability CapEx links to each
    scenario's Capex sheet TOTAL CAPEX row (`'Cpx_B'!…21`, D, U) — initial +
    replacement, no residual. Figures unchanged; 1,732 engine tests pass.
  - Open (out of scope, not started): DSCR uses net project CF, which includes
    the residual in the last year.
  - Not merged to main yet.
- 2026-12-18: compact KPI cards (watchlist bar, phone tiles) show short labels
  NPV / IRR / Payback in all four languages; full "(pre-tax)" names stay in the
  catalog, the Project appraisal KPI cards and the hover tooltip. Web
  `dashboard_2026_12_18` `d9bde10`; checked by the user. Not merged to main.

## Merged to main (2026-12-18)
- web main = `d9bde10` (dashboard_2026_12_18), engine main = `8cd7299`
  (session_2026_12_18): cash-flow renames, affordability analysis (pre-tax, no
  terminal value), Excel CapEx from Capex sheet, short KPI card labels. CI green.
- No new migration. Not deployed yet.

## Funding gap task (2026-12-18) — Part 1 done, Part 2 approved
User decisions: keep working on the _18 branches; overdraft interest = opening
balance × rate; headline gap figures for every tier (statements stay Bankable);
blank/0 limit = no overdraft, limit without rate = 0 % facility + flagged check;
apply dividend_start_year; Equity IRR changes in engine and Excel.
User note: two gaps exist by design — affordability (pre-tax, project view)
and statements (after tax). This task removes the statements plug (automatic
equity + unlimited free overdraft) and shows the statements gap instead.

## Funding gap replaces the automatic plug — Part 2 done, awaiting approval (2026-12-18)

Branches (not merged to main): engine `session_2026_12_18` @ `6427b2e`
(`bf0bc87` change + one re-baseline commit), web `dashboard_2026_12_18` @
`b72c2a3` (`c6f16df` labels/input/banner + PDF baseline commit).

- No automatic equity, no unlimited interest-free overdraft. A shortfall
  stays on its own line "Funding gap (not yet financed)" (balance-sheet
  liability, cash-flow financing line). Equity may go negative.
- Overdraft only with an entered limit; interest = opening balance x rate
  (new input `overdraft_rate`; limit without rate = 0 % + flagged check).
- Headline per plan (every tier): balance, change, peak, peak year, first
  year, years with gap. Web banner, AI, narrative and verifier read only
  this. Gap > 0 = verifier critical fail = DRAFT in PDF/deck; live DRAFT
  banner on the Excel Summary.
- Dividends from `dividend_start_year`, never more than cash in hand, never
  in a gap/overdraft year.
- Ratios: current/quick/cash/OCF ratio use AP + overdraft + gap; debt and
  leverage ratios count overdraft + gap as debt; equity IRR/MOIC use
  entered equity only, exit equity floored at 0.
- `MODEL_VERSION` (core/engine/version.py) = 2026.12.18-funding-gap, sent
  as `X-Model-Version` and in the DTO.
- Café sample before/after: before 117,000 auto equity + 8,411 free
  overdraft, equity 0; after funding gap 47,411 / 84,411 / 121,411
  (2026–28), equity -39,000 / -78,000 / -117,000. NPV/IRR/payback unchanged.
- Tests: engine 1,756 passed (full run + Summary golden fix); web vitest
  1,113 passed, PDF checks 20 passed.
- Saved plans affected: count with
  `select count(*) from project_inputs where coalesce(inputs->'assumptions'->'financing'->>'overdraft_limit','') = '';`
- Next: user approval → merge both `_18` to main → Part 3 (Close the
  funding gap step).
- 2026-12-18: user tested Part 2 locally (furniture plan, 2% overdraft
  closing the gap). Found an Excel-only bug: the Loans sheet read a
  per-year rate list by model year, not loan year, and ignored floor/cap.
  Fixed in engine `c915874` (+ LibreOffice test). User's re-export (-168)
  ties to the app to the unit for 2026–2038; balance check 0.
- Part 3 scope addition approved: a negative-equity check (years +
  amount, marks the plan Draft) shown next to the funding gap, with
  guidance to bring equity forward; also look at the "Y1 Profit €0" card.

### Funding gap Part 3 (2026-12-18) — on the _18 branches, NOT merged

- Engine `session_2026_12_18` `4d06739` + re-baseline `5dd09b4`: `funding_gap` headline adds
  `negative_equity`, `overdraft_years_in_a_row`, `suggested_equity` (engine reruns the
  statements to find equity that closes both the gap and the deficit). Verifier: negative
  equity = critical (Draft); overdraft > 2 years in a row = warning. Facts for both.
- Web `dashboard_2026_12_18` `9a65e71`: "Close the funding gap" step at the top of Funding
  (Overview banner "Close the gap" leads there; banner also shows negative equity). Four
  options, each with when the money arrives; confirm saves an ordinary funding entry or the
  overdraft facility, plan recomputes, step shows what remains. No web arithmetic (T12 test
  scans the component). EN/FR/IT/UK.
- Not done: phone layout has no step yet (desktop only). W6 "not yet committed" mark is a
  proposal only (default `committed: true` on Equity/Loan/Grant items, metadata, no compute
  effect; step would save `false`) — awaiting decision.
- "Y1 Profit" card relabelled "Y1 EBITDA" / "Year 1 EBITDA" (KPI card + Year 1 margin card,
  EN/FR/IT/UK), web `11f771b`. Figures unchanged.
- User decisions: phone layout for the step POSTPONED; W6 "not yet committed" mark NOT needed.
- 2026-12-18: merged on the user's request — web `main` = `11f771b`, engine `main` = `9a54b42`
  (fast-forward, CI green). Funding gap Parts 1–3 + Y1 EBITDA label now on main. Not yet
  deployed. No database migration.

## Decision-log task (2026-12-18) — Part 1 reviewed, Part 2 approved

Approved for Part 2 (on the `_18` branches, which equal main at engine `9a54b42` / web `11f771b`):
- Bugs: (1) engine PDF affordability table still adds terminal value; (2) hard-coded 10% / 1.20
  in one-pager and web NPV/IRR cards; (3) one verifier for all exports (web plan PDF misses
  negative equity/overdraft checks; Excel has no verifier). Fix all three.
- R1 leftovers, R2 pre-tax labels (+ discount rate, drop "WACC"), R3 "Project cash cover" vs DSCR
  (bank), R4 IRR "may not be unique" note, R5 DRAFT in all exports with plain-word reasons,
  R6 always "Proposed targets — edit to match your lender's terms" / "indicative target, not
  lender terms" (no new field), R8 current liabilities + loan principal due within 12 months,
  R9 sales-volume level lever, R10 Monte Carlo wording + runs/sampling/seed (phone → 10,000),
  R14 max 20 years (reject 21+, notice for saved plans, never cut), R15 version no. + fingerprint
  on export_history rows. Bump MODEL_VERSION.
- Not doing: R7 — keep "Salary" labels. Italian engine table — later.
- Moved to phase 10 (chapter review): R11 Assumptions/Conclusions chapters, R12 conventions
  (all 7 verified TRUE), R13 readiness dashboard. R16 plain-language description → phase 11.

### Decision-log task — Part 2 done (2026-12-18)

Pushed, NOT merged (main untouched: web `11f771b`, engine `9a54b42`):
- Engine `session_2026_12_18` @ `ba40779`; model version `2026.12.18-decision-log`.
- Web `dashboard_2026_12_18` @ `04f8d71`.

Done: bugs 1–3, R1, R2, R3, R4, R5 (one verifier; DRAFT + failed checks in PDF,
Excel banner and a deck slide), R6 (proposed wording, covenants "proposed
targets / indicative, not lender terms"), R8 (current/quick/cash/OCF ratio
include loan principal due in 12 months; ROCE kept on its old basis), R9
(units-sold lever), R10 (simulated-runs wording, runs/method/seed/ranges note;
phone fixed at 10,000 runs), R14 (max 20-year horizon, no silent shortening),
R15 (export_history.plan_version / plan_fingerprint).
Not done by decision: R7 (keep "Salary"), Italian engine table (later),
R11–R13 → phase 10, R16 → phase 11.

Tests: engine 1788 passed / 4 skipped; web 1126 passed / 20 skipped; PDF
20 passed. Re-baseline in one commit each repo (engine `ba40779`, web `04f8d71`):
only liquidity ratios changed (in plans with loans) plus the new lever and new
outputs; NPV/IRR/payback/ROCE/statements unchanged in every sample (G2).

Before deploy: run supabase/migrations/20261218120000_export_plan_version.sql
(two nullable columns on export_history; exports still work without it).
Repo-wide `eslint` has 15 old errors in files this work didn't touch (not in CI).
- 2026-12-19 (local-test feedback, still on the `_18` branches, not merged):
  Monte Carlo 1,000 / 10,000 run choice on desktop and phone (business plan
  always 10,000; a 1,000-run save is re-run before a plan build); new "runs with
  IRR > 0" card/tile; hurdle label names the discount rate. Default cases move
  units sold (downside -15%, upside +10%); model `2026.12.19-units-sold`;
  Excel downside/upside NPV recalculated = engine. Engine `676aaf4`, web `8e3e51a`.

### My downloads: project name (2026-12-19)

Web `dashboard_2026_12_18`, checked locally by the user:
- `1e13710` My downloads gets a "Project" column (live project name, else "Project deleted", else "—").
- `cfd296b` Excel export sends the database project id (it sent the local id, so Excel rows had no project).
- `4451d35` each export row keeps `project_name` (owner-checked saved name, else the cleaned client name), so the name survives a project rename/delete.
- `f0cba7a` the list still loads if the `project_name` column isn't migrated yet.

Migrations to run in Supabase before deploying this branch (user has run both locally):
- `20261218120000_export_plan_version.sql` (plan_version, plan_fingerprint)
- `20261219120000_export_project_name.sql` (project_name)

Still not merged to main; merge only on the user's request.

### Excel = engine checks now run in CI (2026-12-19)

Engine `session_2026_12_18`: `a771e3f` fixes two stale formula tests in
`tests/test_excel_statements.py` (the workbook was already right); `6056b0f` adds
the CI job "Excel = engine (recalculated workbooks)", which installs LibreOffice and
`formulas` and fails if any recalculation test is skipped. Before this, GitHub
skipped those 23 tests on every run. The job passed on GitHub; 105 tests pass locally.

## Merged to main (2026-12-19)

At the user's request, both main branches were fast-forwarded to the `_18` branches
(CI green on both):
- web `main` 11f771b → `f0cba7a`
- engine `main` 9a54b42 → `6056b0f`

Not yet deployed. Before deploying, run in production Supabase:
`20261218120000_export_plan_version.sql` and `20261219120000_export_project_name.sql`.

## App review — Batch 1 (security & cost) done on _19 (2026-12-19)

Branches (not merged; main unchanged: web `f0cba7a`, engine `6056b0f`):
- web `dashboard_2026_12_19` @ `cf47f0c`
- engine `session_2026_12_19` @ `3f8ab92`

| Finding | Fix | Web | Engine |
|---|---|---|---|
| SEC-2 | Monte Carlo runs capped (1,000 / 10,000), max 100 correlations | `7177339` | `8607ed8` |
| SEC-3 | Check with AI paid-only, 20,000-char cap, every call metered | `bde7eb7` | `e625fb9` |
| SEC-1 | Draft preview PDF watermarked "PREVIEW" on every page | `c6666f5` | — |
| SEC-4 | Saved model/simulation re-gated by the user's current tier | `cf47f0c` | — |
| SEC-5 | Engine `/export` format `pdf` retired (410) | — | `3f8ab92` |

Behaviour changes users will see: Draft loses "Check with AI"; the Draft
Paper-view preview is watermarked; after a downgrade, saved statements and
Monte Carlo are no longer shown.

**Supabase migration to run before deploying web `_19`:**
`supabase/migrations/20261219130000_server_only_plan_tables.sql` (drops the
direct owner policies on plan_documents, plan_versions, project_simulations;
RLS stays on, only the server reads them).

Noted for Batch 5: `service/api.py::_invariant_guard` now unused; pre-existing
lint error in web `src/lib/engineAuth.ts:45` (hook rule).
Next: Batches 2–5 await user approval.
- 2026-12-19 ~16:00 UTC: **Batch 1 merged to main** after CI passed —
  web main `f4eede0`, engine main `8b82fc6` (includes the PREVIEW logo
  watermark `5ad0a18` and the samples at 1,000 Monte Carlo runs `8b82fc6`).
  Before deploying web: run `20261219130000_server_only_plan_tables.sql`.
  Batch 2 continues on the same `_19` branches (not merged).

## App review — Batch 2 (correctness), 2026-12-19

All eight items done on web `dashboard_2026_12_19` and engine `session_2026_12_19`.
**Not merged to main** (waits for the user's request).

- COR-1: "Lowest DSCR" on Plan at a glance and in the deck is the bank DSCR (`min_dscr_bank`);
  project cash cover only when no bank DSCR exists. Factory sample: 1.48× (was −12.50×).
- COR-2: EBITDA margin on glance/deck is the engine's final-year margin (`plan_figures`).
- COR-9: NPV/IRR labelled pre-tax; IRR dropped from titles when flagged not unique.
- COR-5: figures inside chapter text come only from the engine's `plan_figures`.
- COR-7: uses of funds and funding mix from the engine's new `sources_uses` block;
  investor equity no longer labelled "Own equity".
- COR-4: loan badges (dashboard and glance) show the terms as entered (`loan_details[].terms`);
  stepped rate shown as a range; Total shows the range of rates, not a blended rate.
- COR-6: PDF, preview and deck refuse (503 `version_unavailable`) when the saved version
  can't be read; live inputs used only when the versions table doesn't exist yet.
- COR-10: margins, COGS, capex and profit before tax read from the engine
  (new open `series.gross_margin` / `series.ebitda_margin`); CapEx tab total = engine total.

Engine commits: `5fb6276` (plan_figures), `b0f6fce` (sources_uses, loan terms), `8d939f6` (margin series).
Web commits: `a5e28a3`, `b67f889`, `89521e9`, `41de7f5`, `8dfbc3e`, `fa80d6f`, `0153f96`, `c7a7e22`.
Tests: web 1,160 passed; PDF 21 passed (page images unchanged by COR-10); engine 183 related passed.
Older saved plans built before 2026-12-19 lack the new blocks: rebuilding the plan
(Update business plan) brings them in.
- 2026-12-21: at the user's request, `_19` merged into main (fast-forward, CI green):
  web main = `c7a7e22`, engine main = `8d939f6`. New working branches cut from main:
  web `dashboard_2026_12_21`, engine `session_2026_12_21`.
  Deploy note: run migration `20261219130000_server_only_plan_tables.sql` before deploying web main;
  existing business plans need one "Update business plan" to pick up the new engine figures.

## Batch 3 — translations (2026-12-21, on `_21`, not merged)

- COR-11 (web `4faf582`): phone Monte Carlo lock text had no alias; added, plus a
  test that every `tM('key')` resolves in all four languages.
- COR-8 (engine `6204c94`, fix `8ed792c`): 53 Excel labels missing from the
  engine tables (FR/UA workbooks showed English). Summary title got its own key.
  Follow-up: three keys were shared by places with different English text
  (staff total, Cashflow staff row, Cashflow capex total) and CI caught the
  change; each now has its own key with its old English. Test added.
- DEA-8 (web `e8f44c0`): 107 unused web message keys removed; test guards it.
- COR-3 (web `8781a21`): the business-plan PDF, Plan at a glance, plan screen
  exhibits and deck charts print fixed wording (chart/table labels, footnotes,
  KPI names, cover, draft page, contents, "Table N", page footer, DRAFT/PREVIEW
  marks) in FR/IT/UK. Module `src/features/plan/i18n/` (dictionaries keyed by
  the English text, templates with `{x}`). English output unchanged (PDF images
  identical). User names, amounts and edited titles pass through as written.
- Known limits: AI/template prose is still written in English by the engine;
  Italian is still missing from the engine's Excel tables; plan fonts have no
  Cyrillic, so Ukrainian PDF text falls back to a system font.
- Also (web `a26858f`): the Settings language picker did nothing on the plan
  screen (no LocaleSwitchProvider on the plan route); fixed. User tested the
  French PDF locally on 2026-12-21: passed.
- 2026-12-21: Ukrainian PDF gaps fixed (web `d9ffca7`): loan line, `€ '000` → `тис. €`,
  chart words (TOTAL, Mean, MC labels), "(continued)", run count without a seed,
  rank-correlations note; long translated table headers now wrap.

### `_21` merged into main (2026-12-21)

Fast-forward, CI green on both. Web main = `d9ffca7`; engine main = `8ed792c`.
Deploy notes: run migration `20261219130000_server_only_plan_tables.sql` before the
web deploy; existing plans need one "Update business plan" for the new engine figures.
Next proposed (not yet approved): Batch 4 (EFF-1..10), dead code (DEA-1..7), Phase 10,
Slides view, Phase 11. Open question: decimal comma in FR/UK percentages and ratios.

## Batch 4 — speed and CI (2026-12-21)

On `session_2026_12_21` (engine `66dc989`) and `dashboard_2026_12_21` (web `dcdc34b`).
Not merged. Results are unchanged (hashes and snapshots equal); only speed changes.

- EFF-1: `/plan/compute` takes `headroom` (default true). The dashboard sends false
  except in Credit Risk; the sweep also stops early (42→1 ms funded, 54→35 ms factory).
- EFF-2: scenario trials re-validate only the changed lists. Real gain ~7% of Monte
  Carlo, not the review's 30–45% (its profile was inflated by the profiler).
- EFF-3: new engine `POST /plan/montecarlo/file` + web `/api/montecarlo/file`; a
  download formats the on-screen run. A run loaded from storage (no trials) re-runs.
- EFF-4: plan page computes the live model only for a plan never built.
- EFF-5: Excel font pass on existing cells only: ~23% faster, 9–11% smaller files.
- EFF-6: CI skips duplicate PR runs, drops repeated steps, extended suite nightly,
  pytest-xdist `-n auto` (8→3 min locally, coverage 91%).
- EFF-7/8: no test writes into the repo root; formulas solve memoised.
- EFF-9: web remembers the engine's draft verdict for an unchanged plan (10 min).
- EFF-10 (translation catalog per route) NOT done: the in-place language switch
  swaps the whole catalog, so splitting it needs a separate design. Deferred.

**Deploy order matters:** deploy the engine BEFORE the web. The old engine rejects
the new `headroom` field (422) and has no `/plan/montecarlo/file`.
- 2026-12-21 Batch 4 follow-ups on web `dashboard_2026_12_21`:
  - `2813a30` watchlist compute (`useProjectsKpis.ts`) also sends `headroom: false`.
  - `d7ff575` Safari: no `calc()` in SVG `<rect>` attributes (CapexSection, ProjectionChart);
    the calc values moved to `style`.
- Local check by the user in Safari (2026-12-21): passed — compute sends `headroom:false`
  off Credit Risk (409 ms vs 890 ms, smaller answer); Headroom page still computes the
  matrix; console clean on charts; Monte Carlo CSV (320 ms) and Excel (1.5 s) download via
  `/api/montecarlo/file` without re-running; second PDF download quicker. Excel model
  export (EFF-5) not yet checked by the user. Not merged.
- 2026-12-21: user checked the Excel model export (EFF-5) — figures match the app,
  balance check 0 in all scenarios. **Merged `_21` into main** on request (fast-forward,
  CI green): web main `d9ffca7`→`d7ff575`, engine main `8ed792c`→`66dc989`.
  Deploy order: **engine first** (`ComputeRequest` forbids unknown fields, so an old engine
  rejects the web's new `headroom` field with 422), then web. The PDF service is unchanged.

### Dead-code clean-up (2026-12-21), on the `_21` branches, not merged

Web `dashboard_2026_12_21`: DEA-5 `10919a7` (one Monte Carlo default, 10,000),
DEA-7 `d8bf307` (pagedjs/playwright out, server-only declared), DEA-6 `888ef6f`
(unused exports; phone-only ones kept while the phone layout is postponed).

Engine `session_2026_12_21`:
- DEA-4 `d7df23c`, `22ea5b9`: unused functions/imports; engine code ruff is now a
  blocking CI step.
- DEA-2 `bde6bc8`: Supabase/Resend clients and test packages out of the runtime
  image; tests use `requirements-dev.txt`.
- DEA-1 `c89f3d6`: the retired ReportLab PDF (`core/exports/pdf`, `core/exports/design`)
  is deleted; `formatting.py` and `metrics.py` now live in `core/report`. reportlab and
  the DejaVu font package are out of the image. `/plan/export` no longer accepts the
  PDF-only fields `variant`, `founder`, `mc_config` (the web never sent them).
- DEA-3 `8e1dc07`: app_orchestrator, validators, the AI step reviewer (+prompts),
  ai/tools, inputs_catalog, conversation/history and the demo switch removed; the
  API-key provider is `core/ai/keys.py`; `plan_hash` moved to `tests/_plan_hash.py`.
  `core.report.contract` kept (scripts/export_contract.py uses it).
- CI fix: DEA-2 broke the "Excel = engine" job's install (unhashed `formulas` next to
  the hashed lock); `formulas` now installs in its own step.
- Tests: 1630 passed, 1 skipped.

Deploy note: the engine must still go before the web (the `headroom` field).
- 2026-12-21: web `f54dede` adds the Paper view "Preparing preview…" status card
  (stage messages, all Paper view text in en/fr/it/uk), checked by the user.
- 2026-12-21: **`_21` merged into main** at the user's request (fast-forward, CI green):
  engine main = `63cb68a`, web main = `f54dede`. Not deployed yet; when deploying,
  the engine goes first (the web's `headroom` field).

## Phase 10 — chapter rework: brief for a new session (2026-12-21)

**Status:** not started. The user wants to **brainstorm first**, before any code.
Both mains are current (engine `63cb68a`, web `f54dede`). Work goes on new dated branches
`session_YYYY_MM_DD` / `dashboard_YYYY_MM_DD` from main; merge only when the user asks.

**Source documents (the user has them; attach in the new session):**
`StartUPlan_Proposal_Summary_Chapters_Prose` (17 Dec; section 2 = Phase 10) and
`StartUPlan_PDF_Roadmap_2026_12_17` (main roadmap, phases 1–11).

**Proposal (from that document):** regroup today's 12 spreadsheet-shaped chapters into 10
reader-shaped ones (SBA plan structure):
1 Executive Summary (with Plan at a glance) · 2 Company & Management · 3 Products & Services (new,
founder input) · 4 Market & Competition · 5 Marketing & Sales (new, founder input) · 6 Operations
(capex, operating costs, staff as sections) · 7 Funding Request & Use of Funds · 8 Financial
Projections (revenue, margins, three statements) · 9 Returns & Valuation · 10 Risk & Sensitivity ·
Appendix (detailed tables). All existing charts/tables are kept and move. Users can still reorder or
hide chapters. Founder chapters with no input are left out, never invented.

**Decisions already taken by the user (2026-12-18):**
- Founders type the new chapters' input in **two new sections of the dashboard's Business
  profile** (next to Company, Market, Competition), not on the plan screen.
- **Products & Services is in every tier.** User's words: "it decomposes the revenue into
  quantities and prices" (so it should draw on the engine's per-product units/price data, not
  only founder text). Marketing & Sales tier: not decided.
- **Saved plans:** user said "I just need to review and recheck the chapters myself"; confirm in
  the brainstorm (earlier proposal: keep old chapters until "Update business plan").

**Also moved into Phase 10 (decision log, 2026-12-18):**
- R11: Assumptions and Conclusions chapters.
- R12: the 7 "conventions" sentences (e.g. project cash flow is pre-tax, pre-financing); all 7
  verified TRUE; each should get a test tying it to the engine behaviour.
- R13: readiness dashboard (unticked box per missing input under the right heading; no score).
- R16 (plain-language description) → Phase 11, not 10.

**Constraints to remember:**
- Chapter list and gates are owned by the engine (`core/report/chapters.py`, plan gates);
  the web reads them from the engine contract. Locked chapters get no text.
- No financial arithmetic in the web; every number from the engine.
- PDF quality tests (`npm run test:pdf`, 3 samples × 5 styles) and the deck (Export PPT, built
  from the same saved plan) must follow the new structure.
- Engine translations: en/fr/uk (Italian later); web: en/fr/it/uk.
- After Phase 10: Slides view (option B), then Phase 11 (prose writing).

## Phase 10 — built, merged and deployed (2026-12-23)

**Status:** done and live. The brief above is superseded by this section and by the design note.

**Documents (in this repo, `docs/phase10/`):**
- `StartUPlan_Phase10_Chapter_Rework_Design_Note_v2_2026_12_23.pdf`: the approved design
  (18 chapters + annexes, layout and content decisions P1–P23).
- `StartUPlan_Pipeline_and_Advisor_Spec_v2.2.pdf`: the next phase (writing pipeline + advisor).

**What is live** (deployed 2026-12-23, Cloud Run `startuplan-prod`, `europe-west1`):

| Service | Image | Notes |
|---|---|---|
| engine `startuplan-engine` | `engine:d5e6187` (revision `00062-w8z`) | engine main `d5e61877` |
| PDF `startuplan-pdf` | `pdf:9e25b48b` (revision `00006-8c7`) | shares the print code with the web |
| web `startuplan-web` | `web:c3ef76bf` | web main `c3ef76bfb` |

Supabase: the SEC-4 migration `20261219130000_server_only_plan_tables.sql` (6 `drop policy`
lines) was run in the SQL Editor on 2026-12-23, after the web deploy. Checked live: plans load,
save and export.

**Built (branches `_22` then `_23`, all merged to main by fast-forward at the user's request):**
- **18 chapters** in the approved order (appraisal, affordability and risk before the
  statements; Risk Assessment = ch. 14 with inputs and correlations inside), then **8 annexes**.
- **Point 22 (user's log): built.** Key Assumptions (ch. 9: key inputs + the 7 modelling
  conventions) and Conclusions (ch. 18). The earlier log line "reported done" is now true.
- Products & Services (7 products + Other; full list in the annex), Marketing & Sales with
  sector-specific questions (utility sectors: U1 and U2 only), founder sections filled from app
  data first, "[To be provided]" otherwise. Break-even moved to Revenue & Profitability (Bankable).
- Important notice page (wording N1–N4 approved), model version shown as "No. 3 · 19 December 2026".
- **Plan languages:** one text catalog `data/plan_text/{en,fr,it,uk}.json` in the engine;
  paragraphs, founder lines, draft reasons and **figures** follow the plan language
  (fr "25 420 843 €", "62,6 %"). Guard tests fail on any English left in a fr/it/uk plan.
- **Dashboard (desktop) numbers** follow the app language; the **phone stays English** (user's
  decision).
- **Annexes** read "Annex I: Name" … "Annex VIII: Glossary" (Roman numerals) in the sidebar,
  the PDF contents, annex headings and running headers (fr "Annexe I : …").
- French thousands print as a normal no-break space in the PDF (the thin one was invisible).

**Differences from the design note** (decided after it was written):
- Annexes are numbered **I–VIII**, not lettered A–H.
- Ch. 17 (Debt Service Capacity) shows DSCR, covenants and CFADS; **LLCR and PLCR are deferred**
  (see below), so the note's "DSCR, LLCR, PLCR" for ch. 17 does not apply yet.

**Deferred (user's decisions, 2026-12-23):**
- **LLCR, PLCR, equity IRR, MOIC:** not computed. They stay in the engine and as labelled,
  empty rows in the Excel (Ratios and Coverage sheets), to be added later. Proposed method for
  LLCR/PLCR when it comes: discount CFADS at the year-by-year weighted loan rate
  (each loan's rate × opening balance + drawdown), built as live Excel formulas.
- **AI translation check** (runs only when the catalog changes, report only) and a
  **native-speaker review** of the fr/it/uk wording.
- Small gaps: the Monte Carlo trial count and case banner use the browser's number style.

**Known, not urgent:** web lint has one pre-existing error in `src/lib/engineAuth.ts`
(`useIdToken` hook rule). Live plan "Furtniture Factory 2" has a typo in its company name (user data).

**Next:** the writing pipeline and advisor (Spec v2.2), after any Slides-view decision.

## Tier rename and pipeline decisions (2026-12-26, `_26` branches)

**Tier display names** are now **Basic · Plus · Pro · Partner** (tier_0..tier_3), the same in
every language. They are written once, in the shared contract
`entitlements.contract.json` **v8** (`tier_names`), byte-identical in both repos. Text never
spells a tier name out: web messages and engine catalog text use `{tier_0}`…`{tier_3}`,
filled in at load (web `composeMessages`, engine `fill_tier_names`). Internal ids
(tier_0..3, draft/plan/bankable/advisor, Stripe price settings, `profiles.plan`) are unchanged.
Guard tests in both repos fail on a spelled-out tier name.

- Branches: engine `session_2026_12_26` @ `1aeb2b4b`, web `dashboard_2026_12_26` @ `a609eee80`
  (pushed). Main has only the first rename commit (engine `bb66c092`, web `69a099f11`);
  the placeholder commits are not merged yet. **Not deployed** — the live app still shows
  Draft / Plan / Bankable / Advisor. Deploy can wait (no runtime contract-version check);
  rename the Stripe products and website only when it goes live.

**Pipeline decisions (Spec v2.2), made by the user 2026-12-26:**

| # | Decision |
|---|---|
| A1 | Advisor's agent loop runs in the **engine**; the web keeps auth, tier limits, wallet, confirmations and conversation storage. |
| A2 | Derived figures (growth rates, weakest year, "covenants hold") come from a tested **engine report-layer** module; the AI never computes them. |
| A6 | **Pipeline first** (steps 1–2), then the Advisor. |
| B4 | Critic reads as **three personas**: credit analyst, risk officer, investor. |
| B5 | Verdict **"Bankable"** = all automatic checks pass **and** no open **serious** critic objection after the one revision round; otherwise **"Draft"** with a plain-word list. Minor objections go on the list, not blocking. |
| B5b | The verdict judges **document quality only**; weak numbers (e.g. DSCR below target) are shown and flagged, never a credit decision. |
| Words | "Draft / Bankable" now mean only the plan's verdict (tiers renamed so they don't clash). |
| C1/F1 | P(DSCR < target) and P(cash < 0) in Monte Carlo: **later**, with the other F-features. |

Still open, not blocking step 1: A3 (benchmarks), A4/A5 (what the Advisor may build, export,
edit), B1–B3 (sentence sources, lender questions, QR verify page) — decide at steps 3–5.

**Next:** merge the `_26` placeholder commits when CI passes and the user has checked
locally; then pipeline step 1 (fact packs + claim facts, placeholder writers, number check).

### Step 1 decisions and Slides-view order (2026-12-26)

- **Slides view** comes after pipeline step 2 (it then shows the pipeline's slide titles).
- **Step 1 design note v2** (`docs/phase10/StartUPlan_Pipeline_Step1_Design_Note_v2_2026_12_26.pdf`), 10–12 days:
  - S1: AI writes the 7 engine chapters with `{{fact:id}}` / `{{claim:id}}` placeholders, plus
    founder chapters improved in language only (founder figures unchanged, nothing new; checked in code).
  - S2: only on request (Improve per chapter, "Write all chapters with AI"); Plus and up.
  - S3: only the plan's language, once; en/fr/it/uk supported from the start.
  - S4: no model choice for the founder; code checks + automatic AI quality score per chapter,
    stronger-model rewrite below the minimum, then standard wording. Models chosen by the golden set.
  - S5: failed paragraph → note in the editor with the reason and Try again; PDF reads normally.
  - S6: cache (fingerprint + text) with the saved plan in the web database; engine stateless.

### Step 1 progress, merge to main, roadmap v3.1 (2026-12-26 evening)

**Merged to main 26 Dec** after CI (fast-forward, both repos): engine `startuplan-core`
`c7f89d39`, web `StartUPlan_Web` `9afbab8b6`. **Not deployed**: live is still engine `d5e6187`,
PDF service `9e25b48b`, web `c3ef76bf`. Deploy order: engine, PDF service, web; no Supabase change.

What main now has, beyond Phase 10:
- Tier names Basic · Plus · Pro · Partner written once (contract v8 `tier_names`, `{tier_0}`…`{tier_3}`).
- Pipeline step 1 parts 1.1–1.7: engine-decided claims, fact packs and briefs, slot validator
  (one retry, then standard wording), AI writer with `{{fact:id}}` placeholders, routing table,
  AI quality score with one stronger-model rewrite, founder-text checks, editor note + Try again,
  "Write all chapters with AI".
- Every chapter has text (user request): the 8 table chapters open with a commentary on their
  tables (approved recipes, standard wording en/fr/it/uk, same checks); each annex has a fixed
  introduction. The AI writes 15 chapters.
- Improve works on every chapter with text and pays for that chapter only; AI chapters written in
  parallel; web waits up to 120 s.
- Scenario text, chart, risk register, PDF, deck and dashboard all use the project's own
  Downside / Upside settings (`project_inputs.scenario_config`); before, the plan's chart used
  the engine defaults.
- Conclusions: "The payback period is 4 years."; scenario sentences "a change of X from the base case".

Checked on the user's factory PDF after "Update business plan": chart and text both −€29.8M
downside NPV, risk register −217.1%, 8 annex introductions. Note: "Write all" / Improve do not
add annex introductions or rebuild charts; "Update business plan" does.

Documents: `docs/roadmap/StartUPlan_Roadmap_v3.1_2026_12_26.pdf` (master task list, main plan and
sub-plans), `docs/phase10/StartUPlan_Pipeline_Step1_Design_Note_v3_2026_12_26.pdf` (status per part,
task sequence), `docs/phase10/StartUPlan_Pipeline_and_Advisor_Spec_v2.4.pdf` (section 11b).

**Next, in order:** deploy · 1.8 cache (small Supabase change) · 1.9 golden set with real AI
(needs an OpenAI key) · 1.10 close-out (glossary check, schema output, prompt caching,
native-speaker read) · step 2 (critic, reviser, ledger, Draft/Bankable verdict) · Slides view ·
decide A3–A5 · Advisor (steps 3–4) · decide B1–B3 · trust features, solver (steps 5–6).

## Pipeline step 1 — done, merged and live (2026-12-26 / 27)

**Live** (27 Dec): engine `startuplan-core` `d028315`, PDF service and web `StartUPlan_Web` `3a20c2a1`.
main = live in both repos. New branches for the next work: `session_2026_12_27`,
`dashboard_2026_12_27` (from main, pushed).

Supabase migration `20261226120000_plan_ai_cache.sql` (adds `plan_documents.ai_cache` and
`ai_notes`): given to the user to run; **not yet confirmed**. Without it the plan still works, but
the AI cache and the editor notes are not saved. Check: `select column_name from
information_schema.columns where table_name='plan_documents' and column_name in ('ai_cache','ai_notes');`

What step 1 added after 1.1–1.7 (see the previous section):
- 1.8 cache: an unchanged chapter is reused with today's figures (fingerprint = facts, briefs,
  prompts, glossary); kept with the saved plan in the web database; editor notes survive a reload.
- 1.9 golden set (`scripts/golden_set.py`, run on the user's Mac with `OPENAI_API_KEY`):
  3 plans × 4 languages × 15 chapters. Final run 27 Dec: 180/180 AI text, quality 4.90 / 5,
  0 figures not from the plan, $0.0057 per plan, slowest plan 9.4 s. Routing: gpt-4o-mini writes
  and judges, gpt-4o rewrites. Every new model in any role must pass the golden set first.
- 1.10 close-out: below break-even wording; glossary per language (fr VAN/TRI, it VAN/TIR,
  uk ЧПВ/ВНД, also in the Ukrainian app and plan labels); strict answer shape for writer and
  judge; prompt caching assessed (prompts under OpenAI's 1,024-token minimum, not worth padding);
  `review_<lang>.md` files per golden run for a native-speaker read (the read itself is open).
- Live fixes 26–27 Dec, from the user's live PDF: a claim marker used as a word (". indicates")
  and a unit written twice ("8.43× times") are rejected; the writer is told when a count is one.
  In the 26 Dec golden output 14 of 468 paragraphs had repeated the unit.

Incidents and lessons:
- The engine's OpenAI key (Secret Manager `OPENAI_API_KEY`) had **expired**; every AI call
  failed with 401 and chapters silently kept the standard wording. Renewed 26 Dec (secret
  version 3, engine revision `00064`). Nothing in the app warned: an admin alert when AI calls
  fail is a sensible follow-up.
- GitHub Actions stopped 27 Dec ("recent account payments have failed or your spending limit
  needs to be increased"); fixed by the user in billing, CI rerun green.
- Paper view "The PDF took too long to build" right after an engine deploy: cold start; Retry works.

Open, not blocking: native-speaker read (fr/it/uk review files); admin warning for failing AI
calls; Conclusions risk line "DSCR −6.58× in 2026" should say it is the ramp year; live check of
"1 ramp year" on the factory plan after "Write all chapters with AI".

**Next:** pipeline step 2 (three lender critics, one revision round, claim ledger, Draft /
Bankable verdict with the founder checklist, planted-error tests), then the Slides view.
Roadmap: `docs/roadmap/StartUPlan_Roadmap_v3.2_2026_12_27.pdf`.

## Pipeline step 2 — design note v3 approved (2026-12-27)

Note: `docs/phase10/StartUPlan_Pipeline_Step2_Design_Note_v3_2026_12_27.pdf`. Flow: write → chapter
reviewer per chapter (replaces the S4 judge; typed issues; one immediate rewrite for serious
wording issues) → code checks on the whole plan (verifier, consistency ledger, lender coverage,
repetition) → three lender personas (whole-plan issues only) → one targeted fix → verdict and a
three-group checklist (fixed automatically / needs your input / about the numbers). 6–7 days.

Decisions D1–D9:
- D1 serious = contradicts figures, unsupported claim, chapters disagree, coverage point missing.
- D2 runs automatically after "Write all chapters with AI"; no new buttons.
- D3 AI writing + chapter reviewer on every tier for the chapters it sees (Basic: 12 chapters, from
  the 50,000-token free allowance; replaces S2). Lender read, coverage, verdict: Plus and up.
  Locked chapters: no AI, no tokens, no hints.
- D4 verdict and checklist in editor and PDF. D5 ledger internal.
- D6 minor issues dismissable; serious close only after a change and a passing review; founder reply.
- D7 model registry by role, admission by golden-set test, verified prices; existing cost-weighted
  tokens. First test: reviewer gpt-4o-mini, personas gpt-4o vs a Claude model.
- D8 Keep / Undo for AI fixes.
- D9 coverage: request and use of funds, team, market evidence, competition, risks with
  mitigation, sensitivity. Collateral: suggestion only. Repayment: today's verifier.

## Pipeline step 2 — built, and the decisions of 2026-12-27 evening

Built on the `_27` branches (engine pushed up to `7accc5af`; web `dashboard_2026_12_27` local only):
2.1 chapter reviewer issues, 2.2 code checks (coverage, repetition, ledger), 2.3 lender readers +
one targeted fix, 2.4 verdict + checklist (editor panel, PDF draft page, Keep/Undo, Dismiss,
Reply), 2.5 planted-mistake test (`scripts/planted_review.py`).

Decisions (user, 2026-12-27), changing D3 where they differ:
- **Readers on every tier.** Basic gets 2 readers (risk officer, investor), Plus and up 3 (adds the
  credit analyst), all on the same strong model (gpt-4o): Basic's output must look right, since
  the way on is an upgrade to download.
- **Basic's verdict reads "Potentially bankable"** where paid tiers read "Bankable", with an
  "Upgrade for the bank review" link (opens the existing upgrade dialog; no new buttons).
- **Plans never read by the AI readers** (no "Write all chapters with AI"): unchanged from today,
  the PDF says Draft only if the number checks fail.
- **Basic: 50,000 free AI tokens, once per account**, granted on the first AI write (keyed per
  account, so never twice). Spendable only on writing the plan, never on other AI features, and
  never tokens left from an old paid plan. When used up: "upgrade".
- **Token meter stays off for now** (`AI_METERING_ENABLED` is not set in production). With it off,
  Basic gets "upgrade" instead of free AI. Switching the token wallet on is its own task: check the
  wallet tables, the provisional prices, the wallet display (`_WALLET_UI=false`) and token packs.
- A whole-plan write with the review reserves 20,000 tokens (the old 4,000 under-charged it);
  the unused part is refunded.
- **Weak numbers never block:** a weakness the plan states openly (covenant targets missed, a
  funding gap, a negative downside case) with no plan for it is shown under "About the numbers"
  as the question a lender will ask. Readers mark these themselves; code routes them.
- **Promises always serious:** "risk-free", "guaranteed returns" and the like, found by a code check
  in all four languages (collateral wording is not a promise).

Step 2.5 results (real AI, 3 samples x 4 languages, Plus/Pro readers, run on the user's Mac):

| Run | Caught | False alarms (12 clean plans) | Note |
|---|---|---|---|
| 1 | 79% | 37 | one wrong figure id dropped whole points |
| 4 | 94% | 2 | $0.09 per plan, read clean and planted |

Still weak: an invented claim in the founder's own text (9/12, misses in Italian and Ukrainian).
About 3 non-blocking questions about the numbers per plan.

**Next:** native-speaker read of the readers' wording (`reasons_fr/it/uk.md` from the run), then
push the web branch, merge and deploy. Deploy needs the Supabase migration
`20261227120000_plan_ai_review.sql` (adds `plan_documents.ai_review`). Later: 2.4b model registry,
switching on the token wallet.

## Pipeline step 2 — finished on the `_27` branches (2026-12-28), not merged

State: engine `session_2026_12_27` at `430e3ef4`, web `dashboard_2026_12_27` at `114501f6f`, both
pushed, CI passed. Main is still engine `80d3bf2d`, web `659a49b3` (deployed this morning with the
verdict, checklist and PDF draft page). The user does not want to merge yet.

**Model registry (step 2.4b)** — `data/ai/models.json` in the engine is the one place that says
which model does which job, its verified prices (2026-12-28) and the test it passed.
`scripts/admit_model.py` admits a model only after it passes: golden set at least 95% AI text,
quality 4.5, no figure not from the plan; bank readers at least 90% caught and at most 2 false
alarms per plan. Choices (user's test runs on 28 Dec):
- Writer: **Claude Haiku 5.5** (97.8% AI text, quality 4.54, $0.013 per plan).
- Chapter reviewer: **gpt-4o-mini** stays (Haiku 5.5 failed: 76% AI text, quality 3.74).
- Stronger rewriter: **gpt-4o** stays (Sonnet 5.6 was not better).
- Bank readers: **Claude Sonnet 5.6** (100% caught, 0.25 false alarms per plan, about 19 s;
  GPT-5.4 passed too, 98%, but slower). One retry when an answer does not fit the format.
- A full write with the review costs about $0.11–0.13; "Write all chapters with AI" reserves
  40,000 tokens ($0.20). The tests cost more than a user's plan (12 plans x 2 x 3 readers).
- Each job uses its own provider's key; the engine reads both keys from its settings (.env too).
  Both keys are now required: OpenAI (reviewer, rewriter) and Anthropic (writer, readers).

**Wording fixes** that removed the readers' false alarms: covenant targets missed, funding gap,
debt service not covered in the ramp years, no funding sources, sensitivity without Monte Carlo,
risk mitigations shown in the register. Briefs version 6. The test plans' founder text in
`planted_review.py` is invented and labelled so.

**Web:**
- Founder text (company, management, market, competition, marketing…) is written **only in the
  Business profile**. In the plan it is read-only, with "Edit it in Business profile → <tab>",
  which opens exactly that tab. Text typed earlier in the plan is not copied automatically: the
  update warning asks the founder to copy it into the profile first.
- **Back to the plan: ⌥B / Alt+B on Windows, ⌘B on Mac**, returns to the same place in Edit mode.
- A link for a plan not in the list opens nothing.

**Before deploying:** top up OpenAI credits (they ran out during the GPT-5.5 tests); check the
Anthropic key and `AI_PROVIDER` on Cloud Run; deploy engine, PDF service and web; make one plan.

**Later:** switching on the token wallet; "click a number to see its source"; the funded sample's
odd leverage (-0.63x) and gearing wording; syncing the web samples and PDF baselines with the
engine's.

## Review list design note v2 — decisions of 2026-12-28

Note: `docs/phase10/StartUPlan_Review_List_Design_Note_v2_2026_12_28.pdf` (no code yet, about
6 days). Goal: the founder sees only what they can act on, once, with a link to where to answer,
and an answer stays across every rewrite. Example list: "Needs your input" from 13 to 4 points.

Found in the code: the "only what matters" filter lets through chapter-reviewer remarks filed as
"needs your input"; no merging of duplicates; the automatic fix takes only serious points; a
point's identity includes the AI's wording, so dismissals and replies are lost after a new
review (web `aiReview.server.ts` carries over identical ids only); a reply is not printed.

Changes: R1 hide chapter-reviewer remarks, merge duplicates · R2 the AI also fixes minor
contradictions in its own text · R3 a link on every point to where to answer · R4 "Notes for the
lender": one field per chapter in the Business profile, printed in that chapter, never rewritten,
read by the next review · R5 stable identity (paragraph, kind, coverage point or figures),
"Resolved by your change" · R6 serious first, chapter order, "2 of 4 done", "Show more".
Build order: R1 → R5 → R2, then R4 → R3 → R6, then translations, tests, one planted-mistake run.

Decisions (user, 2026-12-28, all as recommended):
- Q1 chapter-reviewer remarks never reach the founder (they only steer the AI).
- Q2 a reply is saved into that chapter's Notes for the lender, so it is printed in the plan.
- Q3 one general Notes for the lender field per chapter (specific fields maybe later).
- Q4 paragraphs built from the figures stay editable as today (replaced on rewrite, with the
  warning); Notes for the lender is the safe place for lasting information.
- Q5 at most 5 minor points per group, then "Show more".

## Review cost and the Basic verdict — decisions of 2026-12-28/29 (not built)

Design note: `docs/phase10/StartUPlan_Review_Cost_and_Basic_Verdict_Design_Note_v2_2026_12_29.pdf`.

- Cost today per full "Write all" (Plus and up): writing ≈ $0.014, bank review (3 Sonnet 5.6 readers) ≈ $0.09–0.10, fix < $0.005; total ≈ $0.11. Basic (2 readers) ≈ $0.075.
- **Basic: no bank readers.** Its verdict comes from a code-only numbers check:
  - Cash check: cumulative cash flow, including the money raised and after interest and loan repayments, positive in every year (ramp-up years included). Fails → "Funding gap identified: the project is not viable."
  - Return check: project IRR ≥ cost of debt (the loans' weighted average interest rate, used as the hurdle rate; below it is negative leverage). Fails → "Return below the cost of debt: the project is not viable." K1: a plan with no loan compares the IRR with the plan's discount rate.
  - Both pass → "Potentially bankable" (based on the plan's own figures, not a bank's decision). Upgrade line: "Upgrade to Plus for the financial statements and ratios review and the bank review." All in en/fr/it/uk.
- **Paid tiers:** the cash check always counts — a funding gap keeps the plan at Draft (changes B5 for the cash test only). K2: the return check is a warning, never blocks Bankable. Both checks shown as one information line.
- **Cost savings (K3):** build now C1 no new review when the plan's fingerprint is unchanged, C2 one cached copy of the plan for the readers (Claude prompt caching is not used today), C3 Batch API for the golden and planted test scripts. Then test C4 (one reader call with three viewpoints) with the planted-mistake test; C5 (Haiku for two readers) and C6 (shorter answers) after. A change goes live only if the planted test still catches 52/52 with no more false alarms.
- Expected: Basic write ≈ $0.014; Plus first write ≈ $0.09 (≈ $0.05 if C4 passes); repeat write with no change ≈ $0.015. Estimate about 4 days.

## 29 Dec 2026 — built, merged and deployed; then the AI production-grade review

**Built on the `_27` branches, merged to main and deployed 29 Dec** (engine `0813607`, pdf and web `99f3baa6`):
- Numbers check and verdicts: Basic "Potentially bankable" / "Not viable" from code only; paid tiers: a funding gap blocks Bankable, a low return is a warning.
- C1 no new review when nothing changed (fingerprint); C4 one combined bank-reader call (credit analyst, risk officer, investor), switched on.
- Planted test 29 Dec 18:34: 52/52 caught, 0 false alarms, $0.071 per plan, slowest 26 s.
- Decision 29 Dec: an unsupported claim in the founder's own text is **minor**, shown as the evidence a lender will ask for (the readers cannot tell a true claim from a false one). Founder answers in Notes for the lender.
- Wording: summary always names every funding source, the bank DSCR "in the years of operation", the funding gap and a caution sentence (covenants missed, downside); sensitivity says where cover falls short; Conclusions DSCR "over the years of operation"; "years" after year counts.
- Web: "Write all chapters with AI" also refreshes Conclusions and the annex introductions.

**Production incident 29 Dec 19:21:** the Anthropic key in Cloud Run was invalid (401); plans fell back to the standard wording with no alert. Fixed by a new secret version + `gcloud run services update … --update-secrets=ANTHROPIC_API_KEY=ANTHROPIC_API_KEY:latest`. OpenAI key also re-saved (versions 4 and 5 are the same key). Cloud Run reads a secret when a revision starts, not when a version is added.

**Models on main** (`data/ai/models.json`): writer Claude Haiku 5.5, chapter reviewer gpt-4o-mini, stronger rewriter gpt-4o, bank reader Claude Sonnet 5.6 (combined). Form filling (`/extract`, `/guided/next`) is **outside** the registry: `AI_PROVIDER` picks gpt-4o-mini or Claude Haiku 4.5, fixed in `core/ai/plan_extractor.py` and `core/ai/guided_interpreter.py`.

**AI production-grade review** — `docs/hardening/StartUPlan_AI_Production_Grade_Review_v1_2026_12_29.pdf`. Findings A1–A7 (form filling), B1–B5 (writing), C1–C4 (supervision), D1–D5 (across all). Plan H0–H5, about 9–10 working days; tasks in `SPRINT.md` (29 Dec section). Open decisions:
- Q1 founder confirms AI-filled figures once before the first build (recommended yes);
- Q2 when to switch the token meter on (after the H1 test, before public launch);
- Q3 daily cap per user (10 "Write all" a day, more for the top tier);
- Q4 Claude-only if the holdout scores match (recommended yes);
- Q5 release bar on the holdout set (≥95% caught, ≤1 false alarm, quality ≥4.5, ≥95% extracted figures right, 0 invented, stable verdicts).

**Review v2 (29 Dec):** `docs/hardening/StartUPlan_AI_Production_Grade_Review_v2_2026_12_29.pdf` replaces v1. It adds part E, the Advisor, and renames the cross-cutting findings D1–D5 to F1–F5. The Advisor is phase H6 = the existing Phase 13 (Spec v2.4 steps 3–4, tasks 3.0–4.3, 10–13 days); rules E1–E8 are requirements on its tasks (E1 → 3.2/3.3/4.1, E2 → 4.2, E3 → 3.1/4.2, E4 → 3.3, E5 → 4.2 audit log, E6 → 3.2, E7 → release gate, E8 → 3.2). New decision Q6: the Advisor proposes changes the founder applies (with Undo), never changes anything on its own (part of task 3.0). Sequence (section 5): H0 → H1 → H2 → H3 → H4 → wording list → H6 → H5 before public launch → later.
