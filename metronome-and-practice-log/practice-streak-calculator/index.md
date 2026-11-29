# Practice Streak Calculator for Your Practice Log

> Enter your last 14 days of practice and see your current and best streak, with the rules of the practice streak in Metronome and Practice Log.

- Web: https://apps.schimpf.es/metronome-and-practice-log/practice-streak-calculator/
- App: Metronome & Practice Log, https://apps.schimpf.es/metronome-and-practice-log/index.md
A practice streak counts how many days in a row you practiced. The rules decide the number: how much counts as a day, and when a missed day breaks the chain. This calculator uses the rules of the practice streak in Metronome and Practice Log.

## How the answer is worked out

1. A day counts when at least 60 seconds are logged on it.
2. Time from several sessions on the same day adds up.
3. The current streak counts back from today. If today has less than a minute so far, it counts back from yesterday. Today cannot break the streak before the day ends.
4. The best streak is the longest run of counted days in the period you entered.

In the app, a session belongs to the local day it started on.

## Worked example

The last 14 days, oldest first, in minutes: 20, 15, 0, 10, 25, 30, 0.5, 12, 15, 20, 0, 18, 22, and 0 for today.

- Today has no practice yet, so the count starts at yesterday.
- Yesterday (22) and the day before (18) count. The day before that has 0, so the chain stops.
- Current streak: 2 days. One minute today makes it 3.
- Runs of counted days: 2, then 3 (10, 25, 30), then 3 (12, 15, 20), then 2.
- The 0.5 minute day does not count, because it is under 60 seconds.
- Best streak: 3 days.

## What the calculator leaves out

- It reads 14 days you type in. The app reads your whole log, so the best streak covers all your history.
- The app logs time on its own. A session starts on play and ends on pause, and sessions under 30 seconds are ignored.
- The app splits time by piece and shows a 7-day chart on the Stats tab.
- You can edit or delete a session if the log is wrong, and the streak updates.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/practice-streak-calculator/
