# 24V Wire Gauge Calculator: Maximum Length per Wire Size

> 24V wire gauge calculator for 12V, 24V and 48V runs. Shows how far a wire size can run before voltage drop passes your target.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/24v-wire-gauge-calculator/
- App: Wire Gauge: NEC Wire Size, https://apps.schimpf.es/offline-wire-gauge-calculator/index.md
## How the answer is worked out

The calculator sets the allowed drop in volts and divides it by the drop each foot of wire causes.

- Allowed drop = target % / 100 × supply voltage
- Maximum one-way length = allowed drop / (2 × I × R)
- I is the current in amps, R is the wire resistance in ohms per foot

Resistance comes from the public AWG diameter formula and the resistivity of annealed copper at 20 °C. Aluminum uses 61 % of copper conductivity. The factor 2 counts the supply and the return conductor.

Doubling the voltage doubles the allowed drop in volts and halves the current for the same power. The maximum length becomes four times as long.

## Worked example

A 20 A load on 24 V, copper, 3 % target. The allowed drop is 0.72 V.

| Size | Max one-way length |
|---|---|
| 12 AWG | 11.3 ft |
| 10 AWG | 18.0 ft |
| 8 AWG | 28.7 ft |
| 6 AWG | 45.6 ft |
| 4 AWG | 72.4 ft |

For 10 AWG: 0.72 / (2 × 20 × 0.000999) = 18.0 ft.

The same 480 W on 12 V draws 40 A and reaches only 4.5 ft on 10 AWG. On 48 V it draws 10 A and reaches 72.1 ft.

## What the calculator leaves out

This tool checks voltage drop only. The wire must also carry the current and suit the fuse or breaker. Offline Wire Gauge Calculator covers the rest without a signal:

- DC presets for 12 V and 24 V, with sizes from 18 AWG
- sizing by voltage drop with NEC ampacity as the minimum, using Chapter 9 Table 8 resistance
- derating for ambient temperature and conductor count
- breaker size and the 125 % continuous load rule
- maximum load for a chosen wire and length

Results are estimates. Verify with local code and the authority having jurisdiction.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/24v-wire-gauge-calculator/
