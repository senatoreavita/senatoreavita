# Reconciled Build Plan — refreshed status

StartUPlan · bankable plan × assistant × multilingual. Re-verified against live code
**2026-12-03** (every item checked in the repos, not a prior snapshot). Engine
`startuplan-core@main` (`6d71ad2`) · web `StartUPlan_Web@main` (`49f350e`). Legend:
✓ DONE · ◻ TO DO (required, pre-launch) · ⏳ AFTER DEPLOY. "Done" shows the commit that closed it.

**Deployed & verified live (Furniture plan):** engine `startuplan-engine` (`6d71ad2`)
and web `startuplan-web` (`49f350e`) are both live. The six engine commits the
2026-12-02 snapshot listed as "pending the next deploy" are now deployed, plus
break-even and headroom. The full Credit Risk Stress Test — Break-even, Covenants
values-by-year heatmap, and the Headroom per-year fragility matrix — renders live. The
**founder-intake (G1)** chain is live too: UI + engine deployed and the prod
`project_inputs.founder_inputs` column verified present (2026-12-04).

## A. Newly fulfilled since the 2026-11-27 snapshot

| Item | Status | Done | Commit | What it changed |
|---|:--:|---|---|---|
| **Founder intake (G1) — live end-to-end** | ✓ DONE | 2026-12-04 | `8d1bdd6` / `34ff28b`,`744a6cd` | The bankable PDF's founder-written sections (Company · Project · Operations · Management · Security · ESG [+ Market · Competition on Bankable]) are now collected, stored and rendered. Web intake UI + persistence and the engine's founder-section rendering are deployed; the `project_inputs.founder_inputs` prod column was **verified present (2026-12-04)**. Un-drops the narrative sections → the PDF is a real lender document. (Remaining: a go-live smoke test.) |
| **Headroom — reverse-stress fragility matrix** | ✓ DONE | 2026-12-03 | `6d71ad2` / `49f350e` | The Credit Risk → Headroom sub-tab is a **driver × year** heatmap: for each driver (revenue ↓, costs/capex ↑) and each covenant year, the adverse move before that year breaches, banded red→amber→green (`0%` = already breached, `✓` = beyond range), with a "Binds" column. Engine solves it with one shock sweep per driver (~45 computes). Web + tablet + phone, one design source. |
| **Web break-even — interactive dashboard sub-tab** | ✓ DONE | 2026-12-03 | `3497b7e`,`b69dd75` / web | The 2026-12-02 "next actionable" gap, now live: headline tiles, a chart on the shared chart chrome (proper year axis), a per-year margin panel with year chips, the per-product contribution table drilled by year, and click-the-chart → amounts pop-up (with Done). Web + tablet + phone. |
| **Covenants — values-by-year heatmap** | ✓ DONE | 2026-12-03 | `0db3d47` → `01b8de7` | The covenant scorecard is a per-year heatmap: every covenant across the horizon, each cell coloured vs its own threshold (pass/tight/breach), selectable rows drive the coverage chart. Layout: chart → table → threshold cards at the bottom. Web + phone. |
| **Engine + web deploy** | ✓ DONE | 2026-12-03 | `6d71ad2` / `49f350e` | Engine redeployed so the dashboard reads the new `break_even` + `headroom` DTO shapes; web redeployed with the three sub-tabs. Verified live. |
| **Assumptions Book / Glossary (G2/G3)** | ✓ DONE | 2026-12-02 | `55010ed` | A new annex: every modelling input as one sourced, grouped table (timeline, revenue drivers, costs, staff, capex, funding, working capital, covenants) + a plain-language glossary of the finance terms. |
| **§12 Risk register (table)** | ✓ DONE | 2026-12-02 | `2e82c4f` | A rated register where each row's severity and evidence come from the model's own signals (covenants, margin of safety, concentration, sensitivity, downside, Monte Carlo); severity uses the plan's own pass/tight/breach bands. Qualitative risks flagged, no invented figures. |
| **Per-driver break-even** | ✓ DONE | 2026-12-02 | `9e07553` | Operating (cash/EBITDA) break-even computed in the engine (`build_break_even`): break-even revenue, margin of safety, per-product contribution. PDF annex + grounded facts. One source of truth the web can reuse. |
| **Hybrid AI narration** | ✓ DONE | 2026-12-02 | `1f05b63` | The risk register's wording and the break-even prose are improved by AI behind the `use_ai` flag, with a number guard (figures can't drift) and a deterministic fallback. Numbers stay engine-owned; AI only phrases. |
| **Full-detail export fix** | ✓ DONE | 2026-12-02 | `bf0e667` | PDF/PPTX now compute at full detail. Before, the per-product series was omitted, so the Revenue-projections annex and the "contribution by product" table were silently dropped from every exported PDF. |
| **Horizon-safe tables · readable growth · currency once** | ✓ DONE | 2026-12-02 | `7b262ac`,`f9b1697` | Long-horizon tables no longer overprint (years run down the page). Growth schedules collapse to ranges ("2026: −1%, 2027–2045: 1%"). The € is stated once per table, not per cell. Trailing/leading all-zero rows trimmed; a counts table no longer reads "€ thousands". |
| **Terminal-value reconciliation** | ✓ DONE | 2026-12-02 | `dc8a56d`,`aa26ce9` | A replaced asset read "15 of 15 years used, 0% residual, yet €886,667." The engine now exposes the reconciling residual (value + cost) and years used; the annex only displays it. Every row satisfies residual ⅝ × cost = terminal value. |
| **Internal-consistency check-up + export guard** | ✓ DONE | 2026-12-02 | `aa26ce9`,`907d094` | A battery of invariants (balance sheet balances, income cascade, break-even, DSCR, terminal value, loans, cap table, risk register) run over a matrix of plan shapes, plus a fail-open runtime guard on the export that logs any inconsistency. The automated check the terminal-value bug slipped past. |

