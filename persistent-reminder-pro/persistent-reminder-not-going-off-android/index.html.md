# Persistent Reminder Not Going Off on Android

> Five checks that decide whether an Android reminder fires on time, and how to fix each one. Covers exact alarms, battery and autostart.

- Web: https://apps.schimpf.es/persistent-reminder-pro/persistent-reminder-not-going-off-android/
- App: Persistent Reminder: Nag App, https://apps.schimpf.es/persistent-reminder-pro/index.md
A persistent reminder only helps if the alert reaches you. On Android, five phone settings decide that. This page lists them in the order the Persistent Reminder app checks them, with the fix for each.

## The five checks

| Check | What it tests | Fix |
|---|---|---|
| Notifications | The app may post notifications | Allow notifications for the app |
| Exact alarms | The app may schedule alarms at exact times | Allow alarms and reminders for the app |
| Battery | The app is exempt from battery optimization | Set battery use to unrestricted or allow background use |
| Autostart | The phone maker lets the app start in the background | Turn on autostart for the app |
| Reminder sound | The normal and loud notification channels are on | Turn both channels on in the app's notification settings |

The Reliability screen in the app shows each check as OK, a problem, or unknown, and counts how many are OK out of 5. Each row has a Fix link that opens the matching system screen.

## 1. Notifications

If notifications are off, nothing can alert you. On Android 13 and later the app asks for permission the first time. If you declined, open the app's notification settings and turn them on.

## 2. Exact alarms

An exact alarm fires at the minute you set. Without that permission Android may delay the alert by several minutes to save power. On Android 12 and later the app asks for the permission at runtime and, when it is missing, falls back to inexact alarms. The Fix link opens the alarm permission screen for the app.

## 3. Battery optimization

When the phone enters deep sleep (Doze), apps that are optimized get their background work paused. Exempting the app lets the nag keep its schedule. The Fix link opens the battery optimization list.

## 4. Autostart on some phones

Some makers stop background apps unless you allow autostart. The app treats the following brands as needing a manual check: Xiaomi, Redmi, Poco, Huawei, Honor, Oppo, Realme, Vivo, OnePlus, Asus, Letv and Meizu.

Android has no way to read this setting, so the Reliability screen shows it as unknown on those phones. Open the Fix link, find the app in the autostart list and turn it on. For brands the app has no direct link for, it opens the app's system details page.

## 5. Reminder sound

The app uses two notification channels, one for normal alerts and one for loud alerts. If you muted either channel in system settings, alerts arrive silent. Both must be on for the escalating loud step to be heard.

## The missed-alert log

When an alert fires late, the app records the reason. The reasons it can name are:

- Device in deep sleep (Doze)
- Battery optimization
- Notification permission missing
- Exact alarm permission denied
- Notification channel off
- Phone restart
- Unknown

Open the log after a late alert and fix the check it points to.

## After a restart

A restart clears scheduled alarms. Persistent Reminder schedules all reminders again when the phone boots, so a restart does not end a nag.

## A test run

1. Open the Reliability screen and fix every row that is not OK.
2. Create a reminder for 2 minutes from now, for example by typing "test in 2 min". See [nag reminder phrases](../nag-reminder-quick-add-phrases/).
3. Lock the phone and wait.
4. Check that the alert arrives on time, then tap Done on the lock screen.

If the alert is late, read the missed-alert log. For how the nagging speeds up while you wait, see the [escalating reminder gap chart](../escalating-reminder-gap-chart/).
