# Duplicate File Space Calculator for Android

> Find out how much space deleting duplicate files gives back. Enter file size, copies and groups, like a storage analyzer that can find duplicate files.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/duplicate-file-space-calculator/
- App: Storage Analyzer: Large Files, https://apps.schimpf.es/ad-free-storage-analyzer/index.md
## How the answer is worked out

Each group of exact duplicates keeps one copy. Every other copy can go, so a group gives back its file size times (copies minus 1). The calculator multiplies that by the number of groups.

Sizes use decimal units, as Android's storage settings do: 1 MB is 1,000,000 bytes and 1 GB is 1,000 MB.

Files under 1 MB (1,000,000 bytes) are not counted. Storage Analyzer skips them because they add little space, and the calculator follows the same rule.

## Worked example

You saved the same 48.2 MB video in 3 places, and 12 videos on the phone are in that state.

- Copies to delete per video: 3 − 1 = 2
- Space per video: 2 × 48.2 MB = 96.4 MB
- All 12 videos: 12 × 96.4 MB = 1,156.8 MB, shown as 1.2 GB

That is 24 files you can delete while every video stays on the phone once.

## What the calculator leaves out

The calculator trusts the numbers you type. It cannot tell you whether two files are really identical. The app proves this on your phone:

- It groups files by size, then compares a SHA-256 checksum over the full file.
- It lists groups with the biggest gain first.
- It preselects the newest copy to keep and always keeps at least one copy.
- It skips files it cannot read instead of counting them as copies.

Deleted files move to the app's Trash for 7 days, so you can restore them. For files you have not opened in months, see [find old files on Android](../find-old-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/duplicate-file-space-calculator/
