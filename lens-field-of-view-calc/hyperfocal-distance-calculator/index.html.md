# Hyperfocal Distance Calculator and Formula

> Find the hyperfocal distance for your sensor, focal length and aperture. Formula, worked examples, a table and a calculator.

- Web: https://werkalio.com/lens-field-of-view-calc/hyperfocal-distance-calculator/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
The hyperfocal distance is the focus distance that makes everything from half that distance to infinity acceptably sharp. Landscape photographers use it to set focus once and keep both a foreground rock and the horizon in focus.

## The formula

**H = f² ÷ (N × c) + f**

- f is the focal length in millimeters.
- N is the f-number (8 for f/8).
- c is the circle of confusion in millimeters, the largest blur spot that still looks like a point.

Focus at H and the far limit is infinity. The near limit is H ÷ 2. Everything from H ÷ 2 to infinity counts as sharp.

Some sources use H = f² ÷ (N × c) without the final + f. The difference is the focal length itself, which is tiny next to H (50 mm on a distance of almost 11 m). Lens FoV Calc includes it.

## Calculator

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/hyperfocal-distance-calculator/

## The circle of confusion decides the answer

There is no single correct circle of confusion. It depends on the sensor size, the print or screen size and how closely someone looks. A common rule is the sensor diagonal divided by 1500, and this is the default in Lens FoV Calc.

| Sensor | Diagonal | Circle of confusion (diagonal ÷ 1500) |
|---|---|---|
| Full frame | 43.27 mm | 0.0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 28.2 mm | 0.0188 mm |
| Micro Four Thirds | 21.6 mm | 0.0144 mm |
| 1-inch type | 15.9 mm | 0.0106 mm |

A smaller sensor has a smaller circle of confusion, so the same focal length and aperture give a longer hyperfocal distance. If you print large or check images at 100 percent, use a smaller value and the hyperfocal distance grows. You can enter your own value in the app.

## Worked example

A 35 mm lens at f/8 on a full frame camera:

H = 35² ÷ (8 × 0.0288) + 35 = 1225 ÷ 0.2304 + 35 = 5351.8 mm, or 5.35 m.

Focus at 5.35 m. Everything from about 2.68 m to infinity is acceptably sharp.

The same lens and aperture on an APS-C camera (c = 0.0188 mm) gives H = 8.18 m. The smaller sensor needs a farther focus point for the same settings.

## Full frame hyperfocal distance table

Circle of confusion 0.0288 mm.

| Focal length | f/8 | f/11 |
|---|---|---|
| 24 mm | 2.52 m | 1.84 m |
| 35 mm | 5.35 m | 3.90 m |
| 50 mm | 10.90 m | 7.94 m |

The distance grows with the square of the focal length. Going from 24 mm to 50 mm (a little more than double) multiplies it by more than four. Closing the aperture by one stop (f/8 to f/11) cuts it by about 27 percent.

## Using it on location

1. Pick the widest angle that suits the scene. A shorter focal length gives a closer hyperfocal distance.
2. Choose an aperture. Going much beyond f/11 on a small sensor starts to soften the image through diffraction, so the extra depth of field costs sharpness.
3. Calculate H and focus there. Many lenses have no distance scale, so estimate the distance in paces or use the focus distance readout on the camera.
4. Check the near limit. If your foreground is closer than H ÷ 2, stop down more, use a shorter focal length or focus a little closer and accept a softer horizon.

Focusing slightly beyond H gains nothing, because the far limit is already infinity and the near limit moves away.

## Hyperfocal distance in Lens FoV Calc

Lens FoV Calc is an Android app that calculates H for any sensor, focal length and aperture. The sliders stay within the real focal range and widest aperture of the lens you picked from the database of 63 sensors and 286 lenses. The result shows the hyperfocal distance together with the near and far limits and the [field of view](../lens-field-of-view/), in meters or feet.

With Pro, the app exports a hyperfocal table for a lens as CSV or text, so you can carry the numbers without opening the app. The home screen widget shows the hyperfocal distance and field of view of your favorite kit. The calculations run offline, and your lenses and kits stay on the device. To see how focus distance changes sharpness at other distances, read the [depth of field calculator](../depth-of-field-calculator/) guide.
