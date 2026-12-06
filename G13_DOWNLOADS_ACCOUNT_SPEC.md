# G13 — Downloads hardening + account/data deletion — Build Spec

StartUPlan · follow-on to **G12 "My Downloads"** (live, behind `DOWNLOADS_ENABLED`
+ `NEXT_PUBLIC_DOWNLOADS_UI`). Six tasks that take the download/export subsystem
from "professional" to "launch-ready for real users," plus the two deletion
features you asked for. Written **for a user-facing product, not a bank** — the
bar is *user control + privacy + efficiency*, not a regulatory audit trail.

## Principles (apply to every task)
- **Fail-open on bookkeeping, fail-closed on security.** A storage/DB hiccup must
  never break a user's download or leave another user's data reachable.
- **Server owns every mutation.** All writes go through the service role with an
  explicit `user_id` match; RLS stays read-own. The browser never deletes storage
  objects directly.
- **Irreversible actions are confirmed** and clearly worded. Destructive = typed/explicit confirm.
- **Inert-friendly.** Everything stays behind the existing `DOWNLOADS_ENABLED`
  switch where it touches the downloads feature.

Priority order: **1 → 2 first** (user control + privacy; 2 is the pre-public
must-have), then **3–6** as scale/polish.

---

## Task 1 — Delete a single file from history (user-facing)
*(This replaces the former "download access log" idea — for a user, being able to
download and delete their own files is sufficient; no access-audit trail.)*

**Goal.** A user can remove one export from their My Downloads list. It disappears
from the list and its stored file is deleted. (They can always re-export.)

**Approach — hard delete (not the `pruned` soft-state).** `pruned` is for
*retention eviction* (file gone, row kept so history stays complete). A
*user-initiated* delete is different: the user wants it **gone**, so remove both
the blob and the manifest row. This is safe because `unique(user_id, content_hash)`
guarantees one row ↔ one blob per user (no other row references that object).

**API** — `DELETE /api/downloads/[id]` (Node runtime, gated by `downloadsEnabled()`):
1. `verifyAuth`; require `admin` + `userId`.
2. Look up the row **scoped to the caller** (`.eq("id", id).eq("user_id", userId)`).
   Not found → `404` (no cross-user existence leak), same as the re-download route.
3. `storage.from("exports").remove([row.storage_path])` — best-effort; a
   "not found" is fine (already gone).
4. Delete the row: `.delete().eq("id", id).eq("user_id", userId)`.
5. Return `{ ok: true }` (idempotent: deleting an already-deleted id → `{ok:true}`).
   - **Order:** object first, then row. If the object delete errors for a real
     reason, still delete the row (the user asked for it gone) and log; a leftover
     blob is a minor cost that the account-purge/orphan sweep catches.

**UI** (`DownloadsList.tsx`): a trash-icon action per row (next to Download). Click
→ lightweight **confirm** ("Delete this file? You can re-export it any time.") →
`DELETE` call → optimistically remove the row; on error, restore it + toast.
Optional nicety: an "undo" toast (5s) instead of a modal — but that needs a short
soft-delete window; **ship the confirm first**, add undo later if wanted.

**i18n** (`downloads` group, 4 locales): `delete`, `deleteConfirm`, `deleteError`.

**Safety.** Ownership enforced server-side (RLS + explicit `user_id` filter); only
the service role removes objects. **Effort:** S (one route + test + a button).

---

## Task 2 — Delete account (with warning) + full data purge  *(pre-public must-have)*
*(Combines your "delete full account with a warning" requirement with the GDPR
file-cleanup gap: deleting the account must delete the real files, not just rows.)*

**Goal.** A user can permanently delete their account from Settings. They see a
clear, scary warning first. On confirm, **everything of theirs is erased** — the
stored files, the database rows, and the auth user — and they're signed out.

**UI** (`SettingsModal.tsx` → existing **ACCOUNT** section): a red **"Delete
account"** button → a confirm dialog that:
- States it is **permanent and irreversible**;
- Lists what goes: *projects, saved plans, exports & downloaded files, plan/subscription, all account data*;
- Requires an **explicit confirmation** — user types their **email** (or the word
  `DELETE`) to enable the final red button. (Prevents accidents + stray clicks.)
- If they hold an **active paid plan**, note it and that it will be cancelled.

**API** — `POST /api/account/delete` (Node runtime, service role):
1. `verifyAuth`; require a **valid session** + `admin`. Re-check the typed
   confirmation value server-side (don't trust the client alone).
2. *(If applicable)* **Cancel any active Stripe subscription** via the existing
   billing integration, so deletion doesn't leave a dangling paid sub. (Test-mode
   today; wire the real cancel for live.)
3. **Purge storage first** — list and remove every object under the user's prefix
   in the `exports` bucket: `storage.from("exports").list("{userId}/", …)` →
   collect paths (paginate; recurse project subfolders) → `remove([...])`. This is
   the GDPR file-cleanup: the **bytes** go, not just the index rows.
4. **Delete the auth user** — `auth.admin.deleteUser(userId)`. This cascades every
   table with `on delete cascade` referencing `auth.users(id)`: `profiles`,
   `projects` (+ `project_inputs`/`project_outputs`/`export_history` via their own
   cascades), `tier_grants`, `token_grants`/`token_ledger`, `subscriptions`,
   `payments`, etc. **Audit before building:** grep every `references auth.users`
   / `references public.projects` and confirm each is `on delete cascade` (erase)
   or a deliberate `on delete set null` (anonymise). `ai_usage_log.user_id` is
   `on delete set null` — acceptable: it keeps de-identified COGS aggregates with
   **no personal content**. Document this choice in the PR.
