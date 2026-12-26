# Equipment maintenance log: what to record

> Which fields an equipment maintenance log needs, an example entry, how to set service intervals, and how to keep the history usable.

- Web: https://werkalio.com/equipment-maintenance-manager/equipment-maintenance-log/
- App: Equipment Maintenance Log, https://werkalio.com/equipment-maintenance-manager/index.md
An equipment maintenance log is one history per machine that shows what was done, when, at what meter reading, by whom and at what cost. You can keep it in a paper logbook, a spreadsheet or an app. The fields below work in all three.

## Record the machine once

Write these down when the machine joins your fleet, so you don't have to repeat them in every entry:

- A name your crew uses, such as "Mower 2" or "Small excavator"
- Type and serial number
- Which meter it has: hours, kilometres or none
- The current meter reading
- Where it is and who is responsible for it

## What each log entry needs

| Field | Example | Why it helps |
|---|---|---|
| Date | 14 April 2026 | Calendar intervals count from it |
| Type | Service, repair or inspection | Separates planned work from breakdowns |
| Work done | Engine oil and filter changed | The next person knows what was covered |
| Meter reading | 438 h | Hour or kilometre intervals count from it |
| Parts | 1 oil filter, 2 l oil | Saves looking up part numbers again |
| Cost | 46.50 | Shows which machine is expensive to keep |
| Done by | Initials or name | Someone to ask about it |
| Notes and photos | "Left belt is cracked", receipt | Evidence and follow-up |

Write the entry at the machine. An oil change noted from memory on Friday often has no meter reading, and then the next hour-based service has no starting point.

## Set an interval for every recurring job

Take intervals from the manufacturer's manual for your exact model. Each job can be due by calendar, by meter, or by whichever comes first. A rarely used compressor may reach its date long before its hours, while a mower in mowing season reaches its hours first.

For each job, note the interval and when it was last done. The next due point is:

- Next due reading = reading at last service + hour or kilometre interval
- Next due date = date of last service + interval in days

If an oil change was done at 400 h and repeats every 50 h, it is due at 450 h. At 438 h you have 12 hours left.

## Keep the log usable

- Keep one history per machine. A single list for the whole fleet is hard to search when a buyer or insurer asks about one excavator.
- Record repairs as well as planned services, so a repeating fault shows up.
- When a meter is replaced or rolls over, note it, or later readings look wrong. The [hour meter log guide](../hour-meter-log/) shows the arithmetic.
- Look at the due points on a fixed day each week.

Some machines are also subject to legal inspections, and the rules depend on your country and the type of equipment. A maintenance log does not replace them.

## Keeping the log in Equipment Maintenance Manager

Equipment Maintenance Manager is an Android app that holds this log for each machine. You scan a QR label or an existing barcode, tap "Log service", tick the jobs you did and type the meter reading. Parts, cost, receipt photo and notes are optional. Entries are saved on the phone first, so you can log without signal, and they upload to the app's server when you are online.

The Home screen counts machines that are overdue, due soon or on track. For each schedule you choose date, meter, or whichever comes first. The meter can count hours or kilometres (the app has no miles setting).

You can make a service history PDF for one machine with date, type, work, meter, cost and who did it, export all services as CSV, and import your machine list from CSV with the columns name, category, serial, location, meter_unit, meter_value and notes.

Without the Pro subscription, the app holds up to 3 machines for one user, and a schedule is finished once you log its job. Pro covers up to 100 machines, schedules that repeat after each service and team sync for your crew.

Intervals and instructions come from you or the manufacturer. The app gives no safety or compliance guarantee.
