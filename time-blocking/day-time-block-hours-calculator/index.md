# 24 Hour Planner Calculator: Planned and Open Time

> Add your time blocks and see how many waking hours are planned and how many stay open. Uses the same sums as the Time Blocking planner.

- Web: https://apps.schimpf.es/time-blocking/day-time-block-hours-calculator/
- App: Time Blocking Planner, https://apps.schimpf.es/time-blocking/index.md
## How the answer is worked out

The calculator takes your waking window and your list of time blocks.

1. Awake time is the span from wake-up to bedtime. A bedtime earlier than the wake-up time counts as the next day, so 07:00 to 23:00 is 16 hours.
2. Each block is its end minus its start. A block must be at least 15 minutes long and must end by 24:00, the same limits the app sets on its 24 hour timeline.
3. The block total is the sum of all block lengths. The Time Blocking planner shows this sum for each day, so two overlapping blocks count twice in that number.
4. Planned time is the number of minutes covered by at least one block inside your waking window. Overlap counts once here, so the open time is not understated.
5. Open time is awake time minus planned time.

## Worked example

Wake-up at 07:00 and bedtime at 23:00 give 960 minutes awake. The nine blocks in the default list last 30, 30, 150, 15, 45, 60, 120, 30 and 90 minutes.

| Item | Minutes | Hours |
|---|---|---|
| Awake time | 960 | 16h |
| Planned | 570 | 9h 30m |
| Open | 390 | 6h 30m |

570 divided by 960 is 59 %. The result reads: "You have planned 9h 30m of your 16h awake day (59 %), and 6h 30m stay open."

## When blocks overlap

Say a 30 minute call from 13:30 to 14:00 sits inside a work block from 13:00 to 15:00. The block total is 2h 30m, but only 2h of the day is covered. The calculator shows the 30 minutes of overlap as its own line. In the app the two blocks are drawn side by side in columns on the timeline.

## What the calculator leaves out

- It does not save anything. The app keeps every block on your device and shows the total on each day in the days list.
- It has no colors, notes or titles. The app gives each block one of 12 colors, so you can see work, errands and breaks on the timeline.
- It treats one day only. The app repeats a block daily, on weekdays or on days you choose, and copies a whole day to another date.
- You cannot drag anything here. In the app you move a block with a long press and resize it by its bottom edge, in 15 minute steps.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/day-time-block-hours-calculator/
