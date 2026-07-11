# Computers

## Overview

This document records the computer accounts joined to the Active Directory environment.

As additional servers and workstations are deployed, they will be added to this inventory.

---

# Naming Convention

The lab follows a consistent naming convention.

## Domain Controllers

```
<DOMAIN>-DC01
```

Examples:

| Computer | Domain |
|----------|---------|
| ECORP-DC01 | ecorp.lab |
| ECOIN-DC01 | ecoin.ecorp.lab |

---

## Workstations

```
<DOMAIN>-WRK-<USER>
```

Example:

| Computer | Assigned User |
|----------|---------------|
| ECOIN-WRK-RLIN | Rachel Lin |

---

# Computer Inventory

## ECORP Domain

| Computer | Role | IP Address |
|----------|------|------------|
| ECORP-DC01 | Root Domain Controller | 172.16.202.10 |

---

## ECOIN Domain

| Computer | Role | IP Address |
|----------|------|------------|
| ECOIN-DC01 | Child Domain Controller | 172.16.201.10 |
| ECOIN-WRK-RLIN | Windows 10 Workstation | DHCP |

---

# Joining a Computer to the Domain

Before a workstation can join the domain:

- DNS must point to the domain controller.
- The workstation must be able to locate a domain controller.
- Network connectivity must be available.

Verification:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

---

## Domain Join

The workstation joined:

```
ecoin.ecorp.lab
```

using the standard domain user:

```
ECOIN\rlin
```

A reboot completed the domain join.

---

## Verification

Confirm the workstation is joined to the domain:

```cmd
systeminfo | findstr /B /C:"Domain"
```

Expected output:

```
Domain: ecoin.ecorp.lab
```

Display the current user:

```cmd
whoami
```

Example:

```
ecoin\rlin
```

Display computer information:

```powershell
Get-ADComputer -Filter *
```

Retrieve a specific computer:

```powershell
Get-ADComputer ECOIN-WRK-RLIN
```

---

# Remote Administration

The workstation has Remote Desktop enabled for administration.

The domain user `ECOIN\rlin` was added to the local **Remote Desktop Users** group to permit remote logon.

---

# Lessons Learned

Several issues were encountered during the first domain join:

- The workstation initially used the pfSense firewall for DNS rather than the Active Directory DNS server.
- DHCP was updated so that clients automatically received the ECOIN domain controller as their DNS server.
- Routing between the ATTACK and ECOIN networks was implemented using a dedicated transit network.
- Remote Desktop required both network connectivity and appropriate local group membership before successful logon was possible.

These changes established a functioning domain-joined workstation suitable for future administration and security testing.