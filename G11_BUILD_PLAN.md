# G11 — Plan schema-version migration path: Build Plan

**StartUPlan · 2026-12-04.** Keep already-saved plans openable after the `PlanInput`
contract changes, so a future schema change never orphans a plan a user stored earlier.
**Pre-public** (not a beta blocker on its own, but it must land *before* real users save
plans). Web-owned; no engine change to ship the framework.

> **In one line:** add a converter that upgrades an old saved plan to the current format
> when it's opened — the way Word opens an old `.doc` and silently brings it up to date.

---

## 1. What it's about (plain words)

When someone saves a plan, the web serialises it to the shared **`PlanInput` contract**
and stores that JSON in `project_inputs.inputs`, with a `schema_version` label beside it.
Over time the format changes (a field renamed, a unit changed, a block restructured) —
call today's shape "v1" and a future one "v2". A plan saved months ago still sits in the
DB as **v1**, but the app and the engine only understand **v2**. Without a converter, that
old plan opens wrong (fields silently lost) or won't open at all (the engine rejects the
unfamiliar shape). G11 is the converter + the plumbing around it.

---

## 2. Current state (evaluated in the code)

| Fact | Where | Consequence |
|---|---|---|
| `inputs jsonb` + `schema_version INT NOT NULL DEFAULT 1` | `supabase/baseline_schema.sql` (`project_inputs`) | the version label exists… |
| **Save stamps `schema_version: 1` hard-coded** | `src/lib/planStore.ts` `savePlan` (~L84) | …but it's never *computed* — always 1 |
| **Load never selects `schema_version`** and calls `deserializeInputToProject(inputs)` with no version step | `src/lib/planStore.ts` `loadPlans` (select L148, deserialize L168) | the label is **write-only, never read**; there is **no migration layer at all** |
| Engine `PlanInput` + ~18 nested models are `ConfigDict(extra="forbid")` | `core/schema.py` | on compute/export the engine **rejects** a stored blob carrying a now-removed/renamed key → an old plan **won't open** |
| Serialise / deserialise seam already exists | `planSerializer.ts` · `planDeserializer.ts` | the natural, single place to hook migration in |

**Net:** `schema_version` is stamped `=1` and never looked at. The day `PlanInput` changes,
v1 plans break. Today v1 is the only version in the wild, so the framework starts **empty**
— which is exactly why it's cheap to add now and expensive to retrofit later.

---

## 3. The solution & why it's shaped this way (plain words)

A small, **forward-only** migration layer at the serialise/deserialise seam. Five pieces,
each chosen to **never corrupt a user's saved work**:

1. **Convert the raw saved text first, before the app loads it.** The saved plan is just
   JSON; the app and engine only understand the *newest* format, so we upgrade the raw JSON
   to the current shape and *then* deserialize. Loading first would already choke.
2. **Only ever upgrade (old → new), never downgrade.** Converters go forward: 1→2→3. We
   never turn a new plan back into an old one. A plan *newer* than the running app → show
   **"please update the app"**, don't mangle it. One direction = half the code, no edge cases.
3. **Each converter is a tiny, pure step.** One function per version jump; takes old data,
   returns upgraded data, touches nothing else. Compose them in a row for a very old plan.
   Boring = testable = no surprises.
4. **Convert on open; persist the upgrade on the next normal save (lazy write-back).** No
   big risky batch rewrite of everyone's plans. Upgrade **in memory** on read; the upgraded
   version is written only when the user next saves anyway. No downtime, nothing to roll back.
5. **If a conversion ever fails, don't touch the stored plan.** Never overwrite the original
   with a half-finished conversion — worst case the user sees a clear "couldn't open this
   plan" and their data stays intact for us to fix. Never silent data loss.

**Responsibility split:** the **engine stays stateless about versions** (it only knows the
newest shape); the **web owns migration** because it holds the saved plans and the user
identity. Clean, and it keeps the engine simple.

---

## 4. File-by-file changes

### 4.1 `src/lib/planSchemaVersion.ts` (new) — one source of truth
```ts
/** Bump this whenever the stored PlanInput shape changes, and add the matching
 *  migrator + a fixture. v1 = the launch baseline. */
export const CURRENT_SCHEMA_VERSION = 1;
```

