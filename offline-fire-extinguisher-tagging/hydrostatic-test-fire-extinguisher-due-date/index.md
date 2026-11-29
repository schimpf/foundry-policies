# Fire Extinguisher Hydrostatic Test Due Date Calculator

> Find the next hydrostatic test date for a fire extinguisher under NFPA 10, from the type and the manufacture date or the last test.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/hydrostatic-test-fire-extinguisher-due-date/
- App: Fire Extinguisher Inspection, https://apps.schimpf.es/offline-fire-extinguisher-tagging/index.md
## How the hydrostatic test date is worked out

The calculator follows NFPA 10, Standard for Portable Fire Extinguishers (2022 edition), as the Offline fire extinguisher tagging app applies it. The next test is the start date plus the interval for the type.

| Type | Interval |
|---|---|
| ABC dry chemical, BC dry chemical, clean agent, dry powder (Class D) | 12 years |
| CO2, water, foam, wet chemical (Class K) | 5 years |

- The start date is the last hydrostatic test. With no test on record, the manufacture date is used.
- With neither date, there is no answer.
- A 29 February start date plus whole years lands on 28 February.
- Status is overdue below 0 days left, due soon at 0 to 30 days, and otherwise not due yet.

## Worked example

A CO2 extinguisher was made on 2 March 2016 and has no hydro test on record. Assume today is 29 November 2026.

1. The interval for CO2 is 5 years.
2. 2 March 2016 + 5 years = 2 March 2021.
3. From 2 March 2021 to 29 November 2026 are 2,098 days.

The test is overdue by 2,098 days. If the cylinder was tested on 10 June 2024, the next test would be 10 June 2029 and the result would be "not due yet".

## What the calculator leaves out

- It does not know your local rules. The authority having jurisdiction can require a shorter interval.
- It does not check the cylinder, the test pressure or the test record. A shop does the test.
- It handles one unit at a time and keeps nothing.

Offline fire extinguisher tagging stores the manufacture and test dates for every unit on the phone. It works out each next date from the type and lists overdue units first. The extinguisher QR tag scanner opens a unit from its QR code or barcode without a signal. The app records hydro dates only and has no hydro checklist. The [full due date calculator](../fire-extinguisher-due-date-calculator/) covers all four service dates.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/hydrostatic-test-fire-extinguisher-due-date/
