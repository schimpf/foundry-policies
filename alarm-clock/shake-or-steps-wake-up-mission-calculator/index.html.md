# Shake or Steps Wake Up Mission Calculator

> Compare how long a shake mission and a steps mission take to turn off an alarm for heavy sleepers. Enter your count and pace.

- Web: https://apps.schimpf.es/alarm-clock/shake-or-steps-wake-up-mission-calculator/
- App: Alarm Clock for Heavy Sleepers, https://apps.schimpf.es/alarm-clock/index.md
A wake up mission keeps the alarm ringing until you have moved. Shaking the phone and walking both wake you up, but they take different time. The calculator compares them for your counts and your pace.

## How the answer is worked out

- Shake time = shakes ÷ shakes per second.
- Steps time = steps ÷ steps per second.

Alarm Clock accepts 10 to 200 shakes (default 30) and 10 to 500 steps (default 40). Counting has limits that cap your speed:

- A shake counts when the phone reaches 2 g (twice gravity) and at least 250 ms have passed since the last one. The top rate is 4 shakes per second, and gentle movement counts for nothing.
- Steps come from the step sensor. If the phone has none, the app detects steps from the accelerometer, again at most one per 250 ms. On Android 10 and newer the step sensor needs the activity recognition permission.

## Worked example

30 shakes at 2 per second and 40 steps at 1.8 per second:

1. Shake time = 30 ÷ 2 = 15 s.
2. Steps time = 40 ÷ 1.8 = 22 s.

Shaking is 7 seconds shorter. With 100 steps at the same pace you walk for 56 seconds, which gets you across the room.

## What the calculator leaves out

- Your real pace in the morning. Time yourself while you are still groggy, and enter that number.
- Steps from the sensor are counted from your first reading, so steps taken before the mission do not count.
- The mission has no skip. If you leave the app or the screen turns off, the alarm rings again after 1 minute.
- Alarm Clock also offers math problems and QR code or barcode scanning. A QR code on the bathroom mirror forces you out of the bedroom, which no shake count does.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/shake-or-steps-wake-up-mission-calculator/
