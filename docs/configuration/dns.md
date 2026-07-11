# DNS Configuration

## Overview

Active Directory relies heavily on DNS for service discovery and authentication.

Unlike a traditional DNS server that primarily resolves Internet hostnames, an Active Directory-integrated DNS server also stores special service (SRV) records used by domain clients to locate:

- Domain Controllers
- Kerberos services
- LDAP services
- Global Catalog servers
- Active Directory replication partners

Without a functioning DNS infrastructure, Active Directory cannot operate correctly.

---

## DNS Architecture

The lab uses Microsoft DNS integrated with Active Directory.

```
                    +----------------+
                    |  ATTACK LAN    |
                    | 172.16.200.0/24|
                    +----------------+
                           |
                           |
                    ATTACK-pfSense
                           |
                    Transit Network
                     172.16.250.0/30
                           |
            +------------------------------+
            |                              |
      ECOIN-pfSense                 ECORP-pfSense
            |                              |
   172.16.201.0/24               172.16.202.0/24
            |                              |
      ECOIN-DC01                    ECORP-DC01
 Microsoft DNS                 Microsoft DNS
```

---

## DNS Servers

| Server | DNS Zones |
|---------|-----------|
| ECORP-DC01 | ecorp.lab |
| ECOIN-DC01 | ecoin.ecorp.lab |

Both servers host Active Directory-integrated DNS zones.

---

## Client DNS Configuration

Clients do **not** use pfSense for DNS.

Instead, DHCP distributes the appropriate Domain Controller as the preferred DNS server.

### ECOIN Clients

```
DNS Server

172.16.201.10
```

### ECORP Servers

```
DNS Server

172.16.202.10
```

This allows Windows clients to discover Active Directory services automatically.

---

## Domain Controller DNS Configuration

### Before Promotion

Before Active Directory is installed, the future Domain Controller points to an existing DNS server.

Example:

| Server | Preferred DNS |
|---------|---------------|
| ECOIN-DC01 | 172.16.202.10 |

This allows the server to locate the parent domain during child domain creation.

---

### After Promotion

Once promoted, Windows automatically updates the DNS client configuration to use the local DNS service.

Example:

```
127.0.0.1
```

or

```
172.16.x.10
```

Both configurations are valid.

---

## Validation

Verify current DNS configuration.

```cmd
ipconfig /all
```

Expected:

```
DNS Servers:
172.16.201.10
```

---

Verify name resolution.

```cmd
nslookup ecoin.ecorp.lab
```

Expected:

```
Name: ecoin.ecorp.lab
Address: 172.16.201.10
```

---

Locate a Domain Controller.

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

Expected:

```
DC: \\ECOIN-DC01
```

---

Verify Kerberos SRV records.

```cmd
nslookup -type=SRV _kerberos._tcp.ecoin.ecorp.lab
```

Expected:

```
_kerberos._tcp.ecoin.ecorp.lab

service = 0 100 88 ECOIN-DC01.ecoin.ecorp.lab
```

---

## DNS Forwarding

The Microsoft DNS servers resolve internal Active Directory records.

Internet name resolution is provided through DNS forwarding.

Typical flow:

```
Client
    │
    ▼
Microsoft DNS
    │
Unknown record
    │
Forward
    ▼
pfSense
    │
Internet DNS
```

This allows clients to resolve both:

- Internal Active Directory names
- External Internet domains

---

## Troubleshooting

### Domain Could Not Be Contacted

Symptoms:

```
The specified domain either does not exist or could not be contacted.
```

Cause:

The workstation was using the pfSense firewall as its DNS server instead of the Domain Controller.

Resolution:

Update the DHCP configuration so clients receive the Domain Controller as their DNS server.

---

### Kerberos Errors

Symptoms:

```
Cannot find KDC for realm
```

Cause:

The client could not locate the Kerberos SRV records.

Verification:

```cmd
nslookup -type=SRV _kerberos._tcp.ecoin.ecorp.lab
```

---

### DNS Timeouts

Occasionally, `nslookup` displayed:

```
DNS request timed out.
```

while still returning the correct result.

In this lab environment, the timeout did not affect Active Directory functionality, as the required records were successfully resolved.

---

## Lessons Learned

Several important networking concepts became clear during deployment:

- Active Directory depends on DNS rather than broadcast discovery.
- Domain Controllers register SRV records that clients use to locate authentication and directory services.
- Workstations should always use Domain Controllers as their DNS servers.
- DHCP provides the most scalable method of distributing DNS settings to clients.
- A working ping does **not** guarantee that Active Directory will function; successful DNS resolution is the critical requirement.

Correct DNS configuration was essential to:

- Creating the ECOIN child domain.
- Joining workstations to the domain.
- Authenticating users with Kerberos.
- Establishing Remote Desktop sessions using domain accounts.

User types:

ecoin-dc01

        │
        ▼

Windows DNS Client

        │
        ▼

Microsoft DNS

        │
        ▼

SRV Records

        │
        ▼

Domain Controller

        │
        ▼

Kerberos Authentication