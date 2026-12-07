# Forgetting Curve Calculator for FSRS Spaced Repetition

> Enter a card's stability and the days since your last review. See your chance of recall and when it falls to 90%, 80% and 50% in FSRS.

- Web: https://apps.schimpf.es/memory-palace-builder/forgetting-curve-calculator/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
## How the answer is worked out

FSRS-5 describes forgetting with one formula. After t days, for a card with stability S, the chance of recall is:

R = (1 + 19/81 × t / S) ^ -0.5

Stability is the number of days it takes for R to fall from 100% to 90%. A card with S = 10 days is at 90% after 10 days, whatever its difficulty. Memory Palace Builder uses this curve for every station, with a 90% target for the next review.

To find the day when R reaches a target r, the calculator solves the same formula for t:

t = S / (19/81) × (r ^ -2 - 1)

The curve is steep at first and flat later. The chance of recall drops fastest right after a review, and the last percentage points take the longest.

## Worked example

A station has S = 10.7 days (the stability after the second Good review in the [schedule calculator](../spaced-repetition-schedule-calculator/)). You look at it 11 days after the last review.

- R = (1 + 19/81 × 11 / 10.7) ^ -0.5 = 0.898, so about 89.8%.
- R reaches 90% after 10.7 days.
- R reaches 80% after about 25.7 days.
- R reaches 50% after about 137 days.

A review at day 11 comes just after the 90% point, which is why the app asks for it then.

## What the calculator leaves out

- You need to know the stability. Memory Palace Builder keeps it for every station and updates it after each grade, so you never enter it.
- The curve is a model of average memory. A single station can be forgotten earlier or later than it predicts.
- The app turns the curve into a due date for every station, groups the due stations into a drill in route order, and reminds you once a day when something is due. See [FSRS spaced repetition explained](../fsrs-spaced-repetition-explained/) for the full formulas.

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/forgetting-curve-calculator/
