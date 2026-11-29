# Resting Heart Rate Trend Calculator for a Heart Rate Report

> Compare your resting heart rate on the first and last 7 days of a heart rate report and see the change in bpm, the same way the app calculates it.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/resting-heart-rate-trend-calculator/
- App: BP: Blood Pressure Report, https://apps.schimpf.es/health-connect-pdf-reports/index.md
## How the trend is worked out

The calculator compares two short windows of one report: the first 7 days and the last 7 days. Each window gets one number, the average of the daily resting heart rates in it, rounded to a whole bpm. The trend is the last average minus the first average.

- A negative change means the resting rate was lower at the end.
- A positive change means it was higher at the end.
- Days without a resting value are left out of the average and do not count as zero.

The windows must not overlap. A report needs at least 14 days for a trend, so a 7-day report shows none.

## Worked example

A 30-day report. The first 7 days have resting rates of 64, 63, 65, 62, 64, 63 and 66 bpm. The last 7 days have 61, 62, 60, 63, 61, 62 and 60 bpm.

| Window | Sum | Days | Average | Rounded |
|---|---|---|---|---|
| First 7 days | 447 | 7 | 63.86 | 64 bpm |
| Last 7 days | 429 | 7 | 61.29 | 61 bpm |

Change: 61 minus 64 is -3 bpm. The rounding happens before the subtraction, so the result is always a whole number.

## What the calculator leaves out

You type the daily values by hand. The Health Connect PDF Reports app reads them from Health Connect, takes the resting heart rate for each day, and merges duplicates when two apps wrote the same day. It also adds:

- the daily minimum, maximum and average heart rate
- the overall resting average for the whole period
- a trend chart in the heart rate report
- blood pressure and sleep in the same PDF, if you select them

The app shows recorded values only. It gives no diagnosis and no advice. A change of a few bpm can come from illness, caffeine, training, stress or a new watch, so bring the report to your doctor and let them interpret it.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/resting-heart-rate-trend-calculator/
