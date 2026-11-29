# Tap Tempo Metronome Calculator, Find the BPM

> Tap a song's beat or paste tap times to get the BPM with the same median method as the tap tempo metronome in Metronome and Practice Log.

- Web: https://apps.schimpf.es/metronome-and-practice-log/tap-tempo-metronome-calculator/
- App: Metronome & Practice Log, https://apps.schimpf.es/metronome-and-practice-log/index.md
A tap tempo metronome turns your taps into a tempo. One tap tells you nothing, and a single uneven tap can throw off a simple average. This calculator uses the median method of the tap tempo in Metronome and Practice Log.

## How the answer is worked out

1. Each tap is a time in milliseconds.
2. Only the last 4 taps count, so you get 3 intervals.
3. If two taps are more than 2 seconds apart, the measurement starts over.
4. The median of the intervals is the typical beat length. With an even number of intervals, it is the mean of the two middle ones.
5. BPM = 60,000 / median interval in ms, rounded to a whole number.
6. The result stays between 30 and 300 BPM.

The median ignores one sloppy tap. A plain average would move with it.

## Worked example

Taps at 0, 510, 995, 1500 and 2010 ms.

- The last 4 taps are 510, 995, 1500 and 2010.
- Intervals: 485, 505 and 510 ms.
- Median: 505 ms.
- 60,000 / 505 = 118.8, rounded to 119 BPM.

The first tap at 0 ms is dropped because the window holds 4 taps.

## Tips for tapping

- Tap on the beat you count, usually the quarter note.
- Tap at least 4 times before you trust the number.
- Stop for more than 2 seconds to start fresh on a new song.
- A browser tap depends on the device's timing, so a typed list of times is more exact.

## What the calculator leaves out

- The app plays the tempo right away, with a click, wood or beep sound, accents and time signatures.
- Every session you play is logged by piece, with last BPM and time-weighted average BPM.
- The app keeps your practice streak and a 7-day chart of practice time.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/tap-tempo-metronome-calculator/
