# Paced Speech Metronome: Syllables Per Minute Chart

> Paced speech metronome chart: syllables per minute (SPM) to beat length and sentence time, with a worked example and a small calculator.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/syllables-per-minute-chart/
- App: Stutter Practice: DAF, https://apps.schimpf.es/android-stutter-practice-offline/index.md
Paced speech practice asks you to say one syllable on each beat of a steady pulse, like a paced speech metronome. The only number you need is the rate, in syllables per minute (SPM). This page turns that rate into milliseconds per beat, syllables per second and the time a sentence takes. For delayed auditory feedback, see the [DAF delay settings](../daf-delay-settings-ms/).

## The formula

- Beat length in ms = 60,000 ÷ SPM
- Syllables per second = SPM ÷ 60
- Time for a sentence = (syllables + 1) × beat length, where the extra beat is a short pause at the end of the sentence

The last line is how the read-aloud mode in Stutter Practice schedules text: every word gets as many beats as it has syllables, and a word that ends a sentence adds one more beat of pause.

## SPM chart

The app accepts 40 to 200 SPM. This table covers the common steps. The last column is for an 11-syllable sentence (11 beats plus 1 pause beat).

| SPM | Beat length | Syllables per second | 11-syllable sentence |
|---|---|---|---|
| 40 | 1,500 ms | 0.67 | 18.0 s |
| 60 | 1,000 ms | 1.00 | 12.0 s |
| 80 | 750 ms | 1.33 | 9.0 s |
| 100 | 600 ms | 1.67 | 7.2 s |
| 120 | 500 ms | 2.00 | 6.0 s |
| 150 | 400 ms | 2.50 | 4.8 s |
| 200 | 300 ms | 3.33 | 3.6 s |

## Worked example

Take the sentence "Good morning, I would like a cup of coffee."

1. Count syllables: Good (1), morn-ing (2), I (1), would (1), like (1), a (1), cup (1), of (1), cof-fee (2). Total: 11.
2. Pick a rate. The app starts the metronome at 120 SPM, and the reader at 110 SPM.
3. At 120 SPM the beat is 60,000 ÷ 120 = 500 ms.
4. The sentence needs 11 beats, plus 1 beat of pause: 12 × 500 ms = 6,000 ms, or 6 seconds.
5. At 110 SPM the beat is about 545 ms, so the same sentence takes about 6.5 seconds.

If a sentence feels rushed, lower the rate. Going from 120 to 80 SPM adds three seconds to this sentence.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/syllables-per-minute-chart/

## How to practice paced speech at a set rate

1. Start slow, well below conversational speed, so you can say each syllable smoothly.
2. Say exactly one syllable on each beat. Count syllables, not words: "coffee" takes two beats.
3. Keep the voice relaxed and the first sound of each phrase gentle.
4. Raise the rate in small steps only when the current rate feels easy.
5. Keep sessions short and regular.

A speech and language therapist can tell you which rate suits you. This page is general information and not medical advice.

## Words per minute versus syllables per minute

Many charts use words per minute. Words differ in length, so the same WPM can mean different syllable counts. Metronome practice works on syllables because each beat lines up with one syllable. The app does not convert between the two; it counts the syllables in its practice sentences and texts itself.

## Stuttering practice in the app

Stutter Practice is an Android app for paced speech that works without an internet connection. Its paced speech mode shows a visual metronome from 40 to 200 SPM and lights up one syllable of a practice sentence per beat, with the next sentence shown below. You can turn on vibration to feel each beat. Read-aloud mode highlights each word of 30 English texts at the pace you choose. Your voice is processed live and never recorded.
