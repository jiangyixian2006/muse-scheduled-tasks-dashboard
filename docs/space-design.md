# Dashboard space design spec

The dashboard is a full-stack web space (Muse artifact) backed by its
own database. Its source is not part of this repo; this spec is enough
to rebuild an equivalent. All task names below are generic examples
(e.g. "Daily report email", "Weekly cleanup").

## UI

- **Freshness header**: "Data updated at HH:MM" pinned at the top;
  highlighted yellow when the snapshot is older than 24 hours. A manual
  refresh button starts a background re-read (see `refreshTasks`).
- **Next task card**: soonest upcoming enabled task, live countdown
  ("in 7 h 5 min"), its time window and cadence.
- **Four clickable stat cards**: total / enabled / last-run-succeeded /
  last-run-failed, each with a "view list" affordance. Tapping expands
  the matching list below (collapsible, large tap targets, open card
  outlined):
  - Failed list: task name, last-run time, failure reason (or
    "reason not recorded"); empty state "no failures".
  - Succeeded list: task name and last-run time.
  - A footnote counts tasks with no run record yet; they are in
    neither list.
- **Grouped task list**: Today / This week / Later (Later collapsible),
  plus a Completed section for expired one-off tasks.
- **Per-task row**: name, cadence, time display, enabled state,
  last-run status (failure in red), next-run countdown, and operation
  buttons: pause/resume, change time, delete. Queued operations show
  as pending on the row and in a banner, with cancel.
- **Honest times**: approximate schedules render as a window
  ("约 09:30–10:30"), never as a fake exact minute. One-off tasks show
  "in x days". Exact schedules (user named the time) render exact.

## Data model (snapshot)

- `tasks[]`: id, name, kind (daily/weekly/once/…), time, windowEnd,
  approx flag, weekday/date, enabled, note, lastRunAt, lastRunOk
  (true/false/null = no record), lastRunResult (short summary or
  failure reason), nextRunAt.
- `runs[]`: recent run records when available.
- `snapshotAt`, refresh status (running / attemptedAt / error).
- `op_requests[]`: queued operations — id, task reference, operation
  (pause/resume/change-time/delete), requested new time, status
  (pending/done/failed/cancelled), result note, timestamps.

## Queue protocol (important)

Buttons never change real cron jobs directly — a space cannot wake the
agent. Every operation button writes a `pending` op request. At the
start of the next substantive user turn, the agent calls
`listOpRequests`, executes pending operations on the real scheduled
jobs, writes outcomes back with `resolveOpRequest`, then refreshes
the snapshot. Idle cost: zero; no polling cron.

## Actions (server API)

- `getDashboard()` — stored snapshot: tasks, recent runs, snapshot
  time, refresh status, queued op requests.
- `refreshTasks()` — start a background agent task that re-reads the
  real scheduled tasks and run history and saves a fresh snapshot.
- `saveTaskSnapshot(snapshot)` — replace the stored snapshot; empty
  snapshots are rejected and old data kept.
- `seedSnapshot()` — load the initial real snapshot once; no-op when
  data already exists.
- `queueOpRequest(task, operation, newTime?)` — enqueue a
  pause/resume/change-time/delete request; does not touch the real
  cron job.
- `listOpRequests()` — queued requests, newest first, for the agent.
- `resolveOpRequest(id, status, note)` — agent writes back done/failed
  after executing on the real job.
- `cancelOpRequest(id)` — cancel a still-pending request from the UI.

## Refresh contract

The background refresh agent must read the real scheduled jobs (names,
schedules, enabled state, next run) and each job's latest run
(time, success/failure, short result or failure reason) and save them
via `saveTaskSnapshot`. Never fabricate a run result: jobs that have
not run yet get `lastRunOk = null` and display "no run record".

## Motion & startup (2026-12-30)

- Expand/collapse and row insert/remove use Motion layout animation
  loaded as `LazyMotion(strict) + m + domLayout` (layout without
  pan/drag); stat counters use NumberFlow digit rolling. 140–240 ms
  ease-out, transform/opacity only, instant under reduced-motion.
  Expanded content must be visible immediately — no opacity-from-zero
  on height animations (it can stick on the first frame).
- Reopen path: render the persisted last snapshot first, labelled with
  its snapshot time, then revalidate in the background. Stale data is
  always labelled; never presented as live.
- First paint stays 4 requests (HTML/CSS/JS + one `getDashboard`);
  collapsed groups (e.g. Later) do not mount rows until opened.
- Widget uses a glance-only module/CSS subset; unused widget-kit
  layouts must not enter the bundle.
- Structural budget check: JS 466,298 → 445,402 B,
  CSS 50,474 → 39,540 B. Verify with byte/request/mounted-row counts,
  not noisy wall-clock timings.
