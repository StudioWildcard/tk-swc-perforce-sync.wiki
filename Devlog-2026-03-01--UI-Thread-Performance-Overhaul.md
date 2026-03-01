# Devlog: UI Thread Performance Overhaul

**Date range:** February 27 - March 1, 2026
**Branch:** swc_main_ai
**Repos:** tk-swc-perforce-sync, tk-swc-framework-shotgunutils, tk-config-swc
**Issue:** [#5 - Identify and refactor operations that block the main/UI thread](https://github.com/StudioWildcard/tk-swc-perforce-sync/issues/5)

---

## Overview

Major overhaul of P4SG to eliminate UI freezes caused by synchronous Perforce operations running on the main thread. The work spans code cleanup, architectural refactoring, sync infrastructure rewrite, and entity-selection query offloading - touching all three repos over 12 commits.

**Before:** Clicking an entity in the tree froze the UI for 2-11 seconds. Starting a sync blocked the entire application. Cancelling a sync crashed the app with a segfault.

**After:** Entity selection is non-blocking (cached entities load instantly). Sync runs in background threads with real progress tracking and reliable cancel. The codebase is ~2,400 lines lighter and split into focused manager classes.

---

## Day 1 - Feb 27: Cleanup, Refactoring & Sync Infrastructure

### Code Cleanup (b5cc361)

Removed accumulated technical debt before the bigger changes:

- **Removed 40+ dead methods** (_original, _old, _bk suffixes) from dialog.py
- **Deleted 6 backup files** (submit_changelist_widget_bk*.py), log-tester.py, duplicate resources_rc
- **Removed ~213 lines of commented-out code** from dialog.py
- **Consolidated constants** - EXTENSION_TYPE_MAP, ACTION_MAP, STATUS_MAP centralized in constants.py
- **Shared utilities** - added local_to_depot() in utils.py, removed 8 duplicate path methods
- **Bug fixes** - threads.py (file_name scope), perforce_change.py (bare except), model_entitypublish.py (indentation), loader_action_manager.py (linux2 platform check), handle_perforce_data.py (typo)
- **Guard against non-list fstat returns** to prevent bool-object-is-not-iterable error

**Result:** dialog.py reduced from 11,815 to 9,434 lines (-20%)

### Manager Extraction (33d6534)

Broke up the 9,434-line dialog.py monolith into four focused manager classes:

| Class | Lines | Responsibility |
|-------|-------|---------------|
| PerforceSyncManager | 688 | P4 connection, sync operations, sync counting |
| ViewManager | 1,527 | View mode switching, column view, details pane, filtering |
| PublishIntegration | 2,036 | Publishing workflows, pending/submitted views, fix ops |
| EntityBrowser | 401 | Entity details, breadcrumbs, filesystem structure |

dialog.py reduced to ~4,838 lines serving as orchestrator. Managers communicate via Qt signals and callback injection.

### Real Sync Progress & Cancel (f8b8999)

Rewrote sync infrastructure to use P4Python P4.Progress and P4.OutputHandler APIs:

- **SyncMonitor class** combining Progress + OutputHandler with high-water mark for parallel transfer callbacks
- **Dry-run + parallel sync** in background thread - UI stays responsive
- **Cancel button** with immediate UI reset; parallel transfer threads wind down
- **Per-thread P4 connections** via create_thread_connection()
- **Deleted dead code:** _do_sync_files_threading_thread_2, _run_sync, threads.py, duplicate connection.py, UIWaitThread
- **Removed processEvents() calls** in favor of proper Qt signal/slot delivery

---

## Day 2 - Feb 28: Sync Cancel Stability & UI Polish

### Managed Thread Pool (7498e50)

Replaced P4 built-in --parallel sync (which spawns unkillable C++ threads) with our own thread pool:

- **Up to 16 workers**, each with its own P4 connection pulling from a shared queue
- **Writable file pre-check** - scans local files before sync, prompts user with Overwrite All / Skip These / Cancel Sync
- **Coordinator blocks** on threading.Event while user responds to clobber prompt
- Workers use -f flag only for files user chose to overwrite

### Cancel Crash Fix - Attempt 1 (cbb0d56)

cancel_sync() was calling p4.disconnect() on worker connections from the main thread while workers were in p4.run_sync() - a cross-thread access to P4Python C extension that caused a **segfault killing the application**.

**Fix:** Cancel now only sets _cancel_requested flag. Workers check between files and exit cleanly. Coordinator handles all P4 connection cleanup after workers join.

### Cancel Crash Fix - Attempt 2 (252f5d6)

Workers could still be mid-transfer on a large file when cancel was requested, blocking for minutes.

**Fix:** Added CancelProgress handler (P4.Progress subclass) attached to each worker connection. P4 calls progress.update() on the worker thread during file transfers. When _cancel_requested is set, update() returns 1, telling P4 to abort run_sync() immediately - even mid-transfer. Thread-safe and responsive.

### Cancel Crash Fix - Final (8673a10)

P4Python C extension still was not fully thread-safe even with the Progress approach in some edge cases.

**Fix:** Replaced P4Python run_sync() entirely with p4.exe subprocesses for file transfers. Cancel now calls process.terminate() - instant, reliable, no segfault risk. Closes [#4](https://github.com/StudioWildcard/tk-swc-perforce-sync/issues/4).

### UI Toolbar Improvements (17b7d9c)

- **Fix Selected/Fix All** moved from bottom toolbar to right-click context menu on Submitted tab
- **Multi-selection** enabled for changelists in Submitted tab
- **Show-sub-items** converted from checkbox to compact checkable QToolButton with folder icon
- **Progress bar** shrunk to fixed 100px, status format shortened to "n/N Files - X GB"

---

## Day 3 - Mar 1: Entity Selection Threading

### Sync Count Queries Off UI Thread (cd3782e)

refresh_entity_preset_tabs() was blocking the UI for ~12 seconds on startup by running sequential P4 fstat queries on the main thread.

**Fix:**
- **ThreadPoolExecutor** with 4 workers fans out P4 queries across threads
- **Per-thread P4 connections** via create_thread_connection(), disconnected in finally
- **Qt signal** (sync_counts_ready) delivers results to main thread for UI update
- **Replaced 5-second startup timer** with model data_refreshed signal + 2-second debounce - queries start when ShotGrid data actually loads
- **Hierarchy-agnostic tree walker** handles any configuration (with or without project root)

### Entity Selection P4 Queries Off UI Thread (d34bf18, dc9d9e8)

Clicking an entity in the tree ran multiple p4.run_fstat() calls synchronously, freezing the UI for 2-11 seconds.

**Fix:**
- **Background worker** (_perforce_data_worker) runs fstat queries with its own P4 connection
- **Generation counter** (_perforce_data_generation) discards stale results when user clicks faster than queries complete
- **Entity path cache** (_perforce_data_cache) - stale workers still cache their results, so revisiting an entity is instant
- **Deferred publish loading** - on cache miss, _load_publishes_for_entity_item is deferred until background P4 data arrives via _on_perforce_data_ready signal
- **Column view cleared** immediately on entity change to indicate loading state
- **ViewManager data attributes** initialized in __init__ to prevent AttributeError

### Framework: Prefetched fstat_dict Support (2a71292)

**Repo:** tk-swc-framework-shotgunutils

The framework ShotgunFindDataHandler.update_data() ran its own blocking P4 query even when the app already had the data.

**Fix:** Added set_prefetched_fstat_dict() to ShotgunFindDataHandler and ShotgunQueryModel:
- Callers supply pre-fetched fstat data before triggering load_data()
- update_data() skips _connect_P4() and uses the prefetched dict instead
- Dict is consumed once and cleared to prevent stale data on subsequent loads

**Critical detail:** ShotgunModel._load_data() creates a *new* ShotgunFindDataHandler every call, so set_prefetched_fstat_dict() must be called *after* _load_publishes_for_entity_item() returns (after the new handler is created).

---

## Config Release (tk-config-swc)

Updated app_locations.yml and frameworks.yml descriptors from type: dev to type: git_branch pointing to the release commits:

| Descriptor | Commit |
|-----------|--------|
| tk-swc-perforce-sync | d34bf18b6dbe2b57900f45d095e50decc693a502 |
| tk-swc-framework-shotgunutils | 2a71292a1f9048df7e1addbbf20b941065be3922 |

---

## Thread Safety Design

All background P4 work follows these patterns:

- **Per-thread P4 connections** via create_thread_connection(), always disconnected in finally
- **Pure helper functions** in background threads - local_to_depot() (string manipulation), PerforceSyncManager.create_key() (static method), constants.STATUS_MAP (read-only dict)
- **Snapshot copies** of mutable data (list(self._sg_data)) before passing to threads
- **Qt signals** for all cross-thread UI updates - widget modifications only happen on the main thread
- **Generation counter + entity_path check** - double protection against stale results

---

## Stats

| Metric | Value |
|--------|-------|
| Commits | 12 total (11 app + 1 framework) |
| dialog.py | 11,815 to ~4,838 lines (-59%) |
| UI freeze on entity click | 2-11s to 0s (cached) / non-blocking (first click) |
| Startup sync count delay | ~12s blocking to background with signal |
| Sync cancel | Segfault to instant clean termination |
| Issues closed | [#3](https://github.com/StudioWildcard/tk-swc-perforce-sync/issues/3), [#4](https://github.com/StudioWildcard/tk-swc-perforce-sync/issues/4), [#5](https://github.com/StudioWildcard/tk-swc-perforce-sync/issues/5) |
