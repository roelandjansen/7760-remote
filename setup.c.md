# IC‑7760 / RC‑7760 / RS‑BA1  
# Unified LAN + Internet Network Design  
### (Hairpin‑NAT compatible, single profile, no reconfiguration)

Author: PA3MET  
Version: 1.0

---

# 1. Goal

A single configuration for RC‑7760 and RS‑BA1 that works on LAN and Internet, with or without the RC connected, without changing settings. Achieved using hairpin NAT, static RF deck IP, and always connecting to the public FQDN.

---

# 2. IP Plan and LAN Topology

Router (LAN GW): 192.168.1.7  
Switch‑2 (SG350‑10MP): 192.168.1.2  
Switch‑3 (SG350‑10MP): 192.168.1.11  

RC‑7760 (LAN): 192.168.1.15  
Controller (internal): 192.168.1.16  
RF Deck: 192.168.1.17  
Subnet mask: 255.255.255.0  
DNS: 8.8.4.4 / 1.1.1.1  

Switch‑2:  
- GE1 uplink to Switch‑3  
- GE7 display → laptop  
- GE10 uplink to router  

Switch‑3:  
- GE1 uplink to Switch‑2  
- GE7 RF deck  
- GE6 free (SPAN destination)

---

# 3. IC‑7760 Architecture Summary

The IC‑7760 uses three IP addresses simultaneously when connected via LAN or Internet:

- IP Address (LAN)  
- IP Address (Controller)  
- IP Address (RF Deck)

All three are used for network‑based controller ↔ RF deck communication.

---

# 4. Required Ports

**CI‑V (shifted +10):**  
- UDP 50011  
- UDP 50012  
- UDP 50013  

**RF Deck:**  
- TCP 50101  
- TCP 50102  
- UDP 50101  
- UDP 50103  
- UDP 50104  
- UDP 50105  

All must reach 192.168.1.17.

---

# 5. Connection Mode Selection

To avoid changing settings between LAN and Internet, the RC‑7760 must always use a mode that supports port forwarding:

- Internet (by on Controller Port FWD)  
- Internet (by on Both sides Port FWD)

These modes allow:

- Public IP or domain name  
- Port forwarding  
- Hairpin NAT operation  

LAN‑only modes must not be used.

---

# 6. Router / NAT Configuration

Public IP / FQDN:  
- 188.213.94.4  
- pa3met.com  

## 6.1 Static 1:1 NAT (recommended)

Map the RF deck:

- 188.213.94.4 ↔ 192.168.1.17  

If 1:1 NAT is not possible, forward all CI‑V and RF deck ports to 192.168.1.17.

## 6.2 Hairpin NAT

Hairpin NAT must be enabled so LAN devices connecting to `pa3met.com` are looped back to 192.168.1.17.  
This is what enables a single profile for both LAN and Internet.

---

# 7. RC‑7760 Configuration (Single Profile)

**Host:**  
- `pa3met.com`  

**Connection Route:**  
- Internet (by on Controller Port FWD)  
  or  
- Internet (by on Both sides Port FWD)  

**Ports:**  
- Match router forwards (CI‑V + RF deck ports)

**Do not use:**

- LAN modes (for example, “LAN in Same Segment”)  
- `192.168.1.17` as host

Using the public FQDN ensures identical behavior on LAN and Internet.

---

# 8. RS‑BA1 Configuration (Single Profile)

**Radio Host:**  
- `pa3met.com`  

**Ports:**  
- CI‑V + RF deck ports (same as forwarded on router)

RS‑BA1 works:

- On LAN via hairpin NAT  
- Remotely via normal NAT  

No profile change is needed.

---

# 9. DHCP and Static Addressing

- RF deck: static 192.168.1.17  
- Controller: static or DHCP  
- RC‑7760: static or DHCP  
- Router: DHCP for rest of LAN  

Avoid overlap between static addresses and the DHCP pool.

---

# 10. SPAN / Port Mirror for tcpdump

On Switch‑3:

- Source: GE7 (RF deck)  
- Destination: GE6 (laptop)

Example SPAN configuration (Cisco SG350‑style):

```text
monitor session 1 source interface gi3/0/7 both
monitor session 1 destination interface gi3/0/6


