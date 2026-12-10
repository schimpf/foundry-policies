# Custody Log Late Handover Count and Minutes Calculator

> Enter the times from your custody handover log and see how many handovers were late, on time, no-show or voided, and the total minutes late.

- Web: https://apps.schimpf.es/co-parent-exchange-log/late-handover-count-calculator/
- App: Exchange Log: Custody Log, https://apps.schimpf.es/co-parent-exchange-log/index.md
## How the count is worked out

Enter one handover per line: the expected time, the time the handover happened, and the word noshow or void when it applies. Each line is read the way the Exchange Log custody log reads an entry.

- Minutes late are the whole minutes from the expected time to the handover time, rounded down. Seconds are dropped.
- Minutes never go below 0. An early handover counts as on time.
- A handover is late when it is at least 1 full minute after the expected time.
- A no-show stays a no-show. Its minutes are not added to the total.
- A voided entry is counted apart. It is never late and never a no-show.
- Both times are on the same date. A handover that crosses midnight is not supported.

The total and the average use late handovers only.

## Worked example

The prefilled lines are six handovers from March.

| Expected | Handover | Flag | Counted as |
| --- | --- | --- | --- |
| 17:30 | 17:42 | | Late, 12 minutes |
| 09:00 | 09:00:59 | | On time (59 seconds are dropped) |
| 08:15 | 09:40 | | Late, 85 minutes |
| 17:30 | 18:15 | noshow | No-show |
| 09:00 | 09:20 | void | Voided, not counted |
| 17:30 | 17:25 | | On time (early) |

Five entries are live. Two are late, with 12 + 85 = 97 minutes in total, an average of 48.5 and a longest of 85. One is a no-show and one entry is voided.

## What the calculator leaves out

The calculator reads only times you type. In the app, each late handover is a custody exchange log entry with the date, the place, the children, the condition and a note on what happened. Edits to an entry are kept as revisions, and the original time stays locked.

The PDF report counts late handovers, no-shows and voided entries for the date range you choose. The CSV has expected_at, status and minutes_late columns for a spreadsheet.

[Late pickup log: how to count minutes late](../late-pickup-log-minutes-late/) explains the rule for a single handover.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/late-handover-count-calculator/
