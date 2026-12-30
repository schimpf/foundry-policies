# Refrigerant Leak Limit Calculator, Pounds You Can Add

> See how many pounds of refrigerant you can add before an appliance reaches a 10%, 20% or 30% annualized leak rate.

- Web: https://werkalio.com/refrigerant-recovery-log/refrigerant-leak-limit-calculator/
- App: Refrigerant Recovery Log: HVAC, https://werkalio.com/refrigerant-recovery-log/index.md
## How the limit is worked out

The annualized leak rate is:

pounds added ÷ full charge × 365 ÷ days since the last add × 100

The calculator turns that around. It finds the largest amount, to 0.01 lb, that keeps the rate under the limit for your appliance type.

| Appliance type | Limit |
|---|---|
| Comfort cooling | 10% |
| Commercial refrigeration | 20% |
| Industrial process refrigeration | 30% |

Days are counted from 1 to 365. A same-day add counts as 1 day, and an appliance with no earlier add counts as 365. A result at 80% of the limit or higher is marked as near it. A result equal to the limit counts as reaching it.

The limits apply here to appliances with a full charge of 15 lb or more that use a refrigerant with a GWP above 53. The source is 40 CFR Part 84, Subpart C, section 84.106 (EPA rule under the AIM Act, published October 2024). Check the current text on eCFR before you decide on a repair.

## Worked example

A comfort cooling unit holds 40 lb, and you last added refrigerant 90 days ago.

1. 10% of 40 lb is 4 lb per year.
2. 90 days is 90 ÷ 365 of a year, so 4 × 90 ÷ 365 = 0.986 lb.
3. The most you can add and stay under 10% is 0.98 lb.
4. Adding 2 lb gives 2 ÷ 40 × 365 ÷ 90 × 100 = 20.3%, shown as 20%. That is over the limit.

The same unit allows different amounts depending on the last add:

| Days since last add | Most you can add |
|---|---|
| 30 | 0.32 lb |
| 90 | 0.98 lb |
| 180 | 1.97 lb |
| 365 | 3.99 lb |

## What the calculator leaves out

- Residential and light commercial air conditioning and heat pumps are excluded from section 84.106. The calculator does not ask about this.
- It does not cover R-22 or R-12. Those fall under 40 CFR Part 82, Subpart F, which has its own thresholds.
- It does not cover other appliance types, exceptions for particular additions, the rolling average method, or repair and inspection deadlines.

The app keeps the date and pounds of each add per appliance, so it can count the days for you. It shows the leak rate before you save a job and lists appliances over or near their limit on the Alerts tab.

An interactive calculator is on the web page: https://werkalio.com/refrigerant-recovery-log/refrigerant-leak-limit-calculator/
