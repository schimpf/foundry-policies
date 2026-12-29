# Surface finish calculator: lathe feed for a target Ra

> Find the highest feed per revolution that gives the Ra on your drawing with a given insert nose radius, or check the Ra of your planned feed.

- Web: https://werkalio.com/cnc-lathe-calculator/surface-finish-feed-calculator/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
In turning, the rounded insert tip leaves a fine spiral groove. A higher feed spaces the grooves further apart and makes the surface rougher. A larger nose radius makes them shallower.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/surface-finish-feed-calculator/

## How it is worked out

The usual estimate for theoretical roughness is:

Ra ≈ f² ÷ (32 × r) × 1000

Ra is in µm, the feed f in mm per revolution and the nose radius r in mm. Solved for the feed:

f = √(Ra × 32 × r ÷ 1000)

In inch units the calculator converts to metric, applies the same formula and converts back (1 µm = 39.37 µin).

## Worked example

The drawing asks for Ra 1.6 µm and the insert has a 0.8 mm nose radius.

1. 1.6 × 32 × 0.8 ÷ 1000 = 0.04096
2. √0.04096 = 0.2024, so feed no more than 0.202 mm/rev

A planned feed of 0.25 mm/rev would give 0.25² ÷ (32 × 0.8) × 1000 = 2.44 µm, which is rougher than required.

## Nose radius compared

Highest feed for Ra 1.6 µm:

| Nose radius | Feed |
|---|---|
| 0.2 mm | 0.101 mm/rev |
| 0.4 mm | 0.143 mm/rev |
| 0.8 mm | 0.202 mm/rev |
| 1.2 mm | 0.247 mm/rev |

A larger radius allows more feed, but it also pushes harder against the part and can cause chatter on slender work.

## What the estimate leaves out

The real finish also depends on the insert, the machine and the material. Built-up edge, vibration, tool wear and coolant can all make it rougher than calculated. Wiper inserts follow different rules. Measure the first part and lower the feed if needed.

The formula is for Ra only. It does not convert to Rz.

## In the app

The CNC Lathe Calculator app for Android shows the Ra estimate next to spindle speed and feed rate, from the feed and nose radius you enter. It also has cutting speed and feed ranges for 31 materials. To set the spindle, use the [lathe speeds and feeds calculator](../lathe-speeds-and-feeds-calculator/).
