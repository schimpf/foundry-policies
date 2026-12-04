# Turn Based Economic Strategy Harvest Calculator

> Plan fields in Der Monarch, a turn based economic strategy game. See the lowest and highest harvest, the serf limit and next year's soil.

- Web: https://apps.schimpf.es/der-monarch/turn-based-economic-strategy-harvest-calculator/
- App: Turn Based Economic Strategy, https://apps.schimpf.es/der-monarch/index.md
## How the answer is worked out

In Der Monarch you split your land between potatoes, grain and oats. The rest lies fallow. Each crop gets a yearly roll between a low and a high yield per Morgen, and the result is multiplied by soil strength divided by 100.

| Crop | Yield per Morgen | Soil drain |
|---|---|---|
| Potatoes | 2.6 to 3.5 | 8 |
| Grain | 1.8 to 5.2 | 6 |
| Oats | 2.5 to 2.7 | 3 |

Each serf can work at most 6 Morgen. When you sow more than serfs × 6, every crop is scaled down by the same factor. The calculator adds up the lowest and highest yield of the sown land and compares both with the need of 7 bushels per person.

Soil changes by fallow % × 0.6 minus the sum of each crop's share × drain / 100, rounded and kept between 40 and 100.

## Worked example

You hold 12,000 Morgen, 1,500 serfs and 2,140 people. Soil is at 80 %. The plan is 40 % potatoes, 35 % grain, 15 % oats and 10 % fallow.

1. You want to sow 10,800 Morgen, but 1,500 serfs can work only 9,000. The scale is 0.833.
2. Sown land is 4,000 Morgen of potatoes, 3,500 of grain and 1,500 of oats.
3. Lowest harvest: (4,000 × 2.6 + 3,500 × 1.8 + 1,500 × 2.5) × 0.8 = 16,360 bushels.
4. Highest harvest: (4,000 × 3.5 + 3,500 × 5.2 + 1,500 × 2.7) × 0.8 = 29,000 bushels.
5. The need is 2,140 × 7 = 14,980, so even the worst year feeds everyone.
6. Soil drain is 5.75 and fallow gives 6, so the soil stays at 80 %.

## What the calculator leaves out

The app rolls the weather for you each year, and Milde, Normal and Hart skew the rolls. Rats then eat up to 5 %, 10 % or 16 % of the grain you hold. A war cuts your harvest by 2 % per company you send, and an invasion costs the defender 5 % plus 3 % per attacking company. The app also covers feeding, taxes, trade, building and sea routes in a year of nine steps. All text in the app is German.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/turn-based-economic-strategy-harvest-calculator/
