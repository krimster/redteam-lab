# Network Topology

## Overview

The lab simulates a small enterprise consisting of two Active Directory domains connected through routed network segments.

- **ECORP** hosts the forest root domain (`ecorp.lab`).
- **ECOIN** hosts the child domain (`ecoin.ecorp.lab`).
- **ATTACK** contains the Kali attack workstation used for penetration testing.
- A dedicated transit network connects the ATTACK and ECOIN firewalls without relying on the home network for internal routing.

Internet access is provided independently to each pfSense firewall via the home network. Internal routing between lab networks occurs over the transit network.

## Logical Topology

```mermaid
flowchart LR

    Internet((Internet))

    Internet --> HOME[Home Router\n192.168.1.0/24]

    HOME --> APFW["ATTACK-pfSense"]
    HOME --> EPFW["ECOIN-pfSense"]

    APFW
    EPFW

    APFW <-->|172.16.250.0/30| EPFW

    subgraph ATTACK [ATTACK Network]
        Kali["Kali Linux
172.16.200.10"]
        APFW --> Kali
    end

    subgraph ECOIN [ECOIN Child Domain]
        EPFW --> ECOINDC["ECOIN-DC01
172.16.201.10"]

        EPFW --> WRK["ECOIN-WRK-RLIN
172.16.201.101"]
    end

    subgraph ECORP [ECORP Root Domain]
        ECORPDC["ECORP-DC01
172.16.202.10"]
    end

    ECOINDC <-- Child Domain --> ECORPDC
```

## Routing

| Source | Destination | Path |
|---------|-------------|------|
| ATTACK | ECOIN | Transit Network |
| ECOIN | ATTACK | Transit Network |
| ECOIN | Internet | ECOIN pfSense WAN |
| ATTACK | Internet | ATTACK pfSense WAN |
| ECOIN | ECORP | Routed through ECOIN pfSense |

## Design Decisions

### Network Segmentation

Each environment is isolated behind its own pfSense firewall to simulate separate security boundaries commonly found in enterprise environments.

### Transit Network

Rather than routing traffic through the home router, a dedicated `/30` transit network interconnects the ATTACK and ECOIN firewalls. This provides predictable routing while keeping the lab isolated from the home network.

### DNS

Active Directory clients use their local domain controller as their DNS server. DNS server addresses are distributed via DHCP, allowing workstations to locate domain controllers and other Active Directory services automatically.

                 Internet
                     │
              Home Router
             /           \
    ATTACK-pfSense     ECOIN-pfSense
           │                 │
       Kali Linux      ECOIN Domain
                             │
                   ECOIN-DC01   ECOIN-WRK-RLIN
                             │
                     Child Domain Trust
                             │
                        ECORP-DC01