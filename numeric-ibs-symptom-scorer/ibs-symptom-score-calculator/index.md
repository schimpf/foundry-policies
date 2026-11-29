# IBS Symptom Score Calculator: Daily Average and Peak

> Enter 0-10 scores for pain, bloating, gas, cramping and nausea. Get the daily IBS symptom score a symptom diary shows, with its peak.

- Web: https://apps.schimpf.es/numeric-ibs-symptom-scorer/ibs-symptom-score-calculator/
- App: Numeric IBS: IBS Symptom Score, https://apps.schimpf.es/numeric-ibs-symptom-scorer/index.md
## How the score is worked out

Each entry holds up to five symptom scores from 0 to 10: abdominal pain, bloating, gas, cramping and nausea. The calculator follows the same steps as the charts in Numeric IBS Symptom Scorer, an IBS symptom diary.

1. The score of one entry is the mean of the symptoms you rated in it. A symptom you left empty is skipped. It does not count as 0.
2. The daily average is the mean of the entry scores for the day.
3. The daily maximum is the highest entry score, rounded to a whole number (half rounds up).

## Worked example

Three entries on one day:

| Entry | Rated scores | Entry score |
|-------|--------------|-------------|
| 1 | pain 6, bloating 7, gas 5, cramping 4 | 22 ÷ 4 = 5.5 |
| 2 | pain 3, bloating 4, gas 4, cramping 2, nausea 1 | 14 ÷ 5 = 2.8 |
| 3 | pain 2, bloating 5, gas 3 | 10 ÷ 3 = 3.3 |

- Daily average: (5.5 + 2.8 + 3.3) ÷ 3 = 3.9
- Daily maximum: 5.5 rounds to 6, 2.8 to 3, 3.3 to 3, so the maximum is 6

Entry 1 would drop to 4.4 if nausea were entered as 0 instead of left empty. That is why an unrated symptom stays empty.

## What the calculator leaves out

- It scores one day. The app draws the daily average and maximum for each symptom over 7, 30 or 90 days, or all time, with a written summary for each chart.
- It has no notes, no timestamps and no custom symptoms. The app allows up to five custom symptoms with the same 0 to 10 scale.
- It does not link scores to meals. The app's trigger report compares the average score in a window after each food tag with your baseline.
- It does not store anything. Close the page and the numbers are gone.

The result is a number for your own tracking. It is not a medical score and does not diagnose anything.

An interactive calculator is on the web page: https://apps.schimpf.es/numeric-ibs-symptom-scorer/ibs-symptom-score-calculator/
