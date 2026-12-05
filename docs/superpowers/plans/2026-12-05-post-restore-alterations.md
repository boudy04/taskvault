# TaskVault Post-Restore Alterations Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:brainstorming before each task. This plan records **intended effects only** — the "how" is deliberately undecided and must be designed fresh during brainstorming (do not copy the deleted refactor branch or the Oct rebuild implementation). Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Status (2026-12-05):** NOT in the restored baseline. Baseline is `8dac053` (+ checklist commits) in `RESTORED-BASELINE-CHECKLIST.md`; verified absent there: token encryption, idempotency keys, baseVersion, member caching, local API replica (`tools/`), typed routes, coverage/lint gates.

**Goal:** Re-apply, from the restored baseline, every alteration originally wanted for TaskVault — expressed as intended end-states — designing the mechanism for each one fresh, better if possible, before coding it.

**Architecture:** Baseline architecture (unchanged starting point): single-activity Compose app; Room is the source of truth; every mutation writes locally and enqueues a pending op for WorkManager sync to the FastAPI task-api via Retrofit; settings in DataStore. These alterations harden that architecture; they do not replace it.

**Tech Stack:** Baseline pins — Kotlin 2.1.10, Compose BOM 2024.12.01, Room 2.6.1 (schema v6), Hilt 2.53.1, Retrofit 2.11.0 + kotlinx-serialization, WorkManager 2.10.0, DataStore Preferences 1.1.1, JUnit4/Truth/Turbine. New dependencies only if a brainstorm decision justifies one.

