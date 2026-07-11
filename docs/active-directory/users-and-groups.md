# Users and Groups

## Overview

This document records the users, groups, and administrative accounts created within the Active Directory lab.

As the lab evolves, additional users and security groups will be added to simulate a realistic enterprise environment.

---

# Domains

The Active Directory forest currently consists of:

| Domain | Purpose |
|---------|---------|
| `ecorp.lab` | Root domain |
| `ecoin.ecorp.lab` | Child domain |

---

# Built-in Administrative Accounts

## ECORP

| Account | Description |
|----------|-------------|
| `Administrator` | Built-in Enterprise Administrator for the root domain |

---

## ECOIN

| Account | Description |
|----------|-------------|
| `Administrator` | Built-in Domain Administrator for the child domain |

---

# Standard Users

## ECOIN Domain

| Display Name | Username | Purpose |
|--------------|----------|---------|
| Rachel Lin | `rlin` | Standard domain user used throughout the lab |

---

# Administrative Groups

Examples of built-in Active Directory groups include:

| Group | Purpose |
|-------|---------|
| Domain Admins | Full administrative control of the domain |
| Enterprise Admins | Administrative control of the forest |
| Domain Users | Default group for standard user accounts |
| Domain Computers | Computer accounts joined to the domain |
| Domain Controllers | Domain controller computer accounts |

---

# Local Groups

Some administration is performed using local groups on workstations.

### Remote Desktop Users

Users added to this group are permitted to establish Remote Desktop sessions.

Example:

| Computer | Group Member |
|----------|--------------|
| ECOIN-WRK-RLIN | `ECOIN\rlin` |

This permission was required before Rachel Lin could successfully connect using Remote Desktop.

---

# Naming Convention

The lab follows a simple and consistent naming convention.

## Usernames

```
firstname initial + surname
```

Example:

```
Rachel Lin
↓

rlin
```

---

## Computer Names

### Domain Controllers

```
<DOMAIN>-DC01
```

Examples:

```
ECORP-DC01
ECOIN-DC01
```

### Workstations

```
<DOMAIN>-WRK-<USER>
```

Example:

```
ECOIN-WRK-RLIN
```

---

# User Creation

Users can be created using:

- Active Directory Users and Computers (ADUC)
- Active Directory Administrative Center
- PowerShell

Example:

```powershell
New-ADUser
```

---

# Verification

List users:

```powershell
Get-ADUser -Filter *
```

Retrieve a specific user:

```powershell
Get-ADUser rlin
```

List group membership:

```powershell
Get-ADPrincipalGroupMembership rlin
```

---

# Lessons Learned

The first standard user created in the lab was **Rachel Lin (`rlin`)**.

This account was used to:

- Join the Windows workstation to the domain.
- Log on to the workstation as a standard domain user.
- Test Remote Desktop access.
- Simulate a typical enterprise employee account.

Using a standard user instead of the built-in Administrator better reflects real-world enterprise environments, where administrative accounts are reserved for privileged tasks.