### 4.2 `src/lib/planMigrations.ts` (new) — the converter registry
```ts
import { CURRENT_SCHEMA_VERSION } from './planSchemaVersion';

export class PlanMigrationError extends Error {}
type PlanJson = Record<string, unknown>;
type Migrator = (j: PlanJson) => PlanJson;        // pure · additive · vN → vN+1

// Empty at launch (v1 is the baseline). Example of a future entry:
//   1: (j) => ({ ...j, newField: derive(j) }),   // v1 → v2
const MIGRATORS: Record<number, Migrator> = {};

/** Upgrade a raw stored blob to CURRENT. Pure; never mutates `raw`. */
export function migratePlanInput(raw: PlanJson, fromVersion: number): PlanJson {
  let v = Number.isFinite(fromVersion) ? fromVersion : 1;
  let j = raw;
  if (v > CURRENT_SCHEMA_VERSION)
    throw new PlanMigrationError(`stored v${v} is newer than app v${CURRENT_SCHEMA_VERSION}`);
  while (v < CURRENT_SCHEMA_VERSION) {
    const m = MIGRATORS[v];
    if (!m) throw new PlanMigrationError(`missing migrator v${v}→v${v + 1}`);
    j = m(j); v += 1;
  }
  return j;
}
```

### 4.3 `src/lib/planStore.ts` — wire it into load & save
- **`loadPlans`** (L148, L168): add `schema_version` to the select and the `InputRow`
  type; between fetching the row and deserialising, run
  `const migrated = migratePlanInput(pi.inputs as PlanJson, pi.schema_version ?? 1)` then
  `deserializeInputToProject(migrated, …)`. Wrap in try/catch: on `PlanMigrationError`
  **skip that one project** with a logged warning and a non-destructive "couldn't open"
  marker — never crash the whole load, never overwrite.
- **`savePlan`** (L84): replace the hard-coded `schema_version: 1` with
  `schema_version: CURRENT_SCHEMA_VERSION`. Since an opened plan was migrated in memory,
  the next save writes back the upgraded version (lazy write-back).

### 4.4 No DB migration needed
The `schema_version` column already exists (`baseline_schema.sql`). G11 is pure web logic;
nothing to run in Supabase.

---

## 5. Tests — `src/lib/planMigrations.test.ts` (+ fixtures)
- **Fixtures:** a frozen stored blob per historical version (`fixtures/plan_v1.json`, …).
  Each migrates to a shape that (a) `deserializeInputToProject` accepts and (b) round-trips
  through `serializeProjectToInput` back to a **valid current `PlanInput`**.
- **Missing migrator:** a gap in the chain (vN with no `MIGRATORS[N]`) throws `PlanMigrationError`.
- **Newer-than-current blob:** `migratePlanInput(raw, CURRENT+1)` throws (no silent corruption).
- **Purity:** every migrator returns new data and does **not** mutate its input.
- **No-op at baseline:** a v1 blob at `CURRENT_SCHEMA_VERSION = 1` passes through unchanged.
- **Round-trip golden:** serialise a current project → stamp `CURRENT` → reload → identical.
- Extends the existing `planSerializer.test.ts` / `planDeserializer.test.ts` discipline.

---

## 6. Keeping it honest going forward (the discipline + a drift guard)
- **The one rule:** *when you change `PlanInput`, bump `CURRENT_SCHEMA_VERSION`, add a
  `v(n→n+1)` migrator, and add a fixture.* Put it as a comment on `CURRENT_SCHEMA_VERSION`
  and in `planInput.ts`.
- **Drift guard (recommended):** a CI **parity test** asserting the web serialiser's output
  validates against the engine's live `PlanInput` (mirrors the engine's
  `tests/test_view_contract_parity.py`). Today the only validation is the live compute
  round-trip (engine `extra="forbid"`); a dedicated test catches a serialiser↔engine drift
  *before* it ships, which is also what tells you a version bump is due.

**Scope note:** the version governs **`inputs`** (the engine contract — the only strict,
breakable one). The sibling jsonb columns (`scenario_config`, `mc_config`, `founder_inputs`)
are UI-owned and already tolerant (seeded from defaults), so they're lower-risk; the same
registry can migrate them later if a change ever needs it.

---

## 7. Rollout & risk
- **Ship-safe:** at launch the registry is empty and `CURRENT_SCHEMA_VERSION = 1`, so the
  path is a pass-through — **zero behaviour change today**, it just starts reading the label
  it already writes. The value is entirely in being **in place before the first schema change**.
- **Effort:** **Small–Medium** — two new small files, ~15 lines of wiring in `planStore.ts`,
  the test + fixtures. No engine change, no DB migration.
- **Risk:** low. The only failure mode (a bad/old blob) is handled non-destructively
  (skip + "couldn't open", never overwrite). Forward-only + pure migrators are trivial to test.
- **Unblocks:** **G12 "My Downloads"** (faithful re-download needs a pinned, migratable
  snapshot) and **Model Versioning** (same migrator registry). Do G11 first so both are cheaper.

> **Net:** a cheap, high-leverage insurance policy — add the frame while v1 is the only
> version alive, and no customer's saved plan ever dies to a schema change again.
