# Monthly Fire Extinguisher Inspection Due Date

> Check whether your monthly fire extinguisher inspection is overdue. NFPA 10 sets intervals of at most 31 days, so the calculator adds 31 days.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/monthly-fire-extinguisher-inspection-due-date/
- App: Fire Extinguisher Inspection, https://apps.schimpf.es/offline-fire-extinguisher-tagging/index.md
## How the monthly inspection date is worked out

NFPA 10, Standard for Portable Fire Extinguishers (2022 edition), asks for a monthly inspection at intervals not exceeding 31 days. The Offline fire extinguisher tagging app uses the same rule, and so does this calculator.

- Next due date = last monthly inspection + 31 days.
- Overdue means fewer than 0 days left.
- Due soon means 0 to 7 days left.
- More than 7 days left counts as not due yet.

There is no fallback. With no monthly inspection on record, the result is "not recorded".

## Worked example

The last monthly inspection of a unit was on 1 November 2026. Assume today is 29 November 2026.

1. 1 November 2026 + 31 days = 2 December 2026.
2. From 29 November to 2 December are 3 days.

The inspection is due soon, in 3 days. On 3 December the same unit would be overdue by 1 day.

## What the calculator leaves out

- It does not say what to check. The [NFPA 10 checklist page](../nfpa-10-monthly-annual-inspection-checklist/) lists the monthly and annual items.
- It does not look at the other dates. Annual, 6-year and hydrostatic dates run on their own clocks.
- It handles one unit at a time and keeps nothing.

In Offline fire extinguisher tagging, each monthly inspection is a pass or fail checklist per item. A failed item needs a reason, and the unit can carry up to 3 photos per inspection. The next date follows from the last monthly date with the 31 days rule. Reminders and the home screen widget count the overdue units per site, with no signal needed.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/monthly-fire-extinguisher-inspection-due-date/
