# Hours Until My Alarm Rings Calculator

> Find out how many hours you sleep before the next alarm rings, with repeat days and skip next. Useful for heavy sleepers who set several alarms.

- Web: https://apps.schimpf.es/alarm-clock/hours-until-alarm-rings-calculator/
- App: Alarm Clock for Heavy Sleepers, https://apps.schimpf.es/alarm-clock/index.md
Set the time you go to sleep, the alarm time and the repeat days. The calculator shows the wait until the alarm that rings next, so you can see how much sleep you get before an alarm for heavy sleepers goes off.

## How the answer is worked out

Alarm Clock looks for the first ring strictly after the current moment:

1. Start with today and check each day, up to 14 days ahead.
2. Skip any day that is not in the repeat days. With no repeat days, the alarm rings once, on the first day its time is still ahead.
3. Skip a ring whose time is not after now. An alarm set for 06:30 at exactly 06:30 rings the next day.
4. If Skip next is on for a repeating alarm, jump over the first ring that remains.

The wait is the time between those two moments.

## Worked example

Sunday 23:00 to sleep, alarm 06:30, repeat Monday to Friday:

1. Sunday 06:30 has passed and Sunday is not a repeat day.
2. Monday 06:30 is the next ring.
3. The wait is 7 h 30 min (450 minutes).

With Skip next switched on, Monday is jumped over and the alarm rings Tuesday at 06:30, which is 31 h 30 min away.

## What the calculator leaves out

- Daylight saving changes. The app handles a clock change in March or October on its own: in a gap the time moves forward by the gap, and in an overlap the earlier time wins. This page counts plain clock minutes.
- Time zone changes. The app plans its alarms again after a time or time zone change and after a reboot.
- Falling asleep. The result is the wait from the time you enter, not the hours you actually sleep.

Alarm Clock uses the system alarm clock call, so the alarm rings on the exact minute and shows in the next-alarm banner and the home-screen widget with a countdown. It also offers a math alarm clock and QR code alarm clock mission for the moment it rings.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/hours-until-alarm-rings-calculator/
