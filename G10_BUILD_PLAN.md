# G10 — AI Token Wallet (Phase 2): Build Plan

**StartUPlan · 2026-12-03.** Execution plan for the AI wallet / enforcement / top-up.
Builds on **`AI_TOKEN_BILLING.md`** (Rev 2) — that spec's DDL (§3), RPCs (§4), edge
cases (§7) and rollout (§9/§11) stand; this document adds the three things it deferred:
**the token price / exchange rate (decided)**, **the wallet UI (faithful to the upgrade
modal)**, and **the Stripe linkage**, plus a tight execution checklist and test plan.

> **Status going in:** **Phase 1 is already built and live** — `core/ai/pricing.py`
> (real rates, both providers + cache), `core/ai/llm.py` wrapper, every AI call reports
> `usage`, `ai_usage_log` + `logAiUsage` persist COGS. So the measurement foundation
> and the Stripe/grants rails (`stripe-webhook`, `checkout`, `grants.server.ts`) exist.
> This is **enforcement + top-up only**, behind the `AI_METERING_ENABLED` kill-switch.

---

## 1. Pricing & the exchange rate (decided)

### 1.1 The unit: cost-weighted "tokens"
The wallet unit is **tokens (ST)**, but a token is **cost-weighted**, not a raw provider
token — exactly what the spec intends ("a dearer model simply debits more tokens",
§5a). This keeps **margin uniform across models**: a cheap `gpt-4o-mini` turn and an
expensive `gpt-4o` turn of the same raw size debit *different* ST, in proportion to what
they cost us. One formula, applied at settle:

```
billed_tokens (ST) = ceil( call.cost_usd / COGS_PEG_USD )
```

`call.cost_usd` already comes from the engine (`pricing.py`, exact per model incl.
cache). `COGS_PEG_USD` is the COGS value of **one ST** — the single pricing dial.

### 1.2 The constants (proposed; true-up from Phase-1 data before flip)
| Constant | Value | Rationale |
|---|---|---|
| `COGS_PEG_USD` | **$0.000005** ( = $5 / 1M ST of underlying cost) | A round mid-point of the live model blend — above `gpt-4o-mini` (~$0.33/1M), around Haiku's output-heavy cost (~$2.6/1M), well under `gpt-4o` (~$5.5/1M). |
| `MARKUP` | **4× COGS** | Covers Stripe fees (~2.9% + €0.25), VAT handling, refunded/failed calls, infra, support, margin. 3–5× is the AI-resale norm; 4× is defensible and round. |
| `FX_USD_EUR` | **0.92** (conservative peg, in config + `PRICES_VERIFIED`) | COGS is USD, Stripe charges EUR; the peg bakes in FX with headroom. |
| **Retail price** | **€20 per 1,000,000 ST** | = `4 × $5e-6 × 0.92 ≈ €18.4/1M`, rounded up to €20/1M for a clean, safe figure. |

### 1.3 Worked examples (so the numbers are real)
Using `COGS_PEG = $5e-6`, a call's ST = `cost_usd / 5e-6`:

| Action (model) | ~Tokens (in/out) | Our COGS | **Billed ST** | Retail @ €20/1M |
|---|---|---|---:|---:|
| Assistant turn (`gpt-4o-mini`) | 6k / 2k | $0.0021 | **~420** | €0.008 |
| Narrative polish (`gpt-4o-mini`) | 30k / 8k | $0.0093 | **~1,860** | €0.037 |
| Extract (`claude-haiku-4-5`) | 8k / 4k | $0.028 | **~5,600** | €0.11 |
| Assistant turn (`gpt-4o` "large") | 6k / 2k | $0.035 | **~7,000** | €0.14 |

A full plan build + a dozen AI actions ≈ **20k–60k ST ≈ €0.40–€1.20 retail** — tiny
against a €299–€699 plan. So **allowances are generous and top-ups are an overflow /
power-user lever**, not nickel-and-diming. That's the right posture for a premium
bankable product; the wallet's real jobs are abuse-prevention, power-user monetisation,
and the BYOK story — not clawing back COGS.

