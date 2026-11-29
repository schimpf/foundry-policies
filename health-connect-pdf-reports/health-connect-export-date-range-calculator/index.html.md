# Health Connect Export Date Range: How Far Back Can I Go?

> Find out which dates a Health Connect PDF export covers and whether a range needs the history permission. Check 7, 30, 90 days or your own dates.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/health-connect-export-date-range-calculator/
- App: BP: Blood Pressure Report, https://apps.schimpf.es/health-connect-pdf-reports/index.md
## How the range is worked out

Health Connect lets an app read the last 30 days of data by default. Older records need the extra history permission, which you grant once in Android.

The calculator follows the same rules as the Health Connect PDF Reports app:

- The presets (7, 30 and 90 days) end yesterday, so the report holds complete days only.
- The start is the end date minus the number of days, plus one.
- A range needs the history permission when its start is earlier than today minus 30 days.
- A custom range uses the dates you pick, and the end must not be before the start.

## Worked example

Today is 29 November 2026.

| Range | From | To | Days | History permission |
|---|---|---|---|---|
| 7 days | 22 Nov | 28 Nov | 7 | No |
| 30 days | 30 Oct | 28 Nov | 30 | No |
| 90 days | 31 Aug | 28 Nov | 90 | Yes |

The limit is 30 days before today, which is 30 October. The 30-day preset starts on 30 October, exactly on the limit, so it works without the extra permission. The 90-day preset starts on 31 August and does need it.

A custom range from 15 October to 28 November also starts before 30 October, so it needs the permission too.

## What the calculator leaves out

The calculator only checks dates. The app asks for the history permission when you choose a range that needs it, and it builds the PDF on your phone. It also:

- reads heart rate, blood pressure and sleep from Health Connect for the chosen dates
- shows a preview of the pages before you share or print
- adds a resting heart rate trend when the range has 14 days or more
- merges duplicate records when two apps wrote the same reading

Records only exist for the days an app wrote them to Health Connect. A long range does not create data that was never recorded.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/health-connect-export-date-range-calculator/