**Spec:** `docs/superpowers/RESTORED-BASELINE-CHECKLIST.md` (starting point + verification command); `docs/superpowers/plans/2026-08-25-taskvault-restructure.md` (original alteration list, OPEN items); `docs/refactor-handover.md` + `docs/refactor-issue-log.md` (intended behavioral effects, incl. accepted-not-fixed items); `docs/superpowers/specs/2026-08-22-taskvault-offline-client-design.md`. External evidence source: `p4-analysis.md` in the pre-restore backup (`D:\app\prject cv\p4-backup-20261205-114511\`) for idempotency/baseVersion/local-API/DataStore-singleton effects (lines 49-54, 163-164, 209, 297-298, 456-466, 563, 628-629).

## Global Constraints

- Effects first: every task starts with a brainstorm/design step that picks the mechanism and records it under `docs/superpowers/` before code changes.
- Zero behavior change **except** the intended effect named in the task.
- Baseline stays green: JDK 21 verification command in the checklist must pass (145 tests / 16 suites, plus legitimately added tests) after every task.
- Never weaken, skip, or delete a test to make a build pass.
- `local.properties` stays machine-local; no tokens/keys in the tree.

## Brainstorming — intended effects inventory

### A. Data integrity and sync honesty

- **E1 — `IN_PROGRESS` survives end-to-end.** A task in progress reads back as in-progress through storage, mapping, repository, and UI (today the baseline pins it collapsing to `TODO`).
- **E2 — Mutations are atomic with their queue entry.** Task row change and pending-op enqueue succeed together or not at all, including under a crash between the two writes; no orphan rows/ops.
- **E3 — Sync never crashes and never loops forever.** Bounded attempts with backoff; exhausted/corrupt ops park in a terminal, traceable failed state instead of retrying forever or crashing the worker.
- **E4 — Pull errors are honest.** Server 5xx is retryable (never reported as success); 401 is terminal and surfaced; failures reach the user through one consistent message path.
- **E5 — Never-synced rows sync safely.** An update-type op for a row the server has never seen resolves safely (created, or parked with a clear state) — never a crash, never silent loss.
- **E6 — Retries cannot duplicate server rows.** Every queued op carries its own idempotency identity so a retried create/update is deduped server-side.
- **E7 — Stale writes are detected, clocks are not trusted.** The server owns `version`/`updated_at`; the client sends the base version it edited from; reconciliation follows one documented rule when both sides changed. **(p3 side implemented 2026-12-05 in `41fde83`, unpushed — see Task 5.)**
- **E8 — Upgrades are safe for already-queued ops.** Ops queued by an older app version either migrate correctly or fail once, visibly — never silently send the wrong server id or drop a delete.

### B. Security and settings

- **E9 — Token encrypted at rest.** The bearer token is never stored in plaintext; a legacy plaintext token produces one clean re-login, never garbage auth headers. Settings API/behavior otherwise unchanged.
- **E10 — Exactly one settings store instance per file.** No "multiple DataStores active for the same file" failures in any process/test configuration.

### C. Boundaries and offline behavior

- **E11 — UI never talks to the wire.** All task/member data reaches ViewModels/screens through the repository as domain models (no wire DTOs in UI state); members are cached locally so team reads work offline, while member writes stay explicitly server-first. Auth is either moved behind the same boundary or the exception is a recorded decision.
- **E12 — Widget reads the same truth as the app.** The home widget gets its data through the repository path (same ordering/counts as the task list), not a private data back-door.
- **E13 — One home for every configuration constant.** Sync work names/tags, backoff, max attempts, database/store names, placeholder URL, and intent extras tuning points live in one place — no scattered literals.
- **E14 — One error→message mapping.** Every failure path reaches the user as a consistent, localized message (network / unauthorized / not-found / server / generic), with semantic cases (e.g. 403/409/422 on team actions) keeping their specific meanings; logging consistent, no debug prints left in sync paths.

### D. UI state and navigation

- **E15 — Uniform async UI state and one-shot events.** Screens share one state/event model; transient events (snackbar, navigation) fire once and don’t replay as stale state; business logic (overdue checks, name/color lookups, sync percentages) lives in ViewModels/utils where it is unit-testable, not in composables; no dead/no-op loading branches.
- **E16 — Compile-time-safe navigation.** Destinations are typed routes with typed arguments; no stringly-typed route names or duplicated literals.
- **E17 — One biometric prompt everywhere.** Lock gate and settings verification share a single prompt component with identical success/error behavior.

### E. Demonstrability without the dead backend

- **E18 — The app is demoable with no hosted server.** A dependency-free local API replica serves the same routes, JSON shapes, and status codes with deterministic seed data; the app’s default settings can point at it (emulator→host); a verification script proves the replica’s contract. (The original Railway instance is retired.)

### F. Quality gates and open product decisions

- **E19 — Lint enforced.** `lintDebug` passes with 0 errors; remaining warnings are profiled in a baseline file, not silently ignored.
- **E20 — Coverage regression gate.** A coverage floor measured from the real suite is enforced in the build (raise it only with tests, not by lowering silently).
- **E21 — Instrumented tests actually run.** `connectedDebugAndroidTest` plus a manual smoke pass (CRUD, sync, reminders, widget, biometric) executed on a device/emulator and recorded — before any release claim.
- **E22 — No dead API surface.** The unused register/login endpoints in the client API either are removed or kept by an explicit recorded decision (GAP-01 in the analysis).
- **E23 — Dropped work is visible.** When an op is parked as failed/dropped, the user can find out (notification or visible state) — today it would vanish silently into the queue table.
- **E24 — Re-lock behavior is a decided product rule.** Whether/when the app re-locks biometrically in the background is chosen deliberately and documented, not inherited by accident.
- **E25 — Docs stay truthful.** README/test counts and this folder’s plans are updated in the same changes that alter them.

**Already true at baseline (do not re-add):** queued payload is the `TaskDto` itself; shared snackbar collector exists; dead catalog dependencies pruned; README count accurate (145/16).

---

## Phase 1 — Foundations

### Task 1: Single home for constants, errors, and logging (E13, E14)

**Intended effect:** Tuning sync/db/store values or changing how failures surface touches one place; users always see consistent messages.

**Acceptance:** no scattered literals for the listed constants; every ViewModel/repository catch routes through the single mapper; semantic team errors (403/409/422) unchanged; no `println` in sync paths.

- [ ] Step 1 (Brainstorm/design): decide the constants home and mapper shape; record under `docs/superpowers/`.
- [ ] Step 2: pin current error strings/behavior with tests first.
- [ ] Step 3: implement smallest mechanism satisfying the effect.
- [ ] Step 4: Verify: `./gradlew :app:testDebugUnitTest` (JDK 21) green incl. new mapper tests.
- [ ] Step 5: Commit.

## Phase 2 — Model and data integrity

### Task 2: One task-shape mapping, IN_PROGRESS preserved (E1)

**Intended effect:** One mapping seam owns domain↔local↔wire conversions; `IN_PROGRESS` round-trips unchanged.

**Acceptance:** `LocalTask → domain → LocalTask` preserves status (new pinning test replaces the baseline collapse pin); adding a task field touches one mapping file.

- [ ] Step 1 (Brainstorm/design): decide the seam’s shape and what happens to the legacy `isCompleted` flag.
- [ ] Step 2: flip/add the IN_PROGRESS test first (red), then implement.
- [ ] Step 3: Verify: full unit suite green.

### Task 3: Atomic mutation + queue entry (E2, E8)

**Intended effect:** A mutation and its pending op are crash-atomically committed; queued ops from older app versions never send wrong ids.

**Acceptance:** crash-simulation test (failure between row write and op enqueue) leaves no orphan; legacy-payload behavior is tested and documented.

- [ ] Step 1 (Brainstorm/design): choose the atomicity mechanism available in the baseline stack; decide legacy-op handling.
- [ ] Step 2: crash test first, then implement. Verify: full unit suite green.

### Task 4: Robust, honest sync (E3, E4, E5, E7)

**Intended effect:** Bounded retries, parked terminal failures, honest pull outcomes, safe never-synced updates, and one documented reconciliation rule.

**Acceptance:** tests for max-attempts→failed, 5xx pull→retry (not success), 401→terminal, update-without-server-id→safe resolution, poison payload→parked.

- [ ] Step 1 (Brainstorm/design): decide outcome/state model and reconciliation rule (incl. updatedAt/version comparison).
- [ ] Step 2: failing tests per acceptance item, then implement. Verify: full unit suite green.

### Task 5: Idempotency and base-version contract (E6, E7)

**Intended effect:** Retried ops cannot duplicate server rows; stale edits are detected via the base version the client edited from — the server stays the version authority (phone clocks never compared).

**Acceptance:** retry of the same op produces one server row (proven against the real/replica API contract); a stale-base edit gets the documented conflict outcome.

**VERIFIED 2026-12-05 (p3 @ a40df46, `.worktrees/task-api`): neither is honored today.** No idempotency/baseVersion/version fields in `app/schemas.py` `TaskCreate:55` / `TaskUpdate:67` / `TaskRead:91` — extra fields are silently dropped (probe: `TaskUpdate{title, baseVersion, idempotencyKey}` stored only `{title}`), so a client sending them today gets `200` with **false protection**. No version/idempotency column in `app/models.py` `Task:64` (`updated_at:83` is never used as a precondition). Create (`app/routers/tasks.py:108`) unconditionally inserts — a retry after a timeout duplicates the task. Update via `_apply_update:33` is blind `setattr`+commit — concurrent edits are last-writer-wins lost updates, no 409/412. Notes POST (`:191`) appends blindly; re-DELETE (`:173`) returns 404. The only "idempotent" in `app/` is the startup `create_all` docstring (`app/main.py:19`).

**IMPLEMENTED 2026-12-05 in p3 `41fde83` (1 ahead of `origin/task-api`, NOT pushed; 112/112 tests pass incl. 15 new — independently re-run 2026-12-05 against local Postgres 16: `uv run pytest -q` → 112 passed, 2 deprecation warnings):** new `app/idempotency.py` store keyed per user+method+path+key (header `Idempotency-Key` or body `idempotencyKey`); same key+payload replays the original response (same 201 id, no duplicate, no double version bump; replayed DELETE = 204, not 404), same key+different payload = 409, concurrent-key race replays the winner via the unique constraint. Covered writes: POST /tasks, POST /tasks/{id}/notes, POST/DELETE /members, PUT/PATCH/DELETE /tasks/{id}. `Task.version` column (starts 1, SQLAlchemy `version_id_col` auto-increment, startup ALTER backfill, exposed in `TaskRead`); PUT/PATCH accept `baseVersion` (int or the `updated_at` value), PUT/PATCH/DELETE accept `If-Match`; stale → 409 with the current version and nothing applied; assignee status updates honor it too. Omitting both keeps the old unchecked behavior, so existing clients are unaffected. **Skipped/limits:** no true parallel-race test (`StaleDataError`→409 backstop coded but unexercised); keys never expire (`# shortcut:` in `app/idempotency.py:9`); POST /members/login deliberately exempt (replay storage would persist raw tokens — a retry just issues a fresh valid token). **Still TODO:** push/deploy p3, mirror the contract in the local replica (Task 9), and the client half (sends keys + baseVersion/If-Match) — do not claim production protection until pushed/deployed.

- [ ] Step 1 (Brainstorm/design): design the p3 side first (key store scope/TTL, version bump rules, conflict response shape), then the client split; mirror the contract in the replica (Task 9).
- [x] Step 2 (server side): p3 contract tests first, then implemented in `41fde83` — duplicate POST same key → one row / no duplicate note; stale-version PATCH → 409 unchanged; matching version → 200 and bumps.
- [ ] Step 2b (client + replica): client sends idempotency keys + baseVersion/If-Match per this contract; replica mirrors it (Task 9). Verify: p3 pytest green + client full unit suite green + replica verification script.

## Phase 3 — Security and settings

### Task 6: Token encrypted at rest (E9)

**Intended effect:** No plaintext token anywhere on disk; legacy plaintext yields one clean re-login.

**Acceptance:** stored value is ciphertext (test asserts format, not just round-trip); settings repository behavior/API unchanged for callers; round-trip tests pass.

- [ ] Step 1 (Brainstorm/design): choose mechanism against minSdk 21 (incl. API 21–22 path) and dependency cost; record decision.
- [ ] Step 2: failing format test first, then implement. Verify: settings tests + full suite green.

### Task 7: Single settings-store instance (E10)

**Intended effect:** One DataStore instance per file process-wide, in app and tests alike.

**Acceptance:** no multiple-active-DataStore failures in unit/instrumented runs; settings behavior unchanged.

- [ ] Step 1 (Brainstorm/design): decide where the single instance lives.
- [ ] Step 2: reproduction test first, then implement. Verify: full unit suite green.

## Phase 4 — Boundaries and demonstrability

### Task 8: Repository boundary, member caching, widget parity (E11, E12)

**Intended effect:** UI and widget read domain models only through the repository; members readable offline from cache; member writes explicitly server-first.

**Acceptance:** no `TaskApiService`/wire types in ViewModels/screens (grep-verifiable, auth exception decided+recorded); members round-trip test offline; widget state tests still green.

- [ ] Step 1 (Brainstorm/design): decide cache home (Room table vs store) and the auth exception.
- [ ] Step 2: failing boundary/offline tests first, then implement. Verify: full unit suite green.

### Task 9: Local API replica (E18)

**Intended effect:** The whole app is demoable/testable with zero hosted backend.

**Acceptance:** replica serves the documented routes/shapes/status codes with deterministic seed; verification script green; app default settings can target it from the emulator.

- [ ] Step 1 (Brainstorm/design): decide seed data and which contract the replica must mirror (real p3).
- [ ] Step 2: verification script first (red against a dead port), then implement. Verify: script green.

## Phase 5 — UI state and navigation

### Task 10: Uniform UI state and one-shot events (E15)

**Intended effect:** One state/event model on all screens; logic out of composables; no dead loading branches.

**Acceptance:** VM tests cover formerly-composable logic (overdue, lookups, sync math); one-shot event emission test; full suite green.

- [ ] Step 1 (Brainstorm/design): decide state/event shapes per screen.
- [ ] Step 2: tests first, then implement. Verify: full unit suite green.

### Task 11: Typed navigation routes (E16)

**Intended effect:** Destinations and arguments are compile-time typed; string route literals gone.

**Acceptance:** navigation tests pass on typed routes; no route strings remain outside the route definitions.

- [ ] Step 1 (Brainstorm/design): decide route representation compatible with JVM unit tests (no Android-only types in VM paths).
- [ ] Step 2: tests first, then implement. Verify: full unit suite green.

### Task 12: Shared biometric prompt (E17)

**Intended effect:** One prompt component/behavior for lock gate and sensitive-action verification.

**Acceptance:** both call sites use the shared component; compile green; behavior differences (none intended) recorded.

- [ ] Step 1 (Brainstorm/design): decide component API.
- [ ] Step 2: implement; Verify: compile + full unit suite green.

## Phase 6 — Gates and product decisions

### Task 13: Lint and coverage gates (E19, E20)

**Intended effect:** `lintDebug` 0 errors with profiled warnings; coverage floor measured from the real suite and enforced against regressions.

**Acceptance:** both gates run in the normal check build; floor number justified by a measured run recorded here.

- [ ] Step 1 (Brainstorm/design): measure first, then set floor/baseline.
- [ ] Step 2: wire gates; Verify: `./gradlew :app:lintDebug :app:testDebugUnitTest :app:jacocoTestCoverageVerification` green.

### Task 14: Instrumented tests and manual smoke (E21)

**Intended effect:** Device/emulator proof exists and is recorded, not assumed.

**Acceptance:** `connectedDebugAndroidTest` run recorded; smoke checklist (CRUD, sync, reminders, widget, biometric) signed off with date/device.

- [ ] Step 1: run on available emulator/device; record gaps as new tasks here.

### Task 15: Dead surface and visibility decisions (E22, E23, E24, E25)

**Intended effect:** No phantom endpoints; parked/failed sync work is user-visible; re-lock rule is deliberate; docs match reality.

**Acceptance:** each of the three decisions recorded under `docs/superpowers/` with its chosen outcome; README counts accurate after all tasks.

- [ ] Step 1 (Brainstorm/design): decide remove-vs-keep dead auth surface; notification vs in-app visibility; re-lock rule.
- [ ] Step 2: implement decisions; Verify: full unit suite green.

---

## Self-Review

**Spec coverage:** E1–E25 each map to exactly one task above (E2/E8→Task 3; E3–E5,E7→Task 4; E6,E7→Task 5; E9→Task 6; E10→Task 7; E11,E12→Task 8; E18→Task 9; E13,E14→Task 1; E1→Task 2; E15→Task 10; E16→Task 11; E17→Task 12; E19,E20→Task 13; E21→Task 14; E22–E25→Task 15). No effect is dropped; no baseline-true item is re-added.

**How-open scan:** Intentionally no prescribed classes/files/mechanisms — every task’s Step 1 is the brainstorm/design decision, per the 2026-12-05 direction (intended effect now, better “how” worked out then).
