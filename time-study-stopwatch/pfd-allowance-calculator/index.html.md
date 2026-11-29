# PF&D Allowance Calculator for Standard Time

> PF&D allowance calculator: add personal, fatigue and delay allowance to normal time and see the standard time and units per hour.

- Web: https://apps.schimpf.es/time-study-stopwatch/pfd-allowance-calculator/
- App: Time Study Stopwatch, https://apps.schimpf.es/time-study-stopwatch/index.md
## How the answer is worked out

PF&D stands for personal needs, fatigue and delays. The allowance is a percent of normal time that covers them. Standard time is normal time multiplied by (1 + allowance / 100). A 15% allowance multiplies normal time by 1.15.

The calculator accepts allowances from 0 to 100%, the same range as the app. Units per hour is 3600 divided by the standard time in seconds.

Some companies define the allowance as a share of the whole shift. Then standard time is normal time divided by (1 - allowance / 100), which gives a longer time. The calculator shows that figure below the main result so you can compare. Time Study Stopwatch uses the markup version.

For the method, see Niebel and Freivalds, *Methods, Standards, and Work Design* (McGraw-Hill, 12th edition, 2009).

## Worked example

Normal cycle time is 60 s and the allowance is 15%.

- Added time: 60 x 0.15 = 9.00 s
- Standard time: 60 x 1.15 = 69.00 s
- Units per hour: 3600 / 69.00 = 52.17
- Share-of-shift version: 60 / 0.85 = 70.59 s

The two definitions differ by 1.59 s per cycle, so check which one your company uses.

## What the calculator leaves out

- It takes the normal time as given. It does not work it out from stopwatch readings or ratings.
- It uses one allowance for the whole cycle. It does not split personal, fatigue and delay allowances by element.
- It does not look up allowance tables.

Time Study Stopwatch measures the elements with a lap button, applies a rating per observation, and takes the allowance from the study setup screen. The Results screen shows the standard time. Rating, allowance and standard time are part of Time Study Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/pfd-allowance-calculator/
