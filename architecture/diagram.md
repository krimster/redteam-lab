

Internet
     │
Home Router (192.168.1.1)
     │
──────────────────────────────────────────────
              ATTACK
             pfSense
      WAN: DHCP (Home)
      LAN: 172.16.200.0/24
             │
     ┌───────┴────────┐
     │                │
 ATTACK-Kali     ATTACK-RE-Win11
             │
        ECOIN pfSense
     WAN: DHCP (Attack)
     LAN: 172.16.201.0/24
             │
     ┌──────────────┐
     │              │
 ECOIN-DC01    ECOIN-Win10
             │
        ECORP pfSense
     WAN: DHCP (ECOIN)
     LAN: 172.16.202.0/24
             │
        ECORP-DC01