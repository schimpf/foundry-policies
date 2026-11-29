# Crash and ANR Alerts: Google Play Rate Limits

> The Play bad-behavior limits for crash rate (1.09%) and ANR rate (0.47%), how to read them and how to set crash and ANR alerts for your apps.

- Web: https://apps.schimpf.es/android-developer-manager/crash-and-anr-rate-alerts-play-limits/
- App: DevManager: Play Console Stats, https://apps.schimpf.es/android-developer-manager/index.md
## The limits Google Play uses

Google Play measures the stability of every app in Android vitals. Two numbers decide whether an app is in "bad behavior" territory, which can reduce its visibility on Google Play:

| Metric | Overall limit | Per phone model limit |
|---|---|---|
| User-perceived crash rate | 1.09 percent | 8 percent |
| User-perceived ANR rate | 0.47 percent | 8 percent |

Source: Android Developers documentation, "Android vitals: bad behavior thresholds". Google can change these numbers, so check that page for the current values.

## What the rates mean

- Crash rate is the share of daily active users who had at least one crash they could notice while using the app.
- ANR rate is the share of daily active users who had at least one "Application Not Responding" dialog, which appears when the app blocks the main thread for too long.

Both rates count users. A user with five crashes in a day counts once.

## Worked example

An app has 20,000 daily active users.

| Metric | Users affected | Rate | Against the limit |
|---|---|---|---|
| Crashes | 250 | 250 / 20,000 = 1.25 percent | over 1.09 |
| ANRs | 80 | 80 / 20,000 = 0.40 percent | under 0.47 |

The limit in users is 218 for crashes (1.09 percent of 20,000, rounded down) and 94 for ANRs (0.47 percent). This app is 32 users over on crashes and 14 users under on ANRs.

```
crash  1.25 |##########################| over  (limit 1.09)
anr    0.40 |#########################   | under (limit 0.47)
```

## How the alerts work in the app

Developer Manager reads the user-perceived crash and ANR rates from the Play Reporting API and compares each app with your thresholds.

- An alert fires when the rate is higher than the threshold. A rate equal to the threshold does not fire.
- Defaults are the Play limits: 1.09 percent for crashes and 0.47 percent for ANRs.
- You can set your own threshold between 0.1 and 10 percent, for example 0.8 percent to hear about a problem before the Play limit.
- An alert fires once per report date, and again only after the cooldown (1 to 72 hours, default 12).
- When a rate is over the limit, the app marks it in the app list and on the app detail screen.

Crash and ANR rate alerts from one sync arrive as one summary together with sales spike alerts, so a bad release does not flood your notifications.

## What to do after an alert

1. Open the app detail screen to see which rate is over the limit.
2. Open Android vitals in Play Console and look at the clusters, which group similar stack traces.
3. Compare the date with your last release.
4. Fix the top cluster first. One cluster often accounts for most affected users.
5. Check the rate again after the next report. Play data lags, so a fix can take a few days to show.

## Picking your own threshold

The Play limit is the point where Google acts, so an alert at that value comes late. With the example app above, a threshold of 0.8 percent for crashes would have fired when 160 users were affected, well before the 218 users of the limit. A lower threshold means more alerts on apps with few users, where a handful of crashes moves the rate a lot. For a small app, keep the defaults and look at the trend on the app detail screen.

## Why the data is not instant

Play vitals are not live. A rate for a day is complete only after Google has processed it, and the app syncs every hour. A missing value shows as a dash when Play has no data, for example for an app with very few users.

## Sales alerts as well

Installs and revenue have their own alerts. See [how sales spike alerts are calculated](../sales-spike-alerts-percent-formula/) and [net revenue after fees](../app-revenue-tracker-net-revenue/).

## Crash and ANR alerts on your phone

Developer Manager gives you Play console stats for every app you publish, with crash and ANR alerts, ANR rate alerts and a portfolio overview in one list. Set your thresholds in Settings and the app compares every new report with them.
