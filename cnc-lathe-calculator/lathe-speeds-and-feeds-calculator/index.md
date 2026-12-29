# Lathe speeds and feeds calculator: RPM and feed rate

> Find the spindle speed and feed rate for a turning cut from diameter, cutting speed and feed per rev, with your spindle limit and Ra estimate.

- Web: https://werkalio.com/cnc-lathe-calculator/lathe-speeds-and-feeds-calculator/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
Insert makers give a cutting speed, but the machine wants a spindle speed. The same cutting speed needs more revolutions on a small diameter than on a large one, until the spindle cannot go faster.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/lathe-speeds-and-feeds-calculator/

## How it is worked out

| Value | Metric formula |
|---|---|
| Spindle speed | rpm = Vc × 1000 ÷ (π × D) |
| Feed rate | mm/min = rpm × f |
| Cutting speed reached | Vc = π × D × rpm ÷ 1000 |
| Diameter where the limit starts | D = Vc × 1000 ÷ (π × rpm limit) |
| Theoretical roughness | Ra = f² ÷ (32 × r) × 1000 |

Vc is in m/min, D and the nose radius r in mm, f in mm per revolution and Ra in µm. In inch units the first formula reads rpm = SFM × 12 ÷ (π × D).

If the speed needed is above your spindle limit, the limit is used for the feed rate, and the cutting speed actually reached is shown.

## Worked example

Medium-carbon steel (1045, C45), 20 mm diameter, 0.8 mm nose radius, spindle limit 3000 rpm. The material fills in the middle of its ranges: 200 m/min and 0.25 mm/rev.

1. Speed needed: 200 × 1000 ÷ (π × 20) = 3183 rpm
2. That is above the limit, so set 3000 rpm
3. Feed rate: 3000 × 0.25 = 750 mm/min
4. Cutting speed reached: π × 20 × 3000 ÷ 1000 = 188 m/min
5. Limit diameter: 200 × 1000 ÷ (π × 3000) = 21.221 mm
6. Ra: 0.25² ÷ (32 × 0.8) × 1000 = 2.44 µm

With constant surface speed (G96), set a spindle clamp (G50 on many Fanuc controls, LIMS on Siemens). Below the limit diameter the cutting speed falls.

## About the material values

The ranges are starting values for coated carbide in general turning, sorted in the app by the ISO 513 material groups. Your insert maker's data comes first. HSS tools need much lower speeds.

The calculator does not check depth of cut, spindle power, chatter, workholding or tool life.

## In the app

The CNC Lathe Calculator app for Android has the same calculation for 31 materials. You can edit their ranges, add your own materials and copy the results. With the Pro purchase you can save jobs and tool presets.

To see which feed suits a drawing's finish, use the [surface finish feed calculator](../surface-finish-feed-calculator/).
