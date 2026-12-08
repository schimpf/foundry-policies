# Sling Angle Calculator and Tension Chart

> Sling angle tension chart for 2, 3 and 4 leg lifts, with the formula and a worked example. Angles are measured from horizontal.

- Web: https://apps.schimpf.es/sling-angle-calc/sling-angle-chart/
- App: Slingr: Sling Angle Calculator, https://apps.schimpf.es/sling-angle-calc/index.md
A sling angle calculator shows how much force each leg carries when the legs are not vertical. The flatter the legs, the more tension in each one. This page gives the chart, the formula behind it and a worked example.

## Which angle the chart uses

The angle here is measured from the horizontal, the same as in the Sling Angle Calc app. A vertical leg is 90 degrees. Some charts and tags measure from the vertical instead. If your chart says 30 degrees from vertical, that is 60 degrees from horizontal.

## Sling angle tension chart

The tension factor is 1 divided by the sine of the angle. It tells you how many times the vertical share of the load each leg has to carry.

| Angle from horizontal | Tension factor | 2 legs, per leg (% of load) | 3 or 4 legs, per leg (% of load) |
|---|---|---|---|
| 90 | 1.000 | 50.0 | 33.3 |
| 75 | 1.035 | 51.8 | 34.5 |
| 60 | 1.155 | 57.7 | 38.5 |
| 50 | 1.305 | 65.3 | 43.5 |
| 45 | 1.414 | 70.7 | 47.1 |
| 40 | 1.556 | 77.8 | 51.9 |
| 30 | 2.000 | 100.0 | 66.7 |

Read the table like this: with 2 legs at 60 degrees, each leg carries 57.7 % of the load weight. A 1000 kg load puts 577 kg of tension in each leg.

## The formula

For equal legs:

**Tension per leg = load / (number of legs x sin(angle))**

The app uses this for 2, 3 and 4 legs. A 4 leg sling counts as 3 legs carrying the load, because the load seldom shares evenly across four legs. This is the usual conservative rule in ASME B30.9 practice. That is why the 3 and 4 leg columns in the chart are the same.

For a single leg, or for a leg that takes a known share of the load, the same idea applies: the vertical share divided by sin(angle).

## Worked example

A 6000 kg load hangs from a 4 leg sling. The legs sit at 60 degrees from horizontal.

1. Legs counted as carrying the load: 3.
2. sin(60) = 0.866.
3. Tension per leg = 6000 / (3 x 0.866) = 2309 kg.

A 14 mm wire rope sling has a vertical limit of 2.1 t (EN 13414 table in the app). 2309 kg is 110 % of 2100 kg, so it fails. A 16 mm sling at 2.75 t gives 84 %, so it passes.

Now the crane operator lowers the hook and the angle drops to 45 degrees:

- sin(45) = 0.707
- Tension per leg = 6000 / (3 x 0.707) = 2828 kg
- On the 16 mm sling that is 103 %. It now fails.

## Angle limits in the app

- Below 45 degrees the app shows a low angle warning.
- Below 30 degrees the result reads DO NOT LIFT, whatever the other numbers say. At 30 degrees the tension factor is 2.0, and it climbs fast: 2.9 at 20 degrees and 5.8 at 10 degrees.
- The angle field accepts 5 to 90 degrees. Anything else shows an error under the field.

## When the legs are not equal

The chart assumes equal legs and a load that hangs level. When the center of gravity sits off center, the legs carry different shares and sit at different angles. An unequal leg sling calculator has to work out the share of each pick point first, then the tension from each leg's own angle.

The app does this in Pro. For 2 legs the share is a lever: if the pick points are at positions x1 and x2 and the center of gravity at cx, the first leg carries (x2 - cx) / (x2 - x1) of the load. The leg angle follows from the leg length and the horizontal distance from the center of gravity to the pick point. The [sling tension calculator page](../sling-tension-calculator/) has a worked example.

## Check against the sling limit

Tension means little until you compare it with the working load limit of the sling you hang. See the [sling WLL calculator guide](../sling-wll-calculator/) for the tables and hitch factors.

## Sources

- ASME B30.9, Slings (American Society of Mechanical Engineers), for the 4 leg practice and the ASME working load limits.
- EN 13414-1, Steel wire rope slings. Safety. Slings for general lifting service, for the European values.

The tension factors come from trigonometry. A competent person must still check every lift on site.

## Use it in the app

Sling Angle Calc runs this calculation on your phone without signal. Pick 2, 3 or 4 legs, enter the load and the angle, choose the sling, and it shows the tension in each leg with its status: OK, Low angle, Over limit or Do not lift.
