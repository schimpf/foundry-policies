# Subnautica base power calculator

> Add up solar, thermal, bioreactor and nuclear output against your bases power draw, for Subnautica and Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-base-power-calculator/
- App: Deep Dive Calc: Base Power, https://werkalio.com/deep-sea-survival-calc-subnautica/index.md
A base has enough power when its sources make at least as much energy per second as its devices use. Enter what you have built, and the calculator shows the surplus or deficit with every listed device running at once.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-base-power-calculator/

The numbers on this page are the tables built into Deep Dive Calc (data version 1). They come from community testing and may change with game updates. This is an unofficial fan tool, not affiliated with or endorsed by Unknown Worlds Entertainment or KRAFTON.

## Power made by each source

| Source | Output per unit, energy per second | Depends on |
|---|---|---|
| Solar panel | up to 0.25 | depth and daylight |
| Thermal plant | up to 1.65 | water temperature |
| Bioreactor | 0.84 | fixed |
| Nuclear reactor | 4.16 | fixed |

The bioreactor and nuclear figures are the output while the reactor is running. The calculator does not work out how long its fuel or a reactor rod lasts.

### Solar panels by depth

Solar output falls in a straight line from 0.25 at the surface to zero at a maximum depth. That depth is 250 m in the original game and 200 m in Below Zero.

`output = 0.25 × (maximum depth − depth) ÷ maximum depth × daylight share`

| Depth | Original game | Below Zero |
|---|---|---|
| 0 m | 0.25 | 0.25 |
| 50 m | 0.20 | 0.19 |
| 100 m | 0.15 | 0.13 |
| 150 m | 0.10 | 0.06 |
| 200 m | 0.05 | 0.00 |
| 250 m | 0.00 | 0.00 |

The table is for full daylight. At a 50% daylight share, halve the figure.

### Thermal plants by temperature

A thermal plant makes nothing at 25 °C or below and reaches its full 1.65 at 100 °C. Between the two, output rises in a straight line.

`output = 1.65 × (temperature − 25) ÷ 75`

| Water temperature | Output |
|---|---|
| 30 °C | 0.11 |
| 40 °C | 0.33 |
| 50 °C | 0.55 |
| 70 °C | 0.99 |
| 100 °C | 1.65 |

## Power used by base devices

| Device | Draw, energy per second |
|---|---|
| Power cell charger | 1.25 |
| Water filtration machine | 0.85 |
| Battery charger | 0.75 |
| Scanner room (scanning) | 0.50 |
| Moonpool (charging a vehicle) | 0.25 |
| Spotlight | 0.05 |
| Floodlight | 0.05 |

One of each adds up to 3.70 per second. A single nuclear reactor (4.16) covers that with 0.46 to spare.

## Worked example

You have a base at 100 m in the original game with a water filtration machine, a scanning scanner room and a power cell charger. They use 0.85 + 0.50 + 1.25 = 2.60 per second.

1. Four solar panels at 100 m in full daylight make 4 × 0.15 = 0.60.
2. Two bioreactors make 2 × 0.84 = 1.68.
3. Together that is 2.28, a deficit of 0.32 per second.
4. One thermal plant in 50 °C water adds 0.55. The base now makes 2.83, a surplus of 0.23.

The same build in Below Zero makes less from its panels (0.50 in total). It is short by 0.42 before the thermal plant and has a surplus of 0.13 with it.

## How many solar panels for a water filtration machine

The machine draws 0.85 per second. In full daylight you need 4 panels at the surface in either game. At 100 m you need 6 in the original game and 7 in Below Zero. At night solar panels add nothing, so plan the daylight share or add a source that does not depend on the sun.

## Keep your bases on your phone

Deep Dive Calc is an Android app with the same calculation. You can save several named bases for each game, add custom sources and devices with your own figures, and put one base's surplus or deficit on your home screen as a widget. The calculators work without a connection, and the app is in English.

Before a long trip away from base, you can also [check your air with the oxygen calculator](../subnautica-oxygen-calculator/).
