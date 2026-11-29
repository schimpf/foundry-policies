# Practice Time Tracker, Weekly Total Calculator

> Add up your practice sessions for 7 days and see your total, with the 30-second rule of the practice time tracker in Metronome and Practice Log.

- Web: https://apps.schimpf.es/metronome-and-practice-log/practice-time-tracker-calculator/
- App: Metronome & Practice Log, https://apps.schimpf.es/metronome-and-practice-log/index.md
This calculator adds your sessions for the last 7 days with the logging rules of Metronome and Practice Log, so you can see what a practice time tracker would record.

## How the answer is worked out

1. Each session is a length in minutes. Several sessions on one day go in the same field, separated by commas.
2. A session under 30 seconds is not logged. The app ignores it, so a quick tempo test does not clutter the log.
3. The day total is the sum of the logged sessions.
4. The 7-day total is the sum of the 7 day totals. This matches the 7-day chart on the Stats tab.
5. Times show as whole minutes. Seconds are cut off.

## Worked example

Last 7 days, oldest first:

| Day | Sessions (min) | Logged |
|---|---|---|
| 6 days ago | 20, 15 | 35 min |
| 5 days ago | none | 0 min |
| 4 days ago | 25 | 25 min |
| 3 days ago | 10, 0.4 | 10 min |
| 2 days ago | 30 | 30 min |
| Yesterday | 12, 8 | 20 min |
| Today | 20 | 20 min |

- The 0.4 minute session is 24 seconds, so it is ignored.
- Total: 35 + 25 + 10 + 30 + 20 + 20 = 140 minutes, or 2 h 20 min.
- Practice happened on 6 of 7 days. The average is 20 minutes per day.

## What the calculator leaves out

- The app measures time itself. It starts on play and stops on pause, so you do not type anything.
- Each session keeps its piece (or "General"), time signature, last BPM and time-weighted average BPM.
- You can edit the length of a session in whole minutes, up to 24 hours, or delete it.
- The streak counts every day with at least one minute logged.
- The 12-week chart and tempo progress per piece belong to the Pro purchase.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/practice-time-tracker-calculator/
