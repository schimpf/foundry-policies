# Dyslexia Friendly Font Size and Text Spacing Calculator

> See how many screens a text needs with larger text, wider letter and word spacing and taller lines, compared with the Dyslexia Reader defaults.

- Web: https://apps.schimpf.es/dyslexia-reader-android/dyslexia-font-size-spacing-calculator/
- App: Dyslexia Reader: Reading Ruler, https://apps.schimpf.es/dyslexia-reader-android/index.md
## How the answer is worked out

Bigger text and wider spacing mean fewer characters per line and fewer lines per screen. The calculator counts both.

- Characters per line = floor( text width / (text size x width per character) ).
- Width per character = 0.5 + letter spacing + one sixth of the extra word spacing, in em.
- Lines per screen = floor( text height / (text size x line height) ).
- Screens = ceil( characters / (characters per line x lines per screen) ).

The spacing rules follow the sliders in Dyslexia Reader. Letter spacing is a percent of an em, from 0 to 20. Word spacing is extra space on every space character, from 0 to 100. Compose has no word spacing, so the app adds 0.3 em of letter spacing per 100% to each space. About one character in six is a space, which gives the one sixth above. Text size runs from 14 to 40 sp and line height from 1.2 to 3.0 times the text size.

The 0.5 em average character width is an estimate. Fonts differ: Lexend and OpenDyslexic run wider than that, so real screens come out higher.

## Worked example

A 50,000-word book is about 300,000 characters. The text area is 328 x 560 dp. Defaults in the app: 20 sp, line height 1.6, no extra spacing.

Defaults:
1. Width per character: 0.5 em, so 10 dp. Characters per line: floor(328 / 10) = 32.
2. Line height: 20 x 1.6 = 32 dp. Lines per screen: floor(560 / 32) = 17.
3. 32 x 17 = 544 characters a screen. 300,000 / 544 = 551.5, so 552 screens.

Your settings: 24 sp, line height 2.0, letter spacing 5%, word spacing 40%.
1. Width per character: 0.5 + 0.05 + 0.4 x 0.3 / 6 = 0.57 em, so 13.68 dp. Characters per line: floor(328 / 13.68) = 23.
2. Line height: 24 x 2.0 = 48 dp. Lines per screen: floor(560 / 48) = 11.
3. 23 x 11 = 253 characters a screen. 300,000 / 253 = 1,185.8, so 1,186 screens.

That is 634 more screens, 115% more.

## What the calculator leaves out

- Paragraph breaks, headings and short lines, which add screens.
- Word wrapping, which wastes some space at each line end.
- Margins and the status bar. Measure your own text area if you need a closer number.
- Which setting helps you read. Try them on real text. The app has a letter, word and line slider, three fonts (Lexend, OpenDyslexic and Atkinson Hyperlegible) and reading presets for background and contrast. A reading ruler dims the lines around the one you read.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/dyslexia-font-size-spacing-calculator/
