# Service hours calculator: when is service due?

> Enter two hour meter or km readings and the meter total where service is due. Get the average use per day and the expected date.

- Web: https://werkalio.com/equipment-maintenance-manager/service-hours-date-calculator/
- App: Equipment Maintenance Log, https://werkalio.com/equipment-maintenance-manager/index.md
## How the date is estimated

The calculator takes your average use between two readings and carries it forward.

- Average per day = (latest total − earlier total) ÷ days between the readings
- Meter left = meter total where service is due − latest total
- Days until due = meter left ÷ average per day, rounded up
- Expected date = today + days until due

Both readings should come from the last 60 days. The days are calendar days, so weekends and days in the yard are part of the average.

## Worked example

A compact excavator showed 1,210 hours on 3 March 2027 and 1,255 hours on 2 April 2027. Today is 2 April, and the next service is due at 1,300 hours.

| Step | Calculation | Result |
|---|---|---|
| Hours used | 1,255 − 1,210 | 45 h |
| Days between readings | 3 March to 2 April | 30 days |
| Average per day | 45 ÷ 30 | 1.5 h |
| Hours left | 1,300 − 1,255 | 45 h |
| Days until due | 45 ÷ 1.5 | 30 days |
| Expected date | 2 April + 30 days | 2 May 2027 |

## When there is no estimate

You get the hours left but no date if both readings are from the same day, if the meter did not move, or if the earlier reading is more than 60 days old. A lower latest number usually means the meter rolled over or was replaced. Enter running totals that count on across the change.

The estimate moves when the work changes. A mower that runs daily in May and stands still in January needs fresh readings at the start of the season.

## What the calculator leaves out

It looks at one meter limit. A job that also has a date limit, such as an oil change every 100 hours or once a year, can be due earlier than the date shown here.

The Equipment Maintenance Manager app stores each reading with its date, with a photo of the meter if you want one. It averages the first and last reading of the past 60 days, checks date and meter limits together and can warn you a set number of days before the expected date.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/service-hours-date-calculator/
