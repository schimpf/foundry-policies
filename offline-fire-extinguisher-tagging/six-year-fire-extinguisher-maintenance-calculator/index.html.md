# 6-Year Fire Extinguisher Maintenance Calculator

> Find out if a fire extinguisher needs 6-year maintenance under NFPA 10 and when it is due, from the type and the manufacture date or last service.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/six-year-fire-extinguisher-maintenance-calculator/
- App: Fire Extinguisher Inspection, https://apps.schimpf.es/offline-fire-extinguisher-tagging/index.md
## How the 6-year date is worked out

The calculator follows NFPA 10, Standard for Portable Fire Extinguishers (2022 edition), as the Offline fire extinguisher tagging app applies it. Two steps decide the answer.

1. Does the type need it? Only ABC dry chemical, BC dry chemical and clean agent units do. CO2, water, foam, wet chemical (Class K) and dry powder (Class D) do not.
2. If it does, next date = start date + 6 years. The start date is the last 6-year maintenance. With none on record, it is the manufacture date.

With neither date, there is no answer. Status is overdue below 0 days left, due soon at 0 to 30 days, and otherwise not due yet.

## Worked example

An ABC dry chemical extinguisher was made on 15 September 2018. No 6-year maintenance is on record. Assume today is 29 November 2026.

1. ABC dry chemical needs 6-year maintenance.
2. 15 September 2018 + 6 years = 15 September 2024.
3. From 15 September 2024 to 29 November 2026 are 805 days.

The maintenance is overdue by 805 days. After a shop empties and services the unit on 2 December 2026, the next date is 2 December 2032.

## What the calculator leaves out

- It does not describe the maintenance. A trained person empties the unit, examines it and refills it, and that work is not part of the calculation.
- It does not set the hydrostatic test date. The [hydrostatic test calculator](../hydrostatic-test-fire-extinguisher-due-date/) does that.
- Your authority having jurisdiction can require shorter intervals.

Offline fire extinguisher tagging keeps the 6-year date next to the monthly, annual and hydrostatic dates for each unit. It works out which dates apply from the type, and it skips 6-year maintenance for the types that do not need it. The app records the date only and has no checklist for the 6-year service. Scanning the QR tag on a unit opens its dates, with no signal needed.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/six-year-fire-extinguisher-maintenance-calculator/
