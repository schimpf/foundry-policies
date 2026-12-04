# Body Pain Heatmap Calculator for Your Pain Log

> Enter how often you logged each region and see its heatmap level from 1 to 4, the way a body map pain tracker like Body Pain Map Log does.

- Web: https://apps.schimpf.es/body-pain-map-log/body-pain-heatmap-calculator/
- App: Pain Log: Body Pain Map, https://apps.schimpf.es/body-pain-map-log/index.md
A body pain map shows where pain sits on one day. Over weeks you want to know which regions come up again and again. A heatmap answers that by counting. Enter a region name and a count per line, and the calculator ranks the regions and gives each a level from 1 to 4.

## How the levels are worked out

Body Pain Map Log counts the entries that mention a region and ignores the ratings:

- A region's count is the number of entries that mention it. Two ratings of the same region in one entry count once.
- The region with the highest count is the top.
- Level = count × 4 ÷ top count, rounded up, and never below 1 or above 4.
- Level 4 is the most frequent group and level 1 the least.
- Regions are sorted by count, highest first. Ties are sorted alphabetically.

## Worked example

Five regions over a month, top count 12:

| Region | Entries | Calculation | Level |
|---|---|---|---|
| Lower back | 12 | 12 × 4 ÷ 12 = 4.0 | 4 |
| Neck | 9 | 9 × 4 ÷ 12 = 3.0 | 3 |
| Right knee | 5 | 5 × 4 ÷ 12 = 1.67 | 2 |
| Left hand | 2 | 2 × 4 ÷ 12 = 0.67 | 1 |
| Head | 1 | 1 × 4 ÷ 12 = 0.33 | 1 |

Rounding up means any region you logged at least once gets level 1.

## What the calculator leaves out

- It ignores how strong the pain was. A region logged 10 times at rating 2 gets the same level as one logged 10 times at rating 8.
- It does not show the body. In the app the levels are drawn on the front and back body diagram with 36 regions.
- It does not choose a time range for you. The count depends on the days you include.
- It gives no medical advice. A heatmap shows what you wrote down and says nothing about the cause.

## Use it in Body Pain Map Log

The app builds the heatmap from your saved entries. It works as a fibromyalgia pain diary, a lupus pain tracker or an MS pain tracker. The heatmap goes into the PDF or CSV report for your doctor, and the data stays on your phone.

An interactive calculator is on the web page: https://apps.schimpf.es/body-pain-map-log/body-pain-heatmap-calculator/
