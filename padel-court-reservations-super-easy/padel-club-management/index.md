# Padel club management: slots, prices and occupancy

> Work out how many padel slots a court has per day, set peak prices, and calculate occupancy and estimated revenue with worked examples.

- Web: https://werkalio.com/padel-court-reservations-super-easy/padel-club-management/
- App: Padel Court Booking Super Easy, https://werkalio.com/padel-court-reservations-super-easy/index.md
Much of padel club management comes down to how many slots you can sell, what each one costs and how many get booked. You can work them out on paper. The examples below use the same rules as Padel Court Reservations Super Easy.

## Slots per court per day

Slots run back to back from opening time. Only whole slots count.

slots = opening minutes ÷ slot length, rounded down

| Opening hours | 60 minute slots | 90 minute slots |
|---|---|---|
| 08:00 to 23:00 | 15 | 10 |
| 08:00 to 22:00 | 14 | 9 (30 minutes unused) |
| 09:00 to 22:00 | 13 | 8 (60 minutes unused) |
| 10:00 to 22:00 | 12 | 8 |

Check the unused minutes before you fix your hours. With 90 minute slots from 09:00 to 22:00, the last slot ends at 21:00. Opening at 08:30 or closing at 22:30 gives each court a ninth slot.

## Peak and off-peak prices

A price band has days, a start time, an end time and a price. A slot takes its price from the time it starts. When two bands cover the same slot, the narrower one wins, so a "Monday to Friday from 18:00" band overrides an "every day, all day" band.

Take a court open 08:00 to 23:00 with 90 minute slots, 16 € as the base price and 24 € on weekdays from 18:00. The slots start at 08:00, 09:30, 11:00, 12:30, 14:00, 15:30, 17:00, 18:30, 20:00 and 21:30.

- The 17:00 slot costs 16 €, although it runs until 18:30, because it starts before 18:00.
- Three slots (18:30, 20:00, 21:30) cost 24 €.
- A fully booked weekday is 7 × 16 € + 3 × 24 € = 184 € per court.
- A fully booked Saturday or Sunday is 10 × 16 € = 160 € per court.

If you want the 17:00 game at the peak price, start the band at 17:00.

## Occupancy

occupancy = booked minutes ÷ bookable minutes of your active courts

Four courts with ten 90 minute slots each have 40 slots, or 3,600 bookable minutes a day. If 26 slots are booked, that is 2,340 minutes, and 2,340 ÷ 3,600 = 65%.

Unused minutes at the end of the day are left out of the bookable total, so a fully booked court shows 100%. A court you have switched off does not count. A web booking that a player is still confirming counts as booked until its 10 minute hold runs out.

## Estimated revenue

estimated revenue = sum of the listed prices of confirmed bookings

This is an estimate. The app takes no payments, so it does not know who paid, who got a discount or who did not show up. For your accounts, use your till or bank records.

## What the app shows

The home screen has the next booking, today's games, occupancy and estimated revenue. The statistics screen adds figures for a period, including cancellations, the busiest hours and how many bookings came from the web page or were entered by you.

Use the busiest hours to decide where to put the peak band. If the hours from 18:00 fill up and mornings stay open, a lower morning band is one thing to try. Compare the same weekdays before and after the change.

## Weekly bookings

Regular groups and lessons can be entered as a weekly series of 4, 8 or 12 weeks. Before you save, the app lists each date as available, clashing with another booking or block, or outside opening hours. You can skip single dates. Only the available dates are booked.

## Exports and backup

You can export bookings and players to CSV for a spreadsheet, or to PDF. The bookings file has date, start, end, court, name, email, phone, status, source, price and notes. CSV files can be imported again, and a full backup can be restored.

Related pages are [how online padel court booking works](../padel-court-booking-system/) and [rules for padel court reservations](../padel-court-reservation-rules/).
