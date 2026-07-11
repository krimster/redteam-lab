# Active Directory Design

## Overview

The lab implements a multi-domain Active Directory forest to simulate a small enterprise environment.

The forest consists of a single root domain (`ecorp.lab`) and one child domain (`ecoin.ecorp.lab`).

This design provides realistic administrative boundaries while allowing resources to be shared through the forest trust established automatically during child domain creation.

## Forest Structure

```text
ecorp.lab
│
└── ecoin.ecorp.lab
```

### Forest Root

| Property | Value |
|----------|-------|
| Forest Name | ecorp.lab |
| Forest Functional Level | Windows Server 2016 |
| Root Domain | ecorp.lab |

### Child Domain

| Property | Value |
|----------|-------|
| DNS Name | ecoin.ecorp.lab |
| Parent Domain | ecorp.lab |
| Forest | ecorp.lab |

## Domain Controllers

| Server | Domain | Roles |
|---------|--------|-------|
| ECORP-DC01 | ecorp.lab | Root Domain Controller, DNS, Global Catalog |
| ECOIN-DC01 | ecoin.ecorp.lab | Child Domain Controller, DNS, Global Catalog |

## DNS Architecture

Each Active Directory domain hosts its own integrated DNS zone.

| Domain | DNS Server |
|---------|------------|
| ecorp.lab | ECORP-DC01 |
| ecoin.ecorp.lab | ECOIN-DC01 |

Active Directory-integrated DNS enables automatic registration of domain controllers, Kerberos services, LDAP records and client records.

## Authentication

Clients authenticate against the domain controller for their own domain.

Examples:

- ECOIN users authenticate to ECOIN-DC01.
- ECORP users authenticate to ECORP-DC01.

Authentication between domains is possible through the automatic two-way transitive trust created within the forest.

## Trust Relationships

```text
Forest

ecorp.lab
    ▲
    │
Automatic Parent / Child Trust
    │
    ▼
ecoin.ecorp.lab
```

The trust is:

- Automatic
- Two-way
- Transitive

No manual trust configuration is required.

## Administrative Model

Administrative responsibilities are separated between domains.

### ECORP

Responsible for:

- Forest administration
- Schema
- Enterprise administration
- Root DNS

### ECOIN

Responsible for:

- User administration
- Workstations
- Group Policy
- Child domain resources

This separation mirrors how many enterprise environments delegate administration to business units while maintaining centralised forest management.

## Current Environment

| Object | Status |
|---------|--------|
| Forest | Operational |
| Root Domain | Operational |
| Child Domain | Operational |
| DNS | Operational |
| Domain Join | Verified |
| RDP | Verified |
| Inter-domain Name Resolution | Verified |

## Validation

The deployment has been verified using the following commands:

```powershell
Get-ADForest
```

```powershell
Get-ADDomain
```

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

```cmd
nltest /dsgetdc:ecorp.lab
```

All commands returned successful results after the child domain deployment.


## Deployment Considerations

Domain controllers were deployed from a generalized Windows Server template that had been prepared using Sysprep.

This ensured that each virtual machine received a unique machine SID and computer identity prior to Active Directory promotion.

Using generalized templates avoids replication and authentication issues that can occur when cloning existing domain controllers.