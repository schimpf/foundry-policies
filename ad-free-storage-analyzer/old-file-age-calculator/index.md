# Old File Age Calculator: Find Old Files on Android

> Check if a file counts as old. Enter its last modified date and see the days, like a storage analyzer that finds old files after 90 days.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/old-file-age-calculator/
- App: Storage Analyzer: Large Files, https://apps.schimpf.es/ad-free-storage-analyzer/index.md
## How the answer is worked out

Android stores a last modified date for every file. Storage Analyzer calls a file old when the time since that date is more than 90 days.

In numbers: 90 days × 24 hours × 60 minutes × 60 seconds × 1,000 milliseconds = 7,776,000,000 ms. A file that is exactly 90 days old is not old yet. It counts from day 91.

The calculator takes the whole days between the two dates you enter. It also shows the first day the file counts as old.

## Worked example

A file was last changed on 1 March 2026, and today is 1 June 2026.

- March has 30 days left after the 1st, April has 30 and May has 31, so 1 June is 92 days later.
- 92 is more than 90, so the file is old.
- It became old on 1 June minus 1 day, which is 31 May 2026 (day 91).

A file changed on 15 April 2026 is 47 days old on 1 June and does not count.

## What the calculator leaves out

The age rule is only the first step. The app also sorts old files into groups on the Old files screen:

- Downloads
- Screenshots
- WhatsApp media
- APKs
- Other old files

Old photos, videos and music in folders such as DCIM, Pictures, Movies and Music are left out of Other old files, because an old holiday photo is not clutter. The app also needs a scan to read real dates, and it moves deleted files to Trash for 7 days.

Copying or editing a file changes its date, so an old file can look new. For exact copies, see [find duplicate files on Android](../find-duplicate-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/old-file-age-calculator/