5. Return `{ ok: true }`. Client signs out (`supabase.auth.signOut()`) and
   redirects to `/`.

**Order & failure handling.** Storage purge → Stripe cancel → `deleteUser`. If
storage purge partially fails, **still proceed** but log the leftover paths; add an
**orphan-sweep** backstop (below) so nothing lingers. `deleteUser` is the
point of no return — only call it once the above succeeded or was logged.

**Orphan-sweep backstop (small, recommended).** A protected admin/cron route
(mirror `cogs/alerts`' shared-secret pattern) that lists `exports` objects whose
top-level folder (`{user_id}`) no longer exists in `auth.users` and removes them.
Covers any blob a failed purge left behind. Runs weekly.

**Safety.** Destructive + irreversible → typed confirmation, server re-check,
service-role only, rate-limited. Log `{event:"account_deleted", userId, at}` (no
personal data) for operational traceability. **Effort:** M.

> Out of scope here (future): a **"Download my data"** export (GDPR portability).
> Note it exists as a sibling right; not required for launch.

---

## Task 3 — Capture after the response (don't make the user wait)
**Goal.** The export download returns **instantly**; saving the history copy runs
**after** the response, not inside it.

**Approach.** Use Next.js **`after()`** (`import { after } from "next/server"`,
stable in Next 15+ — confirm the exact import against
`node_modules/next/dist/docs` for this Next 16 build). Wrap the capture call:
```ts
after(() => captureExport({ ...args }));   // runs post-response, same request lifecycle
```
Keep `captureExport` **fail-open** (unchanged). The user gets their file the moment
the engine returns; the hash/upload/insert/prune happen afterwards.

**Cloud Run note.** Post-response work needs CPU during that window. Either set the
service to **CPU always allocated**, or keep **min-instances ≥ 1**, or accept that
`after()` completes in the brief keep-alive after the stream. For today's small
files this is a non-issue; document the setting. **Effort:** S (plus one infra flag).

> Full queue (Cloud Tasks / a `capture_jobs` table) is the *next* step if volume
> ever demands it — overkill now. `after()` is the right, efficient first move.

---

## Task 4 — Paginate the history list
**Goal.** The list stays fast with hundreds/thousands of exports.

**Approach — keyset (cursor) pagination** on the indexed `created_at` (more
efficient than `offset` at scale):
- **API** (`GET /api/downloads`): accept `?before=<ISO cursor>&limit=N` (default 25,
  max 100). Query `… where created_at < :before order by created_at desc limit N`.
  Return `{ items, nextCursor }` where `nextCursor` = the last row's `created_at`
  (or `null` when fewer than `limit` returned).
- **UI**: render the first page, show a **"Load more"** button (or infinite scroll)
  that appends the next page using `nextCursor`. Keep the existing `project_id`
  filter.

**Safety/efficiency.** Index `export_history (user_id, created_at desc)` already
exists → keyset scans are O(page). **Effort:** S–M (API tweak + list state).

---

## Task 5 — Stamp each export with the engine version
**Goal.** Each row records which engine build produced it, so an old file is
traceable to its engine (bridge until G11 "Model Versioning").

**Approach.**
- **Engine** (`startuplan-core`): add an **`X-Engine-Version`** response header on
  `/plan/export` (and ideally all AI routes) — value = the engine's git SHA or
  semver. The engine already exposes `version` in `/health`; surface the build SHA
  the same way it's baked into the web (an env stamped at deploy).
- **Web migration:** `alter table public.export_history add column engine_version text;`
- **Capture:** read the header in the export route, pass `engineVersion` into
  `captureExport`, store it.
- **UI (optional):** show it as a subtle tooltip on the row or a thin column; or
  only surface it when it differs from the current engine ("made with an earlier
  version").

**Safety.** Null when the header is absent (older engine) — purely additive.
**Effort:** S (engine header + column + wiring; UI optional).

---

## Task 6 — Alert when capture starts failing
**Goal.** Know automatically if the save-history step begins failing, instead of
discovering it by accident.

**Approach — structured logs + a GCP log-based metric + alert** (minimal code):
- In `exportHistory.ts`, on failure emit a **structured** line, e.g.
  `console.error(JSON.stringify({ event: "capture_failed", feature, reason }))`
  (and optionally a `capture_ok` line with timing).
- In GCP: create a **log-based metric** `downloads_capture_failed` matching
  `jsonPayload.event="capture_failed"`, then an **alert policy** (e.g. > N in 5 min
  → email/Slack). No app infra needed; it's ops config, documented in DEPLOY_STATE.
- Optionally surface a 24h capture-failure count on the existing `/admin/cogs` page.

**Effort:** S (structured logging) + ops config (no deploy).

---

## Summary & sequencing
| # | Task | Why | Effort | When |
|---|------|-----|--------|------|
| 1 | Delete a file from history | user control | S | now |
| 2 | Delete account + full purge (GDPR) | privacy; **pre-public** | M | before public launch |
| 3 | Capture via `after()` | instant downloads at scale | S | as traffic grows |
| 4 | Pagination | fast list at scale | S–M | as histories grow |
| 5 | Engine-version stamp | traceability | S | with/after G11 |
| 6 | Capture-failure alerting | operability | S | with first real traffic |

**Tests (ship-gates):** Task 1 — delete removes blob+row, cross-user `404`,
idempotent. Task 2 — purge enumerates+removes the user's objects, cascade erases
rows, `ai_usage_log` anonymised not orphaned-with-PII, confirmation required.
Task 3 — capture still records (now post-response). Task 4 — cursor paging returns
correct pages + `nextCursor`. All behind `DOWNLOADS_ENABLED`; full suite + RLS
coverage green.
