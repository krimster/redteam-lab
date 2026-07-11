# Firewall Policy

## Overview

Each pfSense firewall enforces traffic boundaries between the lab's security zones.

Routing determines where traffic can travel; firewall rules determine whether that traffic is permitted.

---

# ATTACK-pfSense

## LAN

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Allow | ATTACK LAN | Any | Internet access and access to lab networks via static routes |

## TRANSIT

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Allow | ATTACK LAN | ECOIN LAN | Permit access to the ECOIN environment |

---

# ECOIN-pfSense

## LAN

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Anti-lockout | LAN | Firewall | pfSense management |
| Allow | ECOIN LAN | Any | Standard outbound traffic |

## TRANSIT

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Allow | ATTACK LAN | ECOIN LAN | Allow the ATTACK network into ECOIN |
| Allow | ECOIN LAN | ATTACK LAN | Return traffic |

---

# ECORP-pfSense

## WAN

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Allow | ECOIN LAN | ECORP LAN | Allow child domain to communicate with parent domain |

## LAN

| Action | Source | Destination | Purpose |
|--------|--------|-------------|---------|
| Allow | ECORP LAN | Any | Standard outbound traffic |

---

## Design Notes

The lab intentionally follows a layered design:

- Routing determines the available paths between networks.
- Firewall rules explicitly permit required traffic.
- Each security zone remains isolated by default.
- Inter-zone communication is granted only where required for Active Directory or management tasks.

This closely resembles enterprise network segmentation, where routing and firewall policy are managed independently.