# pfSense Architecture

## Overview

The lab uses two pfSense firewalls to provide network segmentation, routing, DHCP, DNS forwarding, and Internet access.

Each pfSense instance represents the gateway for a separate security zone.

## Firewalls

| Firewall | Purpose |
|----------|---------|
| ATTACK-pfSense | Gateway for the attacker network |
| ECOIN-pfSense | Gateway for the ECOIN Active Directory environment |

---

## Interface Layout

### ATTACK-pfSense

| Interface | Network | Address |
|----------|---------|---------|
| WAN | Home Network | DHCP |
| LAN | ATTACK | 172.16.200.1/24 |
| TRANSIT | Transit | 172.16.250.1/30 |

### ECOIN-pfSense

| Interface | Network | Address |
|----------|---------|---------|
| WAN | Home Network | DHCP |
| LAN | ECOIN | 172.16.201.1/24 |
| TRANSIT | Transit | 172.16.250.2/30 |


## DHCP

ATTACK

- Enabled
- Gateway: 172.16.200.1
- DNS: pfSense

ECOIN

- Enabled
- Gateway: 172.16.201.1
- DNS: 172.16.201.10 (ECOIN-DC01)


## Static Routes

ATTACK-pfSense

Destination:
172.16.201.0/24

Gateway:
172.16.250.2

---

ECOIN-pfSense

Destination:
172.16.200.0/24

Gateway:
172.16.250.1

## Firewall Policy

The following traffic is permitted:

- ATTACK → ECOIN
- ECOIN → ATTACK
- Internet access from both environments
- DNS
- ICMP
- RDP
- Active Directory services

Traffic between the home network and the lab is intentionally restricted.

## Design Decisions

### Dedicated Transit Network

Initially, communication between the ATTACK and ECOIN environments relied on routing through the home network.

This design was replaced with a dedicated `/30` transit network connecting the two pfSense firewalls directly.

Benefits:

- No changes required on the home router.
- Better isolation from the home network.
- More realistic enterprise routing.
- Easier troubleshooting.

## Lessons Learned

Initially, Kali could not communicate with the ECOIN network.

Investigation showed that:

- Both pfSense firewalls were connected only via their WAN interfaces.
- No routed path existed between the internal LANs.
- Traffic was being sent to the home router, which had no routes to the lab networks.

The issue was resolved by introducing a dedicated transit network (`172.16.250.0/30`) between the two pfSense firewalls and configuring static routes on each firewall.

This design provides direct communication between the ATTACK and ECOIN networks while maintaining complete isolation from the home network.