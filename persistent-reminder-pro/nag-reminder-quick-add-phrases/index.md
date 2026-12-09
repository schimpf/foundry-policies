# Nag Reminder Phrases: Repeat Until Done

> Phrases that set up a nag reminder that repeats until done, with examples in English, German and Spanish and what each part sets.

- Web: https://apps.schimpf.es/persistent-reminder-pro/nag-reminder-quick-add-phrases/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
A nag reminder repeats at a short interval until you mark the task done. In Persistent Reminder you create one by typing a sentence. The app reads it on your phone, shows the parts it understood, and you save. This page lists the phrases it accepts.

## How a sentence is read

The parser looks for four kinds of parts. Whatever it does not match stays as the title.

| Part | What it sets | Example |
|---|---|---|
| Repeat | How often the reminder comes back | every 4h, daily, mondays |
| Nag | How often it nags until done | nag every 10m |
| Time | When the first alert fires | at 8:30, 8pm, in 30 min |
| Date | Which day it starts | today, tomorrow |

If you do not write a nag part, the retry interval is 10 minutes. You can change it in the editor.

## Worked examples

- **pills every 4h, nag every 10m**: title "pills", repeats every 4 hours, nags every 10 minutes until done.
- **call Mum Sunday at 6pm**: title "call Mum", repeats weekly on Sunday, first alert at 18:00.
- **rent monthly on the 1st**: title "rent", repeats monthly on day 1.
- **water plants tomorrow at 9**: title "water plants", one time, tomorrow at 09:00.
- **stretch in 30 min**: title "stretch", one time, 30 minutes from now.

The preview before you save shows how many parts were understood, for example 3 of 3. If a part is wrong, change it in the editor.

## Nag phrases

The nag part sets the repeat-until-done interval. It needs a verb, the word for every, a number and a unit.

| Language | Verbs | Example |
|---|---|---|
| English | nag, remind, ping | nag every 10m, remind me every 5 minutes |
| German | nerv, erinnere | nerv alle 10 min |
| Spanish | insiste, avisa | insiste cada 10 min |

Units are minutes (m, min, minutes) and hours (h, hr, hours). The number can have up to three digits.

## Repeat phrases

- Daily: daily, every day, täglich, jeden Tag, cada día, a diario
- Weekdays only: weekdays, werktags, entre semana
- Specific days: every monday, mondays and thursdays, montags, los lunes
- Weekly: weekly, wöchentlich, semanal
- Monthly: monthly, monatlich, mensual, or on the 1st
- Every few hours or minutes: every 4h, every 30 min, alle 4 Std, cada 4 h

## Time and date phrases

- Clock times: at 8, at 8:30, 8pm, 20:00, um 8, a las 8
- Relative times: in 30 min, in 2 hours, en 2 horas
- Days: today, tomorrow, heute, morgen, hoy, mañana

## What needs Pro

Daily, weekly, monthly and every-few-hours repeats work without Pro, together with 5 active reminders. Repeats that skip cycles, such as every 2 days or every 2 weeks, need Pro. Pro also removes the limit of 5 active reminders. A finished one-time reminder frees its slot.

## Phrases that combine several parts

Parts can come in any order, and one sentence can hold all four kinds.

- **ping me every 5 minutes, take pills daily at 8am**: nag every 5 minutes, repeat daily, first alert at 08:00.
- **invoice follow-up weekdays at 9:30 nag every 15m**: weekly on Monday to Friday, first alert at 09:30, nag every 15 minutes.
- **Tabletten alle 4 Std, nerv alle 10 Min**: the same as the English pills example, in German.
- **pastillas cada 4 h, insiste cada 10 min**: the same in Spanish.

The nag part is read first, so "every 10 minutes" inside a nag phrase is never mistaken for the repeat. Without the verb in front, "every 10 minutes" sets the repeat instead.

## Tips for a good nag reminder

1. Put the task first and the schedule after it, so the title stays short.
2. Add a nag part for anything you must not miss. Without it the retry is 10 minutes.
3. Pick an escalation mode to make the nagging stronger over time. The steps are in the [escalating reminder gap chart](../escalating-reminder-gap-chart/).
4. Check the preview before you save.

The app also has six templates for common routines: medication, plants, bills, baby routine, pet feeding and follow-up.
