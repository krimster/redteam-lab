# pfSense Configuration

## Overview

pfSense provides routing, firewalling, DHCP, and Internet connectivity for the lab.

Each security zone is protected by its own pfSense firewall:

- ATTACK
- ECOIN

The firewalls are connected through a dedicated transit network, allowing controlled communication between the security zones while maintaining network separation.

---

## Architecture

| Firewall | WAN | LAN | Transit |
|----------|-----|-----|---------|
| ATTACK-pfSense | 192.168.1.100/24 (DHCP/Reservation) | 172.16.200.1/24 | 172.16.250.1/30 |
| ECOIN-pfSense | 192.168.1.115/24 (DHCP/Reservation) | 172.16.201.1/24 | 172.16.250.2/30 |

Both firewalls connect directly to the home network for Internet access.

The transit network is used exclusively for inter-firewall routing.

---

## Interfaces

### ATTACK-pfSense

| Interface | Network | Purpose |
|----------|---------|---------|
| WAN | vmbr0 | Internet access |
| LAN | vmbr1 | ATTACK network |
| TRANSIT | vmbr4 | Connection to ECOIN |

---

### ECOIN-pfSense

| Interface | Network | Purpose |
|----------|---------|---------|
| WAN | vmbr0 | Internet access |
| LAN | vmbr2 | ECOIN network |
| TRANSIT | vmbr4 | Connection to ATTACK |

---

## Transit Network

A dedicated /30 subnet connects the two firewalls.

| Device | Address |
|---------|---------|
| ATTACK-pfSense | 172.16.250.1 |
| ECOIN-pfSense | 172.16.250.2 |

Only two usable addresses exist on the subnet, making it ideal for point-to-point routing.

---

## DHCP

### ATTACK

DHCP is enabled for the ATTACK network.

Clients receive:

- IP address
- Gateway
- DNS

---

### ECOIN

DHCP is enabled for the ECOIN network.

Clients receive:

- IP address
- Gateway
- DNS Server (ECOIN-DC01)

The DNS server was intentionally configured as the Domain Controller rather than pfSense to support Active Directory.

---

## Static Routes

Static routes allow each firewall to reach the opposite LAN.

### ATTACK-pfSense

Destination:

```
172.16.201.0/24
```

Gateway:

```
172.16.250.2
```

---

### ECOIN-pfSense

Destination:

```
172.16.200.0/24
```

Gateway:

```
172.16.250.1
```

---

## Firewall Rules

Traffic between the ATTACK and ECOIN networks is explicitly permitted over the transit interface.

Rules were added to allow communication required for:

- ICMP
- RDP
- SMB
- Active Directory
- Lab exercises

Additional restrictions can be introduced later to simulate production environments.

---

## Validation

Verify connectivity between firewalls:

```text
ATTACK-pfSense
↓
ping 172.16.250.2
```

```text
ECOIN-pfSense
↓
ping 172.16.250.1
```

---

Verify routing from Kali:

```bash
ping 172.16.201.1
```

Expected:

```
Reply received
```

---

Verify Domain Controller reachability:

```bash
ping 172.16.201.10
```

Expected:

```
Reply received
```

---

Verify workstation connectivity:

```bash
ping 172.16.201.101
```

Expected:

```
Reply received
```

---

## Troubleshooting

### No Connectivity Between Networks

Symptoms:

- Ping fails
- RDP unavailable
- SMB inaccessible

Possible causes:

- Missing static route
- Firewall rule blocking traffic
- Transit interface not assigned
- Incorrect gateway configuration

---

### Transit Interface Blocking Traffic

During deployment, the transit interfaces reported blocked packets.

This was resolved by creating explicit firewall rules permitting traffic over the transit network.

---

### Internet Traffic Routed Incorrectly

Before the transit network was introduced, traffic between the ATTACK and ECOIN environments attempted to traverse the home router.

This resulted in failed connectivity because the home router had no routes for the internal lab networks.

The dedicated transit network eliminated this issue by providing a direct routing path between the pfSense firewalls.

---

## Lessons Learned

The dedicated transit network significantly improved the lab design.

Benefits include:

- Independent Internet connectivity for each firewall.
- No reliance on the home router for internal routing.
- Clear separation between security zones.
- Controlled communication using firewall rules.
- Scalable architecture for future expansion.

This design closely resembles enterprise environments where security zones are connected using routed firewall interfaces rather than relying on consumer networking equipment.


                Home Network
               192.168.1.0/24
                     │
      ┌──────────────┴──────────────┐
      │                             │
 ATTACK-pfSense               ECOIN-pfSense
 WAN: 192.168.1.100           WAN: 192.168.1.115
 LAN: 172.16.200.1            LAN: 172.16.201.1
      │                             │
      └──────172.16.250.0/30────────┘
             Transit Network