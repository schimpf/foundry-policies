# Ping Test Results Calculator (Is My Ping Good?)

> Paste your ping times to get the minimum, average, maximum and packet loss, and see each reply rated good, fair or poor.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/ping-test-results-calculator/
- App: WiFi Scanner & Network Tools, https://apps.schimpf.es/wifi-manager-and-test-tool/index.md
## How the answer is worked out

Paste the round-trip times of a ping run in milliseconds. Write a lost reply as x. The calculator works out:

- Replies and lost replies, and the loss in percent (lost divided by sent).
- Minimum, average and maximum of the replies that came back.
- A rating for each reply, using the same limits as the latency chart in the app: under 30 ms is good, 30 to under 100 ms is fair, 100 ms and above is poor.

The headline rating uses the average. Lost replies are not counted in the average, so the loss figure matters on its own.

## Worked example

A run of 10 pings: 12, 14, 11, 13, 95, 12, x, 15, 120, 13.

- Sent 10, replies 9, lost 1, so loss is 10 %.
- Minimum 11 ms, maximum 120 ms.
- Average: (12 + 14 + 11 + 13 + 95 + 12 + 15 + 120 + 13) / 9 = 305 / 9 = 33.9 ms.
- Ratings: 7 replies good, 1 fair (95 ms), 1 poor (120 ms).

The average of 33.9 ms is fair, yet most replies were fast. Two spikes and one loss are the real finding, and they point to interference or a busy network.

## What the calculator leaves out

- It does not send pings. The Tools screen in the app does, and draws the replies as a live chart with the average line and a red mark for every lost reply.
- It cannot tell you where the delay comes from. Pinging the router shows the WiFi hop, pinging a public address shows the whole path, and the traceroute tool shows each hop in between.
- The 30 and 100 ms limits are the app's own guide. A video call or an online game may need less than these, and a web page loads fine with more.
- Signal strength and channel crowding often explain spikes. See the WiFi signal strength chart and the WiFi channel chart.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/ping-test-results-calculator/
