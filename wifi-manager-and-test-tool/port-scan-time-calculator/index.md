# Port Scan Time Calculator (How Long Will It Take?)

> Enter a port list or range to get the longest a TCP connect scan can take, and check the list against the 1,024 port limit.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/port-scan-time-calculator/
- App: WiFi Scanner & Network Tools, https://apps.schimpf.es/wifi-manager-and-test-tool/index.md
## How the answer is worked out

A TCP connect scan tries to open a connection to each port. Three things can happen:

- Open: the device accepts the connection.
- Refused: the device answers that nothing listens there. This is fast.
- No answer: a firewall drops the packet and the scan waits for the timeout.

The app checks up to 32 ports at the same time and waits at most 500 ms for each. The slowest case is a host that answers on no port at all. Then the scan runs in rounds of 32 ports, and each round takes 500 ms:

longest time = ceil(ports / 32) x 0.5 seconds

The app accepts at most 1,024 ports per scan. It reads single ports (80), ranges (20-25) and lists (22,80,443) or a mix, from 1 to 65,535. Duplicates count once. A list that is longer than 1,024 ports, a range with the low end above the high end, or a port outside 1 to 65,535 is refused.

## Worked example

You scan ports 1-1024 on a device that drops every packet.

- 1,024 ports / 32 at a time = 32 rounds.
- 32 rounds x 0.5 s = 16 seconds at most.

The Common preset has 24 ports. That is one round, so 0.5 seconds at most. A device that refuses closed ports finishes sooner than either figure.

## What the calculator leaves out

- It does not scan anything. The Tools screen in the app runs the scan and lists the open ports.
- The real time depends on the device. Refused ports answer in milliseconds and a slow phone or a weak WiFi signal adds delay.
- It reports the longest case, so a real scan is usually shorter.
- Scan only your own devices and networks. The app is built for that, and it warns when a target is not a local address.
- See the common network ports list on this site for what each open port means.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/port-scan-time-calculator/
