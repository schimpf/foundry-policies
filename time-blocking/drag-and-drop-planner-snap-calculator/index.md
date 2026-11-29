# Drag and Drop Planner Snap Calculator for Time Blocks

> Enter a block's start, length and drag distance to see where it lands after the 15 minute snap in the time blocking planner.

- Web: https://apps.schimpf.es/time-blocking/drag-and-drop-planner-snap-calculator/
- App: Time Blocking Planner, https://apps.schimpf.es/time-blocking/index.md
## How the answer is worked out

The time blocking planner snaps every drag to 15 minute steps. Time is counted in minutes since midnight, and a day has 1,440 minutes.

**Moving a block.** The new start is the old start plus the drag distance, rounded to the nearest multiple of 15. Halves round up. The start is then limited to 0 and 1,440 minus the block length, so the block never leaves the day. The length does not change.

**Dragging the bottom edge.** The new end is the old end plus the drag distance, rounded to the nearest multiple of 15. The start stays. The new length is the end minus the start. It is limited to at least 15 minutes and to the minutes left until midnight.

## Worked example

A block runs from 13:00 to 14:30 (90 minutes). You long-press it and drag it 37 minutes later.

| Step | Minutes since midnight | Clock |
|---|---|---|
| Old start | 780 | 13:00 |
| Start plus drag | 817 | 13:37 |
| 817 / 15 | 54.47 steps | |
| Rounded to 54 steps | 810 | 13:30 |

The block lands at 13:30 to 15:00. A 37 minute drag moved it 30 minutes, because 54.47 rounds down to 54. A drag of 38 minutes gives 54.53 steps, which rounds up to 55 and lands at 13:45.

Switch the gesture to "Drag the bottom edge" with the same numbers. The old end is 14:30, plus 37 minutes is 15:07, which rounds to 15:00. The block now lasts 2h and ends at 15:00.

## Where a tap puts a new block

A tap on empty space is a separate rule. The start snaps down to the half hour and the block lasts 1 hour. A tap at 14:40 creates a block from 14:30 to 15:30. The calculator does not cover taps.

## What the calculator leaves out

- Other blocks. In the app, overlapping blocks are drawn side by side, and nothing stops you from dropping one on another.
- The week view. On a tablet or an unfolded foldable you can also drag a block to another day.
- The feel of the drag. The app rounds while your finger moves, so you see the block jump from step to step on the 24 hour timeline.
- Repeating blocks. Moving one occurrence asks whether the change applies to this occurrence or to all of them.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/drag-and-drop-planner-snap-calculator/
