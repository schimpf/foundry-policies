# Crop Factor Calculator: Equivalent Focal Length

> Convert a focal length to the same angle of view on another sensor, with crop factors worked out from the sensor diagonal.

- Web: https://werkalio.com/lens-field-of-view-calc/crop-factor-calculator/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
A lens frames a different part of the scene on every sensor size. The crop factor tells you by how much, so you can compare a 50 mm lens on full frame with a lens on a smaller or larger sensor.

## How the answer is worked out

The crop factor compares a sensor with full frame by diagonal:

**crop factor = 43.27 mm ÷ sensor diagonal**

The diagonal is the square root of width² + height². The same angle of view on a second sensor needs this focal length:

**new focal length = focal length × crop factor of the first sensor ÷ crop factor of the second sensor**

This is the calculation the app uses for the crop factor of each sensor in its database.

## Worked example

A 50 mm lens on full frame, and you want the same view on APS-C (23.5 × 15.6 mm).

- Diagonal of APS-C: 28.21 mm, so the crop factor is 43.27 ÷ 28.21 = 1.53
- Equivalent focal length: 50 × 1.00 ÷ 1.53 = 32.6 mm

A 33 mm lens on that APS-C camera frames like a 50 mm lens on full frame. In the other direction, a 50 mm lens on APS-C frames like a 76.7 mm lens on full frame. On Micro Four Thirds (crop factor 2.0) you need 25 mm for the same view.

| Sensor | Size | Crop factor |
|---|---|---|
| Full frame | 36 × 24 mm | 1.00 |
| APS-C | 23.5 × 15.6 mm | 1.53 |
| Micro Four Thirds | 17.3 × 13 mm | 2.00 |
| 1-inch type | 13.2 × 8.8 mm | 2.73 |

## What the calculator leaves out

The result matches the diagonal angle of view. Sensors with another aspect ratio, such as the 4:3 Micro Four Thirds, show a slightly different horizontal and vertical angle than a 3:2 sensor at the same diagonal. The equivalent focal length also says nothing about depth of field or light. At the same framing and the same f-number, the smaller sensor has more depth of field.

Lens FoV Calc shows the crop factor and the horizontal, vertical and diagonal angle for 63 sensors and 286 lenses. You can add a custom sensor with its own width and height, and everything works offline.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/crop-factor-calculator/
