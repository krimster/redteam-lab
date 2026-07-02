| Network | Purpose       | Gateway      | DHCP Range         |
| ------- | ------------- | ------------ | ------------------ |
| Home    | Internet      | 192.168.xx.1 | Home router        |
| ATTACK  | Red Team      | 172.16.200.1 | 172.16.200.100–200 |
| ECOIN   | Corporate     | 172.16.201.1 | 172.16.201.100–200 |
| ECORP   | Parent Domain | 172.16.202.1 | 172.16.202.100–200 |


| Network | Gateway      | DHCP        |
| ------- | ------------ | ----------- |
| Home    | 192.168.1.1  | Home router |
| ATTACK  | 172.16.200.1 | 100-200     |
| ECOIN   | 172.16.201.1 | 100-200     |
| ECORP   | 172.16.202.1 | 100-200     |

| Device          | Address          |
| --------------- | ---------------- |
| ATTACK-Kali     | ...              |
| ATTACK-RE-Win11 | ...              |
| ECOIN-pfSense   | DHCP Reservation |
| ECORP-pfSense   | DHCP Reservation |
| ECORP-DC01      | 172.16.202.10    |
