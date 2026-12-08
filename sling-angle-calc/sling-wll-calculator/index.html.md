# Sling WLL Calculator: Working Load Limit by Hitch

> How to find the working load limit of a lifting sling for vertical, choker and basket hitches, with wire rope, chain, web and round sling values.

- Web: https://apps.schimpf.es/sling-angle-calc/sling-wll-calculator/
- App: Slingr: Sling Angle Calculator, https://apps.schimpf.es/sling-angle-calc/index.md
The working load limit (WLL) is the most force a sling may carry in normal use. A sling WLL calculator takes the vertical value from a table and adjusts it for the hitch. This page shows how, with values from the tables in the Sling Angle Calc app.

## How the working load limit is found

1. Pick the sling type and size: wire rope, chain grade 80, chain grade 100, web or round.
2. Pick the standard: ASME B30.9 or EN 13414. The tables differ in units and in some values.
3. Read the vertical WLL for that size.
4. Multiply by the hitch factor: vertical, choker or basket.
5. Compare the tension in each leg with that limit.

In the app the limit of one leg is its vertical WLL times the hitch factor from the same table.

## Hitch factors

| Hitch | Factor in most tables |
|---|---|
| Vertical | 1.0 |
| Choker | 0.8 |
| Basket | 2.0 |

ASME wire rope is the exception. The ASME B30.9 wire rope table lists a separate choker and basket value for each size, so the app uses those values directly. A 1/2 in sling has 2.5 US tons vertical, 1.9 tons choker and 5.1 tons basket. That choker value is 76 % of vertical.

The basket values in the tables assume vertical legs. A basket hitch with angled legs needs the angle check from the [sling angle tension chart](../sling-angle-chart/).

## Example values

### EN 13414, wire rope (6x19 / 6x36 fibre core, grade 1770)

| Diameter | Vertical WLL | Choker | Basket |
|---|---|---|---|
| 8 mm | 0.70 t | 0.56 t | 1.40 t |
| 12 mm | 1.55 t | 1.24 t | 3.10 t |
| 16 mm | 2.75 t | 2.20 t | 5.50 t |
| 20 mm | 4.30 t | 3.44 t | 8.60 t |

### ASME B30.9, alloy chain

| Size | Grade 80 vertical | Grade 100 vertical |
|---|---|---|
| 3/8 in | 7,100 lb | 8,800 lb |
| 1/2 in | 12,000 lb | 15,000 lb |
| 5/8 in | 18,100 lb | 22,600 lb |
| 3/4 in | 28,300 lb | 35,300 lb |

At 1/2 in, a grade 80 chain in a choker hitch is 80 % of 12,000 lb, which is 9,600 lb (4,354 kg). The same size in grade 100 is 15,000 lb, or 6,804 kg vertical.

### Colour-coded web and round slings (EN 1492)

| Colour | Vertical WLL |
|---|---|
| Violet | 1 t |
| Green | 2 t |
| Yellow | 3 t |
| Grey | 4 t |
| Red | 5 t |
| Brown | 6 t |
| Blue | 8 t |
| Orange | 10 t |

The app lists the same colours for EN web and round slings. ASME round slings use their own colour list, from purple at 2,600 lb to black at 53,000 lb.

## Worked example: does it pass?

A 3000 kg load on a 4 leg grade 80 chain sling at 60 degrees. The tension per leg is 3000 / (3 x sin 60) = 1155 kg, because a 4 leg sling counts as 3 legs.

| Chain (EN) | Vertical limit | Tension % | Choker limit | Tension % |
|---|---|---|---|---|
| 7 mm | 1.50 t | 77 % | 1.20 t | 96 % |
| 8 mm | 2.00 t | 58 % | 1.60 t | 72 % |

The 7 mm chain passes in a vertical hitch with room to spare and passes a choker hitch with 4 % left. Any more load or a flatter angle puts it over.

## Why the table value is only the start

- The WLL on the sling tag always wins over a table value. Tags reflect the exact sling, its end fittings and its construction.
- A damaged sling, a sling over a sharp edge or a sling with a small bend diameter needs a lower limit than the table gives.
- The tables in the app cover the sling types listed above. Shackles and other hardware are not included.

## Sources

- ASME B30.9, Slings (American Society of Mechanical Engineers).
- EN 13414-1, Steel wire rope slings. Safety. Slings for general lifting service.
- EN 818-4, Short link chain for lifting purposes. Safety. Chain slings. Grade 8.
- EN 1492-1 (flat woven webbing slings) and EN 1492-2 (roundslings), Textile slings. Safety.
- PAS 1061, for grade 10 chain slings.
- NACM, for alloy chain sling tables.

The values shown are the ones bundled in the app. Check them against your sling tag and your current edition of the standard before you lift.

## Use it in the app

Sling Angle Calc holds these tables offline. Pick the standard and the hitch, choose the size from the list, and each leg is checked against the limit. The [sling tension calculator guide](../sling-tension-calculator/) explains the tension side.
