# IC-7760 Network Setup — Remote Access via RS-BA1 and RC Head

## Overview

This document describes the network topology, IP addressing, port assignments, and NAT
configuration for operating the IC-7760 RF Deck remotely — via RS-BA1 software or via
the RC head — both on the local LAN and over the internet.

The goal is a stable configuration for all four combinations, with as few changes on
the RC or Deck as possible when the operator moves:

- RS-BA1 on LAN
- RS-BA1 over internet
- RC head on LAN
- RC head over internet

Current firmware: **v1.14**

> `rig.example.net` and `<public-ip>` stand for the real name and address. This
> repository is public: keep those, MAC addresses and captures out of it.

**Short version**

- Remote access should go through a VPN to the home network. Do not forward the rig's
  ports from the internet; remove such rules if the router still has them.
- RS-BA1 connects to **192.168.1.15** (IP Address (LAN)), at home and over the VPN.
- The RC head uses mode 00 at home and mode 06 or 07 over the VPN. This one setting
  does change; the four combinations cannot all be had without it.

---

## IC-7760 IP Address Model

The IC-7760 uses three distinct IP addresses when connected via LAN. All three are active
when using any network-based connection route (same segment, different segment, or
internet). Only the control cable connection bypasses this model entirely.

| Address label           | Used for                                            |
|-------------------------|-----------------------------------------------------|
| IP Address (LAN)        | RS-BA1 connection; NTP; network reachability        |
| IP Address (Controller) | Controller-side address for RC head ↔ deck signalling|
| IP Address (RF Deck)    | Deck-side address; used by the RC head, not by RS-BA1|

When the RC head is connected via console cable to the deck (current setup), IP Address
(LAN) and IP Address (Controller) belong to the RC head, and IP Address (RF Deck)
belongs to the deck. All three must be reachable for a full network connection.

---

## Physical Topology

