# Math Alarm Clock Time Calculator

> Work out how long a math alarm clock keeps you up. Set difficulty, problems and your pace, then solve math to turn off the alarm.

- Web: https://apps.schimpf.es/alarm-clock/math-alarm-clock-time-calculator/
- App: Alarm Clock for Heavy Sleepers, https://apps.schimpf.es/alarm-clock/index.md
With a math alarm clock you solve math to turn off the alarm. With too few problems you can fall back asleep, and with too many the alarm becomes a chore. The calculator shows the time you spend per morning.

## How the answer is worked out

Time = (problems + wrong answers) × seconds per problem.

Alarm Clock builds each problem from random numbers:

| Difficulty | Form | Answer range |
| --- | --- | --- |
| Easy | a + b, both 1 to 9 | 2 to 18 |
| Medium | a × b + c, a 10 to 99, b 2 to 9, c 1 to 99 | 21 to 990 |
| Hard | a × b − c, a and b 10 to 99, c 1 to 99 | 1 to 9,800 |

You can set 1 to 10 problems. The default is 3 on medium. The calculator treats a wrong answer as one more try at your usual pace. That is an estimate, since a retry often goes faster.

## Worked example

Medium difficulty, 3 problems, 20 seconds per problem, 1 wrong answer:

1. Tries = 3 + 1 = 4.
2. Time = 4 × 20 s = 80 s.

You are awake and doing arithmetic for 1 min 20 s. The same setup on hard at 45 seconds per problem gives 4 × 45 s = 3 min.

## What the calculator leaves out

- The app has no skip button. After 3 wrong answers it offers an easy problem (a + b) so you are never stuck.
- Snooze stops once the mission has started.
- If you leave the app or the screen turns off during the mission, the alarm rings again after 1 minute.

Your own speed matters most. Solve a few examples from [math alarm problems](../math-alarm-problems-examples/), time yourself, and enter that pace here. If math does not work for you, Alarm Clock also offers shake, QR code or barcode scan, and steps as heavy sleeper alarm missions.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/math-alarm-clock-time-calculator/
