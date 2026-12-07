# NEC 690.7 Table or Voc Coefficient: String Sizing

> Compare NEC 690.7 string sizing with the Table 690.7(A) factor and with the datasheet Voc coefficient, and see how many modules each allows.

- Web: https://apps.schimpf.es/solar-string-voltage-check/nec-table-or-coefficient-calculator/
- App: String Check: PV Calculator, https://apps.schimpf.es/solar-string-voltage-check/index.md
NEC 690.7 lets you correct Voc for cold weather in two ways. The two give different cold Voc values, and the difference can cost a module in the string.

Source: NFPA 70, National Electrical Code, 2020 edition, Section 690.7(A). Numbering and wording differ between editions, and local authorities may amend them.

## How the answer is worked out

- Coefficient method: cold Voc = Voc × (1 + coefficient / 100 × (Tmin − 25))
- Table method: cold Voc = Voc × the Table 690.7(A) factor for the lowest expected ambient

The table has one factor for each 5 °C band, from 1.02 (24 to 20 °C) to 1.25 (-36 to -40 °C). A fractional temperature uses the colder row. The table applies to crystalline and multicrystalline silicon modules and ends at -40 °C.

For each method, the maximum modules by Voc is the inverter's maximum input voltage divided by cold Voc, rounded down.

## Worked example

Module Voc 45 V, coefficient -0.26 %/°C, Tmin -20 °C, inverter maximum 1000 V.

| Method | Factor | Cold Voc per module | Maximum modules |
|---|---|---|---|
| Coefficient | 1.117 | 50.27 V | 19 |
| Table 690.7(A) | 1.18 | 53.10 V | 18 |

The table is 2.84 V higher per module. For 19 modules that is 1008.9 V against 955.0 V, so the table method rejects the 19th module.

## What the calculator leaves out

The app uses the datasheet coefficient when the module has one and falls back to the table only when the Voc coefficient is missing. It also covers:

- Cold Vmp and hot Vmp against the MPPT window
- IEC mode with an optional safety margin on cold Voc
- Minimum and maximum modules per string for each MPPT input
- A PDF report with every value, limit and margin

Ask the authority for your project which method it accepts.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/nec-table-or-coefficient-calculator/
