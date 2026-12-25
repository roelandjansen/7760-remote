# IC-7760 Network Configuration, Short Checklist

Version: 1.14+

Checklist for [IC7760-network-setup.md](IC7760-network-setup.md), which has the details
and is right where they differ. `rig.example.net` stands for the real name.

## 1. Network at home

* **Default gateway:** `192.168.1.7`
* **RS-BA1 target, IP Address (LAN):** `192.168.1.15` (static)
* **RC head, IP Address (Controller):** `192.168.1.16` (static)
* **RF deck:** `192.168.1.17` (static, outside the DHCP range)

---

## 2. Remote access

Use a VPN to the home network and forward only the port of the VPN itself.

Without a VPN, forward these, for known source addresses only:

| Function | Protocol | Port(s) | To |
| :--- | :--- | :--- | :--- |
| **RS-BA1** control, serial (CI-V), audio | UDP | `50011-50013` | `192.168.1.15` |
| **RC head** control/audio | TCP+UDP | `50101` | `192.168.1.17` |
| **RC head** control | TCP | `50102` | `192.168.1.17` |
| **RC head** audio/data | UDP | `50103-50105` | `192.168.1.17` |

The forwards for the controller side belong on the router where the RC head is, not here.

---

## 3. RF deck settings

`MENU » SET > Network > Controller Connection (via LAN) > RF Deck side Settings`

* **IP Address (RF Deck):** `192.168.1.17`
* **Subnet Mask:** `255.255.255.0`
* **Default Gateway:** `192.168.1.7`

---

## 4. RC head settings

* **DHCP:** `OFF` at home, because RS-BA1 connects to `.15`
* **Connection Route:** `LAN (in Same Segment)` at home, one of the VPN modes when away.
  Restart after a change.
* **Connection Destination:** `rig.example.net`, only with forwarded ports
* **Audio Buffer (via Internet):** start at the default of 30 ms, raise it when audio breaks up
* **Audio Retransmission (v1.12+):** `ON`

---

## 5. RS-BA1

* **Remote Utility:** Add New Radio
* **Network address:** `192.168.1.15`, at home and over the VPN
* **Control port:** `50011`, serial port `50012`, audio port `50013`

---

## 6. When the IP stack hangs after several days

1.  **Control cable:** the first pairing needs it. After that, try without the cable, on
    LAN only: this is meant to prevent one MAC address showing up for two units.
2.  **ARP:** look for address conflicts on the SG350 switches.
3.  **SPAN port:** see the SPAN section of the main document. Delete captures after use.

**Recovery:** power cycle the RF deck only, with the switch at the rear.
