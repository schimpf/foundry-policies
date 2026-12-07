# Max Modules per String Calculator (Voc Vmp MPPT)

> Find the min and max modules per string for your module and inverter from cold Voc, cold Vmp and hot Vmp. Voc Vmp MPPT check with a worked example.

- Web: https://apps.schimpf.es/solar-string-voltage-check/max-modules-per-string-calculator/
- App: String Check: PV Calculator, https://apps.schimpf.es/solar-string-voltage-check/index.md
The calculator gives a range. The maximum comes from the two upper limits, the minimum from the bottom of the MPPT window.

## How the answer is worked out

Each module value is corrected for temperature with the datasheet coefficients (in %/°C).

- Cold Voc = Voc × (1 + Voc coefficient / 100 × (Tmin − 25))
- Cold Vmp = Vmp × (1 + Vmp coefficient / 100 × (Tmin − 25))
- Hot Vmp = Vmp × (1 + Vmp coefficient / 100 × (Tmax + cell rise − 25))

Then each limit gives one bound.

- Maximum by Voc = inverter maximum input voltage ÷ cold Voc, rounded down
- Maximum by Vmp = top of the MPPT window ÷ cold Vmp, rounded down
- Minimum = bottom of the MPPT window ÷ hot Vmp, rounded up

The maximum modules per string is the smaller of the two maximums. If the minimum is larger, no length fits. If the datasheet has no Voc coefficient, NEC 690.7 mode uses Table 690.7(A) of NFPA 70, National Electrical Code, 2020 edition. IEC mode multiplies cold Voc by 1 + safety margin / 100.

## Worked example

Module: Voc 37 V, Vmp 31 V, Voc coefficient -0.28 %/°C, Vmp coefficient -0.35 %/°C. Inverter: 1000 V maximum, MPPT window 250 to 800 V. Design range -15 to 35 °C, cell rise 30 °C.

- Cold Voc = 37 × 1.112 = 41.14 V, so 1000 ÷ 41.14 = 24.3, which is 24 modules
- Cold Vmp = 31 × 1.14 = 35.34 V, so 800 ÷ 35.34 = 22.6, which is 22 modules
- Hot Vmp = 31 × 0.86 = 26.66 V, so 250 ÷ 26.66 = 9.4, which is 10 modules

Valid strings are 10 to 22 modules. Cold Vmp sets the maximum. At 22 modules cold Vmp is 777.48 V, 22.52 V under the limit. At 23 modules it is 812.82 V and fails.

## What the calculator leaves out

It checks one module type against one inverter. The app also covers:

- Pass or fail with the margin in volts and percent for each MPPT input
- Several MPPT inputs with their own module and string counts
- Built-in modules and inverters, plus your own entries
- A PDF report with every value, limit and margin

Compare the result with the datasheets of the exact models and the code edition that applies to your project.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/max-modules-per-string-calculator/
