# Hour meter rollover and replacement calculator

> Work out a machines total hours or km after the meter rolled over or was replaced, and how much is left until the next service.

- Web: https://werkalio.com/equipment-maintenance-manager/hour-meter-rollover-calculator/
- App: Equipment Maintenance Log, https://werkalio.com/equipment-maintenance-manager/index.md
## How the total is worked out

The number on the meter and the machine's running total drift apart after a rollover or a meter swap. The calculator keeps one added amount and puts it on top of every later reading.

- Running total = number on the meter now + added amount
- Rolled over: added amount = earlier additions + the number at which the meter starts again
- Replaced: added amount = earlier additions + last number on the old meter

If you leave the rollover number empty, or enter one that is not above the last reading, the calculator uses the next power of ten above that reading: 10,000 after 9,940, or 100,000 after 99,980.

## Worked example

A chipper's four-digit meter showed 9,940 hours. It now shows 35. There were no earlier rollovers, and a service is due at a running total of 10,050.

1. Next power of ten above 9,940: 10,000.
2. Added amount: 0 + 10,000 = 10,000.
3. Running total: 35 + 10,000 = 10,035 hours.
4. Left until service: 10,050 − 10,035 = 15 hours.

Had the meter been replaced instead, the added amount would be 9,940 and the total 35 + 9,940 = 9,975 hours, with 75 hours left.

## Check these before you rely on the total

- A replacement meter is assumed to have started at zero. For a used meter, subtract the number it showed on the day it was fitted.
- Some meters wrap at a number that is not a power of ten. Look it up in the manual and enter it.
- A lower number can also be a typing error. Read the meter again before adding thousands of hours.
- A replacement meter that already shows a higher number than the old one looks like normal use. Correct that case by hand.

## What the app covers beyond this

The Equipment Maintenance Manager app asks "Rolled over" or "Replaced" when you save a reading lower than the last one, then keeps the added amount for that machine, so you type only what the meter shows. It can store a photo of the meter with the reading and compares the running total with each job's meter interval.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/hour-meter-rollover-calculator/
