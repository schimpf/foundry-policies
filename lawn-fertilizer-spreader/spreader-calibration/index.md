# Spreader Calibration: Catch-Pan and Weigh-Back Test

> How to calibrate a lawn spreader with a catch-pan or weigh-back test, the correction factor formula and two worked examples.

- Web: https://apps.schimpf.es/lawn-fertilizer-spreader/spreader-calibration/
- App: Lawn Spreader Settings, https://apps.schimpf.es/lawn-fertilizer-spreader/index.md
Spreader calibration finds out how much product your machine really puts down at a dial setting. You compare what it delivered with what you wanted and keep the ratio as a correction factor. This page explains the two tests the Lawn Spreader app uses and shows a worked example for each.

## Why calibrate

- The dial number on a spreader is not a rate. Two machines at the same number deliver different amounts.
- Product size, moisture and walking speed change the output.
- A [spreader settings chart](../spreader-settings-chart/) gives a starting number. Calibration tells you how far off that number is on your machine.

## The correction factor

The factor is the amount you wanted divided by the amount you measured.

- Factor below 1: the spreader put down more than expected.
- Factor above 1: the spreader put down less than expected.
- Factor of exactly 1: the setting is right.

The app saves factors from 0.50 to 2.00. A value outside that range is clamped and flagged as almost certainly a measuring mistake. A value below 0.80 or above 1.25 is saved with a warning to repeat the run.

The rate your spreader delivers at a chart setting is the chart rate divided by the factor.

## Catch-pan test (rotary spreaders)

A catch-pan test collects product in pans while you walk past. It suits a rotary spreader, which throws product to the side.

1. Set the spreader to the chart setting for your product.
2. Place pans or shallow trays in a line across the swath.
3. Walk past at your normal pace with the hopper open.
4. Weigh what the pans caught.
5. Enter the amount you expected and the amount you caught.

Formula: factor = expected ÷ caught.

### Worked example

- Expected: 3.0 oz
- Caught: 3.6 oz
- Factor: 3.0 ÷ 3.6 = 0.83
- The spreader put down 20% more than expected (1 ÷ 0.83 − 1).
- The factor is inside 0.80 to 1.25, so the app saves it without a warning.

At a chart rate of 3.125 lb per 1,000 sq ft, the spreader delivers 3.125 ÷ 0.833 = 3.75 lb per 1,000 sq ft.

## Weigh-back test (any spreader)

A weigh-back test works on drop and rotary spreaders. You spread a known area and weigh what left the hopper.

1. Weigh the hopper with product in it, or weigh the bag.
2. Measure an area, for example 2,000 sq ft.
3. Spread the area at the chart setting.
4. Weigh again and subtract. The difference is the weight used.
5. Enter the target rate, the weight used and the area covered.

Formula: factor = target rate ÷ (weight used ÷ area covered).

### Worked example

- Target rate: 3 lb per 1,000 sq ft
- Area covered: 2,000 sq ft
- Weight used: 7 lb
- Actual rate: 7 lb ÷ 2 = 3.5 lb per 1,000 sq ft
- Factor: 3 ÷ 3.5 = 0.86
- The spreader put down 17% more than expected.

The spreader is applying too much. Lower the dial or keep the setting and use the factor in your calculations.

## Tips for a clean result

- Run the test with the product you will spread.
- Keep the same walking speed as in the real job.
- Repeat the run if the factor comes back with a warning.
- Calibrate each machine separately. The app stores one factor per saved spreader.
- Reset the factor to 1.00 after you replace a part or change the product type.

## Calibrate in the app

The Lawn Spreader app has a four-step calibration wizard: pick the method, run the test, enter the numbers, save the factor. It shows the new factor and the percentage the spreader is over or under, and warns when the result is far from the chart. You can switch between pounds and kilograms in Settings.

Once a factor is saved, use the [fertilizer rate calculator](../fertilizer-rate-calculator/) page to work out the rate and the number of bags for a lawn.
