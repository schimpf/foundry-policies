# FSRS Spaced Repetition Explained with an Example

> How FSRS spaced repetition schedules reviews: the retrievability formula, intervals for Again, Hard, Good and Easy, and a worked example.

- Web: https://apps.schimpf.es/memory-palace-builder/fsrs-spaced-repetition-explained/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
FSRS is a spaced repetition algorithm that predicts how likely you are to recall a card and schedules the next review for when that chance falls to a target. The open-spaced-repetition project develops it. The model is described in Ye, Su and Cao, "A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling" (KDD 2022), and the version used here, FSRS-5, is documented in the project's wiki page "The Algorithm".

Memory Palace Builder uses FSRS-5 with the default weights, a 90% target, and one card per station. This page shows the numbers it uses.

## The three values FSRS tracks

| Value | Meaning | Range |
|---|---|---|
| Stability (S) | Days until recall probability drops to 90% | at least 0.01 |
| Difficulty (D) | How hard the station is for you | 1 to 10 |
| Retrievability (R) | Chance you recall it right now | 0 to 1 |

## The forgetting curve

Retrievability after t days with stability S is:

R(t, S) = (1 + 19/81 × t / S) ^ -0.5

When t equals S, R is 0.9. That is how stability is defined: S is the number of days it takes for R to fall from 100% to 90%.

The next interval is the number of days at which R reaches the target retention. With a target of 0.9, the interval equals S, rounded to whole days, with a minimum of 1 day and a maximum of 36,500.

## First review of a new station

On the first grade, the app sets stability from the rating. The first four weights give the starting values.

| Button | Starting stability | Next review |
|---|---|---|
| Again | 0.40 days | 10 minutes, same walk |
| Hard | 1.18 days | 1 day |
| Good | 3.17 days | 3 days |
| Easy | 15.69 days | 16 days |

Again puts the station back after a fixed 10 minutes and ignores the 0.40 days as an interval. Hard, Good and Easy always give three different day counts in that order, so each button shows a distinct interval.

Starting difficulty is D0 = 7.1949 − e^(0.5345 × (rating − 1)) + 1, with the rating from 1 (Again) to 4 (Easy). Good gives D = 5.28.

## Worked example: a station graded Good twice

You place "Cranial nerve III: oculomotor" on the coat hooks and grade it Good on day 0.

1. **Day 0, Good.** S = 3.173, D = 5.28. Next review in 3 days.
2. **Day 3, you recall it.** Elapsed time is 3 days, so R = (1 + 19/81 × 3 / 3.173) ^ -0.5 = 0.905.
3. **Grade Good again.** The recall formula is:

   S' = S × (1 + e^1.54575 × (11 − D) × S^-0.1192 × (e^(1.01925 × (1 − R)) − 1))

   With S = 3.173, D = 5.28 and R = 0.905, the inner part works out to about 2.38, so S' = 3.173 × 3.38 = 10.7.
4. **Next review in 11 days.**

The interval grew from 3 to 11 days, a factor of about 3.4. With Hard on day 3 the interval would be 5 days, and with Easy it would be 26 days.

A review done before the interval ends has a higher R and gives a smaller gain. A late review that you still recall has a lower R and gives a larger one.

## What happens after Again

When you forget a station that was already in review, stability drops. The new value is the smaller of two results: a long-term formula based on D, S and R, and S divided by e^(0.51655 × 0.6621), which is about S divided by 1.41. The station also counts one lapse. If you review a station less than one day after its last review, the app uses a short-term stability formula instead of the recall formula.

## What the app does with the result

- Each station has its own due date. The daily reminder appears at the time you choose and only when stations are due.
- A station counts as mastered once its stability reaches 21 days. The share card can show how many stations you have mastered.
- A drill puts due stations first, in route order. With none due, you walk the whole route.
- A streak counts days in a row with at least one review. It stays alive until the end of the day after your last review.

## Why per station

Stations in one palace differ in difficulty. The first stop is easy because you see it first, and a station with a dull cue is hard. Scheduling the whole palace as one card would force you to review the easy stations as often as the hard ones. Per-station scheduling is why the app keeps one FSRS card for every marker.

To build the stations, see [memory palace from photos](../memory-palace-from-photos/).
