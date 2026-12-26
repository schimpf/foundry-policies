# Next service due calculator: hours or date first

> Enter your service interval in days and hours or km to see which limit comes first, the date it falls on and whether the machine is overdue.

- Web: https://werkalio.com/equipment-maintenance-manager/next-service-due-calculator/
- App: Equipment Maintenance Log, https://werkalio.com/equipment-maintenance-manager/index.md
## How the answer is worked out

A service interval such as "every 100 hours or 180 days" has two limits, and the service is due at whichever you reach first.

- Due date = date of last service + interval in days
- Due meter total = meter total at last service + meter interval
- Meter left = due meter total − meter total now
- Expected meter date = today + (meter left ÷ average per day, rounded up)

The service is overdue once the due date has passed or the meter left is zero or below. On the due date itself it is due today and not yet overdue.

## Worked example

Today is 1 April 2027. A mower was last serviced on 2 November 2026 at 400 hours. The interval is 100 hours or 180 days, the meter now shows 470 and the mower runs 1.5 hours per day on average.

1. Due date: 2 November 2026 + 180 days = 1 May 2027, which is 30 days away.
2. Due meter total: 400 + 100 = 500 hours.
3. Meter left: 500 − 470 = 30 hours.
4. Days to get there: 30 ÷ 1.5 = 20, so around 21 April 2027.

The hours come first, 10 days before the date limit. With a warning 7 days ahead the mower is still on track.

## The three ways to be warned

| Setting | The job shows as due soon when |
|---|---|
| A set time ahead | the due date is within your number of days, or the meter left is within your number of hours or km |
| From how much it is used | the expected meter date is within your number of days (a job with only a date limit uses the date) |
| Whichever is earlier | any of the above is true |

## What the calculator leaves out

It checks one job at a time and takes your average as given. Use the interval from your manual or manufacturer. The result is no safety or compliance guarantee.

The Equipment Maintenance Manager app keeps the jobs for each machine, works out the average from the meter readings of the last 60 days and shows which machines are overdue, due soon or on track. A logged service sets the new starting date and meter total. Jobs that repeat after each service need the Pro subscription.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/next-service-due-calculator/
