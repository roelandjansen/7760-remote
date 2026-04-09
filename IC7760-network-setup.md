# IC-7760 Network Setup — Remote Access via RS-BA1 and RC Head

## Overview

This document describes the network topology, IP addressing, port assignments, and NAT
configuration for operating the IC-7760 RF Deck remotely — via RS-BA1 software or via
the RC head — both on the local LAN and over the internet.

The goal is a single, stable configuration that works in all four combinations without
changing settings on the RC or Deck depending on where the operator is located:

- RS-BA1 on LAN
- RS-BA1 over internet
- RC head on LAN
- RC head over internet

Current firmware: **v1.14**

---

## IC-7760 IP Address Model

The IC-7760 uses three distinct IP addresses when connected via LAN. All three are active
when using any network-based connection route (same segment, different segment, or
internet). Only the control cable connection bypasses this model entirely.

| Address label           | Used for                                            |
|-------------------------|-----------------------------------------------------|
| IP Address (LAN)        | RS-BA1 connection; NTP; network reachability        |
| IP Address (Controller) | Controller-side address for RC head ↔ deck signalling|
| IP Address (RF Deck)    | Deck-side address; target for port forwards         |

When the RC head is connected via console cable to the deck (current setup), IP Address
(LAN) and IP Address (Controller) belong to the RC head, and IP Address (RF Deck)
belongs to the deck. All three must be reachable for a full network connection.

---

## Physical Topology

```
Internet (188.213.94.4 / pa3met.com)
        |
    [ Router ]  (hairpin NAT capable)
        |
    [ Switch-2 / 192.168.1.2 — SG350-10MP ]
        GE1   uplink to/from Switch-3
        GE7   display → laptop
        GE10  uplink from internet (router)
        |
    [ Switch-3 / 192.168.1.11 — SG350-10MP ]
        GE1   uplink to/from Switch-2
        GE7   LAN port — IC-7760 RF Deck [LAN]
        GE2   n/c
        GE6   n/c  (use for SPAN/capture)
```

The RC head is connected to the deck's [CONTROLLER] port via the supplied control cable.
The deck's [LAN] port is the only network connection for both units.

---

## IP Address Assignments

| IC-7760 label           | IP Address    | Notes                                    |
|-------------------------|---------------|------------------------------------------|
| IP Address (LAN)        | 192.168.1.15  | RC head LAN interface; used by RS-BA1    |
| IP Address (Controller) | 192.168.1.16  | RC head controller interface             |
| IP Address (RF Deck)    | 192.168.1.17  | RF deck; static; target for port forwards|
| Router / gateway        | 192.168.1.7   | Public IP: 188.213.94.4 / pa3met.com     |
| Subnet mask             | /24           | 255.255.255.0                            |
| Primary DNS             | 8.8.4.4       |                                          |
| Secondary DNS           | 1.1.1.1       |                                          |

> **Observed bridging behaviour:** When the deck's LAN cable is disconnected, ICMP
> to 192.168.1.15 stops. This is consistent with the firmware model: all three IP
> addresses are carried through the single [LAN] port on the deck. The RC head does
> not have an independent LAN port in this wiring.

> **RS-BA1 note:** RS-BA1 connects to **IP Address (LAN)** — 192.168.1.15 — not to
> the RF Deck address. This is explicitly stated in the v1.10 firmware documentation.

---

## Connection Route

**Active setting:** `LAN (in Same Segment)` — CI-V value 00

The controller and RF deck are on the same /24 subnet. All three IP addresses are used
for the connection. This is the correct mode for this setup.

Menu path: `MENU » SET > Network > Controller Connection (via LAN) > Connection Route`

> **Important:** This setting only takes effect after restarting the transceiver.

---

## Port Assignments

Port numbers for this installation are shifted +10 from factory defaults.

### RF Deck side ports (target: IP Address (RF Deck) = 192.168.1.17)

From firmware Port Information (RF Deck side) screen:

| Protocol  | Port  | Purpose             |
|-----------|-------|---------------------|
| UDP + TCP | 50101 | Deck control/audio  |
| TCP       | 50102 | Deck control        |
| UDP       | 50103 | Deck audio/data     |
| UDP       | 50104 | Deck audio/data     |
| UDP       | 50105 | Deck audio/data     |

### Controller side ports (target: RC head addresses)

From firmware Port Information (Controller side) screen:

| Protocol  | Port  | Destination IP              |
|-----------|-------|-----------------------------|
| UDP + TCP | 50101 | IP Address (LAN) — .15      |
| TCP       | 50102 | IP Address (LAN) — .15      |
| UDP       | 50103 | IP Address (Controller) — .16|
| UDP       | 50104 | IP Address (Controller) — .16|
| UDP       | 50105 | IP Address (LAN) — .15      |

### RS-BA1 CI-V ports (target: IP Address (LAN) = 192.168.1.15)

