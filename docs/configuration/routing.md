# Routing Configuration

## Overview

Routing within the lab is provided by the pfSense firewalls.

Each network is isolated behind its own firewall and communicates with other networks through a dedicated transit network.

This design allows:

- Network segmentation
- Controlled inter-network communication
- Independent Internet access
- A topology that closely resembles enterprise environments

---

## Network Topology

| Network | Purpose | Gateway |
|---------|----------|---------|
| 172.16.200.0/24 | ATTACK | 172.16.200.1 |
| 172.16.201.0/24 | ECOIN | 172.16.201.1 |
| 172.16.250.0/30 | Transit | N/A |
| 192.168.1.0/24 | Home Network | Home Router |

---

## Routing Design

```
                    Internet
                        │
                Home Router
                 192.168.1.254
                        │
      ┌─────────────────┴─────────────────┐
      │                                   │
 ATTACK-pfSense                    ECOIN-pfSense
 WAN 192.168.1.100                 WAN 192.168.1.115
 LAN 172.16.200.1                  LAN 172.16.201.1
 Transit 172.16.250.1              Transit 172.16.250.2
      │                                   │
      │                                   │
  ATTACK LAN                         ECOIN LAN
172.16.200.0/24                  172.16.201.0/24
```

The transit network provides direct routing between the two firewalls without involving the home router.

---

## Static Routes

### ATTACK-pfSense

| Destination | Gateway |
|-------------|---------|
| 172.16.201.0/24 | 172.16.250.2 |

---

### ECOIN-pfSense

| Destination | Gateway |
|-------------|---------|
| 172.16.200.0/24 | 172.16.250.1 |

---

## Packet Flow

### Traffic Between Internal Networks

Example:

```
Kali
172.16.200.10
        │
        ▼
ATTACK-pfSense
172.16.200.1
        │
Transit
172.16.250.0/30
        │
        ▼
ECOIN-pfSense
172.16.201.1
        │
        ▼
ECOIN-DC01
172.16.201.10
```

Internal traffic remains entirely within the lab environment.

---

### Internet Traffic

Internet-bound traffic follows a different path.

Example:

```
ECOIN Client
        │
        ▼
ECOIN-pfSense
        │
        ▼
Home Router
        │
        ▼
Internet
```

Only Internet traffic traverses the home network.

---

## Firewall Rules

Routing alone does not permit communication.

Firewall rules were added to allow traffic across the transit interface.

Examples include:

- ICMP
- RDP
- SMB
- DNS
- Kerberos
- LDAP

Without these rules, traffic would be routed correctly but blocked by the firewall.

---

## Validation

Verify routing from the ATTACK network:

```bash
ping 172.16.201.1
```

```bash
ping 172.16.201.10
```

```bash
nc -zv 172.16.201.101 3389
```

---

Verify routing from the ECOIN network:

```cmd
ping 172.16.200.1
```

```cmd
ping 172.16.200.10
```

---

Verify the routing table (Linux):

```bash
ip route
```

Verify the routing table (Windows):

```cmd
route print
```

---

## Troubleshooting

### Initial Design

The original lab topology relied on the home router to route traffic between the ATTACK and ECOIN networks.

```
ATTACK
     │
Home Router
     │
ECOIN
```

This failed because the home router had no knowledge of the internal lab subnets and no static routes were configured.

---

### Symptoms

- Ping failures between networks.
- RDP unavailable.
- SMB inaccessible.
- Traffic leaving the lab and being forwarded towards the Internet.

Example:

```cmd
tracert 172.16.201.10
```

The trace showed packets leaving the lab and traversing the ISP network instead of reaching the destination.

---

### Resolution

A dedicated transit network (`172.16.250.0/30`) was introduced between the two pfSense firewalls.

Static routes were configured on both firewalls, and firewall rules were updated to permit traffic across the transit interface.

This ensured that all inter-network communication remained inside the lab.

---

## Lessons Learned

The routing redesign highlighted several important networking concepts:

- Consumer routers should not be relied upon for routing internal lab networks.
- Static routes are required when multiple routed networks exist.
- A successful route does not imply permitted traffic; firewall rules must also allow the connection.
- Separating Internet access from internal routing simplifies troubleshooting and more closely resembles enterprise network design.

The introduction of the dedicated transit network resulted in a cleaner, more scalable, and easier-to-maintain architecture while preserving complete isolation from the home network.

### Note
I initially assumed that because both pfSense firewalls were connected to the same home network, they would automatically be able to route traffic between their internal LANs.

In reality, the home router had no knowledge of the 172.16.200.0/24 and 172.16.201.0/24 networks, so packets destined for those subnets were sent towards the ISP rather than remaining inside the lab.

Introducing a dedicated transit network and configuring static routes on each pfSense firewall solved the problem while keeping all internal traffic isolated from the home network.