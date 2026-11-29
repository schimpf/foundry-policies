# Paced Speech Reading Time Calculator at Any SPM

> How long does a text take at a paced speech rate? Paste it, set syllables per minute and get the time, using the same beat rules as the app.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/paced-speech-reading-time-calculator/
- App: Stutter Practice: DAF, https://apps.schimpf.es/android-stutter-practice-offline/index.md
## How the time is worked out

Paced speech puts one syllable on each beat of a metronome. The calculator splits your text into words, counts the syllables in each word and adds one beat of pause after every sentence that ends with a period, question mark or exclamation mark. This is the same rule the read-aloud mode in Stutter Practice uses to schedule its texts.

- Beat length in ms = 60,000 ÷ SPM
- Beats = syllables + number of sentence ends
- Time = beats × beat length

The rate can be anything from 40 to 200 syllables per minute, as in the app. Syllables are counted with a simple English rule set, so an unusual word can be off by one.

## Worked example

Text: "Good morning, I would like a cup of coffee. Could you tell me the way to the station?"

1. The first sentence has 11 syllables, the second has 10. Total: 21 syllables.
2. Both sentences end with a mark, so there are 2 pause beats. Total: 23 beats.
3. At 110 SPM (the reader's starting rate) one beat is 60,000 ÷ 110 = 545 ms.
4. 23 × 545 ms = 12.5 seconds.
5. At 80 SPM the beat is 750 ms and the same text takes 17.3 seconds.

## What the calculator leaves out

- Pauses you add yourself, for a breath or a gentle start on a hard word.
- Numbers, abbreviations and names that the syllable rule counts wrongly.
- Breaks between sessions or between texts.

The read-aloud mode in the app highlights each word of 30 English texts at your chosen rate, and you can combine it with delayed auditory feedback. For a table of beat lengths, see the [syllables per minute chart](../syllables-per-minute-chart/). To set the delay for DAF, see the [DAF delay settings](../daf-delay-settings-ms/).

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/paced-speech-reading-time-calculator/
