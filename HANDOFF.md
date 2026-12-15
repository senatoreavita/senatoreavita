# Context handoff: StartUPlan business-plan rendering

_Last updated 2026-12-15._

## Branch state

| | web: `startuplan_web` | engine: `startuplan-core` |
|---|---|---|
| **`main`** | **`59d6eed` = 09 + block-id fix + PDF lock-down** (merged 2026-12-15) | **`8f29b02` = 09 stable** |
| 09 stable branch | `dashboard_2026_12_09` (`1a853c3`) | `session_2026_12_09` (`8f29b02`) |
| 14 work (kept, not on main) | `dashboard_2026_12_14` (`9decef0`) | `session_2026_12_14` (`798a916`) |
| Previous day (`_15`) | `dashboard_2026_12_15` (`c1d2f6c`): main + **phase 2, not merged** | `session_2026_12_15` (`cf109f1`): main + **`/plan/verify`, not merged** |
| `_16` branches (from `_15`) | `dashboard_2026_12_16` (`3249b7e`): `_15` + phase 2 wrap-up + **phase 5 complete** + MC tail fix + plan-currency formatting, not merged | `session_2026_12_16` (`0a40a24`): `_15` + MC histogram tail folding, not merged |

**Rule:** work only on the dated branches (`session_YYYY_MM_DD` for the engine, `dashboard_YYYY_MM_DD` for the web).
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

## Phase 2 wrap-up + phase 5 step 1 (on `_16` branches, NOT merged)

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

