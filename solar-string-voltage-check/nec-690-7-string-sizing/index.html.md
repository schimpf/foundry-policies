# NEC 690.7 String Sizing: Cold Voc Table

> NEC 690.7 temperature correction factors for Voc, with the 690.7(A) table, the coefficient method and a worked string sizing example.

- Web: https://apps.schimpf.es/solar-string-voltage-check/nec-690-7-string-sizing/
- App: String Check: PV Calculator, https://apps.schimpf.es/solar-string-voltage-check/index.md
NEC 690.7 sets the maximum voltage of a PV system. You must correct module Voc for the lowest expected temperature, multiply by the number of modules in series, and keep the result at or below the equipment's maximum input voltage. This page lists the correction factors and shows the calculation for string sizing.

Source: NFPA 70, National Electrical Code, 2020 edition, Section 690.7(A). Section numbering and wording differ between editions, and local authorities may amend them. Check the edition your jurisdiction has adopted.

## Two ways to correct Voc

1. Datasheet coefficient. If the module datasheet gives a Voc temperature coefficient, use it with the lowest expected ambient temperature.
2. Table 690.7(A). If the module has no Voc coefficient, multiply Voc by the factor from the table. The table applies to crystalline and multicrystalline silicon modules.

The coefficient method is the one most installers use because datasheets almost always list it.

## Coefficient method

Cold Voc per module = Voc × (1 + coefficient / 100 × (Tmin − 25))

Coefficient is in %/°C and negative. Tmin is the lowest expected ambient temperature in °C.

Example: Voc 41.5 V, coefficient -0.27 %/°C, Tmin -10 °C.

- Factor = 1 + (-0.27 / 100) × (-10 − 25) = 1.0945
- Cold Voc = 41.5 × 1.0945 = 45.42 V

## Table 690.7(A) correction factors

| Lowest expected ambient (°C) | Factor |
|---|---|
| 24 to 20 | 1.02 |
| 19 to 15 | 1.04 |
| 14 to 10 | 1.06 |
| 9 to 5 | 1.08 |
| 4 to 0 | 1.10 |
| -1 to -5 | 1.12 |
| -6 to -10 | 1.14 |
| -11 to -15 | 1.16 |
| -16 to -20 | 1.18 |
| -21 to -25 | 1.20 |
| -26 to -30 | 1.21 |
| -31 to -35 | 1.23 |
| -36 to -40 | 1.25 |

For a fractional temperature, use the colder row. The table ends at -40 °C. Below that you need the module's coefficient.

Example: the same module without a coefficient, Tmin -10 °C. Factor 1.14, so cold Voc = 41.5 × 1.14 = 47.31 V. That is 1.89 V per module higher than the coefficient method gives, because the table is conservative.

## From cold Voc to modules per string

Maximum modules per string = inverter maximum input voltage ÷ cold Voc per module, rounded down.

With a 600 V inverter and 45.42 V cold Voc per module: 600 ÷ 45.42 = 13.2, so 13 modules. With the table factor, 600 ÷ 47.31 = 12.7, so 12 modules. The table method costs one module in this case.

This is only the Voc limit. The string also has to keep cold Vmp under the top of the MPPT window and hot Vmp above the bottom. The formulas and a full example are in the [PV string calculator](../pv-string-calculator/) guide.

## Check the real limit

- Use the lowest temperature your authority accepts. Some use the ASHRAE extreme minimum, others use a local record low.
- Use the inverter's maximum input voltage for the Voc check.
- Use the datasheet coefficient of the exact module model.
- Rounding down is the safe direction. A string that lands exactly on the limit passes.

## Run NEC 690.7 string sizing in the app

String Check: PV Calculator has an NEC 690.7 mode. It corrects cold Voc with the datasheet coefficient. If a module has no Voc coefficient, it uses the 690.7(A) table down to -40 °C. The result shows cold Voc against the inverter's maximum input voltage with the margin in volts and percent, and gives the minimum and maximum modules per string. Set NEC 690.7 as the default standard in Settings, or switch a single check to IEC mode, which adds an optional safety margin to cold Voc.

The app is a calculation aid. Compare its values with the module datasheet and the code edition that applies to your project.