| Protocol | Port  |
|----------|-------|
| UDP      | 50011 |
| UDP      | 50012 |
| UDP      | 50013 |

---

## Router NAT Configuration

The router uses static NAT (no PAT). Hairpin NAT is supported, so LAN clients can reach
188.213.94.4 / pa3met.com and be redirected to the correct internal address. This allows
RS-BA1 and the RC to be configured once with the public address and work identically
from LAN or internet without reconfiguration.

### Port Forwards — RF Deck side (→ 192.168.1.17)

| Protocol | Ext. Port | Internal IP  | Int. Port |
|----------|-----------|--------------|-----------|
| TCP+UDP  | 50101     | 192.168.1.17 | 50101     |
| TCP      | 50102     | 192.168.1.17 | 50102     |
| UDP      | 50103     | 192.168.1.17 | 50103     |
| UDP      | 50104     | 192.168.1.17 | 50104     |
| UDP      | 50105     | 192.168.1.17 | 50105     |

### Port Forwards — Controller side (→ RC head)

Required when the RC head is used over the internet (mode 04, both sides port FWD).
Not active in the current LAN-same-segment mode, but should be configured in advance.

| Protocol | Ext. Port | Internal IP  | Int. Port | Note                     |
|----------|-----------|--------------|-----------|--------------------------|
| TCP+UDP  | 50101     | 192.168.1.15 | 50101     | → IP Address (LAN)       |
| TCP      | 50102     | 192.168.1.15 | 50102     | → IP Address (LAN)       |
| UDP      | 50103     | 192.168.1.16 | 50103     | → IP Address (Controller)|
| UDP      | 50104     | 192.168.1.16 | 50104     | → IP Address (Controller)|
| UDP      | 50105     | 192.168.1.15 | 50105     | → IP Address (LAN)       |

### Port Forwards — RS-BA1 CI-V (→ 192.168.1.15)

| Protocol | Ext. Port | Internal IP  | Int. Port |
|----------|-----------|--------------|-----------|
| UDP      | 50011     | 192.168.1.15 | 50011     |
| UDP      | 50012     | 192.168.1.15 | 50012     |
| UDP      | 50013     | 192.168.1.15 | 50013     |

### Hairpin NAT

With hairpin NAT active, a LAN client connecting to `pa3met.com` or `188.213.94.4` is
redirected internally to the correct private address. This means:

- RS-BA1 is configured once with `pa3met.com` and works from LAN or internet
- The RC head's Connection Destination (RF Deck WAN Address) is set to `pa3met.com`
  and works from LAN or internet
- No settings change is needed when moving between locations

---

## RS-BA1 Configuration

Set the server address to `pa3met.com` (or `188.213.94.4`) in RS-BA1. RS-BA1 connects
to IP Address (LAN) = 192.168.1.15. With hairpin NAT this resolves correctly from both
inside and outside the LAN.

Port settings in RS-BA1 must match the shifted port numbers: 50011–50013 for CI-V,
50101–50105 for audio/data.

---

## RC Head Configuration Summary

| IC-7760 parameter           | Value                   | Menu path                              |
|-----------------------------|-------------------------|----------------------------------------|
| DHCP                        | OFF                     | SET > Network > DHCP                   |
| IP Address (LAN)            | 192.168.1.15            | SET > Network                          |
| IP Address (Controller)     | 192.168.1.16            | SET > Network                          |
| Subnet mask                 | /24                     | SET > Network                          |
| Default gateway             | 192.168.1.7             | SET > Network                          |
| Connection Route            | LAN (in Same Segment)   | SET > Network > Controller Connection  |
| The Route includes Wireless | OFF                     | SET > Network > Controller Connection  |
| IP Address (RF Deck)        | 192.168.1.17            | SET > Network > RF Deck side Settings  |
| Subnet mask (RF Deck)       | /24                     | SET > Network > RF Deck side Settings  |
| Default gateway (RF Deck)   | 192.168.1.7             | SET > Network > RF Deck side Settings  |
| Connection Destination      | pa3met.com              | SET > Network > Port Forwarding Settings|

> All settings marked with * in the firmware require a transceiver restart to take
> effect. After changing Connection Route or RF Deck side Settings, restart both units.

---

## Initial Setup and Pairing Procedure (from firmware v1.10)

Before the network connection route can be used, the RC head and RF deck must be paired
via the supplied control cable. This is required for first-time setup and after any
RF deck All reset. Without pairing the RC will not connect at all — the deck will not
be detected regardless of connection route or network settings.

1. Connect RC head to RF deck using the supplied control cable ([CONTROLLER] port)
2. Power on the RF deck first, then the RC head
3. Confirm connection — front panel indicator lights blue
4. Open `MENU » SET > Network > Controller Connection (via LAN)`
5. Set Connection Route to `LAN (in Same Segment)`
6. Set IP Address (RF Deck) static address to 192.168.1.17 under RF Deck side Settings
7. Set DHCP to OFF and configure the RC head's own IP addresses
8. Restart the transceiver
9. Confirm network connectivity
10. Adjust Audio Buffer size if audio is intermittent

