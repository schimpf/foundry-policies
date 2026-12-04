# MySQL Pocket: MySQL Client

> MySQL client and MySQL widget with SSH tunnel to check data on your phone

- Android app, Gerrit Schimpf
- Web: https://apps.schimpf.es/mysql-pocket/
- Coming soon to Google Play
- Privacy policy: https://apps.schimpf.es/mysql-pocket/privacy/
- Tools
- Contact: apps@schimpf.es
- DE: https://apps.schimpf.es/mysql-pocket/de/index.md
- ES: https://apps.schimpf.es/mysql-pocket/es/index.md

## About

MySQL Pocket is a MySQL client for Android phones, tablets and foldables. It also works as a MariaDB client, so you can read a table, run a query or check a number without opening a laptop.

## Features

### Connect to your server

- Direct connection or MySQL SSH tunnel, chosen per connection
- SSH tunnel login with a password, or an ed25519 or RSA key with passphrase, plus jump hosts
- TLS 1.2 and 1.3, with certificate pinning for servers that use a self-signed certificate. A failed test shows the certificate fingerprint and a "Trust this certificate" button
- Error messages name the cause and the fix, for example "Host not allowed" or "SSH host key changed"
- The same editor, schema browser and widgets work as a MariaDB client. Passwords and keys are encrypted with the Android Keystore

### Mysql query editor and schema browser

- MySQL query editor with syntax highlighting and a key row for quotes, brackets and semicolons
- Results grid with column types, NULL marks and a sheet for the full row
- Pick a database, then browse its tables, views, procedures and functions, 100 rows at a time
- Saved queries, a history of the last 200 runs and export of a result as CSV
- Read-only mode per connection, and a confirmation before UPDATE or DELETE without WHERE

### Mysql dashboard

- Build a MySQL dashboard from your saved queries
- Each chart is a number, table, line, bar or pie chart
- Parameters such as a date range or a country change every chart at once
- Charts have a text summary for screen readers and a table view

### Mysql widget for the home screen

- A MySQL home screen widget shows a number, a small table or a sparkline from a saved query
- You choose the query, the display type and the refresh interval (15 minutes or more), and you can limit refreshes to Wi-Fi
- If a refresh fails, the widget keeps its last value and marks it as stale
- The widget also works for servers behind a MySQL SSH tunnel
- Threshold alerts send a notification when a widget value crosses a limit you set (Pro)

### Phones, tablets and foldables

- Phone layout first, with two panes on tablets and unfolded foldables
- Light and dark theme follow your system setting
- Screen reader labels and large touch targets

### Your data stays on your device

- This MySQL client for Android has no account and no backend
- Optional biometric lock for the app and for single connections
- Widgets and background refresh read credentials without a prompt, so widget values stay visible on the home screen while the app is locked
- Encrypted export and import of connections and dashboards with a passphrase you choose
- Android backup is turned off for the app

### Base version and pro

- The base version includes 2 connections, 1 widget, 3 reports, the full query editor, SSH tunnel, TLS and export
- Pro is an in-app purchase in Google Play
- Pro removes the limits on connections, widgets and reports and adds threshold alerts

## Screenshots

- [connections-list](https://apps.schimpf.es/mysql-pocket/screen-1.png)
- [ssh-tunnel](https://apps.schimpf.es/mysql-pocket/screen-2.png)
- [tls-readonly](https://apps.schimpf.es/mysql-pocket/screen-3.png)
- [settings](https://apps.schimpf.es/mysql-pocket/screen-4.png)

## Guides

- [MySQL Widget for the Android Home Screen](https://apps.schimpf.es/mysql-pocket/mysql-home-screen-widget-android/index.md): Show a MySQL query result on your Android home screen as a number, small table or sparkline. Setup steps, refresh limits and threshold alerts.
- [MySQL SSH Tunnel on Android: Setup Guide](https://apps.schimpf.es/mysql-pocket/mysql-ssh-tunnel-android/index.md): Connect to a MySQL or MariaDB server through an SSH tunnel from an Android phone: host fields, keys, jump hosts, TLS and the errors you may see.

## Questions and answers

### Which databases does the MySQL client support?

MySQL and MariaDB, connected directly or through an SSH tunnel with TLS 1.2 or 1.3. Postgres, SQL Server and SQLite are not supported.

### Where are my data and passwords stored?

On your device only. The app has no account and no backend, and passwords and SSH keys are encrypted with the Android Keystore. Android backup is turned off for the app.

### Can I change data or the schema from my phone?

The query editor runs any statement you write, and a read-only mode per connection blocks writes. The app asks for confirmation before UPDATE or DELETE without WHERE. It does not offer schema editing, only browsing tables, views, procedures and functions.

### What needs a purchase?

The base version includes 2 connections, 1 widget, 3 reports, the full query editor, SSH tunnel, TLS and export. Pro is a one-time in-app purchase in Google Play that removes these limits and adds threshold alerts.

### Which Android versions does it run on?

Android 10 (API 29) and newer, on phones, tablets and foldables.

### How often does a home screen widget refresh?

Every 15 minutes at the shortest, or every 30 minutes, 1 hour or 6 hours. Widgets only run SELECT queries, and a failed refresh keeps the last value marked as stale.
