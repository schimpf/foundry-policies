# Cold Voc Calculator: Temperature Corrected Voc

> Calculate temperature corrected Voc at your lowest design temperature and check the string against the inverter's maximum input voltage.

- Web: https://apps.schimpf.es/solar-string-voltage-check/cold-voc-temperature-correction-calculator/
- App: String Check: PV Calculator, https://apps.schimpf.es/solar-string-voltage-check/index.md
Module datasheets list Voc at 25 °C. Voltage rises as the cells get colder, so the string is checked at the lowest temperature you design for.

## How the answer is worked out

Cold Voc per module = Voc × (1 + Voc coefficient / 100 × (Tmin − 25))

The coefficient is in %/°C and negative for silicon modules. Tmin is the lowest design air temperature in °C. The string value is the number of modules times cold Voc. The string passes when it is at or below the inverter's maximum input voltage. A string that lands exactly on the limit passes.

Two rules change the factor:

- With no Voc coefficient, NEC 690.7 mode uses Table 690.7(A) from NFPA 70, National Electrical Code, 2020 edition. The table ends at -40 °C.
- IEC mode multiplies the corrected value by 1 + safety margin / 100.

## Worked example

Module Voc 49.8 V, coefficient -0.25 %/°C, Tmin -20 °C, 18 modules, inverter maximum 1000 V.

- Factor = 1 + (-0.25 / 100) × (-20 − 25) = 1.1125
- Cold Voc per module = 49.8 × 1.1125 = 55.40 V
- String = 18 × 55.40 = 997.25 V
- Margin = about 2.8 V (0.28 %)

The string passes with little room. A 19th module gives 1052.65 V, which is over the limit. The maximum for this module is 18.

## What the calculator leaves out

Cold Voc is one of three string checks. The app also runs:

- Cold Vmp against the top of the MPPT window
- Hot Vmp against the bottom of the MPPT window, using ambient temperature plus cell rise
- The minimum and maximum modules per string
- A PDF report with every value, limit and margin

Use the lowest temperature your authority accepts, and the coefficient from the datasheet of the exact module model.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/cold-voc-temperature-correction-calculator/
