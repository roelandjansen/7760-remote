# IC-7760 / RC-7760 / RS-BA1
# Unified LAN + Internet Network Design

Author: PA3MET
Version: 1.1

Summary of [IC7760-network-setup.md](IC7760-network-setup.md). Where they differ, that
document is right. `rig.example.net` stands for the real name.

---

# 1. Goal

RC-7760 and RS-BA1 that work on LAN and over the internet, with as few changes as
possible. RS-BA1 needs none when a VPN is used. The RC head needs its Connection Route
changed when it moves.

---

# 2. IP Plan and LAN Topology

- Router (LAN GW): 192.168.1.7
- Switch-2 (SG350-10MP): 192.168.1.2
- Switch-3 (SG350-10MP): 192.168.1.11

- IP Address (LAN), RC-7760: 192.168.1.15, **target for RS-BA1**
- IP Address (Controller), RC-7760: 192.168.1.16
- IP Address (RF Deck): 192.168.1.17, used by the RC head
- Subnet mask: 255.255.255.0
- DNS: 8.8.4.4 / 1.1.1.1

Switch-2:
- GE1 uplink to Switch-3
- GE7 display → laptop
- GE10 uplink to router

Switch-3:
- GE1 uplink to Switch-2
- GE7 RF deck
- GE6 free (SPAN destination)

---

# 3. IC-7760 Architecture Summary

The IC-7760 uses three IP addresses at the same time when connected via LAN or internet:

- IP Address (LAN)
- IP Address (Controller)
- IP Address (RF Deck)

All three are used for network-based controller ↔ RF deck communication.

---

# 4. Ports

**RS-BA1 (shifted +10), to 192.168.1.15:**
- UDP 50011 control
- UDP 50012 serial (CI-V)
- UDP 50013 audio

**RC head to RF deck, to 192.168.1.17:**
- TCP 50101
- TCP 50102
- UDP 50101
- UDP 50103
- UDP 50104
- UDP 50105

---

# 5. Connection Mode of the RC Head

| RC head                   | Connection Route                              |
|---------------------------|-----------------------------------------------|
| At home                   | LAN (in Same Segment)                         |
| Away, L3 VPN (WireGuard)  | Internet (by L3 VPN from Different Segment)   |
| Away, L2 VPN              | Internet (by L2 VPN in Same Segment)          |
| Away, without VPN         | Internet (by on Both sides Port FWD)          |

A change takes effect after a restart.

---

# 6. Router

## 6.1 VPN (recommended)

Forward only the port of the VPN itself. The VPN routes 192.168.1.0/24.

## 6.2 Port forwarding (only without VPN)

| External port                               | Internal address |
|---------------------------------------------|------------------|
| UDP 50011 - 50013                           | 192.168.1.15     |
| TCP 50101 - 50102, UDP 50101, 50103 - 50105 | 192.168.1.17     |

- Allow known source addresses only.
- No static 1:1 NAT: it exposes every port of the deck, and RS-BA1 would still end up
  at the wrong address.

Hairpin NAT is needed only for using `rig.example.net` from inside the LAN.

---

# 7. RS-BA1 Configuration

- Address: `192.168.1.15`, at home and over the VPN
- Ports: 50011 (control), 50012 (serial), 50013 (audio)

---

# 8. DHCP and Static Addressing

- RF deck: static 192.168.1.17
- RC-7760 (LAN and Controller): static 192.168.1.15 and 192.168.1.16
- Router: DHCP for the rest of the LAN

Keep the static addresses outside the DHCP pool.

---

# 9. SPAN / Port Mirror for tcpdump

On Switch-3:

- Source: GE7 (RF deck)
- Destination: GE6 (laptop)

```text
monitor session 1 source interface GigabitEthernet7 both
monitor session 1 destination interface GigabitEthernet6
```

A capture holds the login and audio of the session: delete it after use.
