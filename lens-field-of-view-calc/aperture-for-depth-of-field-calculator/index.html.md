# Aperture for Depth of Field Calculator

> Find the f-stop and focus distance that keep everything between a near and a far distance sharp, for your sensor and focal length.

- Web: https://werkalio.com/lens-field-of-view-calc/aperture-for-depth-of-field-calculator/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
The usual depth of field calculation starts with an aperture and a focus distance and returns the near and far limits. This calculator runs it the other way. You enter the nearest and the farthest distance that must look sharp, and it returns the focus distance and the f-number.

## How the answer is worked out

With near limit Dn and far limit Df, the focus distance s is the harmonic mean of the two: 1/s = (1/Dn + 1/Df) ÷ 2. Focusing there puts the near and far limits at exactly the distances you chose. If the far limit is infinity, s is twice the near limit.

The hyperfocal distance H follows from H − f = 2 × (s − f) ÷ (s × (1/Dn − 1/Df)), and the f-number from N = f² ÷ ((H − f) × c). Here f is the focal length and c the circle of confusion, all lengths in millimeters. The calculator uses the sensor diagonal divided by 1500 for c, the same default as the app. Because depth of field only grows with the f-number, the page suggests the smallest third-stop value at or above the exact result.

## Worked example

A 35 mm lens on full frame (c = 0.0288 mm). Everything from 2 m to 6 m must be sharp.

- Focus distance: 2 ÷ (1/2 + 1/6) = 3 m
- Exact f-number: f/7.2
- Suggested stop: f/8

Check at f/8: H = 5.34 m, and focusing at 3 m gives a sharp zone from 1.92 m to 6.80 m. That covers the 2 m to 6 m you asked for.

## When no aperture is enough

Small apertures lose sharpness to diffraction, and the formula ignores that. The page reports a result as not reachable when it needs a stop above f/64. In practice, results beyond f/16 on full frame or f/11 on Micro Four Thirds already cost some detail. A shorter focal length or a narrower range gives a smaller f-number.

## What the calculator leaves out

It uses one sensor size and the default circle of confusion. Lens FoV Calc lets you set your own circle of confusion, pick from 286 lenses with their real widest aperture, and read near limit, far limit and depth of field for any setup. With Pro, the app exports a hyperfocal table by aperture as CSV or text.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/aperture-for-depth-of-field-calculator/
