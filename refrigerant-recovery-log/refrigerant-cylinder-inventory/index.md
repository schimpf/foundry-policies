# Refrigerant Cylinder Inventory Log: Tare and Net Weight

> How to track each recovery cylinder by ID, tare and net weight, reconcile the log with the scale and avoid mixed refrigerants.

- Web: https://werkalio.com/refrigerant-recovery-log/refrigerant-cylinder-inventory/
- App: Refrigerant Recovery Log: HVAC, https://werkalio.com/refrigerant-recovery-log/index.md
A cylinder inventory tells you what is in every cylinder on the truck and in the shop without weighing them all first. It also lets you check that the pounds in your job log match the pounds in the cylinders.

## The three weights

| Weight | Meaning |
|---|---|
| Tare (TW) | The empty cylinder, as stamped on it |
| Gross | What the scale reads now |
| Net | The refrigerant inside: gross minus tare |

A cylinder stamped with a tare of 16.50 lb that reads 25.00 lb on the scale holds 8.50 lb of refrigerant.

## What to record for each cylinder

- **Cylinder ID**, matching the tag on the cylinder
- **Refrigerant** type
- **Tare weight**
- **Net contents** when you start tracking it
- **Status**, such as in use, full, empty or retired

Then, for every job that touches the cylinder, record the date, appliance, pounds into it and pounds out of it.

## Keeping a running net weight

**Net now = starting net + pounds recovered into it − pounds added from it**

| Event | Change | Net in cylinder |
|---|---|---|
| Start, empty cylinder | | 0.00 lb |
| Recovered on job 1 | +6.25 lb | 6.25 lb |
| Recovered on job 2 | +4.50 lb | 10.75 lb |
| Charged back on job 3 | −2.00 lb | 8.75 lb |

A negative running total means something is missing or wrong: a recovery that was never logged, a wrong cylinder ID or a wrong starting weight.

## Reconcile with the scale

Weigh the cylinder regularly, and always before you send it out. Subtract the tare and compare with the running net.

In the example, the log says 8.75 lb. If the scale reads 25.00 lb on a 16.50 lb tare, the real content is 8.50 lb. Small gaps can come from hose losses or scale accuracy. Larger ones are worth tracing before you forget the jobs involved. Note the date and reading when you correct the figure.

## Do not mix refrigerants

Recover each refrigerant into a cylinder used for that refrigerant only. Mixed gas can be refused by a reclaimer or cost more to process. Label cylinders clearly and check the ID and refrigerant before you connect.

## Fill limits and cylinder condition

A running net weight is a bookkeeping figure, not a safety check. A recovery cylinder must not be overfilled. The safe maximum depends on the cylinder's water capacity and the refrigerant's density. Follow AHRI Guideline K, the cylinder maker's instructions and US Department of Transportation requirements, including requalification dates. Always weigh while you fill.

## Link the inventory to your job log

Writing the cylinder ID on every job is what connects the two records. It lets you trace a cylinder's contents back to each appliance. For the other fields worth capturing, see [the refrigerant recovery log](../refrigerant-recovery-log/). Pounds charged from a cylinder into an appliance also feed its [leak rate](../refrigerant-leak-rate-calculator/).

Records of refrigerant sent for reclamation or destruction are a separate matter. For appliance disposal jobs, 40 CFR 82.156(a)(3) calls for the quantity, recipient and date, kept for 3 years.

## Cylinder inventory in Refrigerant Recovery Log

Refrigerant Recovery Log is an Android app that keeps the cylinder list next to your job log:

- Add each cylinder once with its ID, refrigerant, tare and current net contents
- Each job you log updates the cylinder's net weight
- After weighing, use Reweigh to set the net weight to what the scale shows
- A warning appears if the cylinder on a job holds a different refrigerant
- Set a status of in use, full, empty or retired

Weights are in pounds. The app does not calculate fill limits, track requalification dates or record shipments to a reclaimer, so handle those separately.
