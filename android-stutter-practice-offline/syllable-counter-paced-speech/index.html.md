# Syllable Counter for Paced Speech and Stuttering Practice

> Count the syllables of a sentence before paced speech practice. See syllables and metronome beats per sentence, counted the way the app counts them.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/syllable-counter-paced-speech/
- App: Stutter Practice: DAF, https://apps.schimpf.es/android-stutter-practice-offline/index.md
## How the syllables are counted

Paced speech practice needs one beat per syllable, so you need the syllable count before you pick a rate. The counter works on English words with a short rule set, the same one the app uses for its read-aloud texts:

- Each group of vowels (a, e, i, o, u, y) counts as one syllable.
- A silent final "e" is dropped when the word has more than one syllable ("like" is 1 beat).
- Endings such as "-le", "-ed" and "-es" are adjusted ("table" has 2, "walked" has 1, "wanted" has 2).
- Every word has at least one syllable.

A sentence that ends with a period, question mark or exclamation mark gets one extra beat of pause. A text that stops without such a mark gets none.

## Worked example

Sentence: "Thank you very much for your help."

| Word | Syllables |
|---|---|
| Thank | 1 |
| you | 1 |
| very | 2 |
| much | 1 |
| for | 1 |
| your | 1 |
| help | 1 |

Total: 8 syllables, plus 1 pause beat at the period, so 9 beats. At 120 SPM each beat is 500 ms, which gives 4.5 seconds.

## What the calculator leaves out

- It is a rule of thumb without a dictionary. Names, numbers, abbreviations and words borrowed from other languages can be off by one.
- It counts written words, so it cannot know how you say "every" (2 or 3 syllables).
- It does not time anything. For that, use the [paced speech reading time calculator](../paced-speech-reading-time-calculator/) or the [syllables per minute chart](../syllables-per-minute-chart/).

The app's paced speech mode comes with 8 practice sentences split into syllables by hand, and lights up one syllable per beat from 40 to 200 SPM. Read-aloud mode counts the syllables of its 30 texts with the rules above.

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/syllable-counter-paced-speech/
