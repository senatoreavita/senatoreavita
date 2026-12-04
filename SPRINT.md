# Sprint — apps code-complete ✓ · now DEPLOY

**Updated:** 26 Nov 2026 · 17:30 UTC

**Deployed ✓ (23 Nov):** engine + web are live on a private Cloud Run (staging) and
**validated end-to-end** — sign-in + a full **Monte Carlo compute** through the ID-token
engine door. See `DEPLOY_STATE.md`. Remaining pre-beta (B4) gates: **RLS re-audit on
prod · provider spend caps · backups on · invite-only**.

**Now (wk 8 · 23–27 Nov · deploy):** both apps are **code-complete** — web + engine
API, the **Export Center** (Excel · PDF · PPT · how-to-read guide) and the **Project
Assistant** are all built. **Streamlit is fully removed from the engine** (FastAPI-only;
`uvicorn service.api:app`, `/health` live) and the web has `output:'standalone'` + a
Dockerfile — so **the only gap to letting people in is deployment**. A private,
**invite-only beta is pulled to ~wk 9**; **public launch holds at 15 Dec (wk 11)**.
**Company ✓ · VAT ✓**; still external: trading-name registration + the business bank
account (gates live payouts). **Phone · iPad · web dashboards done ✓** (device-class
layouts + full EN/FR/UA/IT i18n convergence + in-place language switch + the re-login
language-leak fix). A **deep pre-deploy code review of both branches ran 20 Nov**
(report + plain-language PDF) — see the Launch Readiness go/no-go gate: **3 must-fix-
before-beta** items (engine auth fail-open · `profiles.plan` tier-escalation · the RLS
drift-guard not covering user-data tables), plus the **plan schema-version migration
path** specced as a pre-public item. _Historical narrative below (the sprint began as
"Excel finalised → the UI")._

