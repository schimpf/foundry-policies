# App Revenue Tracker: Net Revenue After Play Fees

> How to work out net revenue for a Google Play app after tax, the service fee and currency conversion, with a worked example and a calculator.

- Web: https://apps.schimpf.es/android-developer-manager/app-revenue-tracker-net-revenue/
- App: DevManager: Play Console Stats, https://apps.schimpf.es/android-developer-manager/index.md
## What net revenue means for a Google Play app

The sales report in Play Console lists every order with the amount charged to the buyer. You keep less than that amount. Tax comes out first, then Google's service fee, and the rest arrives in your payout currency.

An app revenue tracker should show the last number. Developer Manager does this for every app on your account: each sale is reduced by tax and fee, then converted into the currency you chose. Net revenue in the app is what is left after both.

## The formula

Per app, per day and per sale currency, the app adds up the orders and refunds of that day and then calculates:

1. Net of tax = charged amount minus taxes collected.
2. Service fee = net of tax times 15 percent, rounded to the nearest minor unit (half to even).
3. Net revenue = net of tax minus service fee.
4. Converted net revenue = net revenue times the European Central Bank reference rate of the sale date.

The sales report has no fee column, so the 15 percent is an estimate. It is the Play service fee for the first USD 1 million of yearly earnings (source: Google Play Console Help, "Service fees"). Above that amount, or for other product types, your real fee can differ. Check your payout reports in Play Console for the final figure.

Amounts are kept as whole numbers of cents (minor units), so a day with many small orders adds up exactly.

## Worked example

One order of 10.00 EUR, with 1.60 EUR tax included, and you view your stats in USD at a rate of 1.10 USD per EUR.

| Step | Calculation | Result |
|---|---|---|
| Charged amount | from the sales report | 10.00 EUR |
| Taxes collected | from the sales report | 1.60 EUR |
| Net of tax | 10.00 - 1.60 | 8.40 EUR |
| Service fee | 8.40 x 15% | 1.26 EUR |
| Net revenue | 8.40 - 1.26 | 7.14 EUR |
| Converted | 7.14 x 1.10 | 7.85 USD |

The rate in this example is made up. The app uses the real ECB rate of the day the order was charged, so a sale keeps its value in your currency even when the exchange rate moves later.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/app-revenue-tracker-net-revenue/

The calculator uses the same steps as the app. Change the fee if your account has a different rate.

## Refunds

A refund takes its amount back out on the day the report lists it, which can differ from the day of the original sale. The refund reduces the charged amount and the tax by the same amounts the report shows. A day can therefore end below zero when a large refund lands on a quiet day.

## Which currencies work

You can pick any of 31 currencies in Settings: AUD, BGN, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, ISK, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SEK, SGD, THB, TRY, USD and ZAR. These are the currencies the ECB publishes through Frankfurter. The app starts with the currency of your device locale and uses USD when the locale has no country.

Currencies without cents, such as JPY and KRW, are handled with zero decimals.

## Where today's numbers come from

Google updates the sales reports about once a day. "Today" in the app is the newest day that appears in the reports, so the figure for the current calendar day can be incomplete until the next report arrives. The app checks for new reports every hour.

## See it for all your apps

Developer Manager reads your Play reports, calculates net revenue per app and for the whole portfolio, and shows today, the last 30 days and the change against the 7-day average. It works as a developer sales tracker and net revenue tracker on your phone, and the home-screen widget shows today's net revenue and installs. To get a message when sales jump, read [how sales spike alerts work](../sales-spike-alerts-percent-formula/).
