# FSRS Interval Calculator: Again, Hard, Good, Easy

> Enter stability, difficulty and days since the last review. See the FSRS spaced repetition interval each grade button gives, as the app computes it.

- Web: https://apps.schimpf.es/memory-palace-builder/fsrs-interval-calculator/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
## How the answer is worked out

The calculator uses FSRS-5 with the default weights and a 90% target retention, the same setup Memory Palace Builder uses for every station. The open-spaced-repetition project documents the algorithm in its wiki page "The Algorithm".

For a card you have reviewed before, it takes your stability (S, in days), your difficulty (D, 1 to 10) and the days since the last review. From these it works out the chance you remember the card now, R = (1 + 19/81 × t / S) ^ -0.5, and a new stability for each grade. With a 90% target the next interval is the new stability rounded to whole days, at least 1.

Two rules keep the buttons apart: Hard never gives more days than Good, and Good always gives at least one more day than Hard. Easy gives at least one more day than Good. Again gives no day count and puts the card back after 10 minutes.

## Worked example

A station has S = 3.173 and D = 5.28. You last reviewed it 3 days ago, so R = 0.905.

| Button | Next review |
|---|---|
| Again | 10 minutes |
| Hard | 5 days |
| Good | 11 days |
| Easy | 26 days |

Good turns 3 days into 11 because the recall formula multiplies stability by about 3.4 when R is close to 90% and D is near the middle of the scale.

If you review the same card after 20 days instead of 3, R is lower, and the stability gain is larger for every grade.

## What the calculator leaves out

- The calculator does not store your stability and difficulty. Memory Palace Builder keeps one FSRS card for every station and updates it after each grade, so you never type these values.
- The app shows the interval on each of the four buttons before you tap, using the same formulas.
- Lapses, review logs, the daily reminder and the drill order are handled in the app. See [FSRS spaced repetition explained](../fsrs-spaced-repetition-explained/) for the formulas step by step.

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/fsrs-interval-calculator/
