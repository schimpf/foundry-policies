# Quiet Hours Reminder Calculator for Nag Reminders

> Find out when a persistent reminder first sounds if quiet hours cover it, and which repeat alerts wait until the window ends.

- Web: https://apps.schimpf.es/persistent-reminder-pro/quiet-hours-persistent-reminder-calculator/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
Quiet hours stop alerts during a nightly window. A nag reminder that reaches the window waits and sounds again when the window ends. The calculator shows when that happens for your reminder time, retry interval and escalation mode.

## How the answer is worked out

The rules match the app:

- The window runs from the start time up to, but not including, the end time. It can span midnight, as in 22:00 to 07:00.
- If start and end are the same, or quiet hours are off, nothing is held.
- An alert that would sound inside the window moves to the end of the window.
- After that alert, the next gap comes from the escalation ladder. The attempt count keeps going, so a Gentle reminder does not start over.
- A reminder with the quiet hours override flag ignores the window.

## Worked example

Quiet hours are 22:00 to 07:00. A Gentle reminder with a 10 minute interval is set for 21:50.

| Alert | Time |
|---|---|
| 1 | 21:50 |
| 2 | 07:00 (next day, held from 22:00) |
| 3 | 07:10 |
| 4 | 07:20 |
| 5 | 07:25 |
| 6 | 07:30 |

Alert 1 sounds on time. The next one is due at 22:00, which is inside the window, so it waits 9 hours. The gaps after that follow the Gentle ladder: 10, 10, then 5 minutes.

A reminder set for 23:30 with the same window first sounds at 07:00, 7 h 30 min after the set time.

## What the calculator leaves out

- It assumes you ignore every alert. Done, Snooze or Stop end the nagging.
- It uses one time zone and does not cover daylight saving changes. The app keeps a reminder's own time zone and stays correct across DST.
- It cannot tell if your phone delays the alarm. The app flags only chosen reminders to override quiet hours and logs a missed alert with its reason.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/quiet-hours-persistent-reminder-calculator/
