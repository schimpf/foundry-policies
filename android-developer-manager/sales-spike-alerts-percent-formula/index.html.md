# Sales Spike Alerts: Percent Above the 7-Day Average

> How a sales spike alert for installs and revenue is calculated against the 7-day average, with a worked example, defaults and a calculator.

- Web: https://apps.schimpf.es/android-developer-manager/sales-spike-alerts-percent-formula/
- App: DevManager: Play Console Stats, https://apps.schimpf.es/android-developer-manager/index.md
## What a sales spike alert checks

A sales spike alert tells you when installs or net revenue of an app jump well above normal. Normal here means the average of the 7 days before. Developer Manager runs this check after every sync, separately for installs and for net revenue, for each app.

It is useful for a developer sales tracker because a spike is often the first sign of a mention, a feature or a store change, and you can react the same day.

## The formula

For the newest report day:

1. Take the 7 days before it.
2. Add their values and divide by 7. Days with no data count as 0.
3. Spike percent = (today minus average) divided by average times 100, rounded to a whole percent.
4. The alert fires when the spike percent is at least your threshold.

Two rules protect against false alarms:

- At least 3 of the 7 earlier days must have data. With less history the app does not judge.
- If the average is 0 there is no baseline, so no alert fires.

Revenue is compared in net revenue (after tax and fee), so refunds and the service fee are already inside the numbers. See [net revenue after Play fees](../app-revenue-tracker-net-revenue/) for that calculation.

## Worked example

Installs of one app over the 7 days before the newest report day:

| Day | Installs |
|---|---|
| 1 | 20 |
| 2 | 24 |
| 3 | 18 |
| 4 | 22 |
| 5 | 26 |
| 6 | 20 |
| 7 | 22 |

The total is 152, so the average is 152 / 7 = 21.7. The newest day has 40 installs.

Spike percent = (40 - 21.7) / 21.7 x 100 = 84 percent.

With the default threshold of 50 percent, this fires. With a threshold of 100 percent it does not.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/sales-spike-alerts-percent-formula/

Leave a day empty when the report has no row for it.

## Settings

| Setting | Default | Range |
|---|---|---|
| Spike threshold | 50 percent | 10 to 500 percent |
| Cooldown | 12 hours | 1 to 72 hours |
| Spike alerts | on | on or off |

A low threshold suits an app with steady daily numbers. An app that gets 2 installs on most days jumps by 100 percent with 4 installs, so a higher threshold keeps the alerts useful.

## Cooldown

An alert fires once per report date. After it fires, the same kind of alert for the same app waits until the cooldown has passed and a newer report day exists. A repeat check on the same data never sends a second message.

## Alerts arrive in groups

Alerts from one sync arrive as one summary notification instead of one message per app. You can also choose a digest, one notification per hour or per day at a time you pick. Notifications hide amounts on the lock screen.

## Choosing a threshold

Look at the daily numbers of your busiest app over a normal month. If installs move between 40 and 60 around an average of 50, a day with 75 is 50 percent above average and already a strong day, so the default fits. If an app sits at 5 installs a day, 8 installs is 60 percent above average, which is only three extra installs. Raise the threshold for small apps, for example to 150 or 200 percent, and keep the default for apps with steady volume.

Install spikes and revenue spikes use the same threshold but are judged on their own history. A day with many installs and normal revenue alerts for installs only.

## Report timing

Google updates the reports about once a day, and the app syncs every hour. The newest day can be incomplete when it first appears, so a spike alert reflects the report as Google published it at that time.

## Crash and ANR alerts

Spike alerts cover installs and sales. Stability has its own alerts. Read [crash and ANR rate limits on Google Play](../crash-and-anr-rate-alerts-play-limits/) for the thresholds.

## Get the alerts on your phone

Developer Manager is a Play console stats app with an app revenue tracker, an app install tracker and sales spike alerts for all your apps in one place. Set the percentage and the cooldown in Settings, and the app does the checks after each sync.
