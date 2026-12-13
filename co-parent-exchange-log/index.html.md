# Exchange Log: Custody Log

> Custody log and parenting time log for every handover, with locked times

- Android app, Gerrit Schimpf
- Web: https://apps.schimpf.es/co-parent-exchange-log/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.coparentexchangelog&hl=en
- Privacy policy: https://apps.schimpf.es/co-parent-exchange-log/privacy/
- Parenting
- Contact: apps@schimpf.es
- DE: https://apps.schimpf.es/co-parent-exchange-log/de/index.md
- ES: https://apps.schimpf.es/co-parent-exchange-log/es/index.md

## About

Exchange Log is a custody log for one parent. After each pick-up or drop-off you save the date, the time, the place, the children and a note. The saved time is locked, so the entry reads the same months later.

Everything stays on your phone. There is no account, no cloud and no analytics, and the release build has no internet permission.

## Features

### One-tap custody handover log

- Log a drop-off or pick-up with date, time, place, children, the child's condition and a note.
- Mark a handover as late, with the time you expected and the minutes late, or as a no-show.
- Filter the list to late handovers only to keep a late pickup log.
- A home screen widget shows your last handover.

### Edit history that stays on the record

- The saved time cannot be changed. An edit adds a revision and the original stays.
- A voided entry stays in the record, marked as voided. Entries are never deleted.
- Each revision is chained with SHA-256. Verify records in Settings checks the chain.
- The chain shows that records are consistent inside the app. It cannot rule out changes by someone with full control of your phone.

### Custody documentation for court or mediation

- Export your custody records as CSV for the last 30 days, the last 90 days or a date range you pick.
- The PDF report lists every entry, counts late handovers and no-shows, and ends with an integrity line and record hash.
- Use it as a custody journal for your own notes. It is not legal advice.

### Private by design

- Names, places, notes and photos are encrypted with a key in the Android Keystore.
- App lock opens with your fingerprint or screen lock and locks again after 30 seconds in the background.
- The recents preview is hidden on Android 13 and later.
- The location stamp is optional and asks for permission once.

### What the purchase adds

- Without a purchase: logging, the entry list, edit history, CSV export and app lock.
- One purchase on Google Play adds PDF reports, photos on each handover and an encrypted backup file.
- The backup is protected by your password, which the app does not store. Restore it into an empty log on a new phone.
- Restore purchase in Settings checks your Google Play purchases again.

### Phone and tablet

- Follows the system light or dark theme.
- Tablets show the list and the entry side by side.
- TalkBack labels and 48dp touch targets.

## Screenshots

- [Handover list](https://apps.schimpf.es/co-parent-exchange-log/screen-1.png)
- [Handover detail](https://apps.schimpf.es/co-parent-exchange-log/screen-2.png)
- [Late handovers](https://apps.schimpf.es/co-parent-exchange-log/screen-3.png)
- [Export](https://apps.schimpf.es/co-parent-exchange-log/screen-4.png)
- [Verify records](https://apps.schimpf.es/co-parent-exchange-log/screen-5.png)
- [Paywall](https://apps.schimpf.es/co-parent-exchange-log/screen-6.png)

## Calculators

- [Has my exported custody log CSV changed since I created it?](https://apps.schimpf.es/co-parent-exchange-log/custody-log-hash-checker/index.md): Custody Log CSV Hash Checker (SHA-256)
- [How many late handovers and minutes late are in my custody log?](https://apps.schimpf.es/co-parent-exchange-log/late-handover-count-calculator/index.md): Custody Log Late Handover Count and Minutes Calculator

## Guides

- [Custody Documentation: Export Your Records](https://apps.schimpf.es/co-parent-exchange-log/custody-documentation-export-csv-pdf/index.md): How to export custody records as CSV or PDF, what each column means, and what the SHA-256 integrity line does and does not show.
- [Custody Log: What to Write at Each Handover](https://apps.schimpf.es/co-parent-exchange-log/custody-log-what-to-write/index.md): How to keep a custody handover log: the fields to record at each pick up and drop off, with a worked example entry and wording rules.
- [Late Pickup Log: How to Count Minutes Late](https://apps.schimpf.es/co-parent-exchange-log/late-pickup-log-minutes-late/index.md): How to record a late pickup in a custody log: the minutes-late rule, worked examples and a calculator for expected versus actual time.

## Questions and answers

### Does the app need an account or an internet connection?

No. There is no account and no cloud, and the release build has no internet permission. Only the Google Play purchase and its check need a connection.

### Where is my custody log stored?

Only on your phone. Names, places, notes and photos are encrypted with a key in the Android Keystore, and nothing is sent anywhere unless you share an export or save a backup file yourself.

### What is free and what needs a purchase?

Logging, the entry list, edit history, CSV export and app lock are free. One purchase on Google Play adds PDF reports, photos on each handover and an encrypted backup file. It is a single purchase, not a subscription.

### Can I change or delete an entry later?

The saved time is locked. An edit adds a revision and keeps the original, and a voided entry stays in the record marked as voided. Entries are never deleted.

### Will a court accept the export?

That is the court's decision, and the app gives no legal advice. Each revision is chained with SHA-256 and the PDF ends with an integrity line, which shows the records are consistent inside the app but cannot rule out changes by someone with full control of your phone.

### Which Android versions does it run on?

Android 8.0 and later, on phones and tablets. The preview in recent apps is hidden on Android 13 and later.
