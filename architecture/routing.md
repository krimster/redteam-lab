Internet
        │
192.168.1.0/24
        │
ATTACK-pfSense
        │
172.16.200.0/24
        │
ECOIN-pfSense
        │
172.16.201.0/24
        │
ECORP-pfSense
        │
172.16.202.0/24

- ECORP reaches ECOIN via its default gateway (172.16.202.1).
- ECORP reaches the internet through ECORP-pfSense → ECOIN-pfSense → ATTACK-pfSense → Home router.
- Each pfSense performs NAT only on its WAN interface.
- Communication between networks depends on explicit firewall rules.