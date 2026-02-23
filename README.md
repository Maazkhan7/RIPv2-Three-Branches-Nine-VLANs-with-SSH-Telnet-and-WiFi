<div align="center">

# RIPv2 Three Branches, Nine VLANs, SSH, Telnet and Wi-Fi

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-RIP-2ea44f)

</div>

---

## Overview

Three branches in a triangle, each with two wired VLANs and one wireless VLAN, all connected with RIPv2.

| Item | Detail |
|---|---|
| **Lab date** | 24 February 2026 |
| **Routing** | RIPv2 over three serial links |
| **VLANs** | 6 for PCs and 3 for access points |
| **DHCP** | Addresses assigned by DHCP in two branches |
| **Management** | SSH on R-2, Telnet on R-3 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### Route table

RIP routes with 120/1. The link 3.1.1.0 has two equal paths.

![Route table](01-route-table.png)

### RIP database

The RIP database on R-1.

![RIP database](02-rip-database.png)

### DHCP server pools

DHCP pools for VLANs 10, 20 and 100.

![DHCP server pools](03-dhcp-server-pools.png)

### Ping branch C

Ping to the DHCP clients in VLAN 10 and VLAN 20.

![Ping branch C](04-ping-branch-c.png)

### Ping three VLANs

Ping to three more VLANs.

![Ping three VLANs](05-ping-three-vlans.png)

### Ping from smartphone

A smartphone reaches wired and wireless VLANs.

![Ping from smartphone](06-ping-from-smartphone.png)

### SSH user1

SSH to R-2 as user1.

![SSH user1](07-ssh-user1.png)

### SSH user2

user2 logs in at the same time.

![SSH user2](08-ssh-user2.png)

### Telnet R3

Telnet login to R-3.

![Telnet R3](09-telnet-r3.png)

## Key Takeaways

- RIPv2 sends the subnet mask in its updates. RIPv1 does not.
- RIP is simple, but it ignores bandwidth and stops at 15 hops.
- Check the default gateway of every DHCP pool. It must be inside the same subnet as the clients.

## Files

| File | Description |
|---|---|
| `RIPv2-Three-Branches-Nine-VLANs-with-SSH-Telnet-and-WiFi.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-route-table.png` to `09-telnet-r3.png` | Verification screenshots |

*Lab completed on 24 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
