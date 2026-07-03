
### ATTACK
| Firewall | Interface | Rule                                    | Purpose                     |
| -------- | --------- | --------------------------------------- | --------------------------- |
| ATTACK   | LAN       | Temporary Internet                      | Tool updates only           |


# ECOIN-pfSense

### Rules

| Firewall | Interface | Rule                                    | Purpose                     |
| -------- | --------- | --------------------------------------- | --------------------------- |
| ECOIN    | LAN       | Anti-lockout                            | Default Anti-lockout        |
| ECOIN    | LAN       | Allow RFC1918                           | Internal communication      |
| ECOIN    | LAN       | Temporary Internet                      | Lab updates only            |

### Routing
| Firewall | Interface    | Destination        | Gateway         | Purpose                     |
| -------- | -------------| ------------------ | ----------------|------------------------------
| ECOIN    | Static Route | 172.16.202.0/24    | 172.16.202.0/24 | Allow ECOIN access via WAN  |



# ECORP-pfSense

| Firewall | Interface | Rule                                    | Purpose                     |
| -------- | --------- | --------------------------------------- | --------------------------- |
| ECORP    | WAN       | Allow 172.16.201.0/24 → 172.16.202.0/24 | Permit ECOIN to reach ECORP |


