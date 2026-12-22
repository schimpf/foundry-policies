# Aquarium water parameter range checker

> Check whether a water test result is inside the target range for a freshwater, planted or reef tank, in dKH or ppm and °C or °F.

- Web: https://werkalio.com/aquarium-water-log/aquarium-water-parameter-range-checker/
- App: Tanklog: Aquarium Water Log, https://werkalio.com/aquarium-water-log/index.md
## How the check works

Pick the tank type and the parameter, enter the reading from your test kit, and the checker compares it with a target range. The ranges are the starting values the Aquarium water log app puts on a new tank. You can overwrite the minimum and maximum with your own numbers.

The comparison follows three rules:

- The limits are inclusive. A reading equal to the minimum or the maximum counts as in range.
- There is no tolerance. 9.01 dKH is above a maximum of 9.
- A target can have only one limit. Ammonia and nitrite have a maximum of 0 and no minimum, so any reading above 0 is above range.

Alkalinity (KH), general hardness (GH) and temperature are compared in dKH, dGH and °C. If your kit reads in ppm or your thermometer in °F, the checker converts the reading first: ppm divided by 17.848 gives dKH, and (°F − 32) × 5 / 9 gives °C.

## Starting ranges

| Parameter | Freshwater | Planted | Reef |
| --- | --- | --- | --- |
| pH | 6.5 to 7.5 | 6.5 to 7.5 | not set |
| KH | 3 to 8 dKH | 3 to 8 dKH | 7 to 9 dKH |
| Nitrate | up to 20 ppm | up to 20 ppm | 2 to 10 ppm |
| Phosphate | not set | 0.5 to 2 ppm | 0.02 to 0.1 ppm |
| Temperature | 24 to 26 °C | 24 to 26 °C | 25 to 26 °C |

Planted tanks also start with ranges for iron (0.05 to 0.5 ppm) and CO2 (20 to 30 ppm). Reef tanks start with calcium (400 to 450 ppm), magnesium (1250 to 1350 ppm) and salinity (1.024 to 1.026 SG).

## Worked example

A reef tank test kit reads 160 ppm alkalinity. Divide by 17.848 to get 8.96 dKH. The reef range is 7 to 9 dKH, so the reading is in range, only 0.04 dKH below the top. A reading of 162 ppm converts to 9.08 dKH and is above range.

In a freshwater tank, a nitrate reading of 25 ppm against a maximum of 20 ppm is 5 ppm above range.

## What the checker leaves out

It checks one reading at a time. The app keeps every test per tank, marks out-of-range values on the tank screen, and draws a chart per parameter with the target range as a band, so you can see whether a value is drifting toward a limit before it crosses. It also lets you add custom parameters with their own unit and range.

An interactive calculator is on the web page: https://werkalio.com/aquarium-water-log/aquarium-water-parameter-range-checker/
