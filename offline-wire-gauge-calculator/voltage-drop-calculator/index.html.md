# Voltage Drop Calculator and Wire Size Calculator

> Voltage drop calculator for DC, single-phase and three-phase runs. Finds the smallest wire size that stays within your drop target.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/voltage-drop-calculator/
- App: Wire Gauge: NEC Wire Size, https://apps.schimpf.es/offline-wire-gauge-calculator/index.md
## How the answer is worked out

The calculator tries each wire size from small to large and stops at the first one whose drop is within your target.

- Drop in volts = factor × L × I × R
- Factor: 2 for DC and single-phase AC (current goes out and comes back), 1.732 (√3) for three-phase AC
- L is the one-way length in feet, I is the current in amps, R is the wire resistance in ohms per foot
- Allowed drop = target % / 100 × supply voltage

Resistance comes from the public AWG diameter formula and the resistivity of annealed copper at 20 °C. Aluminum uses 61 % of copper conductivity, so its resistance is about 1.64 times higher at the same size. NFPA 70 (the NEC), 2023 edition, gives 3 % for a branch circuit and 5 % for feeder plus branch together in informational notes to Articles 210 and 215. These notes carry no requirement, so you can set a stricter target.

## Worked example

A 240 V single-phase circuit carries 32 A over 100 ft one way, in copper, with a 3 % target.

- Allowed drop: 3 % × 240 V = 7.2 V
- Round trip, 2 × 100 ft × 32 A = 6,400 ft·A, multiplied by R for each size

| Size | Drop (V) | Drop (%) | Within 3 %? |
|---|---|---|---|
| 14 AWG | 16.16 | 6.73 | No |
| 12 AWG | 10.16 | 4.24 | No |
| 10 AWG | 6.39 | 2.66 | Yes |
| 8 AWG | 4.02 | 1.68 | Yes |

The smallest size that passes is 10 AWG, with a drop of 6.39 V (2.66 %).

## What the calculator leaves out

This tool checks voltage drop only. The wire also has to carry the current, and 32 A at 125 % for a continuous load means a 40 A design current, which can call for a larger wire than 10 AWG. Offline Wire Gauge Calculator checks all of these together and shows which one set the size:

- ampacity from NEC Table 310.16 or 310.17, with ambient temperature and conductor count derating
- the 125 % continuous load rule and the 240.4(D) small-conductor limits
- the 110.14(C) termination temperature
- AC reactance and power factor from Chapter 9 Table 9, and DC resistance from Table 8
- maximum length for a chosen wire, and maximum load for a chosen wire and length

Results are estimates. Verify with local code and the authority having jurisdiction.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/voltage-drop-calculator/
