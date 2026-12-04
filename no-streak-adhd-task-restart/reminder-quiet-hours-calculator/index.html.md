# Reminder Quiet Hours Calculator for ADHD Routines

> Check if an ADHD routine reminder falls into quiet hours and when it moves to. Works with overnight windows like 22:00 to 07:00.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/reminder-quiet-hours-calculator/
- App: No-Streak: ADHD Task Restart, https://apps.schimpf.es/no-streak-adhd-task-restart/index.md
## How the answer is worked out

Quiet hours are a window of the day with no reminders. You set a start and an end. The app checks each reminder time against the window.

- If start and end are equal, quiet hours are off.
- If start is before end (for example 13:00 to 15:00), a reminder is inside when it is at or after the start and before the end.
- If start is after end (for example 22:00 to 07:00), the window crosses midnight. A reminder is inside when it is at or after the start, or before the end.

A reminder at exactly the end time is outside the window, so it is not moved.

A reminder inside the window moves to the moment the window ends. If it is before the end (after midnight), that is the same day. If it is at or after the start, the end is on the next day.

## Worked example

Quiet hours are 22:00 to 07:00, the app default.

| Reminder | Inside? | Result |
|---|---|---|
| 21:59 | No | 21:59 |
| 23:30 | Yes | 07:00 the next day |
| 03:00 | Yes | 07:00 the same day |
| 07:00 | No | 07:00 |

A routine with a reminder time of 23:30 is delayed by 7 hours 30 minutes. A reminder time outside the window, such as 21:59, avoids the delay.

## What the calculator leaves out

- The app applies this check to every reminder, including the one that comes back after Restart. A restart that lands at 23:00 moves to 07:00 the next day.
- The restart delay itself (1 hour, 2 hours, this evening or tomorrow) is worked out first. See the restart time calculator.
- The window is set once in Settings and applies to all routines.
- The app sends no overdue warnings later to make up for a delayed reminder, because it has no overdue state.

An interactive calculator is on the web page: https://apps.schimpf.es/no-streak-adhd-task-restart/reminder-quiet-hours-calculator/
