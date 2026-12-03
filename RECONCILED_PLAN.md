# Reconciled Build Plan — refreshed status

**StartUPlan · bankable plan × assistant × multilingual.** Re-verified against live
code **2026-12-03** (checked in the repos, not a prior snapshot). Engine
`startuplan-core@main` (`6d71ad2`) · web `StartUPlan_Web@main` (`49f350e`).
Legend: ✅ **DONE** · ◑ **PARTIAL** · ⏸ **POSTPONED → after deploy**.

**Deployed & verified live (Furniture plan):** engine `startuplan-engine` and web
`startuplan-web` both carry the full Credit Risk Stress Test — **Break-even**,
**Covenants values-by-year heatmap**, and the **Headroom per-year fragility
matrix** all render live. The six engine commits the 2026-12-02 snapshot listed as
"pending the next deploy" are now live, plus break-even and headroom.

---

## A. Shipped since the 2026-12-02 snapshot ✅

| Item | Status | Done | Commit (engine / web) | What it changed |
|---|:--:|---|---|---|
| **Headroom — reverse-stress fragility matrix** | ✅ DONE | 2026-12-03 | `6d71ad2` / `49f350e` | The Credit Risk → Headroom sub-tab is a **driver × year** heatmap: for each driver (revenue ↓, costs/capex ↑) and each covenant year, the adverse move before that year breaches, banded red→amber→green (`0%` = already breached, `✓` = beyond range), with a "Binds" column. Engine solves it with one shock sweep per driver (~45 computes). Web + tablet + phone, one design source. |
| **Break-even — interactive dashboard sub-tab** | ✅ DONE | 2026-12-03 | `b69dd75`,`3497b7e` / break-even commits | **Was the 2026-12-02 "next actionable" GAP.** Now live: headline tiles, a chart on the shared chart chrome (proper year axis), a per-year margin panel with year chips, the per-product contribution table drilled by year, and click-the-chart → amounts pop-up (with Done). Web + tablet + phone. |
| **Covenants — values-by-year heatmap** | ✅ DONE | 2026-12-03 | — / `0db3d47`→`01b8de7` | The covenant scorecard **is** a per-year heatmap: every covenant across the horizon, each cell coloured vs its own threshold (pass/tight/breach), selectable rows drive the coverage chart. Layout: chart → table → threshold cards at the bottom. Web + phone. |
| **Engine + web deploy** | ✅ DONE | 2026-12-03 | `6d71ad2` / `49f350e` | Engine redeployed so the dashboard reads the new `break_even` + `headroom` DTO shapes; web redeployed with the three sub-tabs. Verified live. |

---

## B. Carried forward — done in the 2026-12-02 snapshot (unchanged ✅)

All still ✅ and in main: **Assumptions Book / Glossary** (`55010ed`) · **§12 Risk
register table** (`2e82c4f`) · **Per-driver break-even in the engine** (`9e07553`)
· **Hybrid AI narration** behind `use_ai` (`1f05b63`) · **Full-detail export fix**
— Revenue annex + per-product tables back in the PDF (`bf0e667`) · **Horizon-safe /
readable-growth / currency-once tables** (`7b262ac`,`f9b1697`) · **Terminal-value
reconciliation** (`dc8a56d`,`aa26ce9`) · **Internal-consistency check-up + export
guard** (`aa26ce9`,`907d094`) · **CFADS waterfall table (§5.2)** (`0275141`).

---

## C. Postponed → after deploy ⏸

Nothing here blocks the launch deploy; each resumes once we're live.

| Item | Status | Note |
|---|:--:|---|
| **Headroom — interest-rate lever** | ⏸ POSTPONED | Fast-follow to today's matrix: a 6th **funding-rate** row (how many **bps** rates can rise before each year breaches). Needs a new additive `funding_rate` lever on `apply_scenario` (no rate lever exists today; the rate is `LoanItem.annual_interest_rate`) + a `"bps"` driver unit through the DTO + web/phone formatters + tests. Build notes in `SPRINT.md`. |
| **4th "Severe stress" scenario** | ⏸ POSTPONED | Base/up/down only today; the harsher case needs the engine **and** Excel. |
| **Two-way DSCR matrix (price × volume)** | ⏸ POSTPONED | No grid of debt coverage across price × volume yet; needs Excel too. |
| **LTV / DSRA computation** | ⏸ POSTPONED | LTV is a founder free-text collateral field; no engine-computed LTV, DSRA absent. |
| **G4 — extra 5 charts** (EBITDA bridge · spider · debt profile · heatmap · cash-trough) | ⏸ POSTPONED | Only the core charts are built. |
| **G6 — Multilingual (whole-document)** | ◑ PARTIAL → after deploy | AI narration + titles + break-even can localize; the PDF is still English by default — a one-line switch to localize document-wide remains. |
| **G8 — Inline "plain words" callouts beside charts** | ◑ PARTIAL → after deploy | The how-to-read guide PDF exists; inline callout boxes beside charts don't. |
| **G10 — AI wallet / enforcement / top-up (Phase 2)** | ⏸ POSTPONED | No token balance, spending limit or way to buy more. |
| **G11 — Plan schema-version migration path** | ⏸ POSTPONED (pre-public) | Plans are stamped but never read back / migrated; required before real users store plans. |
| **G5 — Phase-3 cited market research (§4/§5)** | ⏸ POSTPONED | Opt-in upper tier; founder intake (done) was the prerequisite. |

---

## D. Critical path / what's next

The **PDF-render half is complete** and the **Credit Risk dashboard is live**
(break-even · covenants heatmap · headroom matrix, all deployed and verified). The
one remaining launch-track item is **G1 — founder intake activation** (push
`founder_inputs` + the Supabase migration + wire the intake flow). Everything in
section **C** is deliberately parked until after that deploy.

**Critical path to launch:** deploy/activate G1 → (post-deploy) resume section C,
starting with the Headroom interest-rate lever and the G2/G3 bankable-depth items.
