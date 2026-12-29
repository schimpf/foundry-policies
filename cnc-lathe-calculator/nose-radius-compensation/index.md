# Tool nose radius compensation calculator

> How much error the inserts nose radius leaves on a taper or chamfer without G41/G42, how to correct the points, and which tip number to use.

- Web: https://werkalio.com/cnc-lathe-calculator/nose-radius-compensation/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
A turning insert does not have a sharp point. Its tip is rounded, often with a radius of 0.4, 0.8 or 1.2 mm. When you set the tool offsets, you touch off one side of that curve in X and another in Z. The control then steers an **imaginary sharp tip** where those two lines cross, and that point is not on the insert.

On a cylinder or a face this does not matter. On a taper, chamfer or arc, the part of the insert that cuts is somewhere else on the curve, and the surface comes out wrong.

## Nose radius error calculator

Enter the start and end of one straight line as they appear on the drawing: X as diameter, Z as position. Z gets more negative toward the chuck.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/nose-radius-compensation/

## The error formula

α is the angle of the line measured from the Z axis, and r is the nose radius. When the line rises toward the chuck (outside turning, diameter growing as Z goes negative), the error measured at right angles to the surface is

**e = r × (sin α + cos α − 1)**

The result is material left on the part. It is zero at 0° and 90° and largest at 45°. If the line slopes the other way, the formula is e = r × (cos α − sin α − 1). The result is negative, which means the tool cuts too deep. For a bore, the two cases are mirrored.

To remove the error without compensation, shift the line by one of these:

- Along X (radius value): e ÷ cos α
- Along Z: e ÷ sin α

| Angle α | Error with r = 0.4 | Error with r = 0.8 | Error with r = 1.2 |
|---|---|---|---|
| 15° | 0.090 mm | 0.180 mm | 0.270 mm |
| 30° | 0.146 mm | 0.293 mm | 0.439 mm |
| 45° | 0.166 mm | 0.331 mm | 0.497 mm |
| 60° | 0.146 mm | 0.293 mm | 0.439 mm |

## Example: a 45° chamfer

Outside turning, r = 0.8 mm, from X18 Z0 to X20 Z-1.

- Error: 0.331 mm of material left
- Shift in X: 0.469 mm on the radius, which is 0.937 mm on the diameter
- Corrected line: X17.063 Z0 to X19.063 Z-1

The corrected line still has to meet the next surface. Here it must run on until it reaches the 20 mm diameter, which happens near Z-1.469. Check both ends of the line where they join a face or a diameter.

## Using G41 and G42 instead

Tool nose radius compensation lets the control do this. You program the drawing points, enter the radius and tip number in the offset table, and switch compensation on with a G-code.

| Operation (rear tool post, X up) | Code | Tip number |
|---|---|---|
| Outside turning toward the chuck | G42 | 3 |
| Boring toward the chuck | G41 | 2 |

The tip numbers follow the imaginary tool nose directions in the **Fanuc lathe operator's manual**. Front tool posts and other cutting directions change the picture, so confirm yours in the manual for your machine.

Practical points:

- Switch compensation on with a linear move in clear air, before the contour, and off with G40 after it.
- The lead-in move should be longer than the nose radius.
- A concave radius smaller than the nose radius cannot be cut, and many controls raise an alarm.
- Never apply both. If you shift the points by hand, do not also call G41 or G42.

## Nose radius and surface finish

The same radius sets the theoretical roughness for a feed f in mm per revolution:

**Ra ≈ f² ÷ (32 × r) × 1000** (result in µm)

With f = 0.2 and r = 0.8, Ra is about 1.56 µm. This is a geometric estimate. The real finish also depends on the insert, the machine and the material.

## In the app

The CNC Lathe Calculator app for Android calculates the error, the X and Z shifts and the corrected points for outside and bore work. It names G41 or G42 and the tip number, and estimates Ra when you enter a feed.

See also the [lathe taper calculator](../lathe-taper-calculator/) and the [G76 threading calculator](../g76-threading-calculator/).
