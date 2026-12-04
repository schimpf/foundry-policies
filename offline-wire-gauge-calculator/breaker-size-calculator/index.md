# Breaker Size Calculator for Continuous Loads

> Breaker size calculator: enter amps or watts and get the next standard NEC breaker rating, with the 125 % continuous load rule applied.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/breaker-size-calculator/
- App: Wire Gauge: NEC Wire Size, https://apps.schimpf.es/offline-wire-gauge-calculator/index.md
## How the answer is worked out

The calculator turns the load into amps, adds 25 % if the load is continuous, and picks the smallest standard rating at or above that number.

- Amps from watts, DC: W / V
- Amps from watts, single-phase AC: W / (V × power factor)
- Amps from watts, three-phase AC: W / (√3 × V × power factor)
- Continuous load (3 hours or more): sizing current = 125 % of the load
- Standard ratings follow NFPA 70 (the NEC), 2023 edition, 240.6(A): 15, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100, 110, 125, 150, 175, 200 A and larger sizes

The 125 % rule for the overcurrent device comes from 210.20(A) for branch circuits and 215.3 for feeders in the same edition.

## Worked example

A 7,000 W load runs on 240 V single-phase at a power factor of 0.85, continuously.

- Load current: 7,000 / (240 × 0.85) = 34.31 A
- Sizing current: 34.31 × 1.25 = 42.89 A
- Next standard rating: 45 A

The same load treated as non-continuous needs 34.31 A, so a 35 A breaker.

## What the calculator leaves out

The breaker protects the wire, so the wire has to match it. Offline Wire Gauge Calculator also does these steps:

- picks the wire from ampacity, voltage drop and breaker rules together and names the limit that set the size
- derates ampacity for ambient temperature and for more than three current-carrying conductors
- applies the 240.4(D) small-conductor limits, such as 15 A on 14 AWG copper, and the 110.14(C) termination temperature
- checks a breaker size you enter and tells you if it is too small for the load or too large for the wire
- lets you override the suggested breaker

Results are estimates. Verify with local code and the authority having jurisdiction.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/breaker-size-calculator/
