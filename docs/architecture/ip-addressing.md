
| Device                | Configuration                             | Address           |
| --------------------- | ----------------------------------------- | ----------------- |
| ATTACK-pfSense WAN    | DHCP (Home Router reservation if desired) | 192.168.1.x       |
| ATTACK-pfSense LAN    | Static                                    | 172.16.200.1      |
| ECOIN-pfSense WAN     | DHCP                                      | 172.16.200.x      |
| ECOIN-pfSense LAN     | Static                                    | 172.16.201.1      |
| **ECORP-pfSense WAN** | **DHCP Reservation**                      | **172.16.201.30** |
| ECORP-pfSense LAN     | Static                                    | 172.16.202.1      |
| ECOIN-DC01            | Static                                    | 172.16.201.10     |
| ECORP-DC01            | Static                                    | 172.16.202.10     |
