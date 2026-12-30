# Refrigerant Leak Rate Calculator and Formula

> Work out an annualized refrigerant leak rate from pounds added, full charge and days since the last add, with EPA limits and examples.

- Web: https://werkalio.com/refrigerant-recovery-log/refrigerant-leak-rate-calculator/
- App: Refrigerant Recovery Log: HVAC, https://werkalio.com/refrigerant-recovery-log/index.md
A leak rate turns one top-off into a yearly percentage of the appliance's full charge. That lets you compare a small add after two months with a larger add after a year, and hold both against a limit.

## Calculator

An interactive calculator is on the web page: https://werkalio.com/refrigerant-recovery-log/refrigerant-leak-rate-calculator/

The calculator runs the same arithmetic as the Refrigerant Recovery Log app. It is an aid and does not decide whether you comply. Check every result against the current rule.

## The formula

This is the annualizing method in EPA's rules (40 CFR 84.102 for HFCs and substitutes, 40 CFR 82.152 for ozone-depleting refrigerants):

**Leak rate % = (pounds added ÷ full charge) × (365 ÷ days) × 100**

- **Pounds added** is what you charged in on this visit.
- **Full charge** is the appliance's complete refrigerant charge in pounds.
- **Days** is the number of days since refrigerant was last added, capped at 365.

Two details match how the app handles edge cases. If there is no earlier add on record, it uses 365 days. If the previous add was on the same day, it uses 1 day, so it never divides by zero.

The rules also allow a rolling average method. This calculator and the app use the annualizing method only. Neither one adjusts for seasonal variance or other adds that the rule may let you leave out.

## Federal limits by appliance type

| Appliance category | Limit | Shown as near from |
|---|---|---|
| Comfort cooling | 10% | 8% |
| Commercial refrigeration | 20% | 16% |
| Industrial process refrigeration | 30% | 24% |

The limits come from 40 CFR 84.106 and 40 CFR 82.157. The "near" column is not part of any rule. It is an early warning at 80% of the limit.

The rule acts when a rate **exceeds** the limit. The app and this calculator already mark a rate **equal** to the limit as over, which is the more cautious reading.

## Which appliances are covered

The answer depends on the refrigerant.

- **HFCs and substitutes with a GWP above 53** (such as R-410A, R-404A, R-32 or R-454B): 40 CFR 84.106 applies from January 1, 2026 to appliances with a full charge of **15 lb or more**. It does not apply to appliances in the residential and light commercial air conditioning and heat pump subsector.
- **Ozone-depleting refrigerants** (such as R-22 or R-12): 40 CFR 82.157 applies to appliances with a full charge of **50 lb or more**.

The app applies the 15 lb and GWP above 53 test to every refrigerant in its list, including R-22 and R-12, and it does not ask about the subsector. So it can flag an appliance that the federal leak repair rule does not cover. State or local rules may be stricter than the federal ones.

## Worked examples

### Rooftop unit topped off twice

A comfort cooling unit holds 40 lb of R-410A. You add 2 lb, and the last add was 90 days ago.

2 ÷ 40 × 365 ÷ 90 × 100 = about **20%**, which is over the 10% limit.

The same 2 lb with no add in the past year works out to **5.0%**.

### Commercial rack

A commercial refrigeration system holds 120 lb of R-404A. You add 6 lb, 150 days after the last add.

6 ÷ 120 × 365 ÷ 150 × 100 = about **12.2%**, which is under the 20% limit.

## What to do when a rate is over

Under 40 CFR 84.106 and 82.157, the owner or operator generally has to repair the leak within 30 days, or 120 days where an industrial process shutdown is needed, and then verify the repair with tests. Leak inspections can follow. There are extensions and alternatives, so read the section that applies to your appliance.

An appliance that leaks 125% or more of its full charge in a calendar year also has to be reported to EPA by March 1 of the following year. The app does not add up this yearly total for you.

## Keep the numbers behind the rate

The rate depends on the dates and weights you record. Record every add, even small ones, with the date and appliance. See [what to put in a refrigerant recovery log](../refrigerant-recovery-log/).

## Leak rates in Refrigerant Recovery Log

Refrigerant Recovery Log is an Android app for HVAC technicians. Enter each appliance's category, refrigerant and full charge once. When you log an add, the app finds the previous add for that appliance and shows the rate before you save. An Alerts tab lists appliances over or near their limit. The app works in pounds and keeps records on your phone.

It is a private app, not affiliated with or endorsed by the EPA, and it does not certify compliance.
