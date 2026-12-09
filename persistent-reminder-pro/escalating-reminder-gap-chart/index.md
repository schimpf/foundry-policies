# Escalating Reminder Gap Chart and Formula

> See how an escalating reminder shortens the gap between nags, with a chart for 5 to 60 minute intervals and a worked example.

- Web: https://apps.schimpf.es/persistent-reminder-pro/escalating-reminder-gap-chart/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
An escalating reminder repeats until you act, and the longer you wait, the sooner the repeats come and the stronger they sound. This page shows the exact steps Persistent Reminder uses, a chart for common intervals, and a calculator so you can check your own interval before you save a reminder.

## The three escalation modes

Every reminder has a retry interval, the gap between nags. The escalation mode decides how that gap changes while the reminder stays unanswered.

- **Steady**: the gap never changes and every alert has normal strength.
- **Gentle**: starts with soft alerts, then shortens the gap twice and ends loud.
- **Strong**: reaches shorter gaps and the loud alert after only a few repeats.

Done, Snooze and Stop end the nagging in every mode. A finished reminder does not alert again.

## The formula

The app takes your retry interval as the base gap and derives two shorter gaps from it:

- Half gap: base divided by 2
- Fifth gap: base divided by 5
- No gap is shorter than 60 seconds, so a short interval stays at 60 seconds.

The step depends on how many alerts have already been shown for the current occurrence.

| Alerts already shown | Steady | Gentle | Strong |
|---|---|---|---|
| 0 | base, normal | base, soft | base, normal |
| 1 | base, normal | base, soft | half, normal |
| 2 | base, normal | base, soft | half, normal |
| 3 | base, normal | half, normal | fifth, loud |
| 4 to 5 | base, normal | half, normal | fifth, loud |
| 6 and more | base, normal | fifth, loud | fifth, loud |

## Worked example: a 10 minute interval

You set a reminder to take medication with a retry interval of 10 minutes.

- Base gap: 10 minutes (600 seconds)
- Half gap: 5 minutes (300 seconds)
- Fifth gap: 2 minutes (120 seconds)

With Gentle, the first three alerts come every 10 minutes and are soft. Alerts 4 to 6 come every 5 minutes at normal strength. From the seventh alert on, the gap is 2 minutes and the alert is loud. The loud step starts 45 minutes after the first alert (3 x 10 + 3 x 5).

With Strong, the first gap is 10 minutes, the next two are 5 minutes, and from the fourth alert on the gap is 2 minutes and loud. The loud step starts 20 minutes after the first alert (10 + 5 + 5).

## Gap chart for common intervals

Time until the loudest step is counted from the first alert.

| Retry interval | Half gap | Fifth gap | Loud after (Gentle) | Loud after (Strong) |
|---|---|---|---|---|
| 5 min | 2.5 min | 1 min | 22.5 min | 10 min |
| 10 min | 5 min | 2 min | 45 min | 20 min |
| 15 min | 7.5 min | 3 min | 67.5 min | 30 min |
| 30 min | 15 min | 6 min | 135 min | 60 min |
| 60 min | 30 min | 12 min | 270 min | 120 min |

The 10 minute Gentle ladder reads like this, in minutes between alerts: 10, 10, 10 (soft), 5, 5, 5 (normal), then 2 (loud).

## Calculator

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/escalating-reminder-gap-chart/

## Choosing a mode

- Use Steady for a task where the same prompt every few minutes is enough, such as watering plants.
- Use Gentle for routines you usually do on your own, so the early alerts stay quiet.
- Use Strong for time-sensitive tasks, such as a bill due today or a follow-up call.

## Quiet hours

Quiet hours default to 22:00 to 07:00 and can span midnight. An alert that falls inside the window waits until the window ends. A single reminder can override quiet hours when you flag it.

## Set it up in the app

1. Open a reminder and set the retry interval.
2. Pick Steady, Gentle or Strong. The editor draws the steps as a graph before you save.
3. Save. The nagging starts at the reminder time and continues until you tap Done, Snooze or Stop.

You can also set the interval by typing it. See [nag reminder phrases for quick add](../nag-reminder-quick-add-phrases/). If alerts arrive late on your phone, see [why a persistent reminder does not go off on time](../persistent-reminder-not-going-off-android/).