```
Internet (<public-ip> / rig.example.net)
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
| IP Address (RF Deck)    | 192.168.1.17  | RF deck; static; used by the RC head     |
| Router / gateway        | 192.168.1.7   | Public IP: <public-ip> / rig.example.net     |
| Subnet mask             | /24           | 255.255.255.0                            |
| Primary DNS             | 8.8.4.4       |                                          |
| Secondary DNS           | 1.1.1.1       |                                          |

> **Observed bridging behaviour:** When the deck's LAN cable is disconnected, ICMP
> to 192.168.1.15 stops. This is consistent with the firmware model: all three IP
> addresses are carried through the single [LAN] port on the deck. The RC head does
> not have an independent LAN port in this wiring.

> **RS-BA1 note:** RS-BA1 connects to **IP Address (LAN)** — 192.168.1.15 — not to
> the RF Deck address. This is explicitly stated in the v1.10 firmware documentation,
> and Icom's RS-BA1 manual says the same: for the IC-7760, enter IP Address (LAN).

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

### RS-BA1 ports (target: IP Address (LAN) = 192.168.1.15)

| Protocol | Port  | Factory default | Purpose       |
|----------|-------|-----------------|---------------|
| UDP      | 50011 | 50001           | Control       |
| UDP      | 50012 | 50002           | Serial (CI-V) |
| UDP      | 50013 | 50003           | Audio         |

RS-BA1 uses only these three. Ports 50101-50105 are between the RC head and the deck.

---

## Remote Access

### Recommended: VPN

Set up a VPN (WireGuard, for example) on the router or on a host at home, and forward
only the VPN's own port. Then:

- **RS-BA1** connects to `192.168.1.15`, control port 50011. The address is the same at
  home and over the VPN, so its profile never changes and hairpin NAT is not needed.
- **RC head** uses mode 07 (Internet, L3 VPN, different segment), or mode 06 with a VPN
  that extends the home segment (L2). WireGuard is an L3 VPN.
- The VPN must route 192.168.1.0/24. That fails when the network at the other end uses
  192.168.1.0/24 too, which is common: use a less common subnet on that side.
- Limit VPN clients to the rig's addresses and ports when others use the VPN as well.

### Why not forward the ports

Ports 50011-50013 lead to a login that only a user name and password protect, and
whoever gets in can key the transmitter. For the RC ports (50101-50105) it is not known
here how well the rig checks who connects.

### If forwarding cannot be avoided

- Allow only known source addresses, or keep the rules off until they are needed.
- Use a long, unique password in the rig.
- Forward single ports, never the whole address (no static 1:1 NAT to the rig).

Forwards on the **router where the deck is**:

| Protocol | Ext. Port     | Internal IP  | For                        |
|----------|---------------|--------------|----------------------------|
| UDP      | 50011 - 50013 | 192.168.1.15 | RS-BA1                     |
| TCP+UDP  | 50101         | 192.168.1.17 | RC head at another location|
| TCP      | 50102         | 192.168.1.17 | RC head at another location|
| UDP      | 50103 - 50105 | 192.168.1.17 | RC head at another location|

Forwards on the **router where the RC head is**, only in mode 04 (both sides):

| Protocol | Ext. Port | Internal IP                  |
|----------|-----------|------------------------------|
| TCP+UDP  | 50101     | RC head, IP Address (LAN)    |
| TCP      | 50102     | RC head, IP Address (LAN)    |
| UDP      | 50103     | RC head, IP Address (Controller) |
| UDP      | 50104     | RC head, IP Address (Controller) |
| UDP      | 50105     | RC head, IP Address (LAN)    |

> These two tables never belong on the same router. They use the same external ports,
> and a router can send a port to one internal address only. With the RC head at home
> next to the deck, neither set of RC forwards is needed.

### Hairpin NAT

Only useful with forwarded ports: a client at home can then use `rig.example.net` and
reach the forwarded address. It does not change what each port leads to, and it does
not remove the need to switch the RC head's Connection Route.

---

## RS-BA1 Configuration

| Setting      | Value                                                        |
|--------------|--------------------------------------------------------------|
| Address      | `192.168.1.15`, at home and over the VPN                     |
| Control port | 50011                                                        |
| Serial port  | 50012                                                        |
| Audio port   | 50013                                                        |

Only with forwarded ports, and from outside, the address is `rig.example.net`.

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
| Connection Destination      | not used in mode 00     | SET > Network > Port Forwarding Settings|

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
(DHCP = OFF): RS-BA1 connects to .15.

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

> A capture holds the login, CI-V commands and audio of the session. Delete it after
> use, share only what is needed, and never commit it (`.gitignore` covers `*.pcap`).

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
| 04   | Internet — both sides port forward         | Without VPN only |
| 05   | Internet — controller port forward         | —                |
| 06   | Internet — L2 VPN, same segment            | Remote, L2 VPN   |
| 07   | Internet — L3 VPN, different segment       | Remote, L3 VPN   |
| 08   | Internet — static IP address               | —                |

Mode 00 is for the RC head at home. It does not work from elsewhere: change the mode
before leaving, and restart, because the setting takes effect only then.

**To check on the rig**

- Does `192.168.1.15` answer RS-BA1 while the RC head is off or away? That address
  belongs to the RC head. If not, RS-BA1 needs the RC head at home and switched on.
- Do modes 06 and 07 work with the VPN in use? Not tried here yet.

---

## Firmware Version History (relevant changes)

| Version | Change                                                                      |
|---------|-----------------------------------------------------------------------------|
| v1.10   | Added internet and wireless LAN connection routes; 9 connection modes; port forwarding settings in menu; RF deck All reset procedure; pairing info survives controller All reset |
| v1.12   | Audio Buffer renamed; Audio Retransmission added; Network Activity (RTT + loss) replaces Round Trip Time; bandwidth requirements reduced (2/4 Mbps); no restart needed after Audio Buffer change |
| v1.14   | Network Name character set restricted to A–Z, 0–9, hyphen, underscore      |
