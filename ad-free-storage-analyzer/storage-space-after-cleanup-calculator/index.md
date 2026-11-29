# Storage Space After Cleanup Calculator for Android

> See how full your phone is after a cleanup. Add duplicates, old files and APKs, like a storage analyzer that shows what is taking up space.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/storage-space-after-cleanup-calculator/
- App: Storage Analyzer: Large Files, https://apps.schimpf.es/ad-free-storage-analyzer/index.md
## How the answer is worked out

Storage Analyzer counts as reclaimable only what can go without losing anything unique:

- Every duplicate copy except the newest one
- Old files, which are unchanged for more than 90 days
- APK installer files

Large files are not counted, because a big video is not junk. The calculator adds the three amounts you enter and subtracts them from the used space.

The used percent is rounded down to a whole number, the same as the app's usage bar. Sizes use decimal units: 1 GB is 1,000 MB.

## Worked example

A phone has 128 GB in total and 109 GB used.

- Used now: 109 ÷ 128 = 85.2 %, shown as 85 %
- Duplicates 3.5 GB + old files 8 GB + APKs 1.5 GB = 13 GB reclaimable
- Used after cleanup: 109 − 13 = 96 GB, which is 75 %
- Space left: 128 − 96 = 32 GB, up from 19 GB

An amount can be counted twice if an old file is also an APK. The app counts each file once, so the real number can be a little lower than the sum you type.

## What the calculator leaves out

The app reads the real sizes from your phone after a scan, so you do not estimate them. It also shows:

- A treemap of folder sizes
- Large files from 10 MB, sorted by size
- Storage used by each app, including cache

Deleted files go to Trash for 7 days. They keep using space until you empty Trash or the 7 days end, so the space left grows only after that.

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/storage-space-after-cleanup-calculator/
