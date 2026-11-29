# Performance Rating Calculator for Time Study

> Performance rating calculator for a time study stopwatch: turn observed seconds and a rating into normal time, the step before standard time.

- Web: https://apps.schimpf.es/time-study-stopwatch/performance-rating-calculator/
- App: Time Study Stopwatch, https://apps.schimpf.es/time-study-stopwatch/index.md
## How the answer is worked out

Normal time is the time a trained worker needs at a normal pace. Each observation from the stopwatch is multiplied by its performance rating divided by 100. The results are averaged. A rating of 100% means normal pace, above 100% means faster than normal, and below 100% means slower.

The calculator accepts ratings from 50 to 200%, the same range as the app. It rounds to milliseconds, as the app does, and shows seconds with two decimals.

Rate each observation while you watch it. Rating the worker afterward from memory gives numbers that drift toward 100%.

## Worked example

One element, "Pick item", timed over three cycles:

| Cycle | Observed (s) | Rating (%) | Observed x rating (s) |
|---|---|---|---|
| 1 | 20 | 110 | 22.00 |
| 2 | 22 | 100 | 22.00 |
| 3 | 18 | 120 | 21.60 |

- Sum: 22.00 + 22.00 + 21.60 = 65.60 s
- Normal time: 65.60 / 3 = 21.87 s
- Observed average: (20 + 22 + 18) / 3 = 20.00 s

The operator was faster than normal on two of three cycles, so normal time is 1.87 s above the observed average.

## What the calculator leaves out

- It handles one element. A task with several elements needs a normal time per element, added up to the normal cycle time.
- It does not add an allowance for personal needs, fatigue and delays (PF&D). That step turns normal time into standard time.
- It does not keep your observations.

Time Study Stopwatch times every element with a large lap button and stores a rating per observation. Its Results screen shows the normal cycle time, the allowance and the standard time per cycle, and the stopwatch CSV export lists the normal time of each observation. Rating, allowance and standard time are part of Time Study Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/performance-rating-calculator/
