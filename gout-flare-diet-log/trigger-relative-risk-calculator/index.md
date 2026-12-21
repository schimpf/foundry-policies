# Gout Trigger Relative Risk Calculator

> Work out how much more often a food or drink came before your gout flares than before flare-free times, with a confidence level.

- Web: https://werkalio.com/gout-flare-diet-log/trigger-relative-risk-calculator/
- App: Gout Flare Tracker & Diet Log, https://werkalio.com/gout-flare-diet-log/index.md
## How the answer is worked out

The calculator follows the app's ranking for one item in one lag window (0 to 24, 24 to 48 or 48 to 72 hours before a flare starts).

1. Flare share: flares with the item in the window, divided by all flares.
2. Baseline: the app checks the time every 6 hours from your first log. Check points from 72 hours before a flare until it ends (or 7 days after the start when no end is set) are skipped. The baseline is (check points with the item in the window + 0.5) / (all check points + 1). The 0.5 and 1 keep the baseline above zero.
3. Relative risk: flare share divided by baseline. Above 1 means the item came before flares more often than before quiet times.
4. Confidence: the Wilson 95 % interval of the flare share. High needs 10 or more flares and an interval no wider than 45 points. Medium needs 5 or more flares and no wider than 65 points. Everything else is Low.

## Worked example

You logged 8 flares. Beer was in the 24 to 48 hour window before 5 of them, so the flare share is 5 / 8 = 62.5 %. Among 120 flare-free check points, beer was in that window for 20. The baseline is 20.5 / 121 = 16.9 %. Relative risk is 0.625 / 0.169 = 3.7.

The Wilson interval for 5 of 8 runs from 30.6 % to 86.3 %, a width of 55.7 points. With 8 flares that gives Medium.

## What the calculator leaves out

You must count the check points yourself here. Gout Flare Diet Log does that from your log, for every food and drink at once, in all three windows. It needs at least 3 flares and 14 logged days, and it skips items logged fewer than 4 times. The ranking is a Pro feature, and each item has a detail view with lag bars and the matching flares.

A high relative risk shows a pattern in your own log. It does not prove that the food causes flares, and it is not medical advice.

An interactive calculator is on the web page: https://werkalio.com/gout-flare-diet-log/trigger-relative-risk-calculator/
