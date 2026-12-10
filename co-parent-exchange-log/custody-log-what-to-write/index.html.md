# Custody Log: What to Write at Each Handover

> How to keep a custody handover log: the fields to record at each pick up and drop off, with a worked example entry and wording rules.

- Web: https://apps.schimpf.es/co-parent-exchange-log/custody-log-what-to-write/
- App: Exchange Log: Custody Log, https://apps.schimpf.es/co-parent-exchange-log/index.md
## What a custody log is

A custody log is your own dated record of parenting time. Each time the children change homes, you write down when, where and what happened. Mediators and courts often ask for dates and times, so a log kept at the moment of the handover is easier to rely on than one rebuilt from memory.

This is not legal advice. Ask your lawyer or mediator what your case needs.

## The fields to record

Record the same fields every time. A pick up drop off log is only useful if entries can be compared.

| Field | What to write | Example |
| --- | --- | --- |
| Type | Pick-up or drop-off | Pick-up |
| Date and time | When the handover happened | 2026-03-06, 17:42 |
| Place | Where it happened | School parking lot, Oak Street |
| Children | Which children were handed over | Mia, Leo |
| Expected time | The time you agreed on, only if it matters | 17:30 |
| Status | On time, late or no-show | Late, 12 minutes |
| Condition | How the child seemed, in plain words | Tired, had eaten |
| Note | One or two facts about anything unusual | Backpack left at other home |

Exchange Log, the Android custody log, uses these fields. A new entry takes the date and time from your phone, so you pick drop-off or pick-up, check the place and children, and save.

## A worked example

> Pick-up, 2026-03-06, 17:42. School parking lot, Oak Street. Mia and Leo. Expected 17:30, late 12 minutes. Mia tired, had eaten. Leo's backpack stayed at the other home.

Every part of this entry is a fact someone could check. The late time follows from two clock times: 17:42 minus 17:30 is 12 minutes. [Late pickup log: how to count minutes late](../late-pickup-log-minutes-late/) shows the full rule.

## Rules for the wording

1. Write what you saw and heard. "Mia said she was cold" is a fact. "Mia was neglected" is a conclusion.
2. Quote short sentences when someone said something that matters, and name who said it.
3. Leave out opinions about the other parent. A reader should see the same events you saw.
4. Write the entry the same day, ideally in the minute of the handover.
5. Record good handovers too. A log with only problems reads as one-sided.
6. Keep each note to what happened at this handover. Other topics belong in their own entry.

## Fix mistakes without losing the original

You will sometimes mistype a time or a place. A custody journal stays credible when the correction is visible and the first version is still there.

In Exchange Log, the saved time of an entry is locked. An edit adds a new revision and keeps the original. A voided entry stays in the record, marked as voided, and entries are never deleted. Each revision is chained to the one before it with SHA-256, and Verify records in Settings checks the chain. [How custody records are exported and verified](../custody-documentation-export-csv-pdf/) explains what that check shows.

## When to log

- Every pick-up and drop-off, including ones that go as planned.
- A late arrival, with the expected time and the minutes late.
- A no-show, with how long you waited.
- A change of place that was agreed beforehand.

## Keep the log private

A parenting time log holds names, places and notes about children. Exchange Log keeps all of it on your phone. There is no account and no cloud, and the release build has no internet permission. Names, places, notes and photos are encrypted with a key in the Android Keystore, and the app lock opens with your fingerprint or screen lock.
