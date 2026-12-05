# Restored Baseline Checklist — TaskVault (`p4`)

> This is the checklist of what the project **should look like**, taken from the
> restored version below. Future work in this folder must keep the tree matching
> this baseline unless a new entry here records an intentional change.

## Restored version (the baseline)

- [x] Source: `github.com/boudy04/taskvault` (the P4 project), branch `main`
- [x] Commit: `8dac0535d2c30b415dbeb241fdbfb8fda24cf9b2` — "docs: restore checkbox-syntax example in offline-client plan header" (2026-08-30)
- [x] Position: **before the refactor** — this is the merge-base the `refactor/taskvault-restructure` branch forked from; none of that branch's 22 commits are in this baseline
- [x] Restored into: `D:\app\prject cv\p4` (git clone, clean tree on `main`)
- [x] Previous (broken rebuild) tree backed up outside the project: `D:\app\prject cv\p4-backup-20261205-114511` (build outputs and `*.log` excluded)

## Verified working (proven locally, 2026-12-05)

- [x] `$env:JAVA_HOME="C:\Program Files\Eclipse Adoptium\jdk-21.0.12.8-hotspot"` then
      `.\gradlew.bat --rerun-tasks :app:compileDebugKotlin :app:testDebugUnitTest`
      → **BUILD SUCCESSFUL — 16 suites / 145 tests / 0 failures / 0 errors**
- [x] `local.properties` present with `sdk.dir=C:/Users/Admin/AppData/Local/Android/Sdk` (machine-local, gitignored)
- [ ] Instrumented tests (`connectedDebugAndroidTest`) — **not run** in baseline verification; needs a device/emulator
- [ ] GitHub Actions — **not green**: all 13 recorded CI runs on `main` (2026-08-22…29) concluded `failure`. Local suite green ≠ CI green; treat CI as a known-open item, not a baseline property

## Identity and build pins

- [x] Package / namespace / applicationId: `dev.boudy04.taskvault`
- [x] Modules (`settings.gradle.kts`): `:app`, `:shared-test` only
- [x] SDK: compileSdk 35, targetSdk 35, minSdk 21 (`gradle/libs.versions.toml`)
- [x] Stack pins: Kotlin 2.1.10, Hilt 2.53.1, Room 2.6.1, Retrofit 2.11.0, Compose BOM 2024.12.01, DataStore Preferences 1.1.1
- [x] Upstream base retained: Apache-2.0 `LICENSE` + AOSP attribution headers (from `android/architecture-samples`)

## What the app should look like (feature/architecture inventory)

- [x] Single-activity Jetpack Compose UI: tasks list, add/edit task, task detail, statistics, settings + team, auth/login, Glance home widget
- [x] Offline-first data layer: Room is the single source of truth; every mutation writes locally and enqueues a `PendingOpEntity`
- [x] Mutation→op policy in one seam: `PendingOpClassifier` (admin→UPDATE, member→STATUS, personal→none); queued payloads are `TaskDto`
- [x] Reminder policy in one seam: `ReminderEngine` behind `ReminderScheduler`, with injected `Clock`; due dates end-to-end (chips + time picker)
- [x] Mapping consolidated in `data/ModelMappingExt.kt`; `TaskDto` is a plain DTO
- [x] Sync: WorkManager unique-work drain of the pending-op queue via Retrofit (`TaskApiService`, Bearer auth), then pull + reconcile
- [x] Settings screen holds server URL + token in DataStore (documented defaults: Railway base URL, token `dev-token`)
- [x] Room schema **version 6** at this baseline
- [x] This baseline predates the refactor branch, so these refactor-only files must **not** be assumed present: `core/TokenCipher.kt` (token encryption), `data/TransactionRunner.kt`, `data/TaskRepository.kt` interface, `core/Constants.kt` / `core/ErrorMessages.kt`

## Test suites at baseline (16 suites, 145 tests)

- [x] `widget.WidgetStateTest`
- [x] `util.DueDatesTest`
- [x] `tasks.TasksViewModelTest`
- [x] `taskdetail.TaskDetailViewModelTest`
- [x] `sync.SyncEngineTest`
- [x] `statistics.StatisticsViewModelTest`
- [x] `statistics.StatisticsUtilsTest`
- [x] `settings.TeamViewModelTest`
- [x] `settings.SettingsViewModelTest`
- [x] `settings.DataStoreSettingsRepositoryTest`
- [x] `data.TaskMappingExtTest`
- [x] `data.source.network.RetrofitNetworkDataSourceTest`
- [x] `data.PendingOpClassifierTest`
- [x] `data.OfflineFirstRepositoryTest`
- [x] `auth.AuthViewModelTest`
- [x] `addedittask.AddEditTaskViewModelTest`

## Superpowers folder (`docs/superpowers/`) — keep intact

- [x] `plans/2026-08-22-taskvault-offline-client.md` — header checkbox example (`- [ ]`) present (line 3)
- [x] `plans/2026-08-25-taskvault-restructure.md` — status header present (mostly OPEN tasks at this baseline; the branch execution is *not* in this baseline)
- [x] `specs/2026-08-22-taskvault-offline-client-design.md`
- [x] `specs/2026-08-23-due-at-reminders-design.md`
- [x] `plans/2026-12-05-post-restore-alterations.md` — future intended effects (NOT in baseline; effects only, mechanism TBD per task)
- [x] This checklist: `RESTORED-BASELINE-CHECKLIST.md`
- [ ] Rule for future work: new plans/specs/reports go in this folder; update this checklist in the same change

## GitHub state

- [x] Public `main` already is `8dac053` — this is the version everyone sees
- [x] Local remote-tracking ref for `refactor/taskvault-restructure` deleted in this clone
- [x] Failed version deleted: `refactor/taskvault-restructure` branch deleted on GitHub 2026-12-05 (after `gh auth login` renewed the dead keyring/Mem/store tokens, all 401). `git ls-remote --heads origin` shows only `refs/heads/main`
- [x] This checklist pushed to `main` as the commit directly after `8dac053`

## Rules for working from this baseline

- [ ] Run the verification command above (JDK 21) before calling any change done; expect 145/16 green (plus whatever tests the change legitimately adds)
- [ ] Never weaken, skip, or delete a test to make a build pass — if a test looks wrong, stop and say why
- [ ] Keep `local.properties` machine-local; never commit tokens or keys into this tree
