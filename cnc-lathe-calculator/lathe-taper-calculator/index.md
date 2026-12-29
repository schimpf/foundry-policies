# Lathe taper calculator: angle, ratio, diameter

> Work out a tapers half angle, included angle, 1:x ratio or small diameter from your drawing, with formulas, examples and a G-code finish pass.

- Web: https://werkalio.com/cnc-lathe-calculator/lathe-taper-calculator/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
A drawing may give a taper as two diameters and a length, as an angle, or as a ratio such as 1:5. Your lathe needs one particular form: end coordinates for a CNC program, or the half angle for a compound slide. This page converts between them.

## Taper calculator

Use the same unit, mm or inch, for every length. Choose whether you know both diameters or the half angle.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/lathe-taper-calculator/

## Taper formulas

D is the large diameter, d the small diameter and L the taper length measured along the axis.

| Value | Formula |
|---|---|
| Taper ratio | (D − d) ÷ L |
| "1:x" form | x = L ÷ (D − d) |
| Half angle (α/2) | arctan((D − d) ÷ (2 × L)) |
| Included angle (α) | 2 × half angle |
| Small diameter from the half angle | d = D − 2 × L × tan(α/2) |

These follow from the right triangle between the axis and the surface of the cone. Its long side is L and its short side is the difference in **radius**, (D − d) ÷ 2.

## Example 1: from two diameters

D = 50 mm, d = 40 mm, L = 50 mm.

- Ratio: (50 − 40) ÷ 50 = 0.2, which is 1:5
- Half angle: arctan(10 ÷ 100) = 5.711°
- Included angle: 11.421°

## Example 2: from the angle

D = 30 mm, L = 40 mm, half angle 5°.

- d = 30 − 2 × 40 × tan 5° = 23.001 mm

If the result would be below zero, the angle is too steep for that length: the cone would reach its point before the end.

## Half angle or included angle?

This is the most common taper mistake. The **half angle** is measured between the axis and the surface. It is the value you set on a compound slide, or use to check a slope in a program. The **included angle** is measured between the two opposite sides of the cone. Drawings often give the included angle, so read the dimension arrows before you type the number in.

The ratio is based on diameters. A 1:5 taper changes 1 mm in diameter for every 5 mm of length, which is 0.5 mm in radius.

## G-code for a taper finish pass

With diameter programming, the taper is one G01 move that changes X and Z together. For example 1, with the small end at the face (Z0):

1. G00 X40.0 Z2.0
2. G01 Z0.0 F0.1
3. G01 X50.0 Z-50.0
4. G00 X52.0
5. G00 Z2.0

F0.1 is only an example feed in mm per revolution. This is the finish pass alone, so rough the part first. Set spindle, tool and safety lines to suit your machine.

## Watch the tool nose radius

A program that follows the drawing points without G41 or G42 leaves a small error on any taper, because the insert has a rounded tip. Cylinders and faces come out to size, but the slope does not. See [tool nose radius compensation](../nose-radius-compensation/) to work out how much.

## Checking the taper

- Measure both diameters at known distances from the face, then run those values through the diameter formula.
- A diameter measured exactly at a sharp end is unreliable if the edge is chamfered or burred. Measure a little way in and use the shorter length.
- If the angle is right but both diameters are off by the same amount, correct the X offset. If the angle is wrong, look at tool centre height and nose radius compensation.

## In the app

The CNC Lathe Calculator app for Android has a taper calculator that starts from two diameters or from the angle. It shows the half angle, included angle, 1:x ratio and (D − d) ÷ L, and draws D, d, L and the angle so you can compare them with your drawing. It works in metric or inch. With the Pro purchase it writes the taper finish pass for Fanuc, Siemens or Haas.

Cutting a thread next? Use the [G76 threading calculator](../g76-threading-calculator/).
