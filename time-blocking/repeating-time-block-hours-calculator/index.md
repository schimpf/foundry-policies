# Time Block Schedule Calculator: Repeating Block Hours

> Count how often a repeating time block happens and how many hours it takes between two dates, for daily, weekday or custom days.

- Web: https://apps.schimpf.es/time-blocking/repeating-time-block-hours-calculator/
- App: Time Blocking Planner, https://apps.schimpf.es/time-blocking/index.md
## How the answer is worked out

A repeating block in the Time Blocking planner has a set of weekdays, a first day and an optional last day. A date gets the block when all three rules hold:

- The date is not before the first day.
- The date is not after the last day.
- The weekday of the date is one of the chosen weekdays.

The calculator walks through every date from the first to the last day and counts the dates that pass. The total time is that count times the block length. The weekly average is the total divided by the number of days, times 7.

The app offers Daily (all seven weekdays), Weekdays (Monday to Friday) and Custom weekdays. Tick the same boxes here to match them.

## Worked example

A 45 minute email block repeats on weekdays from 1 December 2026 to 31 December 2026. December has 31 days, and 1 December is a Tuesday.

| Week | Weekdays in range | Times |
|---|---|---|
| 1 to 4 Dec | Tue to Fri | 4 |
| 7 to 11 Dec | Mon to Fri | 5 |
| 14 to 18 Dec | Mon to Fri | 5 |
| 21 to 25 Dec | Mon to Fri | 5 |
| 28 to 31 Dec | Mon to Thu | 4 |

That is 23 times. 23 x 45 minutes is 1,035 minutes, or 17h 15m. Spread over 31 days, the average is 234 minutes (3h 54m) per week.

The result reads: "This block happens 23 times and takes 17h 15m in 31 days."

## What the calculator leaves out

- Holidays and days off. The calculator counts every matching date. In the app you skip one day by deleting a single occurrence, and the rest of the series stays.
- Changed occurrences. When you edit, move or resize one occurrence in the app, it becomes a one-off block and leaves the series.
- Open-ended series. The app lets a series run with no end date. Here you need a last day, up to 10 years after the first.
- The plan itself. The app shows each occurrence on the 24 hour timeline next to your other blocks, in one of 12 colors, and adds the day's total in the days list.
- Templates. You can save a block with a name, length and color as a template, then add it to any day without typing it again.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/repeating-time-block-hours-calculator/
