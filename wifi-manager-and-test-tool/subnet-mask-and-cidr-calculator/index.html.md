# Subnet Mask and CIDR Calculator for Home Networks

> Enter an IPv4 address and prefix to get the mask, usable hosts and the address block a LAN scan covers. Works for /16 to /30 networks.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/subnet-mask-and-cidr-calculator/
- App: WiFi Scanner & Network Tools, https://apps.schimpf.es/wifi-manager-and-test-tool/index.md
## How the answer is worked out

The prefix is the number of fixed bits in the address. A /24 fixes 24 bits and leaves 8 for hosts, so the block holds 2^8 = 256 addresses. Two are reserved: the network address (first) and the broadcast address (last). That leaves 254 usable host addresses.

The mask comes from the prefix. A /24 is 255.255.255.0. A /22 is 255.255.252.0. The network address is the IP with the host bits set to zero.

The app scans IPv4 networks from /16 to /30. A prefix outside that range is refused. A network bigger than a /20 (4,094 hosts) is not scanned in full. The app scans the /20 block that contains the phone's address, so a scan stays under a minute.

The calculator applies the same rules. It also tells you whether the address is in a private range: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, loopback or link-local 169.254.0.0/16 (RFC 1918 and RFC 3927).

## Worked example

Your phone has 10.0.20.5 on a /16 network (255.255.0.0).

- A /16 holds 65,536 addresses, so 65,534 are usable.
- That is bigger than a /20, so the scan prefix becomes /20.
- Mask of /20: 255.255.240.0. The third octet 20 is masked to 16 (20 AND 240), so the block is 10.0.16.0/20.
- The scan covers 4,094 hosts, from 10.0.16.1 to 10.0.31.254.

A device at 10.0.40.9 on the same /16 sits outside that block and does not show up.

## What the calculator leaves out

- It does not look at your network. The app finds out which devices answer, using a ping sweep, then reads names from mDNS, SSDP and NetBIOS and looks up the vendor in a bundled list.
- Home networks are almost always a /24, so the block rule rarely matters at home.
- IPv6 and prefixes outside /16 to /30 are not covered by the app or by this page.
- It does not show which addresses are in use. The device list in the app does, with labels and trusted or suspicious marks.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/subnet-mask-and-cidr-calculator/
