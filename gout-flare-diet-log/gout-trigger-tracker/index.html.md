# Gout Trigger Tracker: Find Your Own Triggers

> How to find your personal gout triggers from a food and flare diary: the 72-hour look-back, how risk is compared, and how much data you need.

- Web: https://werkalio.com/gout-flare-diet-log/gout-trigger-tracker/
- App: Gout Flare Tracker & Diet Log, https://werkalio.com/gout-flare-diet-log/index.md
## Why general food lists are not enough

Lists of foods to avoid are a starting point. Beer, spirits, sugary drinks, organ meat and some seafood are commonly named as risk factors for gout attacks. The Arthritis Foundation and the American College of Rheumatology both describe diet as one factor among several, next to weight, medicines, kidney function and alcohol. People still differ. A food that is on every list may never precede your flares, and something that is on no list may keep showing up.

A trigger tracker answers a narrower question: what did you eat or drink before your own flares?

## The method: look back 72 hours

Take the start time of each flare. Then check what you logged in three windows before it:

| Window | Time before the flare starts |
| --- | --- |
| 1 | 0 to 24 hours |
| 2 | 24 to 48 hours |
| 3 | 48 to 72 hours |

For each food or drink, count in how many flares it appeared in the window. If you had 5 flares and a certain beer showed up in the 0 to 24 hour window before 4 of them, that is 4 out of 5.

That count alone is misleading, because some things show up before almost everything. If you drink water every day, water will precede every flare. So the count has to be compared with a normal day.

## Compare with your normal days

Gout Flare Diet Log compares each item with your ordinary time. It takes a point every 6 hours from your first log entry up to now, skips the points that fall in or just before a flare (from 72 hours before the start until the end of the flare, or 7 days after the start if you did not enter an end), and checks how often the item appeared in the same window before those points.

The result is a relative risk:

- Share of flares with the item in the window, divided by the share of normal points with the item in the window.
- A value of 1 means the item is as common before flares as before normal days.
- A value of 3 means it is three times as common before flares.

The normal-day share is slightly smoothed (half a case is added), so an item you never ate on a normal day does not produce an infinite number.

## How sure is the result

Small samples can look dramatic. The app shows a confidence level for each item, based on the 95 percent Wilson interval of its share of flares (a standard way to put an interval on a proportion):

- **High:** at least 10 flares and an interval no wider than 0.45.
- **Medium:** at least 5 flares and an interval no wider than 0.65.
- **Low:** everything else.

With 3 or 4 flares most items will be Low.

## How much data you need

The app shows no ranking until you have at least 3 flares and 14 days with logged food or drink. Below that it shows how much more it needs. An item also needs at least 4 logged entries and at least one flare in its window to be ranked, so a food you ate twice is not judged.

The ranking is sorted by relative risk, and ties go to the item that preceded more flares. You can switch between the three windows. Tapping an item shows how many entries fell in each 12-hour step before a flare, from 0 to 72 hours, and the list of matching flares with the closest distance in whole hours.

## Habits that make the result better

- Log the same day you eat. Memory the next morning is patchy.
- Log boring items too. The comparison needs your normal days.
- Enter flare start times as exactly as you can. See [gout flare tracker](../gout-flare-tracker/).
- Use the same item for the same thing. Pick the built-in beer or add your own entry once, and reuse it.

## What the ranking is not

A pattern in a diary is not proof of a cause. Several items often travel together, such as beer and a large meal. Take the ranking to your doctor and discuss it.

The trigger ranking is part of Pro in Gout Flare Diet Log, a one-time purchase. Logging, history, flares, uric acid, the widget and the reminder work without it. All calculation happens on your phone.
