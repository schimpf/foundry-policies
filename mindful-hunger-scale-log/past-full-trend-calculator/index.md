# Past Full Trend Calculator for a Hunger Scale Log

> Compare Overfull after check-ins in the last 14 days with the 14 days before and see if the trend reads fewer, similar or more.

- Web: https://apps.schimpf.es/mindful-hunger-scale-log/past-full-trend-calculator/
- App: Mindful Hunger: Hunger Scale, https://apps.schimpf.es/mindful-hunger-scale-log/index.md
## How the trend is worked out

The app takes your after check-ins from the last 28 days and splits them in two halves: the earlier 14 days and the recent 14 days. In each half it works out the share of after check-ins rated Overfull (level 5).

Then it compares the two shares:

- Recent share lower than earlier share minus 10 percentage points: "fewer".
- Recent share higher than earlier share plus 10 percentage points: "more".
- Anything else: "similar".

If either half has no after check-ins, the app shows no trend.

## Worked example

Earlier 14 days: 10 after check-ins, 3 of them Overfull. The share is 30 %.

Recent 14 days: 8 after check-ins, 1 of them Overfull. The share is 12.5 %.

The difference is 17.5 points. The recent share is below 30 % minus 10 points (20 %), so the trend reads "fewer".

With 2 of 8 in the recent half (25 %), the difference is 5 points. That is within 10 points, so the trend reads "similar".

## What the calculator leaves out

- It takes counts you type. The app reads them from your saved entries and sorts them by date.
- It does not check that you have at least 5 check-ins in the 28 days.
- It does not cover the other patterns in the app: long gaps between meals and eating when not hungry. The [sometimes or often calculator](../often-or-sometimes-hunger-pattern-calculator/) covers how those are worded.

The trend describes what you logged. A forgotten after check-in is missing from its half, so a small number of entries can move the result a lot.

An interactive calculator is on the web page: https://apps.schimpf.es/mindful-hunger-scale-log/past-full-trend-calculator/
