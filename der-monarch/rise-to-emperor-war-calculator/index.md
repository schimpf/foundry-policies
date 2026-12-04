# Rise to Emperor War Calculator for Der Monarch

> Should you attack in Der Monarch? Enter your companies and the defender's soldiers to see the chance to win, the land gained and the soldiers lost.

- Web: https://apps.schimpf.es/der-monarch/rise-to-emperor-war-calculator/
- App: Turn Based Economic Strategy, https://apps.schimpf.es/der-monarch/index.md
## How the answer is worked out

In Der Monarch you can order one campaign per year against the neutral neighbor or another living player. A company is 100 soldiers. The war is fought at year end, and both sides roll a factor between 0.8 and 1.25.

- Attack: soldiers sent × a roll between 0.8 and 1.25
- Defence: defender soldiers × a roll between 0.8 and 1.25 × 1.1
- You win when the attack is higher than the defence

The calculator runs all 90,000 combinations of the two rolls on an even grid and counts the wins. Winners take the smaller of 20 % of the defender's land and (attack − defence) × 4 Morgen. A winner loses the smaller of the soldiers sent and 35 % of the defenders. A loser loses half of the soldiers sent. Against a player, the winner also takes booty of up to a tenth of the defender's grain, capped at 3 bushels per soldier sent. The neutral neighbor has 7,500 Morgen and 100 to 600 soldiers.

## Worked example

You send 3 companies (300 soldiers) against a neutral neighbor with 300 soldiers.

1. Your attack runs from 240 to 375.
2. Their defence runs from 264 to 412.5, because 300 × 1.1 = 330 is multiplied by 0.8 to 1.25.
3. The ranges overlap, and you win in about 31 % of the cases.
4. A win costs you 105 soldiers, which is 35 % of 300. A defeat costs you 150.
5. Your harvest drops by 6 % in both cases, 2 % per company.

Sending 5 companies against the same neighbor lifts the attack to 400 to 625 and the chance to win above 99 %, at a harvest loss of 10 %.

## What the calculator leaves out

A player's soldiers can change before the year ends, and wars are fought in turn order. Soldiers cost 2.5 Taler pay each, and a company costs 500 Taler to build. If the treasury is empty at year end, a quarter of the soldiers desert. The app also shows the battle report and the standings. All text in the app is German.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/rise-to-emperor-war-calculator/
