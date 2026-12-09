# Gentle or Strong Escalating Reminder Calculator

> Check if a gentle or strong escalating reminder gets loud before your task is due. Enter the retry interval and how long the task can wait.

- Web: https://apps.schimpf.es/persistent-reminder-pro/gentle-or-strong-escalating-reminder-calculator/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
An escalating reminder shortens the gap between alerts and raises the volume the longer you ignore it. Gentle and Strong follow the same idea at a different speed. The calculator shows when each one reaches the loud alert, so you can compare that time with how long your task can wait.

## How the answer is worked out

Both modes use the retry interval as the base gap, plus a half gap and a fifth gap. No gap is shorter than 60 seconds.

- Gentle: three soft alerts at the base gap, three normal alerts at the half gap, then loud alerts at the fifth gap.
- Strong: one normal alert at the base gap, two at the half gap, then loud alerts at the fifth gap.

The loud step starts after the gaps before it add up. For Gentle that is 3 x base + 3 x half. For Strong it is base + 2 x half. The calculator compares that time with the limit you enter and counts the alerts that sound before the limit.

## Worked example

A bill is due today and a call must happen within 30 minutes. The retry interval is 10 minutes.

- Gentle gaps: 10, 10, 10, 5, 5, 5 minutes. The loud step starts at minute 45 (30 + 15). Three alerts sound before minute 30.
- Strong gaps: 10, 5, 5 minutes. The loud step starts at minute 20. Eight alerts sound before minute 30.

Strong is the better fit here, because Gentle only gets loud after the 30 minutes are gone. For a task that can wait 90 minutes, both modes get loud in time, and Gentle gives you the quieter start.

## What the calculator leaves out

- It assumes you ignore every alert. Done, Snooze or Stop end the nagging in either mode.
- It does not apply quiet hours, which can hold an alert until the window ends.
- It cannot tell if your phone delivers the alarm on time. Persistent Reminder has a reliability dashboard for permissions, exact alarms and battery settings, and the editor draws the steps of each ladder before you save.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/gentle-or-strong-escalating-reminder-calculator/
