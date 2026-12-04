# Daily Pain Score Calculator for a Pain Log

> How a pain log turns several body map ratings into one daily score: 0.6 times the highest plus 0.4 times the average, with a worked example.

- Web: https://apps.schimpf.es/body-pain-map-log/daily-pain-score-calculator/
- App: Pain Log: Body Pain Map, https://apps.schimpf.es/body-pain-map-log/index.md
A chronic pain log often has several ratings per day: a stiff neck in the morning, a sore knee at noon, a worse back in the evening. To chart weeks or show a doctor which days were bad, you need one number per day. This page explains the formula Body Pain Map Log uses and lets you try it.

## The formula

The daily score uses every region rating you logged that day, across all entries:

daily score = round(0.6 × highest rating + 0.4 × average rating)

- Highest rating: the largest single region rating of the day.
- Average rating: the mean of all region ratings of the day. Every region rating counts, so a region rated in two entries counts twice.
- Round to the nearest whole number, with .5 rounding up.
- The result stays between 0 and 10.

The highest rating gets more weight because your worst moment shapes how the day felt. The average keeps one spike from hiding that many regions hurt.

## Worked example

You log two entries on one day.

| Entry | Region | Rating |
|---|---|---|
| Morning | Lower back | 6 |
| Morning | Right knee | 4 |
| Evening | Lower back | 7 |
| Evening | Neck | 3 |

1. All ratings: 6, 4, 7, 3.
2. Highest: 7.
3. Average: (6 + 4 + 7 + 3) ÷ 4 = 5.
4. 0.6 × 7 = 4.2 and 0.4 × 5 = 2.0.
5. 4.2 + 2.0 = 6.2, which rounds to 6.

A second example with a rounding step: ratings 8 and 2. Highest 8, average 5. 0.6 × 8 = 4.8 and 0.4 × 5 = 2.0. The sum is 6.8, which rounds to 7.

A day where only one region is rated gives that rating back. A rating of 5 alone gives 0.6 × 5 + 0.4 × 5 = 5.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/body-pain-map-log/daily-pain-score-calculator/

## What the score means

The app labels a day with the same ranges as a single rating: 0 is no pain, 1 to 3 mild, 4 to 6 moderate, 7 to 8 severe and 9 to 10 very severe. These are the app's labels. They are not a clinical grading. The 0 to 10 numeric rating scale itself is described in Hawker GA et al., "Measures of adult pain," Arthritis Care & Research, 2011, volume 63, supplement 11, pages S240 to S252.

## When the number does not fit

A formula cannot know that one bad hour ruined a day, or that a high rating was short. In the app you can set the day's score yourself. A day with a set score is marked as manual, and the chart uses your number instead of the calculated one.

## Where the score goes

In the app, the daily score feeds the chart for the last 7, 30 or 90 days, the home-screen widget and the PDF or CSV report for your doctor. The regions behind each score are in the heatmap and in the report entries. To see how the 36 regions and four pain types work, read the [body pain map chart](../body-pain-map-chart/).

## Use it in Body Pain Map Log

The app does this calculation for you each time you save an entry. It works as a fibromyalgia pain diary, a lupus pain tracker or an MS pain tracker, and the data stays on your phone.
