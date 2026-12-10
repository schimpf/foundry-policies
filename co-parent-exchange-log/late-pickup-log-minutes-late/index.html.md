# Late Pickup Log: How to Count Minutes Late

> How to record a late pickup in a custody log: the minutes-late rule, worked examples and a calculator for expected versus actual time.

- Web: https://apps.schimpf.es/co-parent-exchange-log/late-pickup-log-minutes-late/
- App: Exchange Log: Custody Log, https://apps.schimpf.es/co-parent-exchange-log/index.md
## The rule for minutes late

A late pickup log needs one number that anyone can recompute: the whole minutes between the agreed time and the time the handover happened.

Exchange Log uses this rule:

- Minutes late = whole minutes from the expected time to the handover time, rounded down.
- It never goes below 0. An early arrival counts as 0.
- A handover is marked late when it is at least 1 full minute after the expected time.
- Seconds are dropped. 17:30 to 17:42:50 is 12 minutes.
- A no-show stays a no-show, whatever the times say.

Both times are on the same local date, because the expected time is set as a time of day on the day of the handover.

## Worked examples

| Expected | Handover | Calculation | Result |
| --- | --- | --- | --- |
| 17:30 | 17:42 | 12 minutes | Late, 12 minutes |
| 09:00 | 09:00 | 0 minutes | On time |
| 09:00 | 09:00 and 59 seconds | 0 whole minutes | On time |
| 18:00 | 17:50 | Before the expected time | On time, 0 minutes |
| 08:15 | 09:40 | 85 minutes | Late, 85 minutes |

The second and third rows show why the rule rounds down. A handover 59 seconds after the agreed time is not recorded as a late minute.

## Calculator

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/late-pickup-log-minutes-late/

## What to write in the entry

A late entry in a custody handover log should hold four facts: the expected time, the actual time, the minutes late and the place. Add one line on what happened, for example whether you waited and whether you contacted the other parent.

Example:

> Drop-off, 2026-03-13, 08:15 expected, 09:40 actual, 85 minutes late. Waited at the school entrance from 08:10. Called once at 08:35, no answer.

Keep the call and the wait as facts. Leave out guesses about why it happened.

## No-shows

If the other parent does not come at all, mark the handover as a no-show and leave the minutes empty. Write the time you arrived, how long you waited and when you left. A no-show is counted separately from late handovers in the export.

## Find late handovers later

In Exchange Log you can filter the entry list to late handovers only. The PDF report lists every entry and counts late handovers and no-shows. The CSV has an expected_at column, a status column and a minutes_late column, so you can sort and count in a spreadsheet. Voided entries are counted apart and never as late or no-show.

[Custody log: what to write at each handover](../custody-log-what-to-write/) covers the other fields of an entry.
