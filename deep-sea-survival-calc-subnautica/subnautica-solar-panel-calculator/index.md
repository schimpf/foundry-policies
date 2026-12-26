# Subnautica solar panel calculator

> Find how many solar panels your base needs at its depth and daylight, for Subnautica and Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-solar-panel-calculator/
- App: Deep Dive Calc: Base Power, https://werkalio.com/deep-sea-survival-calc-subnautica/index.md
## How the answer is worked out

One panel makes up to 0.25 energy per second. Output falls in a straight line with depth and reaches zero at 250 m in the original game and at 200 m in Below Zero.

`one panel = 0.25 × (maximum depth − depth) ÷ maximum depth × daylight share`

The calculator adds up what your devices use, divides that by the output of one panel and rounds up to a whole panel.

## Worked example

Your base in the original game is at 100 m and has a water filtration machine, a scanning scanner room and a power cell charger.

1. The devices use 0.85 + 0.50 + 1.25 = 2.60 per second.
2. One panel makes 0.25 × (250 − 100) ÷ 250 = 0.15 per second.
3. 2.60 ÷ 0.15 = 17.33, so you need 18 panels.
4. They make 18 × 0.15 = 2.70, a surplus of 0.10.

In Below Zero one panel at the same depth makes 0.125, so you need 21. At 50% daylight in the original game you need 35.

## Panels per device in full daylight

| Device | Surface | 100 m, original | 100 m, Below Zero | 200 m, original |
|---|---|---|---|---|
| Power cell charger (1.25) | 5 | 9 | 10 | 25 |
| Water filtration machine (0.85) | 4 | 6 | 7 | 17 |
| Battery charger (0.75) | 3 | 5 | 6 | 15 |
| Scanner room (0.50) | 2 | 4 | 4 | 10 |

Each row is for that device alone. For several devices, add the draws first and round up once.

## What this leaves out

The result covers the daylight share you enter. At night panels add nothing. The calculator does not work out how much energy your base stores to get through the night.

The figures are the tables built into Deep Dive Calc (data version 1). They come from community testing and may change with game updates. This is an unofficial fan tool, not affiliated with or endorsed by Unknown Worlds Entertainment or KRAFTON.

The Android app lets you mix solar panels with other sources, keep several named bases and put one base's surplus or deficit on your home screen. To mix sources here, use the [base power calculator](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-solar-panel-calculator/
