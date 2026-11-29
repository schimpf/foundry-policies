# Loud Alarm Clock Volume Ramp Calculator

> See how loud your alarm is after 5, 10 or 30 seconds. Pick a ramp for a loud alarm clock that still wakes heavy sleepers without a shock.

- Web: https://apps.schimpf.es/alarm-clock/loud-alarm-clock-volume-ramp-calculator/
- App: Alarm Clock for Heavy Sleepers, https://apps.schimpf.es/alarm-clock/index.md
A ramp starts the alarm quietly and raises it to full volume. A short ramp suits a loud alarm clock for heavy sleepers. A long ramp wakes light sleepers more gently. The calculator shows the volume at any second.

## How the answer is worked out

Alarm Clock uses this rule, with the ramp time in seconds:

- Progress = seconds since the start ÷ ramp time, held between 0 and 1.
- Linear level = 0.1 + 0.9 × progress.
- Volume = linear level squared.

The square makes the rise match how the ear hears loudness. The start is 1 % (0.1 squared) and the end is 100 % of the alarm stream. A ramp of 0 starts at 100 %. The ramp can be 0 to 120 seconds, and the default is 30.

To find when a share of the volume is reached, take the square root of that share, subtract 0.1, divide by 0.9 and multiply by the ramp time.

## Worked example

A ramp of 30 seconds, checked after 10 seconds:

1. Progress = 10 ÷ 30 = 0.33.
2. Linear level = 0.1 + 0.9 × 0.33 = 0.4.
3. Volume = 0.4 × 0.4 = 0.16, so 16 %.

| Seconds | Volume |
| --- | --- |
| 0 | 1 % |
| 7.5 | 11 % |
| 15 | 30 % |
| 22.5 | 60 % |
| 30 | 100 % |

Half volume comes at 20.2 seconds and 90 % at 28.3 seconds.

## What the calculator leaves out

The percentages refer to the alarm stream. The loudness you hear also depends on the stream volume you set in Android, the speaker and the tone.

Alarm Clock plays on the alarm stream, so it rings in silent mode. You can choose a bundled tone, a system ringtone or your own audio file, and add vibration or a flashlight strobe per alarm. If you still sleep through it, add a wake up mission such as math or a QR code, which keeps the alarm on until you finish it.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/loud-alarm-clock-volume-ramp-calculator/