**Focus (historical · wk 2 · 12–16 Oct):** the **Excel presentation workstream** —
**#14 charts done ✓** (14 Oct: 8-chart Summary dashboard + the KPI ratios board);
**#15 design pass** + **#16 nav dashboard** in progress. In parallel on the web:
**logo upload** (#1) + the **UI review pass** (#5).
**Excel output:** the single-scenario export and the whole scenario model are
**done**; the 9 Oct code-review bugs (loan-name sanitize, localized jump-links)
and the income-statement green-triangle are **fixed** on `session_2026_10_09`
(see the 9 Oct section). Only a finalise-pass on #6, the #7/#8 "options" scope
question, and the remaining quality-hardening items remain on the engine.
**Deferred:** the PDFs (#12/#13) and the Italian export pass.
**Optional parallel:** provision the Google Cloud runway — see `INFRA.md`.

Item numbers (#) map to the original task list.

---

## 26 Nov — Founder intake (G1) web UI **done** (core `session_2026_11_26` · web `dashboard_2026_11_26`)

**G1 — the keystone founder-intake UI — is complete** (manual entry + AI-improve).
Built, tested and committed **locally on both branches**; **not pushed/deployed** (holding
on the GitHub Actions budget). The AI-**research-generate** path + sources annex is split
out as **G5 (deferred)**, so G1 stands on its own.

### Done ✓
- [x] **Founder intake — 8 narrative sections, all optional (absent → stub + Open Item).**
      Six plain-text sections (company · project · operations · management · security · ESG)
      with `TextField`/`TextAreaField` primitives (blank⇄undefined, edit-lock aware);
      management-**team** and security-**collateral** `RowList` editors (stable ids). Section
      registered in the dashboard (registry / subnav / dispatcher), full EN/FR/UA/IT i18n.
      Data chain web `FounderInputs` → `project_inputs.founder_inputs` jsonb → top-level
      `founder` on export → `FounderInputs.from_dict` → bankable PDF.
- [x] **Market & Competition — big editable prose chapters, Bankable-gated.** Reworked from
      the rejected cited-fact grid into one prose box each. New entitlement
      `market_competition` (contract **v7**, byte-identical both repos), **enforced
      server-side** on `/plan/export` (stripped below Bankable), not just in the UI.
- [x] **"Improve with AI" on every narrative prose box.** New engine `POST /plan/polish`
      (token+tier gated at the export floor, reuses `polish_narrative`, metered, degrades to
      `text:null` — never 500); metered web `/api/polish` (rate-limit + daily budget, feature
      `narrative`); reusable `ImproveableTextArea` (button + one-click **Undo** + graceful
      error + paid-tier gate). `plan_writer` now accepts a resolved language **name** (fixes
      Italian, which has no engine slot).
- [x] **Tests green.** Web **563/563** (new FounderSection + ImproveableTextArea suites),
      engine entitlement + polish + founder + bankable-PDF suites green; tsc + lint clean.

### Deferred → G5 (not blocking G1)
- [ ] **"Generate with AI research" (§4/§5)** — AI-written Market/Competition chapters from a
      sector/country research pass → prose **+ a sources box (http links)** → a new **PDF
      Sources Annex** + sector-research cache + token pricing. (Folds in the old "Phase-3
      cited market research" item.)

### To activate G1 (when pushes resume)
- [ ] Push `dashboard_2026_11_26` + `session_2026_11_26` → run the `founder_inputs` Supabase
      migration → redeploy engine + web.

---

## 25 Nov — Bankable plan consistency + assistant grounding + billing Phase 1 (core `session_2026_11_26` · web `dashboard_2026_11_26`)

Hardened the bankable business plan so **no engine value can diverge across surfaces**,
fixed the bankable PDF, grounded the assistant, and landed AI-cost measurement. Branch
hygiene: the `_25` branches were merged to **main** and deploys now go from main.

### Done ✓
- [x] **Scenario consistency — one source of truth for every value.** A single
      resolver (`resolve_definitions` / `resolve_scenario_config` in
      `scenario_spec.py`) + a named **view contract** (`build_view_contract`) so the
      dashboard, Excel and PDF all read the same DTO — not just NPV/IRR, **every**
      computed value. Parity tests (`test_scenario_resolver_parity`,
      `test_view_contract_parity`) fail the build on a divergence.
- [x] **Bankable PDF fixes.** Monte Carlo at **10,000 trials** (was 4,000); tornado
      shows **all levers** (was top 6); the two missing **cash-flow tables** added
      (incl. a Cash Flow with Financing block); the free-cash-flow table laid out in
      the **app's outflow→inflow order**. Levers now thread UI→engine→PDF, so the
      deployed **Downside −€27,685,436 matches Excel + dashboard**.
- [x] **Project Assistant grounding.** `build_facts()` enriched with per-year series
      (revenue · EBITDA · net income · FCF · cumulative CF · net cash flow · DSCR ·
      calendar years) + a currency-formatting instruction, so it answers year-by-year
      questions and stays fail-closed. `startuplan-core@d171f59` + test.
      **Needs an engine redeploy to go live.**
- [x] **AI token billing — Phase 1 (Measure).** Per-call cost pricing (OpenAI +
      Anthropic + cache), a `llm.py` wrapper on every call site, `ai_usage_log` +
      `ai_cogs_rollups` migrations, `aiUsage.ts` + `logAiUsage` in the AI routes, tests.
      *(Phase 2 = wallet/enforcement/top-up, pending — see below.)*
- [x] **Deploy-safety guard.** The web bakes `NEXT_PUBLIC_BUILD_SHA` (shown in
      Settings) and `cloudbuild.yaml` now **requires `_GIT_SHA`**, so no image ships
      without provenance (this killed a stale-bundle hour). `StartUPlan_Web@0dc928f`.
- [x] **Branch hygiene.** `session_2026_11_25` / `dashboard_2026_11_25` fast-forwarded
      to **main** in both repos; tomorrow's `_2026_11_26` branches cut from main.

### Next — before final deployment
- [ ] **Redeploy engine + web** to ship the assistant facts enrichment (engine) and the
      build-SHA stamp (web — now needs `_GIT_SHA`) to staging.
- [x] **Founder intake WEB UI (keystone · G1)** — collect §2/3/6/7/13/14 inputs, absent →
      stub + Open Item; unlocks the 8 narrative sections. **Done (manual + AI-improve) 26 Nov
      — see the 26 Nov section.** AI research-generate split to G5.
- [ ] **Bankable financial depth** — §12 risk-register table · 4th "Severe stress"
      scenario · CFADS waterfall · FCFF/FCFE + Project-vs-Equity IRR labelling · two-way
      DSCR matrix · Assumptions Book + Glossary · surface Equity IRR / LTV / DSRA · the
      Excel **payback off-by-one** (engine/dashboard/PDF already agree on 8). Mostly
      rendering — the engine already computes these.
- [ ] **Bankable charts** — EBITDA bridge · spider / break-even · cumulative-cash
      trough · debt profile · two-way heatmap.
- [ ] **Multilingual business plan (EN/FR/UA/IT)** — shared locale layer → chrome
      translation → AI prose polish (`polish_narrative`) → locale number/date formatting.
- [ ] **Assistant edits + multilingual answers** — enable whitelist-validated
      model-change proposals (Apply → recompute) + any-language replies on the enriched
      facts.
- [ ] **AI token billing — Phase 2 (Enforce)** — wallet
      (`token_grants`/`token_ledger`/`token_reservations`) + reserve→settle in metered
      routes behind `AI_METERING_ENABLED` (= the assistant's caps) · Stripe top-up packs
      · balance/history UI + `tokens` i18n ×4 · admin COGS + spike alert. First **set the
      pricing numbers** (allowance/packs/markup) from the Phase-1 COGS data.
- [ ] **Phase-3 cited market research (§4/§5)** — opt-in, grounded web search, every
      source verified + metered, fail-open to stub.

*Full reconciliation in `RECONCILED_PLAN.md`.*

---

## 28 Oct — Export Center + Project Assistant (core `session_2026_10_28` · web `dashboard_2026_10_28`)

Two feature builds, each phased like the Export Center was (modal → formats → polish).

- [x] **Export Center** — an **"Export model" dialog**: pick a format — **Excel**
      (with a **scenario scope**: base only, or all 3 cases) · **business-plan PDF**
      · **pitch-deck PPT** · **how-to-read guide**. Engine exporters
      (`build_sme_excel_export` / `_pdf_` / `_pptx_` / `_guide_export`), the web
      `ExportDialog`, `/api/export` routing (format + scope), and tests. The PPT path
      needs **`python-pptx`** installed on the engine (else 502); the business-plan
      narrative is a **template + optional OpenAI polish**. *This delivers the deferred
      business-plan PDF (#12/#13).*
- [x] **Project Assistant** — a **floating, draggable/resizable, project-scoped chat**
      in the dashboard: **grounded answers with citations** + **model-change proposals**
      you **Apply → recompute**, validated against an **editable-field whitelist**
      (addressed by **name, never index** — no off-catalog write lands). Small/large
      **model tiers**, a per-user **cost meter + rate/daily caps**, a **fail-closed scope
      guard**. Engine `/plan/assistant` (grounded facts + strict JSON answer|proposal|
      refusal) + web `/api/assistant` + `AssistantDrawer` + tests. **Needs
      `OPENAI_API_KEY` on the engine** to answer live (fails closed with "not available"
      otherwise). Later follow-ups: Light·Dark·Auto theme toggle + bottom-right resize
      grip on the card. *First build of the AI-copilot spec.*
- [x] **Tests** — engine export-endpoint (scope/pdf/pptx/guide) + assistant
      (facts/parse/catalog/validation/red-team/tiers) + pptx-deck; web assistant-patch +
      route + dialog. Both suites green (web **462**).
- [x] **Deploy prerequisites (owner):** done via the deployed engine image —
      `python-pptx` + `openai` are baked into the image and `OPENAI_API_KEY` /
      `ANTHROPIC_API_KEY` are set from Secret Manager on the Cloud Run service (staging),
      so the PPT export + Assistant can run live. *(Still to confirm live: a real PPT
      export + an Assistant answer.)*

---

## 27 Oct — Growth-rows + workbench rebuild + dashboard (core `session_2026_10_27_A` · web `dashboard_2026_10_27`)

- [x] **Detailed ratios / ratio catalog** — single-source ratio catalog module +
      per-family ratio sheets + a **Detailed ratios** tab (Ratios → Key ratios); D-nav +
      i18n (en/fr/uk/it). *(extends #14)*
- [x] **Growth-rows switchboard** — per-line **±pp** block with per-item appraisal
      **re-chaining from `gr`** (drag-safe), i18n across all languages, parametrized
      fidelity + structure tests.
- [x] **Workbench rebuild** — house grid (years from **D**), banner/TOC via
      `write_sheet_index`, **exact per-item growth** (`gr` rate + pp) **plus level**,
      detail tables in the TOC (collapsed by default), recalc-verified for
      tie/level/growth; snapshots/goldens regenerated, full sweep green, render-checked.
- [x] **Dashboard (web)** — compact switchboard with **level vectors moved to a hidden
      engine block**, a **KPI band + context-aware status badge**, and a **live net-CF
      chart** (house style) + a base net-CF row. Fidelity/gating/snapshot tests green.
- [x] **Unit Economics** (CAC/LTV/ARPU) — **removed from launch scope**: engine+web
      clean-delete, logic kept as a note.

---

## 26 Oct — Sensitivity + ratios + entitlements (core `session_2026_10_26`)

- [ ] **Sensitivity Excel sheet** ("Sens" / `sh_Sens`) — **under construction.** A
      one-way **NPV tornado** (diverging floating bars) + a **switching-values
      (break-even)** table + a live chart-data table, under a house banner/TOC index.
      Base NPV links live to IA_B; shock figures are a snapshot. Core built; iterating
      on presentation. *(advances #15/#16; new Risk/Excel deliverable)*
- [x] **Entitlements v6** — **sensitivity moved to Plan (tier_1)**; Monte Carlo stays
      Bankable (tier_2). Shared contract + engine gate + web UI gate flipped; sensitivity
      is now the 3rd Excel-gating key (tier-matrix regenerated).
- [x] **Per-family ratio sheets** + single-source **ratio catalog** module + a
      **Detailed ratios** tab (Ratios → Key ratios); D-nav buttons; i18n (en/fr/uk/it). *(extends #14)*
- [x] **Feature × tier** comparison table (generator + `docs/tier-matrix.md`).
- [x] **Email infrastructure** for startuplan.ai — receive + send + auth working
      (Cloudflare Email Routing + Resend + Supabase SMTP + Gmail send-as). See `EMAIL.md`.
- [x] **Dashboard nav** — sensitivity surfaced at Plan; contract-driven tier-lock cues
      from one source of truth; section reorder; redundant middle sub-view rows removed.
- [ ] **Next (queued for tomorrow):** build the **Sens Check** live what-if sheet —
      parallel pre-tax appraisal, pristine base, `v.Sens_*` multipliers; spec in the
      build-brief PDF (engine-fidelity clause §8).

---

## 15 Oct — session · launch infra (web `dashboard_2026_10_16` · pushed, pending merge)

The three launch-blockers from the timeline — **payments**, **security**,
**log-in-with-Google** — all landed in code this session. Stripe and Google
await only the owner's external account setup; see
`StartUPlan_Web/docs/SETUP_payments_auth_security.md`.

- [x] **Stripe test-mode checkout → entitlements** — `api/checkout` (hosted
      session, buyer id from the verified session) + `api/stripe-webhook` (the
      only writer of paid `tier_grants`: grant on paid checkout, renew/revoke on
      subscription events; signature-verified, idempotent). Catalog-derived
      price→tier map (one `STRIPE_PRICE_<PLAN>` env var each). The upgrade modal's
      Buy button now starts real checkout outside internal trial mode. Runs fully
      in **test mode** (`sk_test_…`, test cards) — no legal entity, no real money.
      *Owner to do:* create the Stripe account + 3 products/prices + webhook
      secret (steps in the setup doc).
- [x] **Security — RLS drift guard** — a static test
      (`supabase/migrations/rls-coverage.test.ts`) that fails the build if any
      `public` table ships without RLS, if a `user_id` table has a
      non-owner-scoped policy, or if any policy is unconditionally permissive.
      Passes on the current schema; guards every future migration.
- [x] **Google OAuth** — the easier provider; the code was already complete
      (buttons, `signInWithOAuth`, `/auth/callback`). No code change — documented
      the Supabase + Google-Cloud config. *Owner to do:* create the Google OAuth
      client and paste it into Supabase → Providers → Google.
- [ ] **Apple (iCloud) OAuth** — deferred: needs the paid Apple Developer
      account ($99/yr), a Service ID, a `.p8` key and domain verification. Hide
      the button with `NEXT_PUBLIC_OAUTH_APPLE=false` until then.
- [x] +22 tests (checkout 8, webhook 10, RLS 4); full web suite **389 green**;
      `tsc` clean.

---

## 15 Oct — session (merged to main · core `session_2026_10_15` → main, web `dashboard_2026_10_15` → main)

**Excel / engine**
- [x] **Equity IRR & MOIC** now computed (`ratios.py`) — shareholder cash flow
      (capital in, dividends out, book-equity exit); mirrored in the KPI sheet as
      live formulas. They were the last engine-`None` valuation ratios. *(extends #14)*
- [x] **Magnitude-adaptive number formats** — one SSOT rule (`adaptive_decimals`):
      a vector keeps 2 dp while small, drops to whole from 1000 up, decided per
      vector from the engine-projected peak. Applied to the Revenue / Opex / Staff /
      COGS / Capex driver matrices + grand totals. *(part of #15)*
- [x] **Decade-start layout rule** across every series sheet incl. IS / BS / CF —
      the first table opens on a clean decade row after the index (one SSOT). *(part of #15)*
- [x] KPI sheet: whole-plan scalars (NPV / IRR / CAGR / EV …) moved to the **first**
      (visible) column, not hidden in the last. *(part of #15)*

**Web UI**
- [x] **Unit Economics section** — CAC / churn / gross-margin-per-customer + a
      manual per-year active-customers grid … *(new; served #5)* — **⚠ later REMOVED
      (26 Oct): cut from launch scope; clean-delete across engine + web, logic kept as a note.**
- [x] **Magnitude-adaptive decimals** in the input/output grids + the output
      matrices (`ProjectionTable`, full scale); **section descriptions → a
      circled-i hover tooltip** (no longer a line under the title). *(part of #5)*
- [x] ~~*follow-up:* gate the Unit Economics section to subscription industries~~ —
      **moot: Unit Economics REMOVED from launch scope (26 Oct).**

---

## ✅ Done (merged to main)

### Excel / engine
- [x] **#9 / #10** Single-scenario Excel export — one chosen case, full model
      (incl. depreciation + financial statements), **no up/down**, titled by the
      case number
- [x] Scenario **single source of truth** — levers flow UI → engine → Excel
      (no client-side calc; the Excel matches the screen)
- [x] IA scenario sheets (IA_B / IA_D / IA_U) + per-scenario depreciation +
      residual-value fix

### Monte Carlo (beyond the original list)
- [x] MC **config persisted** with the project (fresh each run; trials never stored)
- [x] **Latin Hypercube** sampling — second "Run" button
- [x] **Download a selected MC case** as a single-scenario Excel
- [x] **Prudent default shapes** — revenue skews to decrease, costs skew to increase

### Web UI (8 Oct — this session)
- [x] **#2** Left-menu split into **Scenarios modelling** + **Risk assessment**
      groups (Risk assessment is its own section; one source of truth)
- [x] **#3** **Sub-section buttons** / sub-navigation — one `SECTION_SUBVIEWS`
      config drives both the sidebar accordion and each section's in-section nav
- [x] **#4** **Monte Carlo** subdivided — slim run bar, charts on top, a separate
      **MC Cases** inspector; a built run persists for the session
- [x] **FS Projections** subdivided (Income / Balance / Cash flow / Ratios)
- [x] **Floating bottom nav** reworked (predictable toggle + hover-to-scroll arrows)
- [x] **Pricing board**: feature list now **derived from the entitlement contract**;
      upgrade pricing generalised (skip-tier upgrades credit what you paid)
- [x] **Working Capital** + **Tax & Dividends** gated behind the FS entitlement
      (reuse `financial_statements`; not added to the pricing board)
- [x] Fixes: `/api/scenario-defaults` 401 (missing auth token); one shared
      `authHeaders` helper (DRY)

---

## ← THIS SPRINT — the UI (web)
- [ ] **#1** Company **logo upload** (upper tier, gated) — UI
- [x] **#5** **UI review** pass *(wk 1)* — incl. **mobile-usable landing / auth /
      pricing** — **done ✓** (delivered via the phone + iPad device views and the web
      review/improvements pass; full i18n convergence across all four locales)

## Excel — remaining (engine)
*Schedule: **#6 this week (wk 1)**, then the **Excel presentation workstream
#14–#16 next week (wk 2 · 12–16 Oct)**.*
- [x] **#6** Finalise-pass on the **Input page** + **Growth-rates** worksheet
      (verify vs checklist — both heavily reworked in the scenario work) · *wk 1* —
      **done ✓**: 18/18 live-build checklist checks pass (reference integrity,
      clamp parity `=MAX(-0.95,MIN(5.0, base + Inputs!lever))`, completeness,
      free⊆premium subset, presentation) + 180 targeted tests green
      (inputs / gr / scenario / numeric + UI↔Excel parity). No defects found;
      aesthetic polish rolls into #15. Premium sample workbook shared for the
      visual check.
- [x] **#14** Excel **charts** — **done ✓** (14 Oct, `session_2026_10_14`):
      an 8-chart live **Summary dashboard**, all native + recalculating from a
      live chart-data block (no client-side calc) — revenue/EBITDA/net income,
      EBITDA & net margin, operating-cost composition, cash flow & break-even
      (live dynamic break-even marker), cash balance, capex, NPV & IRR by
      scenario. Also the **KPI sheet rebuilt as the full ratios board** (every
      engine ratio from `build_ratios` as a live Excel formula; CAPM / unit-
      economics inputs exposed). Parity + gating + golden fixtures; full suite
      green (1508). · *wk 2*
- [ ] **#15** Excel **design pass** — visual polish & consistency across every
      sheet (typography, colour/theme, spacing, borders, print layout) · *wk 2* —
      **in progress**: chart house-style + the per-sheet top nav band / autofit
      landed with #14/#16; the full cross-sheet polish pass remains.
- [ ] **#16** Excel **navigation dashboard** — a landing sheet with headline
      KPIs + jump-links to every sheet (one entry point into the model) · *wk 2* —
      **in progress**: the KPI/Summary landing + the per-sheet "⬅ Go to dashboard"
      nav band are in; the jump-links-to-every-sheet index is the remainder.
- [ ] **#7 / #8** **NPV of options** + **comparison of options** — ⚠️ *confirm scope:*
      the three scenarios (already compared in the IA sheets), or **alternative
      project plans** compared side-by-side?
- [ ] **#1** Embed company **logo** in the Excel export (upper tier, gated) — engine
- [x] **#9** Verify the **dashboard** view when only one scenario is active —
      done (web `dashboard_2026_10_09`, `995dd89`): the comparison table now
      degrades to a single column when only Base is computed; fan chart / switch
      / MC already handled it. No real path mis-rendered; this hardened the one
      latent gap.

---

## 9 Oct — Excel builder review follow-ups (engine)
From the code-quality review of `core/exports/excel` (verdict **B+**; see the PDF
`StartUPlan_Excel_Builder_Review.pdf`). Work landed on `session_2026_10_09`.

### Done ✓ (9 Oct · `session_2026_10_09`)
- [x] **(bug)** Sanitize loan names written raw in `loans_sheet.py` — formula-injection
      parity with every other writer — `e95dda8`
- [x] **(bug)** Localized per-loan "→ View" jump-links — use `ws.title`, not a hardcoded
      `#Loans!` (dangled in FR/UK builds) — `e95dda8`
- [x] **(SSOT)** Collapse the duplicate frequency map into the engine's single
      `PERIODS_PER_YEAR` — `e95dda8`
- [x] Blank the fixed-rate **"Variable Rate / Ref"** placeholder (was a stray `-`,
      the only leading-`-` text cell in the workbook) — `4df6c1a`
- [x] **Income-statement finance-cost green triangle** — root-caused and cleared:
      single consolidated **Driving Factors** row (`b94df72`) + `<ignoredErrors>`
      suppression for the residual "inconsistent formula" flag (`9c2c739`).
      Verified in a fresh export — links preserved, values unchanged, 155 tests green.
- [x] **Stable "Loan ID" cell** — show the positional label (`L1`, `L2`, …) instead
      of the engine's internal uuid, which regenerated each export because the web
      client sends no loan id (it was the *only* diff between two identical exports) —
      `4ef7b24`. Display-only; results unchanged. Two exports of one plan are now
      byte-identical.

### Remaining (quality hardening — not launch blockers)
- [x] **(DRY)** Shared `write_scenario_label` helper (replaced the copy-pasted
      label block in 7 writers) + `ExcelBuilderSME.series_scenario_total_row`
      single source (driving-factors / working-capital / cashflow delegate) —
      `b646bf3`; proven byte-identical output
- [x] **(SSOT/theme)** `declarative_builder` scenario banner now derives its
      columns + labels from `scenario_layout`; `size=12` hoisted into
      `ExcelStyleConfig.scenario_label_font_size` — `b646bf3`
  - [ ] *follow-up (optional):* hoist the remaining scattered per-sheet hex fills
        into the theme, and the leftover hardcoded `(2,10,18)` lever columns in
        `declarative_builder` — larger, lower value, higher churn
- [x] **(cleanup)** Decompose the ~450-line `create_loans_sheet` → `_write_loan_summary_block`
      + `_write_loan_blocks` (orchestrator now ~249 lines); drop dead
      `LayoutRegistry.create_parameter_named_ranges` — `92d9e9b`; byte-identical output.
      *Kept* `strict_declarative`: not dead (8+ tests + a dedicated contract test rely on
      it as a backward-compat shim).

---

## Later / backlog
- [ ] **Excel — "Credit Stress Test" worksheet** · **After deploy** (Excel credit-depth batch).
      The web Credit Risk Stress Test has no Excel counterpart today (no covenant evaluation
      anywhere in `core/exports/excel/`; DSCR exists only as a KPIs "Coverage" ratio row).
      Add a new `sheet_writers/credit_stress_sheet.py` that mirrors the web tab in the `.xlsx`:
      covenant thresholds + **per-year covenant-values heatmap** (conditional-formatted vs each
      threshold) · **DSCR (bank) vs floor** · **break-even per driver** · the **Headroom**
      driver×year reverse-stress matrix. Reads the engine's existing `credit_risk` / `break_even`
      / `headroom` DTO blocks — **no engine change**. Register it in `worksheet_composers.py` /
      `worksheet_groups.py`; add it to the sheet index + nav. Build together with the other
      Excel-backed calcs (4th severe-stress · two-way DSCR matrix · LTV/DSRA) since they share
      the builder. Gated like the web view (`dscr_covenant`, tier_2).
- [x] **G12 — "My Downloads" (export history + re-download)** · **BUILT — ships INERT behind
      `DOWNLOADS_ENABLED` (capture + API) + `NEXT_PUBLIC_DOWNLOADS_UI` (UI); web `dashboard_2026_12_04`.**
      A per-user / per-project list of every generated document (Excel model · bankable plan ·
      pitch deck · how-to guide), each row: format · scenario scope · language · timestamp ·
      **token/€ cost** · **Re-download**. **Decision reversed → store the FILE, not the recipe:**
      capture the produced bytes into the private `exports` bucket + one `export_history` manifest
      row; re-download mints a 60s signed URL to the exact bytes — **no engine re-run, decoupled
      from G11** (recipe+regenerate becomes a future optimisation once the schema freezes). Dedup
      on (user, content_hash); per-tier retention prunes the oldest blob (row kept → pruned = a
      clean "re-export" CTA, never a dead link). Capture is **fail-open** (never breaks a download).
      Surfaces the per-export cost → the **receipt ledger for the AI wallet (G10)** (ST·€, or
      "Included" until metering is live). Tests: capture / dedup / prune + both API routes + RLS;
      full suite green. **Go-live:** apply the `export_history` migration + flip the two switches
      (UI flag is build-time → add to `cloudbuild.yaml`) — see DEPLOY_STATE.md. Tail: GDPR blob
      purge + single-case (`McCasesSection`) project_id threading. Name chosen: **My Downloads**.
- [ ] **Headroom — interest-rate lever** (reverse-stress fast-follow · **postponed → after deploy**).
      Adds a 6th driver row to the Headroom fragility matrix: how many **basis points** the
      debt rate can rise before each covenant year breaches. No rate lever exists today —
      the rate lives in `LoanItem.annual_interest_rate` (`core/schema.py`). Build: a new
      **additive** `ScenarioLevers.funding_rate` (bps) applied in `apply_scenario` across every
      loan's all-in rate; a bps sweep in `_DRIVERS` (sign +1); a `"bps"` `driver.unit` carried
      through the DTO so `cellLabel`/`fmtTol` render `+150bps` for that row (the other five stay
      `%`); web + phone cell formatters; tests + snapshots. All-equity plans → the row reads
      resilient (no debt to stress). *Headroom per-year matrix itself shipped ✓ (3 Dec).*
- [ ] Excel **Risk Assessment page** — static MC/sensitivity charts, fed by the
      UI's already-computed result (ties into #2)
- [ ] **"Save this case"** — persist a chosen MC case's levers as a scenario
- [ ] **"Pin this run"** — optional fixed seed for a frozen report copy
- [x] **Export builder dialog** — **done ✓** (the 28 Oct **Export Center**): "Export
      model" dialog with format **Excel** (+ scenario scope) · **PDF** · **PPT** ·
      how-to-read guide; engine exporters + web dialog + `/api/export` + tests.
      *Remaining (backlog):* per-section include/exclude manifest + single-table extraction.
- [ ] **#11** Explore other options for a project
- [x] **#12 / #13** PDF — business plan + how-to-read guide — **built ✓** via the Export
      Center (reportlab; optional AI narrative polish). *Remaining:* live-verify once the
      engine is deployed + final design polish. ⚠ *review note:* the PDF/PPT export runs a
      synchronous ~40s AI polish on the request path by default — turn it off on the
      export path (see the pre-deploy review, "Important").
- [ ] Logo in the PDF (rolls in with #12/#13)
- [ ] Italian (IT) export translation (currently falls back to EN)
- [ ] **Model Versioning** (user-facing feature — save / name / compare versions of a
      business model) — **no engine + no store** backing today. Options: (a) ship the UI
      behind its tier lock; (b) **defer** (recommended — don't advertise a paid feature
      that doesn't render yet); (c) a `localStorage` stopgap (single-device, not real
      history — avoid on a paid tier). A real build sits on the store **plus** the
      schema-version migration path below. **Not a launch item.** *(internal task #10)*
- [ ] **Plan schema-version migration path** (plumbing · **pre-public**, not a beta
      blocker — specced in Launch Readiness + Launch Timeline). Today
      `project_inputs.schema_version` is stamped `=1` but never read back, and `PlanInput`
      is `extra="forbid"`. Build: one `CURRENT_SCHEMA_VERSION`, a migrator registry
      (`v(n→n+1)`, pure/additive), version-aware load (read `schema_version` → migrate →
      deserialize) + save (stamp `CURRENT`), and a per-version fixtures test — so engine
      schema changes never orphan a saved plan. **Required before real users store plans.**
      *(internal task #11)*
- [ ] **[deploy] Recompile the engine lockfile in CI before building the image.**
      Phase-0 cleanup dropped the unused `plotly` from `startuplan-core/requirements.in`
      and hand-removed the `plotly`/`narwhals` blocks from `requirements.txt` (pip-tools
      wasn't installable in the cloud sandbox). The lock is correct + installable, but run
      `pip-compile --generate-hashes --output-file=requirements.txt requirements.in` in CI
      (where pip-tools works) to guarantee no other plotly-only transitive orphan lingers.
      Note also left at the top of `requirements.in`.
- [ ] **Google Workspace migration** (Business Starter ~$7/user·mo) — real
      `@startuplan.ai` mailboxes + free Groups for role addresses; repoint apex
      **MX Cloudflare → Google** (Resend sending unaffected); then retire
      Cloudflare Email Routing + the Gmail "Send mail as" aliases. **Not a launch
      blocker.** Decided 26 Oct — see `EMAIL.md`.
- [ ] **At the Streamlit → Next.js cutover: wire the ops-watcher helpers.** The
      watcher is the Cloud Run job in `startuplan-ops`; do this while already in
      GCP for the deploy (needs Secret Manager + a static egress IP for the
      Namecheap whitelist). (1) Drop in `ops/namecheap_expiry.py` + replace the
      `.ai` RDAP branch with `check_domain_expiry()` → turns the domain line green
      with the real registrar expiry (2029-08-05). (2) Use
      `ops/mission_control_status.build_status_doc(http, tls, domain)` to write the
      full `status/site` doc each run (fresh `checked_at`) so the Live-status card
      self-refreshes instead of freezing. Then flip Mission Control's **"Live site
      — Streamlit"** card → Next.js and start the Streamlit retirement (closes
      SEC-2). Helpers + wiring steps are in `ops/README.md`. **Not a launch
      blocker.**

> Reminders:
> - **No financial calculations on the client side** — the UI reads numbers from
>   the engine DTO only.
> - **#7 / #8** are **Excel** deliverables (engine), not the web UI.
