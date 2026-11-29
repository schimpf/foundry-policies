# Cycle Time Stopwatch Calculator: Average and Spread

> Cycle time stopwatch calculator: enter your time study readings and get the average, fastest, slowest and standard deviation in seconds.

- Web: https://apps.schimpf.es/time-study-stopwatch/cycle-time-stopwatch-calculator/
- App: Time Study Stopwatch, https://apps.schimpf.es/time-study-stopwatch/index.md
## How the answer is worked out

Enter one stopwatch reading per cycle, in seconds. The calculator returns the same basic statistics as the app:

- Average: the sum of all cycle times divided by the number of cycles.
- Fastest and slowest: the minimum and maximum reading.
- Standard deviation: the sample version, which divides by n - 1. It needs at least 2 cycles.

Cycles per hour is 3600 divided by the average cycle time in seconds. Readings are rounded to milliseconds.

A small standard deviation next to the average means the cycles are alike. A large one means the method, the operator or the way you split the work elements is not stable yet. Look at it before you apply a rating or an allowance.

## Worked example

Five cycles timed with a stopwatch: 61, 63, 60, 64 and 62 s.

- Average: 310 / 5 = 62.00 s
- Fastest 60.00 s, slowest 64.00 s
- Squared distances from the average: 1 + 1 + 4 + 4 + 0 = 10
- Standard deviation: the square root of 10 / 4 = 1.58 s
- Cycles per hour: 3600 / 62 = 58.06

The slowest cycle is 4 s above the fastest, and the spread is about 2.5% of the average.

## What the calculator leaves out

- It treats each reading as one whole cycle. It does not split a cycle into work elements.
- It does not apply a performance rating or a PF&D allowance, so the result is the observed time.
- It does not flag outliers or check how many cycles you need.

Time Study Stopwatch records every element of a cycle with a large lap button, keeps multiple cycles, and shows average, minimum, maximum and standard deviation per element. Stopwatch CSV export moves the readings to a spreadsheet. Rating, allowance and standard time are part of Time Study Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/cycle-time-stopwatch-calculator/
