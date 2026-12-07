# Hunger Scale Log: Sometimes or Often Calculator

> Enter a count and a total from your hunger scale log and see whether the app words the pattern as never, sometimes or often.

- Web: https://apps.schimpf.es/mindful-hunger-scale-log/often-or-sometimes-hunger-pattern-calculator/
- App: Mindful Hunger: Hunger Scale, https://apps.schimpf.es/mindful-hunger-scale-log/index.md
## How the word is worked out

Mindful Hunger Scale Log turns every pattern into a count out of a total, then into one word. The rule has three steps:

1. If the count is 0, or the total is 0, the word is "never".
2. If the count times 3 is at most the total, the word is "sometimes". That means up to one third.
3. In every other case the word is "often".

The count and the total depend on the pattern:

| Pattern | Count | Total |
|---|---|---|
| Eating when not hungry | Before check-ins rated Neutral or higher (3 to 5) | All before check-ins |
| Past full | After check-ins rated Overfull | All after check-ins |
| Long gaps | Gaps of 6 hours or more between two befores on one day | Days with at least one before |

The app looks at the last 28 days and needs at least 5 check-ins in that window before it shows any pattern.

## Worked example

You saved 12 before check-ins in four weeks. 4 of them are Neutral, Satisfied or Overfull. 4 times 3 is 12, which is not more than 12, so the word is "sometimes". With 5 of 12, 5 times 3 is 15, which is more than 12, so the word is "often".

For a total of 12, the highest count that still reads "sometimes" is 4.

## What the calculator leaves out

- It does not collect your check-ins. The app counts them from your saved entries, the calculator takes the two numbers you type.
- It does not check the 28-day window or the minimum of 5 check-ins.
- It does not show the past-full trend, which compares the last 14 days with the 14 days before.

The words describe what you logged. They do not grade you. Entries you forgot to log are missing from the count.

An interactive calculator is on the web page: https://apps.schimpf.es/mindful-hunger-scale-log/often-or-sometimes-hunger-pattern-calculator/
