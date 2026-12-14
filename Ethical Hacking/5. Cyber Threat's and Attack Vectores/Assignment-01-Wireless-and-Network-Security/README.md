# Assignment 01: Wireless and Network Security

This assignment looks at four ways a wireless network can be attacked, and what a small company can do about each one. The practical part was smaller than the title suggests. The Kali VM didn't have a wireless adapter, so none of the wireless attacks could be run. What I did instead was check the network setup, and capture DNS and TLS traffic in Wireshark.

I've kept those two parts separate, so it's clear which claims have evidence behind them.

## Part 1: What was observed (practical)

| Check | Command | Result |
|---|---|---|
| Wireless hardware | `iw dev`, `nmcli dev wifi list` | Nothing listed |
| Wi-Fi status | `nmcli general status` | `WIFI-HW` shows **missing** |
| Interfaces | `ip -br link`, `ip addr` | `lo`, `eth0` (192.168.40.128), `eth1` (192.168.53.130) |
| Default route | `ip route` | Default via `192.168.53.2` on `eth1` |
| Reachability | `ping -c 4 192.168.53.2` | 4 packets sent, 4 received, 0% loss |
| DNS traffic | Wireshark, filter `dns` | Standard queries and responses |
| TLS traffic | Wireshark, filter `tls` | Client Hello messages, with server names visible |
| Listening sockets | `ss -tuln` | None |

### The missing wireless hardware

The VM reported no wireless device. `iw dev` listed nothing, and `nmcli general status` showed `WIFI-HW` as missing. That's why the attacks couldn't be run here. It's also a useful first check on any system: if the hardware isn't there, the attack surface is different.

![Wireless hardware and interfaces](./screenshots/01-wireless-hardware-and-interfaces.png)
![Interface list](./screenshots/03-wifi-list-and-addresses.png)
![Wi-Fi status and routes](./screenshots/04-wifi-status-and-routes.png)

The MAC addresses of both adapters are covered in the screenshots.

### DNS in Wireshark

Filtering on `dns` showed the queries the VM sends when it's online, mostly to Mozilla and Google services, and the answers that came back.

![DNS capture](./screenshots/05-dns-capture-wireshark.png)

DNS is one of the first things an attacker on the same network can see. The queries are not encrypted by default, so anyone who can see the traffic can see which sites are being looked up.

### TLS in Wireshark

Filtering on `tls` showed the handshakes and encrypted application data.

![TLS capture](./screenshots/06-tls-capture-wireshark.png)

The Client Hello messages show the server name in plain text, in a field called SNI. An observer on the network can't read the page content, but can see which site is being contacted. That's a useful limit to keep in mind when thinking about what encryption protects.

### Listening sockets

`ss -tuln` returned only its column headings. No TCP or UDP socket was listening on the VM at the time.

![Listening sockets](./screenshots/07-listening-sockets-ss.png)

The report says this command "listed listening TCP and UDP sockets". That's not what the output shows. The correct observation is that none were found.

### Gateway ping

A ping to the default gateway (`192.168.53.2`) succeeded with no packet loss. The report doesn't mention it, but it's a good quick check that the route works.

![Gateway ping](./screenshots/08-gateway-ping.png)

## Part 2: The four wireless attacks (explained, not run)

| Attack | How it works | Prevention |
|---|---|---|
| Evil twin | A fake access point copies the company's network name, and devices connect to it | WPA3 or WPA2-AES, 802.1X enterprise login where practical, certificate validation, staff trained to check the network name |
| Deauthentication | Forged management frames disconnect devices, often to push them onto a rogue access point | Protected Management Frames (802.11w) where supported, firmware updates, monitoring for repeated disconnections |
| Wi-Fi password | Guessing a weak passphrase, or tricking a user into giving it away | Long unique passphrase, WPA3 or WPA2-AES, WEP disabled, default admin credentials changed, individual enterprise accounts |
| Man-in-the-middle | Sitting between a user and a service, through a rogue access point or unencrypted traffic | HTTPS/TLS everywhere, not ignoring certificate warnings, a VPN on untrusted networks, watching for unexpected DNS or gateway changes |

Each attack hits a different part of the CIA triad. Evil twin and man-in-the-middle threaten confidentiality and integrity. Deauthentication threatens availability. The wireless password attack threatens confidentiality, because it gives access to everything on the network.

The practical captures tie into the MITM row. The DNS and TLS traffic above is exactly what an on-path observer would see, which is why encryption and certificate checks matter.

## Corrections to the report

- **Step 1 screenshot doesn't match the command.** The report names `nmcli general status` for Step 1. The first screenshot shows `iw dev`, `ip -br link` and `wireshark --version`. `nmcli general status` appears in the routing screenshot instead.
- **Step 2 command.** The report says `ip addr show`, but the screenshot runs `ip addr`. The output is the same.
- **Step 3 command isn't shown.** The report says `cat /etc/resolv.conf` was run to show DNS resolvers. No screenshot shows it, so the DNS resolver claim has no evidence.
- **Step 6 overstates the result.** The report says `ss -tuln` listed listening sockets. It listed none.
- **The wireless list is missing from the report.** `nmcli dev wifi list` ran, with empty output. That's the strongest evidence for the missing hardware, and the report should cite it.

## Ethical notes

- Wireless attacks on networks you don't own or have written permission to test are illegal in most places. Even a fake access point or a deauth test on someone else's network can cause real disruption.
- Capture only traffic on networks you're allowed to monitor. The captures here are from the VM's own interface.
- DNS and TLS captures can include the names of sites people visit. Don't publish captures that show anyone else's traffic.

## What I took from this

- A system's hardware decides which attacks are even possible. Checking that first saves time.
- Encryption protects content, not everything. DNS queries and TLS server names still show what someone is connecting to.
- Prevention for wireless attacks is mostly configuration: the right encryption, the right authentication, and watching for changes.
- An observation has to match what the output shows. "Listed sockets" was wrong, and the empty output is the real finding.

## Files in this folder

| File | What it is |
|---|---|
| `README.md` | This write-up |
| `screenshots/` | Interface, Wi-Fi, route, DNS, TLS, socket and ping captures. MAC addresses are redacted, and the packet details pane is cropped out of the TLS capture. |
