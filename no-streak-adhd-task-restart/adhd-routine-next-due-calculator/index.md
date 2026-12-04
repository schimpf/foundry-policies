# ADHD Routine Schedule: When Is It Due Next?

> Pick daily, weekly or custom days, a reminder time and when you tap Done. See the next due date of your ADHD routine. No streak, no missed count.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/adhd-routine-next-due-calculator/
- App: No-Streak: ADHD Task Restart, https://apps.schimpf.es/no-streak-adhd-task-restart/index.md
## How the answer is worked out

Tapping Done on a routine moves it to its next regular occurrence. The app takes the later of two moments, now and the current due time. It then looks for the first day, starting with that day, where two things are true:

1. The day is one of the routine's days. Daily routines use every day. Weekly and custom routines use the days you ticked. If no day is ticked, every day counts.
2. The reminder time on that day is strictly after that moment.

The search covers up to 8 days, so a routine with at least one day always has a next time.

Because the later moment is used, finishing a routine early does not pull the next due time forward. If you tap Done at 06:00 on a daily routine due at 08:00, the next time is 08:00 the next day.

## Worked example

A custom routine, "Take vitamins", repeats on Monday, Wednesday and Friday at 08:00.

- Tap Done on Monday at 12:15. Monday 08:00 is already past, Tuesday is not a routine day, so the next time is Wednesday 08:00.
- Tap Done on Friday at 07:00, with Friday 08:00 as the due time. The moment used is Friday 08:00 (the later one). That is not strictly after itself, so the next time is Monday 08:00.

## What the calculator leaves out

- A weekly routine in the app has one day. Custom has any number of days.
- Restart does not use this rule. It brings an item back after its restart delay and leaves the regular schedule alone.
- A one-off task has no next time. Done finishes it, and the app deletes it after 7 days.
- Quiet hours (22:00 to 07:00 by default) can push the reminder later than the time shown here.
- The app keeps no history of completions, so there are no streaks to break. It is a no streak habit tracker for ADHD routines.

An interactive calculator is on the web page: https://apps.schimpf.es/no-streak-adhd-task-restart/adhd-routine-next-due-calculator/