## B. Full status matrix (verified)

| Area / requirement | Status | Done | Commit | Plain words |
|---|:--:|---|---|---|
| CFADS waterfall table (§5.2) | ✓ DONE | 2026-11-27 | `0275141` | The "Debt Service Capacity" section shows the EBITDA→CFADS bridge as a waterfall chart and a reconciliation table for the binding year. |
| §12 Risk register (table) | ✓ DONE | 2026-12-02 | `2e82c4f` | Was prose only. Now a rated risk→severity→evidence→mitigation table, engine-derived. |
| Assumptions Book / Glossary | ✓ DONE | 2026-12-02 | `55010ed` | One sourced table of every assumption + a glossary. |
| Break-even per driver (engine) | ✓ DONE | 2026-12-02 | `9e07553` | Was one switching-value line. Now a full break-even annex + per-product contribution. |
| Full-detail export (per-product in PDF) | ✓ DONE | 2026-12-02 | `bf0e667` | The Revenue annex + per-product tables now appear in the exported PDF (were dropped by a detail-level default). |
| Terminal-value rows reconcile | ✓ DONE | 2026-12-02 | `dc8a56d` | Residual ⅝ × cost now equals the terminal value; replacement assets marked. |
| Consistency check-up + runtime guard | ✓ DONE | 2026-12-02 | `0104b73` | Automated checks that the engine's blocks tie together; fail-open guard on every export. |
| **Web break-even (dashboard section)** | ✓ DONE | 2026-12-03 | `3497b7e` / web | Break-even is now live as an interactive dashboard sub-tab (engine render-DTO + web UI), not just in the PDF. Was the "next actionable" gap. |
| **Covenants values-by-year heatmap** | ✓ DONE | 2026-12-03 | `0db3d47` | The covenant scorecard is a per-year heatmap; selectable rows drive the coverage chart. |
| **Headroom reverse-stress matrix** | ✓ DONE | 2026-12-03 | `49f350e` | Driver × year fragility heatmap (how far each driver can move before each year breaches). Web + tablet + phone. |
| Headroom — interest-rate lever | ⏳ AFTER DEPLOY | — | – | A 6th funding-rate row (bps the debt rate can rise before each year breaches). Needs a new additive `funding_rate` lever on `apply_scenario` + a `"bps"` driver unit through the DTO + web/phone formatters + tests. Build notes in `SPRINT.md`. |
| 4th "Severe stress" scenario | ⏳ AFTER DEPLOY | — | – | Base/up/down only; the harsher stress case isn't built. Needs Excel too. |
| Two-way DSCR matrix (price × volume) | ⏳ AFTER DEPLOY | — | – | No grid of debt coverage across price and volume. Needs Excel too. |
| LTV / DSRA computation | ⏳ AFTER DEPLOY | — | – | LTV is a founder free-text collateral field; no engine-computed LTV, DSRA absent. |
| Excel — Credit Stress Test worksheet | ⏳ AFTER DEPLOY | — | – | The web Credit Risk Stress Test has **no Excel counterpart** (grep "covenant" across the Excel builder = nothing). Add a new sheet writer that mirrors it in the `.xlsx`: covenant thresholds + per-year values heatmap · DSCR (bank) vs floor · break-even-per-driver · the **Headroom** reverse-stress matrix. Consumes the engine's existing `credit_risk` / `break_even` / `headroom` blocks (**no engine change**). Build with the Excel-backed calcs above (4th severe-stress · two-way DSCR matrix · LTV/DSRA) — same builder. |
| G4 — extra 5 charts (EBITDA bridge · spider · debt profile · heatmap · cash-trough) | ◻ TO DO | — | – | Only the core charts are built; the five fancier charts aren't. |
| G6 — Multilingual ({{LANGUAGE}}) | ◻ TO DO | — | – | Partial today: language threads through export + titles; AI narration can localize the register/break-even. The whole PDF is still English by default — a one-line switch to localize document-wide remains. |
| G8 — Inline "plain words" callouts beside charts | ◻ TO DO | — | – | Partial today: the how-to-read guide PDF exists; inline callout boxes beside charts don't. |
| G10 — AI wallet / enforcement / top-up (Phase 2) | ◻ TO DO | — | – | No token balance, spending limit or way to buy more. |
| G11 — Plan schema-version migration path | ◻ TO DO | — | – | Plans are stamped but never read back / migrated; a future engine change could orphan saved plans. Pre-public. |
| G12 — My Downloads (export history + token-cost ledger) | ◻ TO DO | — | – | A per-user / per-project list of every generated document (Excel model · bankable plan · investor plan · PPT · how-to-read), each with format, scenario scope, language, timestamp and **token/€ cost**, plus **Re-download**. Stored compactly as a manifest (pinned plan snapshot + cached AI narrative), regenerated on demand — a faithful re-download costs **no new tokens**; a re-export with changed data may. Receipt ledger for the AI wallet (G10); relies on snapshot pinning (G11). |
| G5 — Phase-3 cited market research (§4/§5) | ⏳ AFTER DEPLOY | — | – | Opt-in upper tier; founder intake (done) was the prerequisite. |

**Critical path:** G1 ✓ → G2/G3: the **PDF-render half and the Credit Risk dashboard
are now complete and live** — CFADS waterfall ✓, risk register ✓, assumptions book ✓,
per-driver break-even ✓, and on the web the break-even sub-tab ✓, covenants heatmap ✓
and headroom fragility matrix ✓, all deployed and verified. On top of that this cycle:
the full-detail export bug was fixed, long-horizon tables were made overprint-proof,
terminal-value rows now reconcile, and an internal-consistency check-up + export guard
was added. **G1 founder-intake is live end-to-end** (UI + engine deployed; the `founder_inputs` prod
column verified 2026-12-04) — the keystone is behind us; only a go-live smoke test remains.
**Still to do (required, pre-launch):** G4 extra charts · G6 multilingual · G8 inline
callouts · G10 AI wallet (Phase 2) · G11 schema-migration path · G12 My Downloads (export
history + token-cost ledger). **Parked until after deploy:** the
Headroom interest-rate lever · the Excel credit-depth batch (the **Credit Stress Test
worksheet** + LTV/DSRA · 4th severe-stress · two-way DSCR matrix, same builder) · G5
Phase-3 market research.