> Do not power off the RF deck using [I/O] during setup. Do not disconnect the units
> until all settings are saved and the restart is complete.

---

## Audio Buffer Settings (v1.12+)

Menu: `MENU » SET > Network > Controller Connection (via LAN) > Audio Buffer`

No restart is required after changing these settings (changed in v1.12).

| Connection type             | Default  | Note                                    |
|-----------------------------|----------|-----------------------------------------|
| Wired LAN (in Same Segment) | 1.5 ms   | Increase only if audio breaks up on LAN |
| Wired LAN (via Internet)    | 30 ms    | Increase if audio is intermittent       |

Audio Retransmission (default ON) is active for internet connection routes and when
wireless LAN is included. Leave at default.

Network Activity shows packet RTT and loss rate. Check after establishing an internet
connection to verify link quality.

**Bandwidth requirements (v1.12, reduced from v1.10):**

- Controller → RF deck: 2 Mbps or faster
- RF deck → Controller: 4 Mbps or faster (7 Mbps if IF output is enabled)

---

## DHCP and Static Address Notes

The RF deck's static IP address (192.168.1.17) is configured under RF Deck side Settings
in the controller's menu — it is separate from the DHCP server's address pool, and must
not overlap with it. The RC head's own addresses (.15 and .16) should be set statically
(DHCP = OFF) to ensure stable port forward targets.

When "RF deck's static IP address" (CI-V `1A 05 01 71`) is set to ON, the address set
via `1A 05 01 72` is used (RF Deck side Settings path), overriding the main Network
menu address.

---

## SPAN Port Configuration (for tcpdump / packet capture)

To capture traffic to/from the RF Deck, configure a SPAN (mirror) port on Switch-3.
The deck is on GE7; GE6 is unused and available for the capture laptop.

### On the SG350-10MP (Switch-3)

**Via web GUI:**

1. Navigate to **Status and Statistics → SPAN & RSPAN → SPAN**
2. Destination Port: GE6 (connect capture laptop here)
3. Source Port: GE7 (RF Deck uplink)
4. Type: Both (TX and RX)
5. Apply and save

**Via CLI (SSH to 192.168.1.11):**

```
monitor session 1 source interface GigabitEthernet7 both
monitor session 1 destination interface GigabitEthernet6
```

### tcpdump commands

```sh
# All IC-7760 addresses (captures full protocol including RC head side)
tcpdump -i <interface> -n \
    host 192.168.1.15 or host 192.168.1.16 or host 192.168.1.17

# Filtered to IC-7760 ports only
tcpdump -i <interface> -n \
    \( host 192.168.1.15 or host 192.168.1.16 or host 192.168.1.17 \) and \
    \( port 50101 or port 50102 or port 50103 \
       or port 50104 or port 50105 \
       or port 50011 or port 50012 or port 50013 \)

# Write pcap for Wireshark analysis
tcpdump -i <interface> -n -w ic7760-capture.pcap \
    host 192.168.1.15 or host 192.168.1.16 or host 192.168.1.17
```

> Always include .15 and .16 in capture filters. The RC head addresses carry the
> controller side of the protocol, which is essential for diagnosing connection and
> pairing issues.

---

## Connection Mode Reference

CI-V command `1A 05 03 69` (valid after restart):

| CI-V | Mode                                       | This setup       |
|------|--------------------------------------------|------------------|
| 00   | LAN — same segment                         | **Active**       |
| 01   | LAN — different segment                    | N/A              |
| 02   | LAN — controller port forward              | —                |
| 03   | LAN — RF Deck port forward                 | —                |
| 04   | Internet — both sides port forward         | Future internet  |
| 05   | Internet — controller port forward         | —                |
| 06   | Internet — L2 VPN, same segment            | N/A              |
| 07   | Internet — L3 VPN, different segment       | N/A              |
| 08   | Internet — static IP address               | —                |

For internet access using this router (port forwards on both sides, dynamic DNS via
pa3met.com), mode 04 is the correct choice. With hairpin NAT active, mode 00 continues
to work from inside the LAN without any change to the RC or deck settings.

---

## Firmware Version History (relevant changes)

| Version | Change                                                                      |
|---------|-----------------------------------------------------------------------------|
| v1.10   | Added internet and wireless LAN connection routes; 9 connection modes; port forwarding settings in menu; RF deck All reset procedure; pairing info survives controller All reset |
| v1.12   | Audio Buffer renamed; Audio Retransmission added; Network Activity (RTT + loss) replaces Round Trip Time; bandwidth requirements reduced (2/4 Mbps); no restart needed after Audio Buffer change |
| v1.14   | Network Name character set restricted to A–Z, 0–9, hyphen, underscore      |
