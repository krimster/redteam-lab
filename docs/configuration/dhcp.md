# DHCP Configuration

## Overview

Dynamic Host Configuration Protocol (DHCP) is provided by the pfSense firewalls for each internal network.

Each security zone maintains an independent DHCP scope, allowing clients to automatically receive:

- IP address
- Subnet mask
- Default gateway
- DNS server

Using DHCP simplifies workstation deployment while ensuring clients receive consistent network settings.

---

## DHCP Architecture

| Network | DHCP Server | Scope |
|---------|-------------|-------|
| ATTACK | ATTACK-pfSense | 172.16.200.0/24 |
| ECOIN | ECOIN-pfSense | 172.16.201.0/24 |
| ECORP | Static addressing only | N/A |

Domain Controllers use static IP addresses and are excluded from DHCP.

---

## ECOIN DHCP Configuration

The ECOIN DHCP server distributes the following configuration:

| Setting | Value |
|---------|-------|
| Network | 172.16.201.0/24 |
| Gateway | 172.16.201.1 |
| DNS Server | 172.16.201.10 |
| Domain Name | ecoin.ecorp.lab |
| DHCP Server | ECOIN-pfSense |

Example client configuration:

```text
IP Address:     172.16.201.101
Subnet Mask:    255.255.255.0
Gateway:        172.16.201.1
DNS Server:     172.16.201.10
```

---

## Why the DNS Server Was Changed

Initially, DHCP distributed the pfSense firewall (`172.16.201.1`) as the DNS server.

This allowed Internet name resolution but prevented Active Directory clients from locating domain services.

Symptoms included:

- Unable to join the domain
- "The specified domain either does not exist or could not be contacted."

The DHCP configuration was updated so that all clients automatically receive the Domain Controller as their DNS server.

```
Before

Client
    │
DNS → pfSense
```

```
After

Client
    │
DNS → ECOIN-DC01
```

This allows Windows clients to resolve:

- Active Directory records
- Kerberos
- LDAP
- Global Catalog
- Domain Controllers

---

## Renewing a DHCP Lease

After making DHCP changes, clients should renew their lease.

```cmd
ipconfig /release
ipconfig /renew
```

Verify:

```cmd
ipconfig /all
```

Expected:

```
DNS Servers . . . . . . . : 172.16.201.10
```

---

## Validation

Verify current DHCP configuration:

```cmd
ipconfig /all
```

Verify DNS resolution:

```cmd
nslookup ecoin.ecorp.lab
```

Locate the Domain Controller:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

---

## Best Practices

- Use DHCP for client systems.
- Assign static IP addresses to infrastructure servers.
- Configure Domain Controllers as the DNS servers for all domain-joined clients.
- Avoid manually configuring network settings on individual workstations where DHCP can provide them centrally.

---

## Lessons Learned

During the initial deployment, the DHCP server distributed the pfSense firewall as the DNS server. Although clients received valid IP addresses and Internet connectivity, Active Directory operations failed because the clients could not locate the Domain Controller.

Updating the DHCP configuration to distribute the Domain Controller's IP address resolved the issue for all clients without requiring manual changes on each workstation.

This approach provides a scalable and centrally managed configuration that closely mirrors enterprise environments.

### Note

Gateway and DNS serve different purposes.

Gateway determines where traffic is sent when leaving the local subnet.
DNS determines how hostnames are resolved into IP addresses.

Even though both addresses are delivered by DHCP, they often point to different systems in an Active Directory environment:

Gateway → pfSense
DNS → Domain Controller