# IC-7760 Unified "Universal" Network Configuration
# Version: 1.14+ Optimized
# Strategy: "Always-Remote" logic with Hairpin NAT

## 1. Network Infrastructure (Home Base)
This setup relies on your router's ability to loop back external traffic (Hairpin NAT).

*   **Public Address:** `pa3met.com` (188.213.94.4)
*   **Default Gateway:** `192.168.1.7`
*   **RF Deck IP:** `192.168.1.17` (Static - Set outside DHCP range)
*   **RC Head IP:** DHCP assigned (Allows portability)

---

## 2. Port Forwarding (Router Settings)
Forward the following ports to the RF Deck Internal IP (**192.168.1.17**).


| Function | Protocol | Port(s) | Note |
| :--- | :--- | :--- | :--- |
| **CI-V Control** | UDP | `50011-50013` | Shifted +10 for your environment |
| **Control/Data** | TCP/UDP | `50101` | Primary session port |
| **Scope Data** | TCP | `50102` | High bandwidth |
| **Streaming** | UDP | `50103-50105` | Audio/Voice streaming |

---

## 3. RF Deck Settings (Permanent)
Go to `MENU » SET > Network > Controller Connection (via LAN)`

*   **Connection Route:** `Internet (by on RF Deck Port FWD)`
*   **RF Deck side Settings:**
    *   **IP Address (RF Deck):** `192.168.1.17`
    *   **Subnet Mask:** `255.255.255.0`
    *   **Default Gateway:** `192.168.1.7`
*   **Audio Retransmission (v1.12+):** `ON` (Critical for remote stability)

---

## 4. RC-7760 Head Settings (Permanent/Portable)
These settings never change, whether you are at home or away.

*   **DHCP:** `ON`
*   **Connection Destination:** `pa3met.com`
*   **Audio Buffer (via Internet):** `60ms`
    *   *Note: Using a higher buffer prevents the internal IP stack from crashing during NAT state transitions.*

---

## 5. RS-BA1 Setup (Independent Mode)
RS-BA1 will connect directly to the RF Deck regardless of the RC Head's status.

*   **Remote Utility:** Add New Radio.
*   **Network Address:** `pa3met.com`
*   **CI-V Port:** `50011` (Matches your +10 shift)
*   **Control Port:** `50101`

---

## 6. Stability & Monitoring (Prevention of "Internal Bork")
To prevent the IP stack from hanging after several days:

1.  **Physical Decoupling:** Physically **disconnect** the proprietary control cable between the RC Head and RF Deck. Use ONLY the LAN ports. This prevents MAC address "flapping" between identities.
2.  **ARP Management:** If the rig hangs, use your Cisco SG350 switches to monitor for ARP conflicts.
3.  **Cisco Span Port (Troubleshooting):**
    *   To monitor RF Deck traffic from Switch-2 (GE 7):
    *   `Switch-3 (Source): monitor session 1 destination interface ge1 network; monitor session 1 source interface ge7 both`
    *   `Switch-2 (Dest): monitor session 1 source interface ge1; monitor session 1 destination interface ge7`

---
**Recovery Note:** If the config "borks," perform a **Power Cycle of the RF Deck only** via the rear physical switch. This clears the internal NAT state table without requiring a full Reset.