### 1.4 Included allowances per tier (proposed)
Granted on purchase, expire with the access window (the spec's rule):

| Plan | Price | Included ST | ≈ covers |
|---|---|---:|---|
| `draft` (free) | €0 | **50,000** (trial) | a couple of extracts / chats — a taste; no export |
| `plan` | €299 | **500,000** | a full plan build + many polishes + Q&A, with headroom |
| `bankable` | €699 | **1,500,000** | 3 projects' builds + heavy assistant use |
| `advisor` | €1,469/yr | **6,000,000 / yr** | advisor-volume use across clients |

### 1.5 Top-up packs (proposed; volume bonus baked in)
One-time Stripe purchases; **purchased ST valid 12 months**, consumed **after** allowance:

| Pack | ST | Price | €/1M | Bonus vs base |
|---|---:|---:|---:|---|
| Starter | 500,000 | **€10** | €20.0 | — |
| Standard ⭐ | 1,500,000 | **€25** | €16.7 | ~17% |
| Pro | 5,000,000 | **€75** | €15.0 | ~25% |

> **All numbers in 1.2/1.4/1.5 are the *starting* proposal.** The spec's discipline
> holds: ship Phase-1 metering (done), let **real COGS accrue**, then confirm
> `COGS_PEG`, allowances and pack sizes in **config** (`tiers.catalog.json`), never code,
> before flipping `AI_METERING_ENABLED`. The formula and the UI don't change when the
> numbers do. **Read the actual numbers with the calibration report
> `supabase/analytics/g10_pricing_calibration.sql`** (Supabase SQL editor, service role):
> blended `$/1M` → `COGS_PEG` (Q2) · per-action percentiles → reserve caps (Q4) ·
> per-user/project consumption → allowances (Q5) · pack & realised-margin economics (Q6).

### 1.6 Reserve cap per feature (the only non-obvious enforcement point)
The web can't see the engine's assembled prompt, so it **reserves a conservative ST
ceiling per feature** (worst-case `cost_usd / COGS_PEG`), then `settle_reservation`
refunds down to the true `actual`. Caps live in config next to the packs:

| Feature | Model | Reserve cap (ST) | Basis |
|---|---|---:|---|
| extract | haiku | 12,000 | worst-case long doc + 16k out |
| assistant (small) | gpt-4o-mini | 1,500 | input-cap + max_output |
| assistant (large) | gpt-4o | 12,000 | same size × gpt-4o rate |
| guided build/next | haiku | 4,000 | bounded prompt |
| narrative polish | gpt-4o-mini | 4,000 | per-section, looped |

---

## 2. Wallet UI — faithful to the upgrade modal

**Design source of truth = `src/components/tiers/UpgradeModal.tsx`.** Reuse its exact
system so the wallet reads as native:

- **Shell:** `auth-card glass modal-shell`, `bg-gradient-to-b from-emerald-950/60 to-black/60`, `framer-motion` enter/exit, `useModalA11y` focus-trap, `X`/`Check` lucide icons.
- **Type & tokens:** `font-serif font-bold` headings, `text-fg` / `text-fg-muted` / `text-fg-subtle`, `border-border bg-panel` cards, emerald accent (`emerald-400/500`), `btn-primary` / `btn-outline`.
- **Commerce machinery (reused verbatim):** `pricingView` for pack prices (dated-price / EU-Omnibus / recommended badge come free), `useVatCountry` + `grossFor` for the VAT preview line, the **terms-gate `ConfirmPlanDialog`** before any checkout, and `startCheckout` as the Stripe seam.

### Components
1. **Balance readout** — sidebar, beside `TierBadge.tsx`. Compact pill: a tiny doughnut (allowance used/remaining) + "N tokens", amber under the low-balance threshold; click → opens the Wallet modal. Backed by a new `useTokenBalance()` hook (reads `token_balance` RPC / read-own `token_grants`, 60s cache like `useUserTier`).
2. **AI-dialog pie** — `AssistantDrawer.tsx` footer (where `sessionCost` already renders): a small allowance doughnut + remaining + a **"Top up"** button (the drawer already has `onUpgrade`/`entitled`/`locked`). A one-line "~N tokens · balance M" mirror in `DescribeProjectDialog.tsx` and `ExportDialog.tsx` (pdf/pptx/guide only; xlsx is free).
3. **`TokenWalletModal.tsx`** — patterned on `UpgradeModal`: header "Token wallet"; a **balance summary card** (doughnut, remaining, allowance-vs-purchased split, both expiries); a **pack grid** of `PackCard`s (mirrors `PlanCard`: name, ST amount, price via `pricingView`, VAT note, "Buy" → terms-gate → checkout; ⭐ recommended = Standard); a link to **usage history**; the same error banner + `insufficient_tokens` entry state.
4. **Usage history** — `/account/usage` (or a Settings tab): paginated table over `ai_usage_log` (read-own RLS) — date · feature · model · in/out tokens · **ST charged**. Reuse table styling.
5. **i18n** — new `tokens` group in `messages/{en,fr,it,uk}.json` (balance, remaining, lowBalance, topUp, usageHistory, insufficient, perCall, packs, expiry…).

---

## 3. Stripe linkage

Reuses the existing rails end-to-end — **no new payment plumbing**, only a pack product
+ one webhook branch.

| Step | Where | What |
|---|---|---|
| **Products** | Stripe dashboard | 3 one-time **Prices** (EUR, mode `payment`) for Starter/Standard/Pro; **Stripe Tax on** (VAT, already wired). |
| **Env** | deploy config | `STRIPE_PRICE_PACK_STARTER` / `_STANDARD` / `_PRO` (mirrors `STRIPE_PRICE_<PLAN>`). |
| **Catalog** | `tiers.catalog.json` | add `tokenPacks: [{ id, tokens, priceEnv, priceSchedule }]` → packs inherit the dated-price / VAT / Omnibus machinery. Add `aiTokens: <n>` per plan. |
| **Checkout** | `/api/checkout/route.ts` | accept `{ packId }`; `priceIdForPack(packId)` → one-time `payment` session with `metadata { user_id, pack_id, tokens }` + Stripe Tax. Tier checkout path untouched. |
| **Webhook** | `/api/stripe-webhook/route.ts` | new branch in `checkout.session.completed`: `pack_id` present → `grantTokens(purchased, tokens, expiresAt = now + 12mo, ref = "stripe:"+event.id)`. **Idempotent** via `token_grants.source_ref` unique. Existing tier-grant branch unchanged. |
| **Allowance grant** | `grants.server.ts writeGrant` | after writing the tier grant: `grantTokens(allowance = plan.aiTokens, expiresAt = tier window, ref = "tier:"+source_sku)`. Idempotent. |

Security inherited: raw-body signature verify, idempotency on `event.id`, service-role-only writes, Stripe Tax for VAT.

---

## 4. Code plan (safe · efficient · professional)

Follows the spec's architecture (`AI_TOKEN_BILLING.md` §3–§6). Key guarantees:

- **All mutations via SECURITY DEFINER RPCs** (`grant_tokens` / `token_balance` /
  `reserve_tokens` / `settle_reservation` / `refund_reservation` /
  `sweep_stale_reservations`), service-role only; `token_grants`/`token_ledger`
  **read-own RLS**, `token_reservations` **server-only** (no policy).
- **Reserve → call → settle:** reserve the per-feature cap (§1.6); `-1` ⇒ **402
  `insufficient_tokens`** (nothing deducted); on engine error/refusal **`refund`** (no
  charge); **crash-sweep job** auto-refunds reservations open past TTL.
- **Billed_tokens = `ceil(cost_usd / COGS_PEG)`** at settle; logged on `ai_usage_log`.
- **Kill-switch `AI_METERING_ENABLED`** (default **off**) → Phase-1 behaviour (log only),
  so Phase 2 ships dark and flips on after staging validation.
- **Idempotency:** `source_ref` unique on grants; webhook keyed on `event.id`.
- **Privacy:** only token counts + model are stored, **never prompt/response text**.
- **Efficiency:** balance = one indexed `SUM` (partial index `remaining > 0`); reserve
  draws under `FOR UPDATE` in a single txn; client-side 60s balance cache.

### Execution checklist (Phase 2 — the spec's §11 steps 11–20)
1. **Supabase** — `token_grants` + `token_ledger` + `token_reservations` migrations; the six RPCs; RLS + add the 3 tables to `rls-coverage.test.ts`.
2. **`src/lib/tokenWallet.ts`** — `getBalance` / `reserveTokens` / `settle` / `refund` / `grantTokens` (thin RPC wrappers, service-role). Schedule `sweep_stale_reservations` (Cloud Run job / cron, every few min).
3. **Metered routes** (`extract`, `assistant`, `guided`, `guided-next`, `export`) — `ref = crypto.randomUUID()`; reserve cap → 402 on `-1`; settle `actual` from `usage.total_tokens`; refund on failure; `logAiUsage(..., billed_tokens)`. All behind the kill-switch.
4. **Allowance grant** in `writeGrant` on tier purchase.
5. **Top-up packs** — catalog `tokenPacks`; checkout pack branch; webhook pack grant.
6. **Config numbers** — `COGS_PEG`, `MARKUP`, `FX`, `aiTokens` per tier, `tokenPacks`, reserve caps, low-balance threshold — read from Phase-1 COGS via `supabase/analytics/g10_pricing_calibration.sql`.
7. **UI** — `useTokenBalance`; balance by `TierBadge`; pie + "Top up" in `AssistantDrawer`; pre-submit estimate; `TokenWalletModal`; usage history; `tokens` i18n ×4.
8. **Admin COGS page** (allowlist-gated) + cost-spike email alert.
9. **Tests → staging → flip `AI_METERING_ENABLED`.**

---

## 5. Tests (ship-gates)
- **RPCs (DB):** `reserve_tokens` all-or-nothing (insufficient = `-1`, no deduction); draw **order** (allowance/trial before purchased, earliest-expiry first); `settle_reservation` refunds to the **original** grants (expired allowance not resurrected); `refund_reservation` + `sweep_stale_reservations`; `grant_tokens` idempotent on repeated `source_ref`; expiry excluded from balance.
- **Routes:** 402 at balance 0; **no deduction** on engine error/refusal; export reads `X-AI-Usage`; kill-switch off ⇒ no reserve/settle.
- **Webhook:** pack `checkout.session.completed` → `grant_tokens(purchased, 12mo)`, idempotent on duplicate `event.id`.
- **Pricing math:** `billed_tokens = ceil(cost_usd / COGS_PEG)` across models incl. cache.
- **RLS coverage:** 3 new tables read-own / service-role-write-only.

---

## 6. Rollout & risk
- **Kill-switched + measured:** nothing touches a wallet until the metered routes run with `AI_METERING_ENABLED` on; Phase-1 metering + the per-minute/per-day rate caps already bound runaway cost — so **Phase 2 need not block launch**; it's a clean fast-follow once real COGS set the numbers.
- **Money-correctness is the one careful area** — the reserve→settle→refund-to-original-bucket ledger. It's fully specced and hardened (Rev 2); the gate is the DB test suite in §5, not new design.
- **Dependencies:** none hard. Pairs with **G12 "My Downloads"** (its receipt ledger reads this wallet's `ai_usage_log` + per-document cost). BYOK is **Phase 3**, separate.

> **Net:** a **de-risked Large** — roughly two focused passes (DB + RPCs + tests; then routes + Stripe pack + UI), numbers filled last from Phase-1 data. The groundwork, the rails and the design system all already exist.

---

## 7. Price-change monitoring (keeping COGS honest)

Billing reads an **assumed** price table (`core/ai/pricing.py`), not the provider
invoice. If OpenAI/Anthropic **raise a price on a model we already use**, `cost_usd`
under-reports and margin erodes silently. Because billing is cost-weighted
(`billed = cost_usd / COGS_PEG`) and the table is one source of truth, the fix is
always a one-row edit that self-corrects everything downstream — so the job is just to
**detect drift fast**, with layered alarms:

| Layer | Detects | Mechanism |
|---|---|---|
| **1 · Invoice reconciliation** (primary, automated) | a **list-price rise on an existing model** — nothing else catches this | weekly job pulls actual spend from the provider billing APIs (OpenAI Costs/Usage · Anthropic Admin usage/cost report) and compares to `sum(cost_usd)` in `ai_usage_log` per provider/model over the same window (our side = Q7 of the calibration SQL); divergence > ±5% → alert |
| **2 · Staleness reminder** | the table going stale | scheduled check: `PRICES_VERIFIED` older than 30d → nudge to re-verify the two pricing pages and bump the stamp |
| **3 · Unpriced-model guard** *(exists)* | a **new** model (not a rate change) | unknown model ⇒ `cost 0` + logged warning + a failing pricing-coverage test |
| **4 · Margin floor** (Phase 2) | the business impact, whatever the cause | scheduled check on realised margin % (calibration Q6); alert if effective markup < floor (e.g. 2.5×) |
| **5 · Cost-spike alert** *(spec §6)* | sudden daily COGS jumps | the scheduled threshold email already planned (coarse, volume-driven) |

**Response playbook.** (1) Update the one row in `pricing.py` + bump `PRICES_VERIFIED`;
billing self-corrects (a dearer model debits more tokens automatically). (2) Re-run the
calibration SQL; if blended `$/1M` moved materially, re-peg `COGS_PEG` and/or pack prices
in config (`tiers.catalog.json`) via a **new dated `priceSchedule` phase** (EU-Omnibus-
safe — forward increase, no struck-through). (3) **Already-sold purchased tokens are
honored** (you booked them at the old peg); only new packs reprice. Allowances are
unaffected (generous vs COGS). (4) The `AI_METERING_ENABLED` kill-switch is the backstop
if margin ever inverts before you re-peg.

> Reality check: provider prices change rarely and are usually **announced** (and have
> trended **down**); new **cheaper** models are the common event, caught by layer 3. So
> layers 1–2 are the real guard against a rise; the rest are backstops.
