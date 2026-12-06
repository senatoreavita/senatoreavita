# Monitoring & backups runbook — StartUPlan

> **Goal: know before your users do.** A professional product has no *silent*
> failures — when something breaks, an alert reaches you, and your data can be
> recovered from a bad day. This is the one-time setup for that.

**Context (prod):** GCP project `startuplan-prod` (number `861173221940`), region
`europe-west1`, services `startuplan-web` + `startuplan-engine`.
Web URL `https://startuplan-web-861173221940.europe-west1.run.app` (public).
Engine URL `https://startuplan-engine-861173221940.europe-west1.run.app`
(**IAM-locked** — returns 403 to anonymous callers; that matters below).
Supabase project `amcdnkzhpotillagcqop`.

All GCP steps are in the **Google Cloud Console**; `gcloud` equivalents are noted
where simple. Do **Step 0 first** — every alert needs a notification channel.

---

## Step 0 — Notification channel (do this first)
GCP Console → **Monitoring → Alerting → Edit notification channels** → add **Email**
(your address) — or Slack/SMS if you prefer. Every alert policy below points at
this channel.

---

## 1. Capture-failure alert (My Downloads) — code already emits the signal
The export-capture step logs a structured line `{"event":"capture_failed", …}` on
failure (fail-open — the user's download still works; you just want to know if the
*history* starts failing).

**a) Create the log-based metric**
GCP Console → **Logging → Log-based Metrics → Create metric**
- Type: **Counter**
- Name: `downloads_capture_failed`
- Filter:
  ```
  resource.type="cloud_run_revision"
  resource.labels.service_name="startuplan-web"
  jsonPayload.event="capture_failed"
  ```
- Create.

**b) Alert on it**
Monitoring → **Alerting → Create policy** → select metric
`logging/user/downloads_capture_failed` →
- Condition: **is above** a threshold, e.g. **> 5** in a **5-minute** rolling window.
- Notification: the Step-0 channel. Name it "Downloads capture failing".

*(Why a rate, not any-single-failure: one-off failures are normal/fail-open; a
sustained rate means something's actually wrong — storage, the migration, RLS.)*

---

## 2. Error-rate alerts on both services (the core "is it broken" signal)
Cloud Run emits `request_count` labelled by `response_code_class`. Alert when 5xx
climbs.

Monitoring → **Alerting → Create policy → Add condition** → metric
`Cloud Run Revision → Request count` (`run.googleapis.com/request_count`):
- **Filter:** `service_name="startuplan-web"` and `response_code_class="5xx"`.
- **Condition:** rate **> ~1/s sustained for 5 min** (tune to traffic) — or use a
  ratio of 5xx:2xx if you prefer.
- Repeat a second condition (or policy) with `service_name="startuplan-engine"`.
- Notify the Step-0 channel. Name it "5xx error rate".

**Optional latency alert (the "smooth" guard):** add a condition on
`Request latencies` p95 **> 20s** for `startuplan-engine` → catches exports slowing
under load before users feel it.

---

## 3. Uptime check (liveness)
Monitoring → **Uptime checks → Create uptime check**.

- **Web (public):** Protocol HTTPS, Host
  `startuplan-web-861173221940.europe-west1.run.app`, Path `/`, check every 1–5 min,
  expect **2xx/3xx**. Alerts via the Step-0 channel on failure.
- **Engine (IAM-locked):** a plain uptime check gets **403** (auth layer rejecting
  anonymous) — which actually proves the service is *up*. Two options:
  1. In the check's **Response Validation**, accept **403** as success (403 = "engine
     is responding"), **or**
  2. Skip a direct engine uptime check and rely on its **5xx error-rate alert**
     (Step 2) + the web's export errors (a dead engine makes web exports 5xx/503).
  Option 2 is simpler and sufficient.

---

## 4. Provider spend caps (so a runaway can't surprise-bill you)
The app already enforces a **durable per-user daily budget** (`api_daily_usage`) +
per-minute rate limits. Add provider-side hard caps as the backstop:

- **OpenAI** → platform.openai.com → **Settings → Limits** → set a **monthly budget**
  + **email notification threshold** (e.g. alert at 50%, hard-stop at 100%).
- **Anthropic** → console.anthropic.com → **Billing / Usage limits** → set a
  **monthly spend limit** + alert.

*(The engine reads these keys from Secret Manager: `OPENAI_API_KEY`,
`ANTHROPIC_API_KEY`.)*

---

## 5. Backups — Supabase Point-in-Time Recovery (data safety)
A professional product can recover from a bad write, a bad migration, or an
accidental delete.

- **Enable PITR:** Supabase Dashboard (`amcdnkzhpotillagcqop`) → **Database →
  Backups** → enable **Point-in-Time Recovery** (requires the **Pro** plan — this is
  the Dec-1 Pro upgrade from the launch plan).
- **Restore drill (do once):** restore to a scratch project/branch and confirm the
  data comes back — an untested backup isn't a backup.

### Interim manual backup (before Pro / PITR) — `pg_dump`
A one-off logical snapshot of your app data. Do this **before real testers store
plans**, and whenever you want a safety point. (It's a point-in-time snapshot, not
continuous like PITR — that's why PITR is still the go-live goal.)

**1. Get the connection string.** Supabase Dashboard (`amcdnkzhpotillagcqop`) →
**Project Settings → Database → Connection string → URI**. Use the **Session /
direct** connection (port **5432**), **not** the transaction pooler (6543). It looks
like `postgresql://postgres.<ref>:<PASSWORD>@…pooler.supabase.com:5432/postgres`.

**2. Dump (run in Cloud Shell — it has `pg_dump`).** Back up the `public` schema
(your app data: profiles, projects, plans, payments, tokens, export history, …):
```bash
STAMP=$(date +%Y%m%d_%H%M)
pg_dump "postgresql://postgres.<ref>:<PASSWORD>@…pooler.supabase.com:5432/postgres" \
  --schema=public --no-owner --no-privileges \
  --format=custom --file="startuplan_${STAMP}.dump"
```
Then **move the file somewhere durable** — Cloud Shell storage is not a backup:
```bash
gsutil mb -l europe-west1 gs://startuplan-prod-backups 2>/dev/null   # once
gsutil cp "startuplan_${STAMP}.dump" gs://startuplan-prod-backups/
```

**3. Restore (into a scratch project — never test a restore on prod).**
```bash
pg_restore --no-owner --no-privileges --clean --if-exists \
  --dbname="postgresql://postgres.<other-ref>:<PASSWORD>@…:5432/postgres" \
  "startuplan_YYYYMMDD_HHMM.dump"
```

> Caveats: this backs up the **`public`** schema (your data). Supabase manages the
> **`auth`** (users/logins) and **`storage`** schemas separately — restoring those is
> special, so a `public`-only dump protects your business data, not the login table.
> For full, precise recovery (and auth/storage), that's exactly what **PITR on Pro**
> gives you — so treat `pg_dump` as the interim seatbelt, PITR as the real one.

---

## Recommended cadence (keep it professional, not noisy)
- **Alerts** (push/email): capture-failure, 5xx rate, uptime, provider budget.
- **Weekly glance:** Cloud Run dashboards (latency, instance count, errors),
  Supabase usage, `select * from public.ai_cogs_by_feature;` for COGS trend,
  `/admin/cogs` for margin.
- **Monthly:** confirm backups ran + one restore drill per quarter.

> This set is the Ops Agent crew's "Phase 0 watchers" from the Ops Agent Blueprint —
> stand them up alongside the deploy so they're live for the beta and launch.
