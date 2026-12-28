# Scale Length String Tension Calculator

> Compare string tension on two scale lengths, such as 25.5 and 27 inch guitar or 34 and 35 inch bass, for every string of a set.

- Web: https://werkalio.com/string-tension-calc/scale-length-string-tension-calculator/
- App: String Tension Calculator, https://werkalio.com/string-tension-calc/index.md
## How the answer is worked out

The calculator uses the formula D'Addario publishes in its string tension guide, once for each scale length:

**T = UW × (2 × L × F)² / 386.4**

T is the tension in pounds, UW the unit weight of the string in pounds per inch, L the scale length in inches and F the frequency of the note in hertz, with A4 at 440 Hz (ISO 16).

The scale length is squared, so with the same string and note the ratio of the two tensions is (B / A)². This percentage is the same for every string and every set. The second line turns the difference into semitones: 12 × log2(B / A).

## Example: 25.5 inch against 27 inch

1. 27 / 25.5 = 1.0588
2. 1.0588² = 1.121, so tension rises by 12.1%
3. A .010 to .046 set in E standard goes from 102.7 lb to 115.1 lb
4. 12 × log2(1.0588) = 1.0, so one semitone lower on the 27 inch guitar feels about like E standard on 25.5 inches

| Scale pair | Change in tension |
|---|---|
| 25.5 to 24.75 inches | 5.8% less |
| 25.5 to 27 inches | 12.1% more |
| 34 to 35 inches (bass) | 6% more |
| 34 to 30 inches (bass) | 22.1% less |

## Baritone tuning

This calculator and the app define baritone tuning as five semitones below standard, so the lowest string of a six-string guitar is B1. A .010 to .046 set in that tuning has 64.6 lb in total on 27 inches, far below the 102.7 lb of E standard on 25.5 inches. The longer scale alone does not make up the difference, so you also need heavier gauges. Change the gauges in the table to see what they add.

## What the calculator leaves out

The results are estimates. The wound-string weights are our own model for nickel-wound strings, and brands differ. Scale length also affects fret spacing and reach, which the numbers do not show. Check that the strings you buy are long enough for the longer scale.

The Android app String Tension Calculator works offline and lets you set the scale length, gauges and notes and save up to 3 named sets. A one-time Pro purchase adds unlimited sets, comparison of two saved sets and multiscale, where the bass and treble sides of a fanned fret neck have their own scale lengths.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/scale-length-string-tension-calculator/
