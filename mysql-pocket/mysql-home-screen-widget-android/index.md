# MySQL Widget for the Android Home Screen

> Show a MySQL query result on your Android home screen as a number, small table or sparkline. Setup steps, refresh limits and threshold alerts.

- Web: https://apps.schimpf.es/mysql-pocket/mysql-home-screen-widget-android/
- App: MySQL Pocket: MySQL Client, https://apps.schimpf.es/mysql-pocket/index.md
A MySQL widget shows the result of one saved query on your Android home screen, so you can see a count or a total without opening an app. This guide explains how a MySQL home screen widget works in MySQL Pocket, how to set one up, and what limits apply. It also works for MariaDB.

## What a widget shows

A widget runs one saved query against one connection. You choose how it displays the result:

| Display | Shows | Good for |
|---|---|---|
| Number | One big value | Orders today, open tickets, users online |
| Small table | A few rows of label and value | Top products, counts per status |
| Sparkline | The latest value plus a small line | A trend such as signups per day |

For the number display the widget uses the first row of the result. You can name the **value column**. With **Auto**, the widget takes the first numeric column. Add an optional **label** to replace the query name on the widget.

## Write a query that fits a widget

Widgets run `SELECT` statements only. A widget with an `UPDATE`, `DELETE` or `INSERT` query is refused with "Widgets only run SELECT queries." Background refresh never writes to your database.

Good widget queries return few rows. The app keeps at most 50 rows of a result for the widget.

Examples:

- Number: `SELECT COUNT(*) AS orders_today FROM orders WHERE created_at >= CURDATE();`
- Small table: `SELECT status, COUNT(*) AS total FROM orders GROUP BY status;`
- Sparkline: `SELECT DATE(created_at) AS day, COUNT(*) AS signups FROM users GROUP BY DATE(created_at) ORDER BY day;`

## Set up a widget

1. Add a connection and run your query in the Query tab.
2. Tap the bookmark button to save the query.
3. Long-press the Android home screen, open the widget list and choose the MySQL Pocket widget.
4. In the configuration screen, pick the saved query.
5. Choose Number, Small table or Sparkline. The preview shows real data from your server.
6. Pick the value column and, optionally, a label.
7. Choose the refresh interval.
8. Tap **Add widget**.

If the list of saved queries is empty, the screen tells you to save a query first.

## Refresh interval

The app offers 15 minutes, 30 minutes, 1 hour and 6 hours. Android's WorkManager runs the refresh, and its minimum period for repeating work is 15 minutes (Android developer documentation, "Define work requests"). Android may run a refresh later than planned when the battery is low or the phone is idle.

Turn on **Only on Wi-Fi** to skip refreshes on mobile data. The widget then waits for an unmetered network.

## When a refresh fails

If the server is not reachable, the widget keeps the last value and marks it as stale. It shows a short error title such as "Connection timed out". The app does not retry sooner than the refresh interval, to save battery. The widget also reports "The saved query was deleted." when you delete the query it uses.

## Widgets behind an SSH tunnel

A widget uses the same connection as the app, including an SSH tunnel and jump hosts. See [MySQL SSH tunnel on Android](../mysql-ssh-tunnel-android/) for the connection fields.

## Credentials and the app lock

Widgets and background refresh read the database credentials from the Android Keystore without a prompt. A connection with a biometric lock still refreshes its widgets, so the values stay visible while the app is locked. Anyone who can see your home screen can see the widget value, so choose queries accordingly. For widgets on a sensitive database, a read-only user on the server limits what the query can reach.

## Threshold alerts

An alert sends a notification when the widget value crosses a limit you set. Alerts are part of Pro. An alert rule has:

- a column to watch
- an operator: above, at least, below, at most, equals or is not
- a threshold number
- a cooldown, so the same alert does not fire on every refresh

The check runs after each successful refresh, on the first row of the result. A message looks like `Orders today: 120 > 100`. If the value is not a number, no alert fires.

## Limits

| | Base version | Pro |
|---|---|---|
| Widgets | 1 | Unlimited |
| Threshold alerts | No | Yes |

When you reach the limit, the configuration screen shows a banner instead of adding a second widget.
