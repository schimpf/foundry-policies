# Lens Field of View: Angle of View by Focal Length

> How to work out the horizontal, vertical and diagonal field of view of a lens from sensor size and focal length, with a calculator and a table.

- Web: https://werkalio.com/lens-field-of-view-calc/lens-field-of-view/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
The field of view of a lens is the angle of the scene that lands on the sensor. It depends on two numbers only: the focal length of the lens and the size of the sensor. Aperture and focus distance do not change it (apart from small focus breathing on some lenses).

## The formula

For one side of the sensor, the angle is:

**FOV = 2 × arctan(side ÷ (2 × focal length))**

Use the sensor width for the horizontal angle, the height for the vertical angle and the diagonal for the diagonal angle. The diagonal is the square root of width² + height². Lens makers quote the diagonal angle, so a "50 mm, 46.8°" lens is a diagonal figure on full frame.

## Calculator

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/lens-field-of-view/

## Example: 50 mm on full frame

A full frame sensor measures 36 × 24 mm, with a diagonal of 43.27 mm.

- Horizontal: 2 × arctan(36 ÷ 100) = 39.6°
- Vertical: 2 × arctan(24 ÷ 100) = 27.0°
- Diagonal: 2 × arctan(43.27 ÷ 100) = 46.8°

Put the same 50 mm lens on an APS-C sensor (23.5 × 15.6 mm) and the horizontal angle drops to 26.4°. The lens did not change. The sensor sees a smaller part of the image circle.

## Full frame field of view by focal length

| Focal length | Horizontal | Vertical | Diagonal |
|---|---|---|---|
| 24 mm | 73.7° | 53.1° | 84.0° |
| 35 mm | 54.4° | 37.9° | 63.4° |
| 50 mm | 39.6° | 27.0° | 46.8° |
| 85 mm | 23.9° | 16.1° | 28.6° |
| 135 mm | 15.2° | 10.2° | 18.2° |

The angle shrinks more slowly as the focal length grows. Going from 24 mm to 50 mm cuts the horizontal angle by about 34°. Going from 85 mm to 135 mm cuts it by about 9°.

## Crop factor

The crop factor compares a sensor with full frame by diagonal:

**crop factor = 43.27 mm ÷ sensor diagonal**

| Sensor | Size | Crop factor |
|---|---|---|
| Full frame | 36 × 24 mm | 1.0 |
| APS-C (Nikon, Sony, Fujifilm) | 23.5 × 15.6 mm | 1.53 |
| Micro Four Thirds | 17.3 × 13.0 mm | 2.0 |
| 1-inch type | 13.2 × 8.8 mm | 2.73 |

Multiply the focal length by the crop factor to get the full frame focal length with the same angle of view. A 50 mm lens on APS-C (1.53) frames like a 76.5 mm lens on full frame. A 25 mm lens on Micro Four Thirds frames like a 50 mm lens on full frame. The equivalence covers the angle only. Depth of field and light gathering follow the real aperture and the real sensor area.

## Common mistakes

- Using the focal length printed on the lens without the sensor size. The same lens gives a different angle on each sensor.
- Mixing up horizontal and diagonal angles when comparing lens specifications. Check which one a spec sheet lists.
- Reading a zoom lens at its end stops only. The angle at 70 mm and at 200 mm on a 70-200 mm lens differ by a factor of almost three.
- Using the sensor's pixel dimensions. The formula needs the physical size in millimeters.

## Check it in the field with Lens FoV Calc

Lens FoV Calc is an Android app that does this calculation for a database of 63 sensors and 286 lenses from Sony, Canon, Nikon, Fujifilm, Panasonic, OM System, Leica, Pentax, DJI and others. You pick a sensor and a lens, move the focal length slider within the real range of that lens, and read the horizontal, vertical and diagonal angle with a diagram. The crop factor is shown for the chosen sensor. If a lens or sensor is missing, you can add a custom one with its focal length and sensor size.

The app works offline and keeps everything on the device. Results can be shared as text. You can also read the same numbers on the home screen widget for your favorite kit, and use the same screen for depth of field and [hyperfocal distance](../hyperfocal-distance-calculator/). For focus limits, see the guide to the [depth of field calculator](../depth-of-field-calculator/).
