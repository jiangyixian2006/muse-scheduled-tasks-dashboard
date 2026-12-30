# Muse Scheduled Tasks Dashboard（定时任务仪表盘）

A dashboard space for Muse that shows all your scheduled tasks and
reminders in one place: what runs next, what ran last, and what failed —
without asking the agent every time.

把 Muse 的全部定时任务和提醒收进一个看板：下一个跑什么、上次跑没跑、
哪个失败了，一眼看清，不用每次开口问 Agent。

## What it does / 功能

- **Next task countdown** — the soonest upcoming task with a live
  "in X hours Y minutes" countdown.
- **Four clickable stat cards** — total tasks / enabled / last run
  succeeded / last run failed. Tap any card to expand the matching list;
  failures show the task name, last-run time and failure reason, and
  tasks with no run record yet are counted separately (never guessed
  into success or failure).
- **Honest times** — approximate schedules display as a window
  ("约 09:30–10:30"), not fake minute precision. One-off tasks show
  "in x days"; expired one-offs move to a completed section.
- **Grouped view** — Today / This week / Later, with Later collapsible
  so far-future reminders don't take screen space.
- **Queue-mode operations** — pause / resume / change time / delete
  buttons on every task only enqueue a pending request; the agent
  executes it on the next user turn and writes back the result. The
  page shows queued state and lets you cancel. Idle cost: zero.
- **Freshness label** — "data updated at HH:MM" pinned at the top,
  highlighted yellow when the snapshot is over 24 hours old.

## How it works / 原理

The space stores a **snapshot** of the scheduled tasks in its own
database. A refresh starts a background agent task that re-reads the
real scheduled jobs and their run history, then saves a fresh snapshot
(tasks, last-run status/result, next-run time). The page renders the
snapshot; it never invents run results — a task that has not run yet
says "no run record".

Operation buttons cannot wake the agent by themselves on Muse, which
is why they are queue-mode: `queueOpRequest` writes a pending row, the
agent picks it up via `listOpRequests` at the start of the next
substantive user turn, performs the change on the real cron job, and
writes the outcome back with `resolveOpRequest`.

## Layout

- `docs/space-design.md` — design spec: UI, data model and the full
  action API, enough to rebuild an equivalent space.

## Notes and limits

- Built for Muse (full-stack web artifact + scheduled-task tools);
  the snapshot + queue protocol ports to other agents, tool names don't.
- Snapshot data is only as fresh as the last refresh; the freshness
  label exists so you can judge whether to trust it.
- Example task names in the spec are generic placeholders.

## Changelog

- 2026-12-30: motion + startup pass. Group expand/collapse and row
  reflow use Motion layout animation via `LazyMotion + m + domLayout`
  (layout without drag, strict mode) instead of the full Motion import;
  the four stat counters roll digit by digit (NumberFlow, respects
  reduced-motion). Reopening shows the last snapshot immediately with
  its snapshot-time label while a fresh one is fetched in the
  background — never presented as live data. The home-screen widget
  uses a slim glance-only code path. JS 466,298 → 445,402 B,
  CSS 50,474 → 39,540 B, first-paint requests still 4.
- 2026-12-25: unified tool-dashboard design language (light/dark
  tokens, 20/15/13 type scale, 44px touch targets, inline boot
  skeleton, collapsed groups mount on open only).

## License

MIT
