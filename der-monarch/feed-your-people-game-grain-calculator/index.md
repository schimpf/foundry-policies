# Feed Your People Game: Grain Calculator for Der Monarch

> How much grain should you feed in Der Monarch? Enter your people, taxes and justice and see births, deaths, starvation and migration for the year.

- Web: https://apps.schimpf.es/der-monarch/feed-your-people-game-grain-calculator/
- App: Turn Based Economic Strategy, https://apps.schimpf.es/der-monarch/index.md
## How the answer is worked out

Der Monarch is a turn based economic strategy game where feeding your people decides how many of them stay. The need is 7 bushels per person, counting serfs, merchants, clergy and nobles. The calculator divides the grain you feed by that need to get a ratio, then applies the same yearly forecast the game shows on the feeding screen.

- Births: serfs × 3 % × the ratio, with the ratio capped at 1.2
- Deaths: people × 1.5 %
- Starved: only below a ratio of 1, people × (1 − ratio) × 25 %
- Migration: (ratio capped at 1.5 − 1) × people × 8 %, plus (30 − tax pressure) × people × 0.15 %, plus the justice mood × people

Tax pressure is (customs + income tax) / 2. The justice mood is +0.01 for Milde, 0 for Gerecht, −0.01 for Streng and −0.03 for Grausam. A positive migration result means immigrants, a negative one means people leave.

## Worked example

Take the start position: 1,820 serfs, 196 merchants, 88 clergy and 36 nobles, which makes 2,140 people and a need of 14,980 bushels. Customs are 20 %, income tax is 25 % and justice is Gerecht. At 100 % the births are 55, the deaths 32, and migration is +24, so the population grows by 47.

Now raise customs to 40 % and income tax to 50 %. Tax pressure becomes 45, and the tax part of migration turns into −48. The births and deaths stay the same, so at 100 % the population shrinks by 25. Fully fed people still leave when taxes are high.

## What the calculator leaves out

The game settles feeding at year end, after rats and the harvest. It caps the grain fed at what you hold after rats plus the new harvest, and rats take up to 5 % on Milde, 10 % on Normal and 16 % on Hart. Ships can bring settlers, which add to the net change, and war can take grain. The app also rolls the weather and prices each year and plays the whole year in nine steps for one to four rulers on one device. All text in the app is German.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/feed-your-people-game-grain-calculator/
