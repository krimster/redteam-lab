# ECOIN Child Domain Deployment

## Overview

The ECOIN domain was deployed as a child domain of the existing ECORP Active Directory forest.

```
Forest
└── ecorp.lab
    └── ecoin.ecorp.lab
```

The child domain simulates a subsidiary company while sharing the same Active Directory forest as the parent organisation.

---

## Server Information

| Setting | Value |
|---------|-------|
| Hostname | ECOIN-DC01 |
| Domain | ecoin.ecorp.lab |
| Parent Domain | ecorp.lab |
| Forest | ecorp.lab |
| IP Address | 172.16.201.10 |
| Gateway | 172.16.201.1 |
| Preferred DNS | 172.16.202.10 (before promotion) |
| Preferred DNS | 127.0.0.1 (after promotion) |
| Operating System | Windows Server 2019 Datacenter |

---

## Pre-requisites

Before creating the child domain, the following requirements were verified:

- ECORP root domain operational
- DNS resolution working between networks
- Routing configured between ECOIN and ECORP
- Active Directory Domain Services installed
- Enterprise Administrator credentials available
- Time synchronisation functioning correctly

Connectivity tests included:

```cmd
nslookup ecorp.lab
```

```cmd
nltest /dsgetdc:ecorp.lab
```

Both commands completed successfully before promotion.

---

## Installing Active Directory

Install the Active Directory Domain Services role using Server Manager.

After installation, promote the server as:

- Add a new domain to an existing forest
- Child Domain
- Parent Domain:

```
ecorp.lab
```

Child Domain Name:

```
ecoin
```

Resulting FQDN:

```
ecoin.ecorp.lab
```

DNS Server:

- Installed

Global Catalog:

- Enabled

---

## Promotion

The child domain can be created through:

- Server Manager
- PowerShell

PowerShell example:

```powershell
$cred = Get-Credential

Install-ADDSDomain `
    -Credential $cred `
    -NewDomainName "ecoin" `
    -ParentDomainName "ecorp.lab" `
    -InstallDns `
    -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM Password")
```

After successful promotion the server automatically restarts.

---

## Validation

Verify the deployment.

Current user:

```cmd
whoami
```

Expected:

```
ecoin\administrator
```

Current domain:

```cmd
echo %USERDNSDOMAIN%
```

Expected:

```
ECOIN.ECORP.LAB
```

Locate the Domain Controller:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

Expected:

- Domain Controller located
- Global Catalog present
- DNS functioning

---

## Common Deployment Issues

### Initial Promotion Failure

During the first deployment attempt the child domain repeatedly failed to install.

Errors included:

```
The server is not operational.
```

and

```
Verification of user credential permissions failed.
```

The environment appeared healthy:

- DNS working
- Routing working
- Enterprise Admin credentials valid

The problem was eventually traced to the Windows template.

---

### Root Cause

The original Windows Server template had been cloned **without first running Sysprep using the Generalize option**.

Although the servers had:

- different hostnames
- different IP addresses

they originated from the same non-generalized installation.

This caused deployment failures when Active Directory attempted to create the child domain.

---

### Resolution

The issue was resolved by:

1. Deleting both domain controllers.
2. Rebuilding the Windows Server template.
3. Running Sysprep with **Generalize** enabled.
4. Creating fresh virtual machines.
5. Redeploying ECORP.
6. Redeploying ECOIN.

The child domain promotion then completed successfully on the first attempt.

---

## Post-Deployment Checks

Verify Active Directory:

```powershell
Get-ADDomain
```

Verify the forest:

```powershell
Get-ADForest
```

Verify DNS:

```cmd
nslookup ecoin.ecorp.lab
```

Verify authentication:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

All commands should complete successfully.

---

## Lessons Learned

Several important lessons were learned during the deployment:

- Always deploy from a Sysprep-generalized template.
- Verify DNS before promoting a Domain Controller.
- Test routing between networks before creating trust relationships.
- Validate the parent domain before attempting to create a child domain.
- Troubleshoot infrastructure (DNS, routing, connectivity) before assuming Active Directory is at fault.

Although the promotion errors initially appeared to indicate authentication or DNS issues, the underlying cause was the cloned Windows installation. Rebuilding the template correctly resolved the issue completely.


| Attempt                | Result    | Cause                              |
| ---------------------- | --------- | ---------------------------------- |
| Initial deployment     | ❌ Failed  | Template not generalized           |
| Rebuilt template       | ✅ Success | Sysprep (Generalize) used          |
| Child domain promotion | ✅ Success | Fresh unique Windows installation  |
| Domain join tests      | ✅ Success | DNS and routing verified           |
| RDP to workstations    | ✅ Success | User added to Remote Desktop Users |
