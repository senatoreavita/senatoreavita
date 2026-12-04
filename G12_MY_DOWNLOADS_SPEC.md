# G12 — "My Downloads": Detailed Spec

**StartUPlan · 2026-12-04.** A per-user, per-project **history of every document they've
generated** (Excel model · bankable plan · pitch deck · how-to-read guide), each row
showing when, what, its **token/€ cost**, and a **Re-download** of that exact version.
Front-end-readiness feature. **Web-owned; decoupled from the engine and from G11.**

> **In one line:** every export is remembered with its cost and the actual file, so the
> user can see their history and download any past version again — byte-for-byte.

---

## 1. The design decision: store the file (not a recipe)

Two ways to make a past export re-downloadable:

| Approach | Re-download | Depends on | Verdict |
|---|---|---|---|
| **Store the produced file** (chosen) | hand back the exact stored bytes | nothing — no engine, no schema | **faithful · instant · survives all engine changes · no G11** |
| Store a recipe + re-render | regenerate from a pinned plan snapshot | the plan still loading later → **G11** schema migration | most compact, but pulls plumbing forward |

Because the engine is still changing and **G11 is deliberately last**, we **store the file**.
Re-download then never re-runs the engine, so it can't drift and needs no migration. The
compact "recipe + regenerate" path stays a **future optimization** for once the schema freezes.

**Cost control without losing compactness:** de-duplicate by content hash (identical
exports share one stored object) and prune/cold-store old blobs past a retention window
while keeping the manifest row forever (so the history list is always complete).

---

## 2. What already exists (so this is mostly wiring)
- **A private `exports` Storage bucket** — `supabase/baseline_schema.sql`: `storage.buckets('exports', public=FALSE)`, path **`{user_id}/{project_id}/{filename}`**, served via **signed URLs**, with RLS *read-own* + *service-role insert*. **Pre-provisioned, currently unused by app code.**
- **The export route** — `src/app/api/export/route.ts`: takes `{plan, format, scenario_scope, case_label, language, founder}`, forwards to the engine, returns the binary. Formats: `xlsx` (free) · `pdf` · `pptx` · `guide`. AI formats already return an **`X-AI-Usage`** header (the token cost).
- **Cost source** — `public.ai_usage_log` (feature/model/tokens/`cost_usd`/`billed_tokens`/`request_id`), the Phase-1 metering already live.

So G12 = one manifest table + a capture step in the export route + a list/re-download UI.

---

## 3. Data model — `public.export_history` (the manifest)
```sql
create table public.export_history (
  id             uuid primary key default gen_random_uuid(),
  user_id        uuid not null references auth.users(id) on delete cascade,
  project_id     uuid references public.projects(id) on delete set null,
  created_at     timestamptz not null default now(),
  format         text not null,                 -- 'xlsx'|'pdf'|'pptx'|'guide'
  doc_label      text,                           -- display name resolved at capture
  scenario_scope text,                           -- 'base'|'all'|…
  case_label     text,
  language       text,                           -- locale the doc was built in
  options        jsonb,                          -- sections/flags that produced it (audit)
  storage_path   text not null,                  -- exports bucket key: {user_id}/{project_id}/{hash}.{ext}
  content_hash   text not null,                  -- sha256 of the bytes (dedup)
  size_bytes     bigint not null default 0,
  cost_usd       numeric(12,6) not null default 0,   -- our COGS for this export (0 for xlsx/free)
  billed_tokens  bigint not null default 0,          -- ST charged to the user (0 until wallet live)
  request_id     text,                               -- correlation → ai_usage_log
  status         text not null default 'available' check (status in ('available','pruned')),
  unique (user_id, content_hash)                      -- dedup: identical bytes stored once
);
create index export_history_user_idx on public.export_history (user_id, created_at desc);
create index export_history_project_idx on public.export_history (project_id, created_at desc);
alter table public.export_history enable row level security;
create policy "read own export history" on public.export_history for select using (auth.uid() = user_id);
-- no insert/update/delete policy → service-role writes only. Add to rls-coverage.test.ts.
```
Blobs live in the existing `exports` bucket; this table is the index over them.

---

