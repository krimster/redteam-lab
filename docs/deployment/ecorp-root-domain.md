# ECORP Root Domain Deployment

## Overview

The ECORP root domain is the first Active Directory domain deployed in the lab. It forms the root of the Active Directory forest and provides the foundation upon which the remaining domains are built.

```
Forest
└── ecorp.lab
    └── ecoin.ecorp.lab
```

ECORP represents the parent company in the simulated enterprise environment, while ECOIN represents a subsidiary business operating within the same forest.

---

## Server Information

| Setting | Value |
|---------|-------|
| Hostname | ECORP-DC01 |
| Domain | ecorp.lab |
| Forest | ecorp.lab |
| IP Address | 172.16.202.10 |
| Gateway | 172.16.202.1 |
| Preferred DNS | 127.0.0.1 (after promotion) |
| Operating System | Windows Server 2019 Datacenter |

---

## Initial Network Configuration

Before promoting the server to a domain controller:

| Setting | Value |
|---------|-------|
| IP Address | 172.16.202.10 |
| Subnet Mask | 255.255.255.0 |
| Gateway | 172.16.202.1 |
| Preferred DNS | 172.16.201.1 (temporary) |

The temporary DNS configuration allowed the server to resolve names while the Active Directory DNS service was not yet installed.

After domain promotion, Windows automatically configured the DNS client to use the local DNS service (127.0.0.1).

---

## Installing Active Directory

The Active Directory Domain Services role was installed using Server Manager.

Following installation, the server was promoted as:

- A new forest
- Root domain: **ecorp.lab**
- DNS Server installed
- Global Catalog enabled

---

## Post-Promotion Validation

The following commands were used to verify the installation.

### Confirm hostname

```cmd
hostname
```

Expected output:

```
ECORP-DC01
```

---

### Confirm current domain

```cmd
echo %USERDNSDOMAIN%
```

Expected output:

```
ECORP.LAB
```

---

### Confirm current user

```cmd
whoami
```

Expected output:

```
ecorp\administrator
```

---

### Verify Domain Controller discovery

```cmd
nltest /dsgetdc:ecorp.lab
```

Expected result:

- Domain controller located
- DNS working
- Global Catalog present

---

### Verify Active Directory

```powershell
Get-ADForest
Get-ADDomain
```

Expected values:

Forest:

```
ecorp.lab
```

Domain:

```
ecorp.lab
```

---

## DNS Configuration

Once promoted, ECORP-DC01 became authoritative for:

- ecorp.lab
- _msdcs.ecorp.lab
- ForestDnsZones
- DomainDnsZones

The server provides DNS services for all domain controllers within the forest.

---

## Notes

During DNS validation (`dcdiag /test:dns`), warnings relating to Internet root servers were observed.

Example:

```
PTR record query for 127.0.0.1 failed
```

These warnings are expected in an isolated lab environment and did not affect Active Directory functionality.

No remediation was required.

---

## Lessons Learned

The root domain should always be deployed before any child domains.

Successful validation of:

- DNS
- Active Directory
- Domain Controller services

greatly simplifies deployment of additional domains within the forest.