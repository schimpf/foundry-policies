# Hour meter log: readings, rollover and service due

> How to keep an hour meter log, handle a rolled-over or replaced meter, and estimate the day the next service is due.

- Web: https://werkalio.com/equipment-maintenance-manager/hour-meter-log/
- App: Equipment Maintenance Log, https://werkalio.com/equipment-maintenance-manager/index.md
An hour meter log is a dated list of readings for one machine. With it you can tell how many hours are left until the next service and, from recent use, roughly which day that will be.

## What to write for each reading

| Date | Meter shows | Total hours | Note |
|---|---|---|---|
| 3 March | 392 | 392 | |
| 17 March | 415 | 415 | |
| 2 April | 440 | 440 | Photo of meter |

"Meter shows" is the number on the machine. "Total hours" is the machine's running total, which differs after a rollover or a meter swap. A photo of the meter settles later questions about a mistyped number.

Read the meter at the same moment each time, for example at every refuel or at the end of each week.

## Hours left until service

Hours left = hours at last service + service interval − current total hours

With a last service at 400 h, an interval of 50 h and a current total of 440 h, you have 400 + 50 − 440 = 10 hours left. At zero or below, the service is overdue.

## Estimate the due date

Take two readings from recent weeks and work out the average use per day:

Average per day = (newer total − older total) ÷ days between them

Days until due = hours left ÷ average per day, rounded up

From 392 h on 3 March to 440 h on 2 April is 48 hours in 30 days, or 1.6 hours per day. With 10 hours left, 10 ÷ 1.6 = 6.25, so the service is due in about 7 days. These are calendar days, so weekends are already part of the average. The estimate shifts when the season changes, which is a reason to use recent readings only.

## When the meter rolls over

A counter with a limited number of digits starts again at zero. A four-digit meter that showed 9,985 and now shows 12 has passed 10,000, so the total is 10,000 + 12 = 10,012 hours. Keep adding 10,000 to every later reading.

## When the meter is replaced

Add the last total of the old meter to every reading of the new one. If the old meter stopped at 3,240 and the new one shows 5, the total is 3,245. This assumes the new meter started at zero. If the replacement is a used meter, note its starting number and subtract it, or your total will be too high.

Without that note, a lower number looks like a typing error, and a service due at 3,250 h seems to be thousands of hours away.

## The hour meter log in Equipment Maintenance Manager

In this Android app you scan the machine's QR label, tap "Add reading" and type the number, with a meter photo if you want proof. A meter value entered with a service is saved as a reading too.

If a number is lower than the last one, the app asks "Rolled over" or "Replaced":

- Rolled over: it adds the highest number you entered for that meter. If that field is empty, it uses the next power of ten above the last reading (10,000 after 9,985).
- Replaced: it adds the old meter's last reading, so enter the new meter's numbers as shown. It assumes the new meter started at zero.

The app asks only when the number is lower. A replacement meter that shows a higher number than the old one is counted as normal use.

It averages daily use from the readings of the last 60 days, using the first and last of them. It needs two readings on different days with use between them. A job can be marked due soon a set number of days ahead (7 by default), a set number of hours ahead, or from the predicted date.

The meter can also count kilometres, for example on a trailer. Schedules that repeat after each service need the Pro subscription, which also raises the limit from 3 machines to 100.

For the other fields worth recording, see [what goes in an equipment maintenance log](../equipment-maintenance-log/).
