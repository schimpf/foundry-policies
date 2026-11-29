# Reading Ruler Height Calculator for Line Focus Reading

> Work out how tall a line focus ruler is for your text size and line height, and how many lines stay dimmed. Reading ruler sizes from 1 to 5 lines.

- Web: https://apps.schimpf.es/dyslexia-reader-android/reading-ruler-height-calculator/
- App: Dyslexia Reader: Reading Ruler, https://apps.schimpf.es/dyslexia-reader-android/index.md
## How the answer is worked out

A line focus ruler is a band of lines that stays clear while the text above and below it is dimmed. The band height follows the text.

- Line height = text size x line height multiple.
- Band height = ruler lines x line height.
- Lines on screen = floor( text height / line height ).
- Dimmed lines = lines on screen - ruler lines.
- Clear share of the screen = band height / text height.

Dyslexia Reader draws the ruler the same way. The band covers 1 to 5 lines, the basic ruler covers 2 lines and dims the rest to half strength. Text size runs from 14 to 40 sp and line height from 1.2 to 3.0 times the text size. The default is 20 sp at 1.6.

## Worked example

Text area of 560 dp. Text size 20 sp, line height 1.6, ruler of 2 lines.

1. Line height: 20 x 1.6 = 32 dp.
2. Band height: 2 x 32 = 64 dp.
3. Lines on screen: floor(560 / 32) = 17.
4. Dimmed lines: 17 - 2 = 15.
5. Clear share: 64 / 560 = 11.4%.

With 1 line the band is 32 dp and 16 lines are dimmed. With 5 lines it is 160 dp and 12 lines are dimmed.

## Choosing a height

- One line gives the strongest focus. Your eye cannot slip to the next line, but it also cannot see the line below when it moves down.
- Two or three lines keep the line you read and the one before or after in view. Many readers start there.
- Four or five lines suit large text, where one line holds only a few words.

Try each height on a page of real text. Comfort differs between readers, and no figure in this calculator predicts it.

## What the calculator leaves out

- Dim strength and tint. The app lets you set both, and it can move the band by dragging a handle or with screen reader actions that step one line at a time.
- Font choice. Lexend, OpenDyslexic and Atkinson Hyperlegible have different heights, so the same sp value looks different.
- Display scaling. The calculator treats sp and dp as equal, which holds at the default Android font size. A larger system font size makes lines taller.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/reading-ruler-height-calculator/