## 4. Capture flow (on a successful export)
In `src/app/api/export/route.ts`, after the engine returns the file and **before/around**
returning it to the user (all **fail-open** — a history error must never break the download):
1. Buffer the engine's bytes (already in hand as an ArrayBuffer).
2. `hash = sha256(bytes)`; `path = {user_id}/{project_id}/{hash}.{ext}`.
3. If no `export_history` row exists for `(user_id, hash)`: **upload** to the `exports`
   bucket via the **service-role** client (skip if the object already exists — dedup), then
   **insert** the manifest row. Pull `cost_usd` / `billed_tokens` / `request_id` from the
   **`X-AI-Usage`** header (AI formats) or set `0` (xlsx).
4. Return the file to the user exactly as today (unchanged UX).

> Keep it inline (sizes are small — a PDF/xlsx is a few MB) but wrapped in try/catch; a
> failed capture logs a warning and the download still succeeds. A later refinement can
> move capture to a queue if needed.

---

## 5. Re-download flow
1. **List:** `GET /api/downloads` (or a server component) reads `export_history` for the
   user (read-own RLS), newest first, optionally filtered by `project_id`.
2. **Download:** `POST /api/downloads/:id/url` → verify the row is the caller's → mint a
   **short-lived signed URL** (`storage.from('exports').createSignedUrl(path, 60)`) → the
   browser fetches the exact stored bytes. **No engine call.** A `pruned` row returns a
   friendly "this version expired — re-export" instead of a dead link.

---

## 6. UI — the "My Downloads" view
- **Location:** a dedicated `/account/downloads` page **and** a compact "Downloads" panel on
  the project (its own exports). Opened from the sidebar and from the Export dialog's "done" state.
- **Row:** date · document (icon + label) · format · scenario scope · language · size ·
  **token cost (ST / €)** · **Download** button. Paginated, newest first.
- **Design:** faithful to the existing surfaces — the data-surface table styling used across
  the dashboard (tokens `DATA_BG/INK/SUB/BORDER`), the tier/wallet modal chrome for any
  dialog. The **cost column is the receipt ledger** that pairs with the **G10 wallet**
  (same ST unit; links to the wallet's usage history).
- **i18n:** a `downloads` group in `messages/{en,fr,it,uk}.json`.

---

## 7. Retention · quota · privacy
- **Quota per tier:** cap stored exports (count or total bytes) in config; beyond it, prune
  the oldest **blob** (delete the object) and set its row `status='pruned'` — the history row
  stays, re-download disabled with a re-export CTA.
- **De-dup:** `(user_id, content_hash)` unique → re-exporting the same document reuses the
  one stored object (no duplicate storage).
- **GDPR / delete:** `on delete cascade` drops the rows with the user; a purge job deletes the
  user's blobs from the bucket too. "Download my data" can zip the bucket folder.
- **Security:** private bucket, **signed URLs ~60 s**, RLS read-own on the manifest, path
  namespaced by `user_id` (the storage policy enforces `foldername[1] = auth.uid()`),
  service-role-only writes. The manifest stores **no document content** beyond the file in the
  private bucket.

---

## 8. Tests (Vitest, next to source)
- Capture: a successful export **writes one `export_history` row + one blob**; a storage/DB
  error is **fail-open** (download still returns). xlsx → `cost 0`.
- De-dup: exporting identical bytes twice → **one** object, two manifest rows (or one, by
  policy) pointing at it; the `(user_id, content_hash)` constraint holds.
- Re-download: a signed URL is minted **only** for the caller's own row; another user's id → 404.
- Prune: beyond quota, the oldest blob is deleted and its row flips to `pruned`; its
  re-download returns the re-export CTA, not a dead link.
- RLS coverage: add `export_history` to `rls-coverage.test.ts` (read-own / service-role-write).

---

## 9. Rollout, dependencies, effort
- **Dependencies:** **none hard.** The `exports` bucket + `ai_usage_log` already exist.
  **Decoupled from G11** (store-the-file). **Pairs with G10** (shows the per-export ST cost —
  build G12 after or alongside the wallet so the cost column is populated; until the wallet is
  live, show `cost_usd`/"included").
- **Effort:** **Small–Medium** — one migration (table; bucket exists), capture wiring in the
  export route, two small API routes, the list UI + i18n, tests.
- **Risk:** low — capture is fail-open (never blocks a download); storage is private + signed;
  re-download is pure byte-serving with no engine dependency.

> **Net:** a faithful, low-risk "history + re-download" that rides the Storage bucket already
> in the schema, needs no engine or migration work, and becomes the user-facing receipt ledger
> for the wallet.
