# Custody Documentation: Export Your Records

> How to export custody records as CSV or PDF, what each column means, and what the SHA-256 integrity line does and does not show.

- Web: https://apps.schimpf.es/co-parent-exchange-log/custody-documentation-export-csv-pdf/
- App: Exchange Log: Custody Log, https://apps.schimpf.es/co-parent-exchange-log/index.md
## What you can hand over

Exchange Log exports your custody documentation as one file for the last 30 days, the last 90 days or a date range you pick. The 30 and 90 day options include today, so "last 30 days" covers today and the 29 days before it.

- CSV: one row per revision of each entry.
- PDF report: every entry in the range, a count of late handovers and no-shows, and an integrity line with a record hash.

CSV export is part of the app without a purchase. PDF reports come with the one-time purchase on Google Play.

## CSV columns

The CSV header is fixed, so a spreadsheet can read it every time:

| Column | Meaning |
| --- | --- |
| entry_id, revision | Which entry, and which version of it |
| saved_at | When that revision was saved |
| occurred_at | When the handover happened |
| type | DROP_OFF or PICK_UP |
| place, children | Where, and which children |
| expected_at, status, minutes_late | The late rule inputs and result: ON_TIME, LATE or NO_SHOW |
| condition, note | Your text |
| photo_sha256 | Hash of an attached photo, if any |
| latitude, longitude | Only if you turned on the location stamp |
| voided | true if the entry was voided |
| revision_hash | The chain hash of this revision |

Times are written in ISO 8601 with the UTC offset. The file follows the quoting rules of RFC 4180 (IETF, 2005). A text cell that starts with =, +, - or @ gets a leading apostrophe so a spreadsheet does not run it as a formula.

After the rows, the file ends with comment lines: the date range, the time of creation, the chain head and the SHA-256 of the CSV body.

## How the integrity line works

Each revision gets a hash:

hash = SHA-256 of previous hash, entry data, time saved and entry id, joined with | characters

The first revision starts from 64 zeros. Every later revision includes the hash before it, across all entries, so the records form one chain. SHA-256 is defined in FIPS PUB 180-4, Secure Hash Standard (NIST, 2015).

If one saved revision changes, its hash no longer matches and every later link breaks. Verify records in Settings walks the chain and reports the first problem it finds: a broken link, a hash mismatch, a gap in revision numbers, an entry that differs from its last revision, or a changed photo.

The CSV and the PDF print the same hash of the CSV body. If you give both files for one range, a reader can match them.

## What the chain does not prove

The hash chain shows that the records are consistent inside the app. Someone with full control of your phone could still rebuild a chain. Treat the export as a careful, dated record of your own notes. Whether a court accepts it is the court's decision, and your lawyer can tell you what format your case needs.

## Steps to export

1. Open Export in Exchange Log.
2. Pick the last 30 days, the last 90 days or a custom range.
3. Choose CSV, or PDF if you have the purchase.
4. Share the file from the Android share sheet to the person who needs it.
5. Keep a copy. The hash lets you check later that the copy still matches.

If an entry is wrong, void it before you export, because entries cannot be removed. A voided entry stays visible, is marked as voided and is counted apart from late handovers and no-shows. [Custody log: what to write at each handover](../custody-log-what-to-write/) explains how to word entries, and [late pickup log: how to count minutes late](../late-pickup-log-minutes-late/) explains the minutes column.
