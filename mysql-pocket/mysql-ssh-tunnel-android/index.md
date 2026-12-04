# MySQL SSH Tunnel on Android: Setup Guide

> Connect to a MySQL or MariaDB server through an SSH tunnel from an Android phone: host fields, keys, jump hosts, TLS and the errors you may see.

- Web: https://apps.schimpf.es/mysql-pocket/mysql-ssh-tunnel-android/
- App: MySQL Pocket: MySQL Client, https://apps.schimpf.es/mysql-pocket/index.md
A MySQL SSH tunnel lets you reach a database that is closed to the internet. Your phone logs in to an SSH server, and that server opens the connection to MySQL for you. This guide shows how to set up an SSH tunnel MySQL client connection on Android with MySQL Pocket, which fields mean what, and how to fix the usual errors. It works the same for a MariaDB client connection.

## How the tunnel works

1. The app opens an SSH connection to your SSH host (port 22 unless you change it).
2. The app opens a local port on the phone itself, bound to 127.0.0.1 only, with a number chosen by Android.
3. SSH forwards that local port to the database host and port you entered.
4. The MySQL login runs through the forwarded port.

Nothing outside the phone can use that local port, because it listens on the loopback address only. The database port (3306 by default) never has to be open to the internet. Only the SSH port does.

## What you need

- An SSH server you can reach from the phone, with a user that may forward ports.
- The address of the MySQL or MariaDB server as the SSH server sees it.
- A MySQL user and password.
- An SSH password, or a private key in OpenSSH or PEM format (ed25519 or RSA, with or without a passphrase).

The SSH server and the database can be the same machine. In that case the database host is usually `127.0.0.1`.

## Fill in the connection

Open the connection editor, tap **New connection** and fill the sections in this order.

### Server

| Field | What to enter |
|---|---|
| Name | Any label, for example "Shop DB" |
| Engine | MySQL or MariaDB |
| Host | The database address from the SSH server's point of view, such as `127.0.0.1` or `10.0.0.5` |
| Port | 3306 unless your server uses another port |
| User, Password | Your database login |
| Default database | Optional. Leave it empty to pick a database after connecting |

The most common mistake is typing the public address of the SSH server here. If the database runs on the SSH server itself, use `127.0.0.1`. If it runs on another machine in the private network, use that machine's private address.

The editor rejects a host with a URL, a path or spaces, and a host with the port after it (`db.example.com:3306`). Put the port in the Port field.

### SSH tunnel

1. Turn on **Use SSH tunnel**.
2. Enter the SSH host, the SSH port (22 by default) and the SSH user.
3. Choose **Password** or **Private key**.
4. For a key, paste the key text into the private key field. Add the passphrase if the key has one.

The app stores the SSH password, key and passphrase in the Android Keystore. After you save, the fields show "Stored" and stay empty. Leave them empty when you edit the connection to keep the stored values.

### Jump hosts

If the SSH server is only reachable through another server, tap **Add jump host**. Each jump host has its own address, port, user and password or key. The app connects to the jump hosts in the order shown, then to the SSH host, and the editor prints the chain, for example `bastion → app-gateway → SSH host`. A jump host must allow forwarding.

### Security

The security section offers **Off**, **TLS 1.3** and **TLS 1.2+**. A new connection starts on TLS 1.2+. When the whole path runs inside an SSH tunnel, you can switch TLS off, because SSH already encrypts the traffic. The editor warns that without TLS, data travels in clear text unless an SSH tunnel carries it.

## Test and save

Tap **Test**. A working setup shows "Connected" with the engine and server version. If something is wrong, the message names the cause and the fix. Tap **Save** when the test passes. A failed save keeps what you typed and says whether the Keystore or the storage failed.

## Host key warnings

The first time the app connects to an SSH server, it stores the server's key fingerprint (SHA-256). On later connections it compares the key with the stored one. If the key differs, the app stops with "SSH host key changed" and shows the new fingerprint. Trust the new key only if you know the server was reinstalled or its keys were replaced.

## Errors and fixes

| Message | Cause | Fix |
|---|---|---|
| SSH login failed | The SSH server rejected the user, password, key or passphrase | Check all four. A wrong passphrase gives the same message |
| Jump host unreachable | A server earlier in the chain did not answer | Check its address and that it allows forwarding |
| Connection refused | Nothing listens on the host and port you entered, as seen from the SSH server | Check the database host field and the port, and that MySQL is running |
| Connection timed out | A firewall drops the traffic | Open the SSH port to your phone's network |
| Host not allowed | MySQL does not accept your user from the address the connection comes from | Create the user for `'%'` or for the SSH server's address |
| Login failed | Wrong database user or password | Check both |

For "Host not allowed", the database sees the SSH server's address as the source of the connection. A user created as `'app'@'10.0.0.5'` works when 10.0.0.5 is the SSH server. MySQL reports this as error 1130, and a wrong password as error 1045 (MySQL 8.4 Reference Manual, "Error Messages Reference").

## Use the tunnel for widgets

Home screen widgets and background refresh use the same connection settings, so a widget on a database behind a tunnel works. The app opens the tunnel when a refresh needs it. The app reads the SSH credentials from the Keystore without a prompt, even when the connection has a biometric lock.

MySQL Pocket includes the SSH tunnel in the base version, together with 2 connections, 1 widget and 3 reports.
