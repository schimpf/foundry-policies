# Persistent Reminder Nag Count Calculator

> See how many times a persistent reminder nags you in the first hour or any window, for Steady, Gentle and Strong escalation.

- Web: https://apps.schimpf.es/persistent-reminder-pro/persistent-reminder-nag-count-calculator/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
A persistent reminder repeats until you tap Done, Snooze or Stop. How often it repeats depends on the retry interval and the escalation mode. The calculator counts the alerts that sound before a moment you choose, for example the first 60 minutes.

## How the count is worked out

The first alert sounds at minute 0. After each alert, the app waits one gap and sounds the next one. The gap comes from the retry interval (the base gap):

- Steady: every gap equals the base gap.
- Gentle: base gap for alerts 1 to 3, half the base gap for alerts 4 to 6, a fifth of the base gap from alert 7 on.
- Strong: base gap after alert 1, half the base gap after alerts 2 and 3, a fifth of the base gap from alert 4 on.
- No gap is shorter than 60 seconds.

The calculator adds up gaps until it passes the time you entered. Every alert that starts before that time counts. Alerts at the fifth gap are the loud ones.

## Worked example

You set a 10 minute retry interval for a medication reminder and ignore it for 60 minutes.

| Mode | Alerts before minute 60 | Loud alerts |
|---|---|---|
| Steady | 6 | 0 |
| Gentle | 14 | 8 |
| Strong | 23 | 20 |

Gentle sounds at minutes 0, 10, 20, 30, 35, 40, 45, 47, 49 and so on until 59. The first six are soft or normal, the other eight are loud. Strong sounds at 0, 10 and 15, then every 2 minutes from minute 20 to 58.

## What the calculator leaves out

- It assumes you ignore every alert. Done, Snooze or Stop end the nagging in the app.
- It ignores quiet hours. An alert that lands inside the window waits until the window ends. The [quiet hours calculator](../quiet-hours-persistent-reminder-calculator/) shows that case.
- It does not know if your phone delays an alarm. The Persistent Reminder reliability dashboard checks notification permission, exact alarms, battery optimization and the notification channel, and the missed-fire log records the reason when an alert comes late.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/persistent-reminder-nag-count-calculator/
