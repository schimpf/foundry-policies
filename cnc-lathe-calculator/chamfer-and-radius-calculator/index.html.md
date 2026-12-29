# Chamfer and radius calculator for CNC lathes

> Get the X and Z start and end points for a chamfer or corner radius on a lathe, outside or bore, with arc center, G02 or G03 and I/K.

- Web: https://werkalio.com/cnc-lathe-calculator/chamfer-and-radius-calculator/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
A drawing shows "C1" or "R3" on a corner, but the program needs the two points where it starts and ends. This calculator works them out for the front corner of an outside diameter or a bore.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/chamfer-and-radius-calculator/

## How it is worked out

D is the finished diameter, Z0 the face position and s the radius or the chamfer length along Z. X is programmed as a diameter, so every radial distance counts twice.

| Value | Formula |
|---|---|
| Radial depth, radius | s |
| Radial depth, chamfer | s × tan(angle from the Z axis) |
| Start X, outside | D − 2 × radial depth |
| Start X, bore | D + 2 × radial depth |
| Start Z | Z0 |
| End point | X = D, Z = Z0 − s |
| Arc center | X = start X, Z = Z0 − s |
| Arc offsets from the start | I = 0, K = −s |

The arc directions follow a rear tool post with X positive upwards: G03 for an outside corner, G02 for a bore. Check this against your machine's arrangement.

## Example 1: outside radius

D = 40 mm, face at Z0, R3.

1. Start X: 40 − 2 × 3 = 34, so X34.000 Z0.000
2. End point: X40.000, Z = 0 − 3 = −3.000
3. Arc: G03 with I0 K−3, center at X34 Z−3

## Example 2: chamfer on a bore

Bore 20 mm, face at Z0, 1 mm chamfer at 45°.

1. Radial depth: 1 × tan 45° = 1
2. Start X: 20 + 2 × 1 = 22, so X22.000 Z0.000
3. End point: X20.000 Z−1.000

For a 30° chamfer, check which line the drawing measures the angle from. Here it is measured from the Z axis.

## What is left out

These are the points of the part's contour. The insert has a rounded tip, so a chamfer or radius programmed from these points without G41 or G42 does not come out exactly to drawing. Use cutter compensation on the control, or see [nose radius compensation](../nose-radius-compensation/) for corrected points on a chamfer.

The calculator covers a square corner between a face and a diameter. It does not cover corners next to a taper, lead-in moves or roughing passes.

## In the app

The CNC Lathe Calculator app for Android calculates the same points in mm or inch and lets you copy them. With the Pro purchase it writes G-code for Fanuc, Siemens or Haas and saves jobs.
