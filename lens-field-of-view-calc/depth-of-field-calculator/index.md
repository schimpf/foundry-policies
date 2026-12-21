# Depth of Field Calculator: Near and Far Limits

> Work out the near limit, far limit and total depth of field for your sensor, focal length, aperture and distance. Formulas, examples and a calculator.

- Web: https://werkalio.com/lens-field-of-view-calc/depth-of-field-calculator/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
Depth of field is the range of distances that looks acceptably sharp in a photo. A camera focuses on one distance only, and sharpness falls off gradually on both sides. Depth of field is the zone where that falloff stays below a chosen limit, the circle of confusion.

## Four things set it

- **Aperture.** A larger f-number (f/11 instead of f/2.8) gives more depth of field.
- **Focal length.** A longer lens gives less, at the same subject distance.
- **Subject distance.** Closer focus gives less.
- **Sensor size.** With the same focal length, aperture and distance, a smaller sensor has a smaller circle of confusion and gives less depth of field. Framing the same scene from the same spot with a shorter lens on that sensor gives more.

## The formulas

First the hyperfocal distance H = f² ÷ (N × c) + f, with f the focal length, N the f-number and c the circle of confusion, all lengths in millimeters. For a subject distance s:

- **Near limit = s × (H − f) ÷ (H + s − 2f)**
- **Far limit = s × (H − f) ÷ (H − s)**
- **Depth of field = far limit − near limit**

When s is equal to or larger than H, the far limit is infinity and the depth of field has no end. The calculator and the app show this as infinity.

## Calculator

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/depth-of-field-calculator/

## Example 1: a portrait lens wide open

85 mm at f/1.8, subject at 2 m, full frame (c = 0.0288 mm).

H = 85² ÷ (1.8 × 0.0288) + 85 = 139.5 m.

- Near limit: 1.97 m
- Far limit: 2.03 m
- Depth of field: about 5.5 cm

Focus on the eye and the tip of the nose is already outside the sharp zone. This is why portrait photographers stop down to f/2.8 or f/4 for group shots.

## Example 2: a standard lens at moderate distance

50 mm at f/2.8, subject at 3 m, full frame.

H = 31.05 m.

- Near limit: 2.74 m
- Far limit: 3.32 m
- Depth of field: 0.58 m

Here 26 cm of the zone lies in front of the focus point and 32 cm behind it. Close to the camera the split is nearly even, and more of the zone falls behind the subject as the distance grows. At the hyperfocal distance the near limit is half the focus distance.

## What circle of confusion to use

The calculation needs a value for c. Lens FoV Calc defaults to the sensor diagonal divided by 1500:

| Sensor | Circle of confusion |
|---|---|
| Full frame | 0.0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 0.0188 mm |
| Micro Four Thirds | 0.0144 mm |
| 1-inch type | 0.0106 mm |

The result describes normal viewing, and sharpness fades gradually at the limits. If you crop heavily or view at 100 percent on a high-resolution sensor, use a smaller c and the depth of field shrinks. The numbers also assume the lens is sharp at the chosen aperture. Beyond about f/11 on small sensors, diffraction softens the whole image regardless of depth of field.

## Practical rules

1. For landscapes, focus at the [hyperfocal distance](../hyperfocal-distance-calculator/) when you want sharpness from half that distance to infinity.
2. For portraits, pick the aperture from the depth you need at the subject distance, then compare near and far limits to the face or the group.
3. For macro and close-ups, depth of field is a few millimeters at wide apertures. Calculate before shooting.
4. For video, you cannot refocus afterwards, so check the calculated zone before the shot.

## Depth of field in Lens FoV Calc

Lens FoV Calc is an Android app that calculates near limit, far limit and depth of field from your sensor, lens, focal length, aperture and subject distance. The values update as you move the sliders, and the near and far limits appear on a distance scale next to the [field of view](../lens-field-of-view/) diagram. The lens database holds 286 lenses and 63 sensors, with the real focal range and widest aperture of each lens. You can switch between meters and feet, set your own circle of confusion, and share the result as text.

With Pro, the app can compare two setups side by side, for example a 35 mm at f/4 and a 50 mm at f/5.6, and save kits for the gear you carry. The app works offline.
