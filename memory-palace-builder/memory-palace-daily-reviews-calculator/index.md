# Memory Palace Daily Reviews Calculator

> How many reviews a day does a memory palace need? Enter stations added per day and see the daily load under FSRS spaced repetition, in minutes.

- Web: https://apps.schimpf.es/memory-palace-builder/memory-palace-daily-reviews-calculator/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
## How the answer is worked out

Every station in Memory Palace Builder has its own FSRS card, so a palace with 300 stations creates 300 separate due dates. The calculator follows one batch of stations through FSRS-5 (default weights, 90% target retention) and repeats that batch for every day you add stations. It then adds up how many stations fall due on each day.

It assumes you grade every station with the grade you choose and review on the due day. A first grade of a new station counts as a review, because you walk it in the drill.

The time estimate is your seconds per station multiplied by the number of reviews.

## Worked example

You add 10 stations every day. With Good at every review, one station is reviewed on its age of 0, 3 and 14 days, then again 35 days later (see the [schedule calculator](../spaced-repetition-schedule-calculator/)).

On day 14 of adding, these batches are due:

| Batch | Age | Reviews |
|---|---|---|
| Added today | 0 days | 10 |
| Added 3 days ago | 3 days | 10 |
| Added 14 days ago | 14 days | 10 |

That is 30 reviews. At 8 seconds per station, that takes 4 minutes. On day 13 the same count is 20, because no batch has age 14 yet.

The load keeps growing for several weeks, because each batch comes back at ages 3, 14, 49 and later. Once you stop adding stations, the load falls.

## What the calculator leaves out

- Stations you forget. Again returns the station after 10 minutes in the same walk and shortens its next interval, so real days are heavier than the calculator shows.
- Early or late reviews, and days you skip.
- Memory Palace Builder shows the due count for every palace, puts due stations first in the drill and sends one reminder at the time you pick, only when stations are due. See [FSRS spaced repetition explained](../fsrs-spaced-repetition-explained/) for how each interval is set.

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/memory-palace-daily-reviews-calculator/
