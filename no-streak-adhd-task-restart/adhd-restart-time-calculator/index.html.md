# ADHD Routine Reminder Time After a Miss: Formula

> How an ADHD routine reminder is rescheduled after a miss. The four restart delays, the 18:00 evening rule, quiet hours and worked examples.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/adhd-restart-time-calculator/
- App: No-Streak: ADHD Task Restart, https://apps.schimpf.es/no-streak-adhd-task-restart/index.md
## The rule in one line

When you tap Restart, an ADHD routine reminder comes back at a time that depends on one setting, the restart delay. The regular schedule does not change. This page gives the formula for each delay, with examples you can check by hand. For the full method, see [how to restart a missed routine](../restart-missed-routine/).

The rules below are the ones No-Streak: ADHD Task Restart uses.

## Terms

- **Now** is the moment you tap Restart.
- **Reminder time** is the time of day you set for the routine, for example 08:00.
- **Quiet hours** are a window with no reminders. The default is 22:00 to 07:00.

## The four formulas

| Delay | Restart time |
|---|---|
| 1 hour | now + 1 hour |
| 2 hours | now + 2 hours |
| This evening | the later of 18:00 today and now + 1 hour |
| Tomorrow | reminder time on the next calendar day |

The default delay for a new routine is 2 hours.

### Why this evening has a "later of" rule

If you tap Restart at 09:00, the reminder comes at 18:00. If you tap at 17:40, 18:00 is only 20 minutes away, so the reminder comes at 18:40 (17:40 plus 1 hour). If you tap at 20:00, 18:00 has passed, so the reminder comes at 21:00. A restart is never less than 1 hour away with this delay.

## Quiet hours adjustment

After the restart time is worked out, the app checks it against quiet hours.

1. If the time is outside quiet hours, it stays.
2. If the time is inside quiet hours, it moves to the moment quiet hours end.
3. If the time is before the end (for example 03:00), the end is on the same day. Otherwise (for example 23:00), the end is on the next day.

With the default 22:00 to 07:00 window, a time of 23:00 becomes 07:00 the next day. A time of 03:00 becomes 07:00 the same day. If start and end are equal, quiet hours are off.

## Worked examples

All examples use the default quiet hours of 22:00 to 07:00.

| Tap time | Reminder time | Delay | Result |
|---|---|---|---|
| 10:15 | 08:00 | 2 hours | 12:15 today |
| 10:15 | 08:00 | 1 hour | 11:15 today |
| 10:15 | 08:00 | This evening | 18:00 today |
| 17:30 | 08:00 | This evening | 18:30 today |
| 21:00 | 08:00 | 2 hours | 07:00 tomorrow (23:00 falls in quiet hours) |
| 14:00 | 08:00 | Tomorrow | 08:00 tomorrow |
| 14:00 | 07:30 | Tomorrow | 07:30 tomorrow |

### One example in full

A weekly routine, "Water the plants", has a reminder time of 09:00 and the delay "Tomorrow". You skip it on Saturday and tap Restart at 14:00.

1. Delay is Tomorrow, so the restart time is 09:00 on Sunday.
2. 09:00 is outside quiet hours, so it stays.
3. The reminder comes back Sunday at 09:00.
4. The weekly schedule is untouched. The next planned Saturday still happens.

## When a routine counts as ready to restart

A routine becomes due at its reminder time. It shows as ready now for the next 30 minutes. After that it shows as ready to restart. Neither state is red or counted, and there is no overdue state. The home screen shows the earliest item due by the end of today, so a skipped routine moves to the top and stays there until you act on it.

## What Done does

Tapping Done on a routine moves it to its next regular occurrence after the later of now and its current due time. For a daily routine at 08:00 completed at 12:15, the next time is 08:00 the next day. For a one-off task, Done finishes it, and it is deleted after 7 days.

## Use it in the app

No-Streak: ADHD Task Restart applies these formulas for you. Pick a delay per routine and tap Restart in the app, the widget or the notification. The app has no streaks, no scores and no missed counter, and it stores your tasks only on your phone. There is a working calculator on the [restart a missed routine](../restart-missed-routine/) page.
