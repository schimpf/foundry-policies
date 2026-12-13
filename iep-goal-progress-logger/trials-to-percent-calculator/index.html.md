# Trials to Percent Calculator for IEP Goal Tracking

> Turn trials like 7 of 12 correct into a percent and compare two sessions. Use it for IEP goal progress and 504 plan data before you log them.

- Web: https://apps.schimpf.es/iep-goal-progress-logger/trials-to-percent-calculator/
- App: IEP Logger: IEP Goal Tracker, https://apps.schimpf.es/iep-goal-progress-logger/index.md
## How the answer is worked out

IEP goals are often written as trials, for example "8 of 10 correct". Goal progress needs a percent, and the sessions may have different totals, so each session is converted first.

percent = correct × 100 ÷ total trials

The calculator then subtracts the earlier percent from the latest percent. The difference is in percentage points, which is how far apart the two sessions are, whatever the totals were.

The IEP goal tracker IEP Logger uses the same rules. The total must be above 0, and the correct answers must be from 0 up to the total. The calculator shows one decimal place, rounded half up (72.25 becomes 72.3). The app shows the whole percent next to a logged entry, such as 6/10 · 60%, and the calculator shows both forms.

## Worked example

The baseline session was 3 of 10. The latest session was 7 of 12.

- Earlier: 3 × 100 ÷ 10 = 30%
- Latest: 7 × 100 ÷ 12 = 58.33, shown as 58.3% (58% in the app)
- Change: 58.3 − 30 = 28.3 percentage points

Comparing 3 and 7 directly would hide that the second session had 2 more trials. The percent removes that difference.

## What the calculator leaves out

The calculator compares two sessions. It does not know the goal target, so it cannot say how far along the child is. For that, use the [IEP goal progress calculator](../iep-goal-progress-calculator/), which takes a baseline, a target and a latest result.

In IEP Logger you enter the baseline and target once, then log each session as correct answers and total trials. The app keeps the date of every entry, draws all of them on a chart for the goal, and puts the results into a PDF for the school meeting. Goals tracked under a Section 504 plan work the same way, as described in [504 plan tracker](../504-plan-tracker/).

An interactive calculator is on the web page: https://apps.schimpf.es/iep-goal-progress-logger/trials-to-percent-calculator/
