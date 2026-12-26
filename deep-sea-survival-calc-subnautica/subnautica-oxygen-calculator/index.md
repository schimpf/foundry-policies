# Subnautica oxygen calculator and dive planner

> Work out how long your air lasts by tank and depth, and whether a dive gets you back. For Subnautica and Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-oxygen-calculator/
- App: Deep Dive Calc: Base Power, https://werkalio.com/deep-sea-survival-calc-subnautica/index.md
Your air has to cover the way down, the time you spend there and the way back. Enter each part of the dive as a leg with a depth and a time, and the calculator shows the air left after every leg.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-oxygen-calculator/

The numbers on this page are the tables built into Deep Dive Calc (data version 1). They come from community testing and may change with game updates. This is an unofficial fan tool, not affiliated with or endorsed by Unknown Worlds Entertainment or KRAFTON.

## Air by O2 tank

You have 45 seconds of air without a tank. A tank adds to that. The app uses the same figures for the original game and Below Zero.

| Tank | Added by the tank | Total air |
|---|---|---|
| No tank | 0 s | 0:45 |
| Standard O2 tank | 30 s | 1:15 |
| High capacity O2 tank | 90 s | 2:15 |
| Lightweight high capacity tank | 90 s | 2:15 |
| Ultra high capacity tank | 180 s | 3:45 |

These totals are in shallow-water seconds. Deeper down you use more than one of them per second.

## Air use by depth

| Depth | Air used per second |
|---|---|
| 0 to 100 m | 1.0 |
| 150 m | 1.25 |
| 200 m | 1.5 |
| 300 m | 1.75 |
| 400 m and deeper | 2.0 |

Between 100 and 400 m the calculator draws a straight line between the neighbouring points. With the rebreather switched on, the rate stays at 1.0 at every depth.

## How long a full tank lasts

Divide the total air by the rate at your depth. These times are without a rebreather and with no reserve, in minutes and seconds.

| Tank | Up to 100 m | 200 m | 300 m | 400 m |
|---|---|---|---|---|
| No tank | 0:45 | 0:30 | 0:26 | 0:23 |
| Standard | 1:15 | 0:50 | 0:43 | 0:38 |
| High capacity | 2:15 | 1:30 | 1:17 | 1:08 |
| Ultra high capacity | 3:45 | 2:30 | 2:09 | 1:53 |

The lightweight high capacity tank has the same times as the high capacity tank.

## Worked example: a 250 m dive

You take the ultra high capacity tank, keep a 10 second reserve and have no rebreather. You swim 30 seconds at 50 m and 40 seconds at 150 m, spend 40 seconds at 250 m, then swim the first two legs again on the way up.

| Leg | Depth | Time | Air used | Air left |
|---|---|---|---|---|
| Out 1 | 50 m | 30 s | 30 | 3:15 |
| Out 2 | 150 m | 40 s | 50 | 2:25 |
| Out 3 | 250 m | 40 s | 65 | 1:20 |
| Back 1 | 150 m | 40 s | 50 | 0:30 |
| Back 2 | 50 m | 30 s | 30 | 0:00 |

The verdict is "Not safe: you dip into your reserve". You reach the end with nothing left. With the rebreather on, the same dive ends with 0:45 and is safe.

## Entering the way back

Tick a leg to swim it again on the return, in reverse order. Leave the leg at your destination unticked so its time counts once. If your way up differs from your way down, add it as extra unticked legs after the destination, in the order you swim them. The calculator only counts the legs you enter, so a dive with no return legs says nothing about getting back.

The result has three outcomes:

- Safe: the air never runs out and at least your reserve is left at the end.
- Reserve: the air never runs out, but less than your reserve is left.
- Out of air: at least one leg ends below zero.

The calculator does not count air refills on the way, for example from a vehicle or a base. Plan the parts between two refills as separate dives.

## Plan dives on your phone

Deep Dive Calc is an Android app with the same calculation for up to 20 legs. You can save dives, open them again later and switch between the original game and Below Zero. It works without a connection, and the app is in English.

If you are building a place to refill underwater, [check its power with the base power calculator](../subnautica-base-power-calculator/).
