# Deploy state — STAGING (Cloud Run)

Live record of the staging deployment on Google Cloud Run. Captured so the
facts survive the ephemeral Cloud Shell / session. **No secret values live
here** — the real secrets are in Secret Manager (`gcloud secrets list`); this
file only names them. The Supabase URL + *publishable* (anon) key and the
Turnstile *site* key are public by design (baked into the browser bundle), so
they are safe to record.

_Last updated: 2026-12-06 21:22 UTC (**DEPLOYED LIVE** — engine `startuplan-core@2fea1ac` → revision `startuplan-engine-00043-lss` (G4 bankable-PDF charts + PDF design passes 1–2 + bankable Monte Carlo now reproduces the user's run); web `StartUPlan_Web@6fe7e46` → revision `startuplan-web-00084-5cj` (landing-page i18n fix: proxy + geo-detection + sticky-cookie). Both serving 100% traffic. Earlier: G10 wallet Phase 2 + admin COGS deployed inert; G12 "My Downloads" built + deployed inert)._

## Shipped 2026-12-06 (now LIVE)
Deployed to Cloud Run on 2026-12-06 ~21:10–21:20 UTC. Engine `2fea1ac` →
`startuplan-engine-00043-lss`; web `6fe7e46` → `startuplan-web-00084-5cj`. Both at
100% traffic. No migration or env change was required for any of this.
- **G4 — five bankable-PDF charts** (debt profile · cumulative-cash trough · spider/
  break-even · EBITDA bridge · risk map) + **document-design passes 1–2** (measure cap,
  section openers, keep-with-next, cover rework). Merged to `main` @ `0c47a80`, shipped in
  the `2fea1ac` engine deploy. Tests green (133-test PDF sweep). ✅ LIVE.
- **Bankable Monte Carlo = the user's run.** The PDF's §11 Monte Carlo was an
  independent, model-derived engine run (default ranges, fixed seed, no correlations).
  Now the PDF runs the **same engine function on the user's configured run** — ranges ·
  distributions · correlations · iterations · sampling · seed — and **prints the params
  used** (audit). Falls back to the model-derived default when no MC was configured.
  - **Engine** `startuplan-core@2fea1ac` (via `main`): `ExportRequest.mc_config` →
    `build_sme_pdf_export` → `build_bankable_pdf` →
    `build_risk_analysis(mc_ranges/correlations/sampling/seed)`. Robust to arbitrary
    driver/correlation counts (orphans skipped, non-PSD sets repaired). +tests. ✅ LIVE.
  - **Web** `StartUPlan_Web@6fe7e46` (via `main`): `MCConfig.run` records
    the effective run (resolved ranges + correlations + iterations + sampling + seed) on
    each MC run; the PDF export sends it; `/api/export` forwards `mc_config` (PDF only).
    ✅ LIVE.
  - Backward-compatible: an export with no `mc_config` still uses the model-derived default.
- **Landing-page i18n fix** (web `6fe7e46`): the root `/` opened in IT/UK and selecting
  English didn't stick, because the i18n **proxy was never committed** (Next 16 renamed
  `middleware`→`proxy`). Added `src/proxy.ts`; set `localeDetection: true` with a
  sticky `NEXT_LOCALE` cookie (`localeCookie.maxAge` 1 yr) so first visit **geo-detects**
  by Accept-Language (fr→/fr, it→/it, unsupported→en) and an **explicit switcher choice
  persists** (Navbar writes the cookie, which outranks Accept-Language). Dev-verified
  before deploy. ✅ LIVE. Note for testers: a stale `NEXT_LOCALE` cookie from earlier
  testing overrides detection by design — clear it or use a private window.

## Project / registry
| Key | Value |
|---|---|
| Project ID | `startuplan-prod` |
| Project number | `861173221940` |
| Region | `europe-west1` |
| Artifact Registry | `europe-west1-docker.pkg.dev/startuplan-prod/startuplan` |
| GCP owners | `startuplan.ai@gmail.com`, `senatoriavita@gmail.com` |

## Services (both deployed from the branches below)
### Engine — `startuplan-engine`
| Key | Value |
|---|---|
| URL | `https://startuplan-engine-861173221940.europe-west1.run.app` |
| Deploy method | **`gcloud run deploy startuplan-engine --source . --region europe-west1`** (builds the repo `Dockerfile` → `cloud-run-source-deploy` registry, digest-pinned). NOT the Artifact-Registry/cloudbuild flow. |
| Image | `cloud-run-source-deploy/startuplan-engine@sha256:…` (no git tag — the deployed commit is not readable from the image; gauge currency by revision timestamp vs `startuplan-core` `main`) |
| Live as of | revision `startuplan-engine-00043-lss`, deployed **2026-12-06 ~21:10 UTC** from `main` @ `2fea1ac` (G4 charts + PDF design 1–2 + bankable-MC-from-user's-run). Previously `00038-qkp` @ `6d71ad2`. |
| Access | `--ingress all --no-allow-unauthenticated` (IAM-locked) |
| Scaling | min 0 / max 1, cpu 1, mem 1Gi, concurrency 8, timeout 120 |
| Env vars | `ENVIRONMENT=staging`, `AI_PROVIDER=openai`, `STARTUPLAN_DEBUG=false`, `SUPABASE_URL`, `SUPABASE_ANON_KEY` (publishable), `APP_URL`=web URL, `LANDING_PAGE_URL`=web URL |
| Secrets | `EXTRACT_SERVICE_TOKEN`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `RESEND_API_KEY` |

> Engine is `pydantic extra="forbid"` — pass **only** those 7 env fields or it won't boot.

### Web — `startuplan-web`
| Key | Value |
|---|---|
| URL (canonical) | `https://startuplan-web-861173221940.europe-west1.run.app` |
| URL (legacy alias) | `https://startuplan-web-fibbvtlv6a-ew.a.run.app` |
| Image | `…/startuplan/web:6fe7e46` |
| Source | `StartUPlan_Web@main` @ commit `6fe7e46` (fast-forwarded from `dashboard_2026_12_04`) |
| Live as of | revision `startuplan-web-00084-5cj`, deployed **2026-12-06 ~21:12 UTC** from `6fe7e46` (bankable-MC-send + landing i18n proxy/geo-detect fix). Previously `00083-ncc` @ `ef51b22`. |
| Access | `--ingress all --allow-unauthenticated` (public) |
| Scaling | min 0 / max 2, cpu 1, mem 512Mi |
| Build config | `cloudbuild.yaml` (bakes `NEXT_PUBLIC_*` at build time) |
| Baked `NEXT_PUBLIC_*` | `SUPABASE_URL`, `SUPABASE_ANON_KEY` (publishable), `SITE_URL`=web URL, `TURNSTILE_SITE_KEY`=`0x4AAAAAAEL9xyuSP3Vlm2h5` (Cloudflare widget "StartUPlan Dev"), `API_URL`=engine URL, `OAUTH_GOOGLE=true`, `OAUTH_APPLE=false`, `TRIAL_UPGRADES=false` |
| Env vars | `ENGINE_EXTRACT_URL`=engine URL, `STRIPE_TAX_ENABLED=false`, `ALLOW_TRIAL_UPGRADES=false`, `STRIPE_PRICE_PLAN`/`STRIPE_PRICE_BANKABLE`/`STRIPE_PRICE_ADVISOR`, `STRIPE_PRICE_PACK_STARTER`/`_STANDARD`/`_PRO` (test-mode pack prices, G10), `AI_METERING_ENABLED` (unset→off), `ADMIN_USER_IDS` (unset→nobody), `COGS_ALERT_TOKEN` (optional) |
| History | `web:fbc36e8` (G10 wallet + admin COGS, 2026-12-04) → `web:ef51b22` (bankable-MC-send, `00083-ncc`, 2026-12-06) → **`web:6fe7e46`** (+ landing i18n fix, `00084-5cj`, 2026-12-06, current). G10/G12 kill-switches unchanged across these. |
| Secrets | `SUPABASE_SERVICE_ROLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `TURNSTILE_SECRET_KEY`, `EXTRACT_SERVICE_TOKEN` |

## Supabase (public identifiers)
| Key | Value |
|---|---|
| Project URL | `https://amcdnkzhpotillagcqop.supabase.co` |
| Publishable (anon) key | `sb_publishable_QGd-tGZZ0N6ChzS_0TFnGA_raZrmt1G` |
| Service-role key | in Secret Manager as `SUPABASE_SERVICE_ROLE_KEY` (never in chat/repo) |

## IAM grants made during deploy
- Project `startuplan-prod`: compute SA `861173221940-compute@developer.gserviceaccount.com` → `roles/secretmanager.secretAccessor` (lets revisions read secrets).
- Service `startuplan-engine`: compute SA `861173221940-compute@…` → `roles/run.invoker` (lets the web SA call the IAM-locked engine; the ID-token audience = engine URL).

## Engine-door auth (ID-token path)
Web mints a Google ID token (audience = engine URL) → `Authorization: Bearer`.
Shared `EXTRACT_SERVICE_TOKEN` moved to `X-Extract-Token` as an app backstop.
Engine `_require_token` prefers `X-Extract-Token`, falls back to legacy Bearer.
**Verified ✅ (2026-11-23):** engine returns **403** to anonymous callers, and a
live compute in the app — including a full Monte Carlo run — succeeded, which
proves the web→engine ID-token accept-leg end-to-end. (A human Cloud Shell
login cannot mint an audience-scoped token, so this leg can only be tested
through the running app, not curl.)

## Turnstile / captcha (login) — resolved
- Login captcha token is verified by **Supabase** (`signInWithPassword({ options: { captchaToken }})`), not by app code. So the **site key** baked into the web and the **secret key** set in Supabase's captcha settings must both belong to the **same** Cloudflare widget ("StartUPlan Dev").
- Correct site key: `0x4AAAAAAEL9xyuSP3Vlm2h5`. (An earlier build baked a *different* widget's key — that was the cause of the `400020` / "100% bot" failures.)
- The app CSP (`next.config.ts`) needed **`data:` in `connect-src`** — Turnstile's challenge fetches a `data:` URI; without it the challenge 401'd ("Refused to connect to data:"). Fixed in commit `4aed4d2`.
- Cloudflare "StartUPlan Dev" widget has `startuplan-web-861173221940.europe-west1.run.app` in its allowed hostnames.
- Note: the GCP `TURNSTILE_SECRET_KEY` secret is used only by the **contact form** (`custom-inquiry`), not login — make sure it's the StartUPlan Dev widget's secret too before relying on that form.

## TODO before / during beta
- [ ] Replace web `STRIPE_PRICE_*` placeholders with real Stripe `price_…` IDs (`gcloud run services update startuplan-web --update-env-vars …`).
- [ ] Replace `STRIPE_WEBHOOK_SECRET` (currently `whsec_pending`) with the real live webhook secret after registering the Stripe webhook.
- [x] Sign-in allowlists (web hostname `startuplan-web-861173221940.europe-west1.run.app`):
  - [x] Cloudflare Turnstile → "StartUPlan Dev" widget → allowed hostnames.
  - [x] Supabase → Auth → URL Configuration → Site URL + `/**` redirect.
  - [ ] **Google OAuth is NOT enabled** in Supabase ("provider is not enabled") — enable the Google provider + set the Google client's redirect URI to `https://amcdnkzhpotillagcqop.supabase.co/auth/v1/callback` if Google sign-in is wanted for the beta. Email/password works today.
- [x] End-to-end: sign in ✅ + compute (Monte Carlo) ✅. Still to try: **export** (Excel/PDF) and **assistant** (second/third engine paths).
- [ ] Post-launch: custom domain (startuplan.ai), then rebuild web + update engine `APP_URL`/`LANDING_PAGE_URL` with the domain; revisit account consolidation.

## B4 pre-open gates
- [x] **RLS re-audit on prod — PASSED (2026-11-23).** Verified live against the prod DB (not just the static drift-guard):
  - Every `public` table RLS-on, owner-scoped (`auth.uid()`), no `using(true)` policy.
  - Live tables: `profiles, projects, project_inputs, project_outputs, export_files, payments, entitlements→(dropped), subscriptions, tier_grants, custom_inquiries, api_daily_usage`. `entitlements` + `plans` were **intentionally dropped** by `20260825140000_consolidate_persistence.sql` (superseded by `tier_grants` + shared `project_inputs`); their absence is correct, the drift-guard's expected-list is just stale on those two.
  - **Money/entitlement tables** (`tier_grants`, `payments`, `subscriptions`): users have **SELECT-only** owner-scoped policies → writes are **service-role only** (Stripe webhook). No tier self-grant possible.
  - **Storage** `exports` bucket = private; SELECT + INSERT policies both folder-scoped to `auth.uid()`.
  - SECURITY DEFINER fns: `handle_new_user` (signup→profiles, standard) and `increment_api_usage` (revoked from public/anon/authenticated) — both legit.
  - **Fix applied during the audit:** the `api_daily_usage` migration (durable global daily LLM cap, COST-01) was missing on prod — applied via SQL editor. Without it the app degraded to the weaker per-instance in-memory cap.
- [ ] Provider monetary spend caps — Anthropic Console → Limits + OpenAI → Limits (hard monthly cap + alerts).
- [ ] Backups (PITR) on + one restore drill — Supabase is on **FREE** (no backups/PITR). **Deferred to 1 Dec** (owner is aligning all paid subscriptions to that date), then upgrade to **Pro**. Interim risk: no recovery if data is lost before then — take at least one manual `pg_dump` snapshot before real testers store plans (see `BACKUPS.md`).
- [ ] Invite-only enforcement (Auth signup settings + app-side beta gate).

## AI token metering — Phase 1 (measurement layer)
Spec: `AI_TOKEN_BILLING.md`. **Measurement only — no wallet, no balance, no blocking.** Phase 2 (reservations/top-ups/Stripe packs) is a separate build behind the `AI_METERING_ENABLED` kill-switch.
- **Engine** (`startuplan-core` branch `session_2026_11_24`, commit `4e7d516`): single price table `core/ai/pricing.py` (`PRICES_VERIFIED=2026-11-24`) + one `core/ai/llm.py` seam; all AI call sites route through it; every AI endpoint returns `usage` (`/extract`, `/guided/next`, `/plan/assistant`) or an `X-AI-Usage` response header (`/plan/export`, binary). Full suite **1433 passed / 4 skipped**.
- **Web** (`StartUPlan_Web` branch `dashboard_2026_11_24`, commit `5d46d5c`): `src/lib/aiUsage.ts` fail-open logger wired into all four AI routes; **56 web tests** + typecheck + lint green.
- **Supabase migrations applied to prod via SQL editor (2026-11-24, both success):**
  - `20261124120000_ai_usage_log.sql` — COGS ledger. RLS-on, single read-own SELECT policy → **service-role-write-only**. Stores token counts + model + `cost_usd` only — **never prompt/response text** (privacy).
  - `20261124121000_ai_cogs_rollups.sql` — read-only views `ai_cogs_daily` / `ai_cogs_by_feature` / `ai_cogs_by_model` / `ai_cogs_by_user`, all `security_invoker = true` (honour the table's RLS: service role sees all, a user sees only their own).
- **DEPLOYED & VERIFIED LIVE (2026-11-24):** engine redeployed from `4e7d516` → revision `startuplan-engine-00005-tj2`; web redeployed from `5d46d5c` → revision `startuplan-web-00005-f7g`. First real COGS row captured end-to-end: `extract · openai · gpt-4o-mini · in 683 / out 316 · $0.000292` (price math verified: `683×$0.15/1M + 316×$0.60/1M`). Watch COGS with `select * from public.ai_cogs_by_feature;`.
  - **Deploy-day ops notes:** (1) **Provider API keys had expired** — refreshed `OPENAI_API_KEY` + `ANTHROPIC_API_KEY` in Secret Manager and rolled the engine (`gcloud run services update ... --update-secrets`); extract failed with "The AI couldn't read that" until this was done. (2) **Turnstile login** was blocked on fresh sessions until the widget's **Hostname Management** allowed the Cloud Run URL(s); email-link/session logins had masked this. Note Cloud Run now also serves the newer alias `startuplan-web-861173221940.europe-west1.run.app` alongside `...fibbvtlv6a-ew.a.run.app`.

## G1 — Founder intake (narrative sections) — LIVE
The bankable PDF's founder-written sections (Company · Project · Operations · Management ·
Security · ESG [+ Market · Competition on Bankable]) are collected, stored and rendered.
- **Engine** (`startuplan-core@main`): `core/report/founder_sections.py` + `export_service.py`
  passes `founder=founder_inputs` into the bankable PDF (`8d1bdd6` "G1 Phase 1"). Deployed
  (in `6d71ad2`).
- **Web** (`StartUPlan_Web@main`): intake UI `FounderSection.tsx` (`34ff28b`), persistence
  `founderInputs.ts` (`744a6cd`), `/api/export` forwards `founder`. Deployed (in `49f350e`).
- **Supabase migration applied to prod:** `20261126120000_founder_inputs.sql` — adds the
  nullable `public.project_inputs.founder_inputs jsonb` column (sibling to scenario_config /
  mc_config; RLS unchanged). **Verified present in prod via SQL editor on 2026-12-04**
  (`information_schema.columns` → 1 row `founder_inputs`). (This record was previously missing
  from the deploy log though the migration had been applied.)
- **Remaining:** end-to-end smoke test (fill Business Profile → export PDF → narrative sections
  render). Schema + code confirmed live.

## G10 — AI token wallet (Phase 2) + admin COGS — DEPLOYED INERT (2026-12-04)
Spec: `G10_BUILD_PLAN.md`. The whole wallet (ledger, reserve→settle, Stripe packs,
admin grant, wallet UI) and the admin COGS dashboard shipped to prod but are
**dormant behind two kill-switches** — nothing user-facing changed. Flipping them
on is the go-live step below; it needs calibrated pricing first.
- **Source:** `StartUPlan_Web` branch `dashboard_2026_12_04` → fast-forwarded into
  `main`. Deployed web image `web:fbc36e8` (G10 steps 1–5b + 8). Commit `2b42a0a`
  (= `fbc36e8` + the Stripe-pack provisioning script) is `main`'s head; the script
  is a dev tool, not in the image.
- **Supabase migrations applied to prod via SQL editor (2026-12-04, both success):**
  - `20261204120000_token_wallet.sql` — `token_grants` / `token_ledger` /
    `token_reservations` + the six SECURITY DEFINER RPCs (`grant_tokens`,
    `token_balance`, `reserve_tokens`, `settle_reservation`, `refund_reservation`,
    `sweep_stale_reservations`). Grants idempotent on `source_ref`; reserve is
    all-or-nothing; reservations table is server-only (RLS on, no policy).
  - `20261204130000_ai_cogs_grain.sql` — windowed `ai_cogs_grain` view
    (day × feature × provider × model, with `billed_tokens`) powering `/admin/cogs`.
    `security_invoker=true` → no new RLS surface.
- **Kill-switches (both OFF — this is why nothing shows):**
  - `AI_METERING_ENABLED` (runtime env, unset ⇒ **measure-only**: no reserve/settle,
    no debits — Phase-1 behaviour continues).
  - `NEXT_PUBLIC_WALLET_UI` (build-time, **not** baked ⇒ wallet pill / meter /
    top-up / usage section all render **null**). Changing it needs a web **rebuild**.
- **Admin surfaces:** `/admin/cogs` COGS dashboard + `/api/admin/grant-tokens`
  voucher/comp grant, both gated to `ADMIN_USER_IDS` (unset ⇒ 403 for everyone →
  set an operator UUID to use them). `GET /api/admin/cogs/alerts` serves the
  cost-spike / margin-floor / staleness alerts to an admin JWT **or** a scheduler
  presenting header `x-cogs-token = COGS_ALERT_TOKEN` (unset ⇒ that path closed).
- **Stripe top-up packs (TEST mode — prod runs Stripe in test/beta):** the checkout
  pack branch + webhook credit (`purchased`, 12-mo) were already in the image;
  `scripts/stripe-setup.mjs` was extended (commit `2b42a0a`) to also mint the three
  one-time pack Prices from `catalog.tokenPacks`. Ran it (`--live` flag, **test**
  key ⇒ test prices): `pack_starter` €10 / `pack_standard` €25 / `pack_pro` €75
  created; plan prices reused unchanged. Set on the service:
  `STRIPE_PRICE_PACK_STARTER` / `_STANDARD` / `_PRO` (test `price_…` ids). No new
  webhook — packs reuse `/api/stripe-webhook` (distinguished by `pack_id` metadata).
- **Safe-by-design:** every new path is fail-soft — the COGS route returns
  `{ ready:false }` if a view is missing, token grants in the webhook are fail-soft,
  and the metered routes don't touch a wallet while `AI_METERING_ENABLED` is off.
  So code-before-migration or an unset env can't break prod.

## Go-live runbook — flipping the wallet ON (do in order)
Everything above is live but inert. To actually charge for AI tokens:

0. **Apply the outstanding wallet DB patch** (do before metering — step 4).
   The G10 review hardened two RPCs; the code is deployed but the **DB functions
   are not updated until this runs**. In Supabase (prod) → SQL Editor → New query,
   paste `StartUPlan_Web/supabase/migrations/20261204140000_token_wallet_hardening.sql`
   and run it. It's two `create or replace function` statements — no data touched,
   idempotent, safe to re-run. Fixes: `reserve_tokens` propagates infra errors
   (503) instead of masking them as a false "insufficient" 402; `settle_reservation`
   logs the *actually-restored* sum so the audit ledger reconciles with grants.
   (The base migration `20261204120000_token_wallet.sql` must already be applied.)
1. **Calibrate the pricing dials from real beta COGS.** Let Phase-1 usage accrue,
   then run `StartUPlan_Web/supabase/analytics/g10_pricing_calibration.sql` (or read
   `/admin/cogs`): Q2 → `COGS_PEG`, Q4 → reserve caps, Q5 → tier allowances, Q6 →
   pack prices + margin. Update the numbers in **config** only
   (`src/config/aiTokens.ts` dials: `COGS_PEG_USD`, `MARKUP`, `FX_USD_EUR`;
   `src/config/tiers.catalog.json` `aiTokens` + `tokenPacks.priceEur`), never code.
2. **Go live on Stripe** (only when the account is live-activated): re-run
   `STRIPE_SECRET_KEY=sk_live_… node scripts/stripe-setup.mjs --live` to mint **live**
   Prices for **all** plans *and* packs, then set every `STRIPE_PRICE_*` (plans +
   the three `_PACK_*`) on `startuplan-web` to the live ids, swap `STRIPE_SECRET_KEY`
   + `STRIPE_WEBHOOK_SECRET` to live, and register the live webhook
   (`checkout.session.completed` at minimum).
3. **Reveal the wallet UI** — rebuild the web image with the extra substitution
   `_NEXT_PUBLIC_WALLET_UI=true` (it's build-time; a plain env update won't do it),
   then deploy that image. *(Requires adding `NEXT_PUBLIC_WALLET_UI` to
   `cloudbuild.yaml`'s substitutions/Dockerfile build-args first — not yet wired,
   since the flag defaults off.)*
4. **Turn on metering** — set `AI_METERING_ENABLED=true` on `startuplan-web`
   (runtime env, rolls a revision). From here calls reserve→settle against the
   wallet and a balance of 0 returns 402.
5. **Scheduled jobs (reservation sweep + alerts).**
   - **Reservation sweep — REQUIRED once metering is on.** `sweep_stale_reservations`
     (auto-refunds reservations orphaned by a crash between reserve and settle) is
     the backstop that stops tokens being stranded, but **nothing runs it yet** — the
     RPC + `sweepStaleReservations()` wrapper exist, there is **no HTTP endpoint or
     job** calling them. Before/at flip, wire one: add a tiny secret-gated cron route
     (e.g. `/api/admin/tokens/sweep`, mirror the `cogs/alerts` shared-secret pattern)
     **or** a Cloud Run job that calls the RPC, then a Cloud Scheduler cron every few
     minutes. Without it a stuck reservation only clears on the next matching
     reserve, not automatically.
   - **(Optional) alerts delivery** — set `COGS_ALERT_TOKEN` and point a Cloud
     Scheduler cron at `/api/admin/cogs/alerts` to forward cost-spike/margin alerts.
6. **Admin access** — set `ADMIN_USER_IDS` to the operator UUID(s) to open
   `/admin/cogs` and grant comp/voucher tokens.

> Order matters: calibrate (1) before reveal (3)/meter (4) so users never see
> provisional prices; packs (2) exist before the buy button appears (3). Allowances
> are granted **always** on plan purchase, so there is no go-live backfill. The two
> switches are independent — you can reveal the UI (display-only) without metering,
> or meter without the UI, but normal go-live is 1→2→3→4.

## G12 — "My Downloads" (export history + re-download) — DEPLOYED INERT (2026-12-04)
Per-user / per-project history of every generated document, each with its token/€
receipt (shown in **ST tokens**, not €) and a **re-download of the exact stored
bytes** (no engine re-run → decoupled from G11). Code is on `dashboard_2026_12_04`;
ships **inert** behind two switches, exactly like the wallet. A gated **"My
Downloads" link** sits in the account menu (bottom-of-sidebar avatar popover),
shown only when the UI switch is on.
- **Design:** store the FILE, not a recipe. On a successful export, the route
  captures the bytes into the existing private `exports` bucket + one
  `export_history` manifest row. Capture is **fail-open** — a storage/DB error logs
  and the download still succeeds; it never runs unless `DOWNLOADS_ENABLED=true`.
- **New migration:** `StartUPlan_Web/supabase/migrations/20261204150000_export_history.sql`
  (manifest table, read-own RLS, service-role writes, dedup on (user, content_hash)).
  The `exports` bucket + its storage RLS already exist in `baseline_schema.sql`.
- **Switches:** `DOWNLOADS_ENABLED` (runtime → capture + the `/api/downloads` routes)
  and `NEXT_PUBLIC_DOWNLOADS_UI` (build-time → the `/account/downloads` UI). Both
  default off; independent (capture can run without the UI, or vice-versa).
- **Retention:** per-tier cap (config `src/config/downloads.ts`); beyond it the
  oldest blob is pruned and its row flips to `pruned` (row kept → a clean "re-export"
  CTA, never a dead link). Dedup means identical re-exports don't consume a slot.
- **Safety:** inert while the switch is off, fail-open capture, fail-soft list
  (`available:false` if the migration isn't applied) — so code-before-migration or
  an unset env can't break prod or an export.
- **G13 Task 3 (capture after the response):** capture now runs via Next `after()`
  (post-response), so downloads return instantly. **Cloud Run requirement:** for the
  post-response work to run reliably, the web service needs **CPU always allocated**
  (`gcloud run services update startuplan-web --region europe-west1 --no-cpu-throttling`)
  or **min-instances ≥ 1** — otherwise, on an idle instance that scales to zero, a
  pending capture can be dropped. Capture is still fail-open, so a dropped capture
  only misses a history row; the user's download is unaffected. (Scheduling is
  try/caught, so a context without `after()` just skips capture.)
- **G13 user actions (live with the downloads UI):** delete a single file
  (`DELETE /api/downloads/:id`) and keyset pagination (`?before=&limit=`, "Load more").
- **G13 Task 5 (engine-version stamp):** the engine now returns an `X-Engine-Version`
  header (Cloud Run `K_REVISION`; `startuplan-core` `9e09373`+), stored on each new
  export in a new `engine_version` column. To activate: **apply migration**
  `StartUPlan_Web/supabase/migrations/20261206120000_export_engine_version.sql`
  (additive, nullable) AND **redeploy the engine** (`gcloud run deploy
  startuplan-engine --source . …`). Null for older rows / pre-header engine — harmless.
- **G13 Task 6 (capture-failure alerting):** capture failures emit a structured log
  `{"event":"capture_failed", feature, reason}`. To alert: in GCP → Logging → create a
  **log-based metric** `downloads_capture_failed` matching
  `jsonPayload.event="capture_failed"` on the `startuplan-web` service, then an
  **alert policy** (e.g. > 5 in 5 min). Code-side done; the metric + policy are a
  one-time console setup (no deploy).

### Go-live — enabling My Downloads (do in order)
1. **Apply the migration** — Supabase (prod) → SQL Editor → New query → paste
   `StartUPlan_Web/supabase/migrations/20261204150000_export_history.sql` and run.
   Additive (one new table + indexes + RLS); no data touched. (The `exports` bucket
   is already provisioned.)
2. **Turn on capture + API** — set `DOWNLOADS_ENABLED=true` on `startuplan-web`
   (runtime env, rolls a revision). Exports now record history; `/api/downloads`
   serves it. Safe to do before the UI is revealed (records history silently).
3. **Reveal the UI** — rebuild the web image with the extra substitution
   `_DOWNLOADS_UI=true` (build-time; a plain env update won't do it), then deploy
   that image. The `NEXT_PUBLIC_DOWNLOADS_UI` build-arg is **now wired** in
   `cloudbuild.yaml` (`_DOWNLOADS_UI`, default `'false'`) + the Dockerfile, so this
   is just a flag on the build. Revealing the UI also shows the account-menu link.
4. **(Tail, not blocking)** GDPR purge job for orphaned blobs on account deletion
   (rows already `on delete cascade`); thread `project_id` through `McCasesSection`
   so single-case exports group under their project (today they capture with
   `project_id=null`).

> Pairs with G10: the receipt column shows the ST·€ a user paid, or "Included"
> until the wallet is metering (billed_tokens = 0). The two features are
> independent — My Downloads works with the wallet off.

## Scaling for load (before heavy / concurrent traffic)
The **re-download** path (My Downloads → Download a stored file) scales effortlessly
— it's a DB read + a 60s signed URL + Supabase Storage; no engine, no compute. The
**web** (`/api/export`) is already async and I/O-bound, so Node's event loop handles
many concurrent requests; Cloud Run adds web instances as needed.

The bottleneck is **export GENERATION on the engine** — CPU-bound (openpyxl /
reportlab / python-pptx). It is correctly a **sync `def`** that FastAPI runs in a
threadpool; **do NOT convert the builders to `async def`** — an async CPU handler
blocks the event loop and serializes everyone. The limit is purely the Cloud Run
scaling config (recorded as `max-instances 1, cpu 1, concurrency 8`), which means
**no horizontal scale-out** and up to 8 heavy exports sharing one core + the GIL.

**The fix is one command — no code change, reversible, pay-per-use (scales to 0):**
```bash
gcloud run services update startuplan-engine --region europe-west1 \
  --max-instances 20 --cpu 2 --concurrency 1 --memory 2Gi
```
- `max-instances 20` — removes the ceiling: up to 20 containers build in **true
  parallel** (one dedicated core each), back to 0 when idle.
- `concurrency 1` — one export per container → each gets a full core, never fights
  the GIL. One concurrent export ⇒ one instance.
- `cpu 2` — each export finishes faster. `memory 2Gi` — headroom vs OOM.
- Optional `--min-instances 1` — keep one warm to avoid cold-start latency (small
  always-on cost). Check live config: `gcloud run services describe startuplan-engine --region europe-west1`.

**Web timeout:** `/api/export` waits up to **110s** for the engine (under the engine's
120s Cloud Run request timeout, headroom for large models). With dedicated CPU per
export (concurrency 1) exports don't contend, so this rarely bites.

**Next tier (only if exports get long or traffic is huge):** offload generation to a
background job (Cloud Tasks / Pub-Sub) — the request returns instantly, the engine
builds the file async, and it appears in My Downloads when ready. The store-the-file
design (G12) already sets this up; not needed for beta or moderate launch load.

## Redeploy cheatsheet
Full walkthrough: `DEPLOY_QUICKSTART.md`. Reference: `DEPLOY_CLOUD_RUN.md`.
