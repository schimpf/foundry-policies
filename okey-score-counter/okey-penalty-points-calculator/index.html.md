# Okey Penalty Points Calculator for Standard Okey

> Okey score calculator for one round of standard Okey. Enter the finish, the loser penalty and wrong okey discards to see every player's points.

- Web: https://apps.schimpf.es/okey-score-counter/okey-penalty-points-calculator/
- App: Okey Score Counter: 101 Okey, https://apps.schimpf.es/okey-score-counter/index.md
## How the round is worked out

The lowest total leads, so a finish is a negative number. The calculator follows the same rules as the Okey Score Counter app.

1. The finisher gets the finish value: -2 normally, -4 with the okey tile, -4 from hand.
2. Every other player gets the loser penalty, +2 by default.
3. After a finish with okey, the loser penalty is doubled, so +4.
4. Each wrong okey or joker discard adds the wrong okey penalty, +2 by default, to the player who made it. This includes the finisher.
5. If nobody finished, only wrong okey discards score.

Every value stays between -999 and 999. A player can have 0 to 9 wrong discards in one round.

## Worked example

Player 2 finishes with the okey. Player 1 made one wrong okey discard. Defaults apply.

| Player | Calculation | Round points |
|---|---|---|
| Player 1 | 4 (doubled loser penalty) + 2 (wrong discard) | 6 |
| Player 2 | -4 (finish with okey) | -4 |
| Player 3 | 4 | 4 |
| Player 4 | 4 | 4 |

Player 2 takes the round with -4. Player 1 pays 2 more than the other losers.

## What the calculator leaves out

This page scores one round. It does not keep a running total across a match. It also does not support the manual adjustment per player that the app offers for house rules.

Okey Score Counter adds each round to an okey scoreboard for 2 to 4 players, in individual or paired (eşli) mode. You can edit or undo any past round, change the okey penalty points for a match, and see per player stats. The app is an okey score keeper for standard Okey and for 101 Okey.

An interactive calculator is on the web page: https://apps.schimpf.es/okey-score-counter/okey-penalty-points-calculator/
