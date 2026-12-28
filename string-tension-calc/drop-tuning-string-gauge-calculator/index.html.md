# Drop Tuning String Gauge Calculator

> Find the guitar or bass string gauge that keeps your current tension in drop D, half step down, whole step down or baritone tuning.

- Web: https://werkalio.com/string-tension-calc/drop-tuning-string-gauge-calculator/
- App: String Tension Calculator, https://werkalio.com/string-tension-calc/index.md
## How the gauge is chosen

The calculator first works out the tension of each string as you have it now. Then it takes the note of the new tuning and tries every gauge in the list (.007 to .090 for guitar, .025 to .200 for bass). It suggests the one whose tension comes closest to what you have now. A string that keeps its note keeps its gauge.

Tension follows the formula D'Addario publishes in its string tension guide:

**T = UW × (2 × L × F)² / 386.4**

T is the tension in pounds, UW the unit weight of the string in pounds per inch, L the scale length in inches and F the frequency of the note in hertz, with A4 at 440 Hz (ISO 16). Above .018 on guitar and .045 on bass the calculator treats a string as wound, below .017 as plain.

## Example: .046 to drop D

On a 25.5 inch scale, the .046 low string at E2 (82.41 Hz) has a unit weight of 0.00037062 lb/in in our table.

1. 2 × 25.5 × 82.41 = 4,203
2. 4,203² = 17,665,000
3. × 0.00037062 / 386.4 = 16.9 lb

At D2 (73.42 Hz) the same string has 13.4 lb. A .052 (0.00046443 lb/in) has 16.9 lb at D2, so it replaces the .046. The other five strings stay as they are.

## Gauges for a half step down

For a .010 to .046 set tuned from E standard to E flat standard, the calculator suggests .011, .014, .018, .028, .038 and .049. The total goes from 102.7 lb to 104.7 lb.

## What the calculator leaves out

The unit weights for wound strings are our own estimate for nickel-wound strings. They do not describe phosphor bronze, flatwound or nylon strings, and brands differ. Pick the nearest gauge your string maker sells. The calculator does not check nut slots, intonation or neck relief, which may need adjusting after a gauge change.

The Android app String Tension Calculator shows the tension for the gauges you choose, offline, and can save up to 3 named sets. A one-time Pro purchase adds unlimited sets, a string by string comparison of two sets and multiscale (fanned fret) scale lengths.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/drop-tuning-string-gauge-calculator/
