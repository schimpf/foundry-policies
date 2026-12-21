# Focal Length Calculator for Framing a Subject

> Find the focal length that fits a subject of a given width at a given distance on your sensor, plus the angle of view it gives.

- Web: https://werkalio.com/lens-field-of-view-calc/focal-length-calculator/
- App: Lens FoV Calc: Field of View, https://werkalio.com/lens-field-of-view-calc/index.md
Before a shoot you often know two things: how wide the scene is and how far you can stand from it. A group of four people is about 4 m wide, and the fence stops you at 8 m. The focal length follows from those numbers and the sensor size.

## How the answer is worked out

A lens projects a scene of width W at distance D onto a sensor of width w through the focal length f, with W ÷ D = w ÷ f. Solved for the lens:

**f = w × D ÷ W**

Use the long side of the sensor for a landscape frame and the short side for a portrait frame. The angle of view then comes from the same formula the app uses, 2 × arctan(side ÷ (2 × f)). The full frame equivalent is f multiplied by the crop factor, which is 43.27 mm divided by the sensor diagonal.

## Worked example

A group 4 m wide, photographed from 8 m on a full frame camera held in landscape (36 × 24 mm).

- Focal length: 36 × 8 ÷ 4 = 72 mm
- Frame height at 8 m: 24 ÷ 36 × 4 = 2.67 m
- Horizontal angle: 2 × arctan(36 ÷ 144) = 28.1°

The nearest common lenses are 70 mm or a 24-70 mm zoom set near its long end. With a 70 mm lens the frame covers about 4.1 m, so the group fits with a little room.

On an APS-C sensor (23.5 × 15.6 mm) the same framing needs 23.5 × 8 ÷ 4 = 47 mm, which frames like 72 mm on full frame.

## What the calculator leaves out

The formula assumes the subject is far enough that focus distance does not change the angle. Close up, many lenses lose some focal length when focused near (focus breathing), so the real frame is wider than calculated. Wide lenses stretch the edges of the frame. The page does not correct for that.

Lens FoV Calc works from a database of 63 sensors and 286 lenses and shows the horizontal, vertical and diagonal angle for the real focal range of each lens, so you can see whether a zoom reaches your framing. The same screen shows the depth of field at your distance and aperture. The app works offline.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/focal-length-calculator/
