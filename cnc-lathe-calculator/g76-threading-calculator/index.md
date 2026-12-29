# G76 threading calculator for CNC lathes

> Thread depth, minor diameter, infeed passes, 3-wire size and G76 values for 60° ISO metric and UN threads, with a worked M20x2.5 example.

- Web: https://werkalio.com/cnc-lathe-calculator/g76-threading-calculator/
- App: CNC Lathe Calculator, https://werkalio.com/cnc-lathe-calculator/index.md
Before you can write a G76 cycle you need four numbers from the thread: the final X diameter, the thread depth, the first cut and the lead. This page shows how to get them for 60° ISO metric and unified (UN) threads.

## Thread calculator

Enter the values in millimetres. For a UN thread, the pitch is 25.4 divided by the threads per inch, and the major diameter is the inch size times 25.4.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/g76-threading-calculator/

## Formulas

P is the pitch and D is the major (nominal) diameter. The basic 60° profile is defined in **ISO 68-1**, and **ASME B1.1** defines the unified thread. The external depth and core diameter follow the design profile used in **DIN 13**. The same factors are used here for metric and UN threads.

| Value | Formula |
|---|---|
| Fundamental triangle height H | 0.866025 × P |
| External thread depth (radius) | 0.61343 × P |
| Internal thread depth (radius) | 0.54127 × P |
| Pitch diameter d2 | D − 0.64952 × P |
| External minor diameter d3 | D − 1.22687 × P |
| Internal minor (bore) diameter D1 | D − 1.08253 × P |
| Best wire size w | 0.57735 × P |
| Measurement over 3 wires M | d2 + 3 × w − 0.86603 × P |

These are basic sizes. They do not include tolerance classes such as 6g or 6H, so take the limits for your part from the standard or the drawing.

## Infeed passes

A thread tool touches more flank with every pass. If each pass had the same depth, the load would rise steadily. The usual answer is **constant chip area**: the total depth after pass n is

total(n) = rough depth × √(n ÷ N)

N is the number of roughing passes, and the rough depth is the thread depth minus the finish allowance. No roughing pass is smaller than the minimum cut you set. A finish pass and spring passes follow.

## Worked example: M20x2.5 external

Six roughing passes, minimum cut 0.1 mm, finish allowance 0.05 mm, one spring pass, thread length 30 mm.

- Thread depth: 1.534 mm
- Minor diameter (final X): 16.933 mm
- Pitch diameter: 18.376 mm
- Best wire: 1.443 mm
- Measurement over 3 wires: 20.541 mm

| Pass | Cut (radius) | X (diameter) |
|---|---|---|
| 1 | 0.606 | 18.789 |
| 2 | 0.251 | 18.287 |
| 3 | 0.193 | 17.902 |
| 4 | 0.162 | 17.577 |
| 5 | 0.143 | 17.291 |
| 6 | 0.129 | 17.033 |
| Finish | 0.050 | 16.933 |
| Spring | 0.000 | 16.933 |

## G76 on Fanuc (two lines)

For a metric program, the example becomes:

- G76 P010060 Q100 R0.05
- G76 X16.933 Z-30.0 P1534 Q606 F2.5

In the first line, P010060 holds three pairs of digits: 01 spring pass, 00 chamfer (pull-out) and a 60° tool angle. Q100 is the minimum cut of 0.1 mm in microns, and R0.05 is the finish allowance.

In the second line, X is the final diameter, Z the thread end, P the thread depth (1.534 mm in microns, radius), Q the first cut (0.606 mm) and F the lead. In inch mode the P and Q words are in units of 0.0001 inch.

## G76 on Haas (one line)

- G76 X16.933 Z-30.0 K1.534 D0.606 F2.5 A60 P1

K is the thread depth and D the first cut, both written with a decimal point. A is the tool angle. The finish pass is set in the control's settings, not on this line.

Parameter meanings differ between controls and software versions, so check them against the **Fanuc** or **Haas lathe operator's manual** for your machine. A Siemens control does not use this G76 format. You can program the passes from the table as single G33 moves instead.

## Before you cut

- Start the cycle clear of the thread in X and far enough ahead in Z for the axis to reach the lead. The example above can start at X22 Z5.
- Thread with a fixed spindle speed (G97), not constant surface speed.
- Run the program above the part or in graphics first.
- Check the finished thread with a gauge or over wires.

## In the app

The CNC Lathe Calculator app for Android does this for ISO sizes M3 to M64, UN sizes #10 to 1-1/2 inch, or your own dimensions, external and internal. It shows the pass table as you type. With the Pro purchase it writes the G76 program for Fanuc and Haas, or G33 passes for Siemens.

Related: [lathe taper calculator](../lathe-taper-calculator/) and [tool nose radius compensation](../nose-radius-compensation/).
