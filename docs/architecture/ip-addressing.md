# IP Addressing

## Overview

The lab is segmented into separate networks to emulate a multi-domain Active Directory environment with distinct security boundaries. Each network is connected through its own pfSense firewall, with a dedicated transit network providing routing between the ATTACK and ECOIN environments.

The home network (192.168.1.0/24) is used **only** to provide Internet access to the pfSense firewalls. Internal lab traffic does not traverse the home router.

## Network Summary

| Network | Purpose | Gateway |
|---------|----------|---------|
| 172.16.200.0/24 | ATTACK network | 172.16.200.1 |
| 172.16.201.0/24 | ECOIN child domain | 172.16.201.1 |
| 172.16.202.0/24 | ECORP root domain | 172.16.202.1 |
| 172.16.250.0/30 | Transit network between ATTACK and ECOIN pfSense firewalls | N/A |

## Device Addressing

| Device | Interface | Address |
|---------|-----------|---------|
| ATTACK-pfSense | WAN | DHCP (192.168.1.x) |
| ATTACK-pfSense | LAN | 172.16.200.1/24 |
| ATTACK-pfSense | TRANSIT | 172.16.250.1/30 |
| ECOIN-pfSense | WAN | DHCP (192.168.1.x) |
| ECOIN-pfSense | LAN | 172.16.201.1/24 |
| ECOIN-pfSense | TRANSIT | 172.16.250.2/30 |
| ECOIN-DC01 | Ethernet | 172.16.201.10/24 |
| ECOIN-WRK-RLIN | DHCP Reservation | 172.16.201.101 |
| ECORP-DC01 | Ethernet | 172.16.202.10/24 |

## DNS

| Network | DNS Server |
|---------|------------|
| ATTACK | Public DNS (via pfSense) |
| ECOIN | 172.16.201.10 (ECOIN-DC01) |
| ECORP | 172.16.202.10 (ECORP-DC01) |

Windows clients obtain their DNS configuration via DHCP. The ECOIN DHCP scope distributes the address of the ECOIN domain controller, allowing clients to locate Active Directory services without requiring manual configuration.