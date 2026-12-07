# PV String Calculator: Voc Vmp MPPT Check

> Calculate cold Voc, hot Vmp and max modules per string for your inverter, with the formulas and a worked example. Try the string voltage check here.

- Web: https://apps.schimpf.es/solar-string-voltage-check/pv-string-calculator/
- App: String Check: PV Calculator, https://apps.schimpf.es/solar-string-voltage-check/index.md
A PV string calculator checks whether a number of modules in series stays inside the inverter's voltage limits at your coldest and hottest design temperatures. This page shows the three checks, the formulas, a worked example and a calculator you can use right here.

## The three string voltage checks

Module datasheets give Voc and Vmp at 25 °C (STC). Voltage rises when the cells are cold and falls when they are hot, so a string is checked at both extremes.

| Check | Value | Limit | Passes when |
|---|---|---|---|
| Cold Voc | Voc at the lowest design temperature, times modules | Inverter maximum input voltage | Value is at or below the limit |
| Cold Vmp | Vmp at the lowest design temperature, times modules | Top of the MPPT window | Value is at or below the limit |
| Hot Vmp | Vmp at the highest cell temperature, times modules | Bottom of the MPPT window | Value is at or above the limit |

The margin is the distance to the limit in volts. The percent margin is that distance divided by the limit. A negative margin fails.

## Formulas

Temperature coefficients are in %/°C and are negative for silicon modules.

1. Temperature corrected Voc (cold Voc per module) = Voc × (1 + coefficient Voc / 100 × (Tmin − 25))
2. Cold Vmp per module = Vmp × (1 + coefficient Vmp / 100 × (Tmin − 25))
3. Hot Vmp per module = Vmp × (1 + coefficient Vmp / 100 × (Tmax + cell rise − 25))
4. String value = modules per string × the per-module value

Tmin is the lowest design air temperature. Tmax is the highest ambient temperature. Cell rise is how much hotter the cells run than the air. The app starts with a design range of -10 to 40 °C and a cell rise of 30 °C. Change all three to match your site.

If the datasheet has no Voc coefficient, NEC 690.7 mode uses the correction table instead. See [NEC 690.7 string sizing](../nec-690-7-string-sizing/). IEC mode multiplies the corrected Voc by 1 + safety margin / 100.

## Max modules per string and min modules per string

Each limit gives one bound.

- Maximum by Voc = inverter maximum input voltage ÷ cold Voc per module, rounded down
- Maximum by Vmp = top of the MPPT window ÷ cold Vmp per module, rounded down
- Minimum = bottom of the MPPT window ÷ hot Vmp per module, rounded up

The maximum modules per string is the smaller of the two maximums. If the minimum is larger than the maximum, no string length fits this module and inverter pair.

## Worked example

Module: Voc 41.5 V, Vmp 34.5 V, Voc coefficient -0.27 %/°C, Vmp coefficient -0.34 %/°C.
Inverter: maximum input 600 V, MPPT window 200 to 500 V.
Design: -10 °C to 40 °C, cell rise 30 °C.

1. Cold Voc factor = 1 + (-0.27 / 100) × (-10 − 25) = 1.0945. Cold Voc per module = 41.5 × 1.0945 = 45.42 V.
2. Cold Vmp factor = 1 + (-0.34 / 100) × (-35) = 1.119. Cold Vmp per module = 34.5 × 1.119 = 38.61 V.
3. Hot Vmp factor = 1 + (-0.34 / 100) × (40 + 30 − 25) = 0.847. Hot Vmp per module = 34.5 × 0.847 = 29.22 V.
4. Maximum by Voc = 600 ÷ 45.42 = 13.2, so 13.
5. Maximum by Vmp = 500 ÷ 38.61 = 12.95, so 12.
6. Minimum = 200 ÷ 29.22 = 6.84, so 7.

Valid strings are 7 to 12 modules. Cold Vmp sets the upper limit here.

Result for 12 modules:

| Check | Value | Limit | Margin |
|---|---|---|---|
| Cold Voc | 545.06 V | 600 V | 54.94 V (9.16 %) |
| Cold Vmp | 463.27 V | 500 V | 36.73 V (7.35 %) |
| Hot Vmp | 350.66 V | 200 V | 150.66 V (75.33 %) |

With 13 modules, cold Vmp is 501.87 V. That is 1.87 V over the MPPT limit, so the check fails even though cold Voc still passes.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/pv-string-calculator/

## Do the same check in the app

String Check: PV Calculator runs these three checks for every MPPT input. You pick a module and an inverter, set the modules per string, and read pass or fail with the margin in volts and percent. The app shows the minimum and maximum modules per string, and Apply sets every MPPT input to a valid length. If no length fits, the result names the limit that blocks it.

- Up to 60 modules per string and 20 strings in parallel for each MPPT input
- NEC 690.7 and IEC modes, set once in Settings or changed per check
- Built-in modules and inverters, plus your own entries with Voc, Vmp, Isc, Imp, coefficients and MPPT range
- PDF report with every value, limit and margin
- Works offline, with no account

Built-in values are typical datasheet values. Compare them with the datasheet of the exact model and with your local electrical code before you install.
