# Spaced Repetition Schedule Calculator for FSRS

> See the review dates of one card or memory palace station under FSRS spaced repetition, and how many reviews it takes to count as mastered.

- Web: https://apps.schimpf.es/memory-palace-builder/spaced-repetition-schedule-calculator/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
## How the answer is worked out

The calculator follows one new card through FSRS-5 with the default weights and a 90% target retention. These are the settings of Memory Palace Builder. You choose the grade you give at every review. On the review day the calculator applies the grade, takes the new stability, and sets the next review that many days later, rounded to whole days.

A card counts as mastered once its stability reaches 21 days. That is the rule the app uses for the stations mastered number on its share card.

"Days late" adds a fixed delay to every review. A late review finds a lower chance of recall, which makes the next interval grow more. It also means more time with a weaker memory, so late reviews give no real gain.

## Worked example

You grade a new station Good at every review and never review late.

| Review | Day | Stability after | Next review in |
|---|---|---|---|
| 1 | 0 | 3.17 days | 3 days |
| 2 | 3 | 10.7 days | 11 days |
| 3 | 14 | about 34.6 days | 35 days |

After review 3 the stability is above 21 days, so the station counts as mastered on day 14. Three reviews take it from new to a 35-day interval.

Grading Hard at the first review sets the first interval to 1 day. Grading Easy sets it to 16 days.

## What the calculator leaves out

- It assumes you recall the card every time. In a real drill, Again sends the station back after 10 minutes, and the stability drops.
- It follows one card. Your palace has many stations, each with its own due date. The [daily reviews calculator](../memory-palace-daily-reviews-calculator/) adds them up.
- Memory Palace Builder grades each station with Again, Hard, Good or Easy, shows the interval before you tap, and keeps the review log. For the formulas, see [FSRS spaced repetition explained](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/spaced-repetition-schedule-calculator/
