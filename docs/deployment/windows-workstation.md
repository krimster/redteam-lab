# Windows Workstation Deployment

## Overview

A Windows 10 workstation was deployed to simulate an end-user computer within the ECOIN subsidiary.

The workstation is joined to the **ecoin.ecorp.lab** Active Directory domain and is used throughout the lab to demonstrate:

- Active Directory authentication
- Domain user logons
- Remote Desktop access
- Administrative tooling (RSAT)
- Vulnerable service deployment
- Lateral movement techniques

---

## System Information

| Setting | Value |
|---------|-------|
| Hostname | ECOIN-WRK-RLIN |
| Operating System | Windows 10 |
| Domain | ecoin.ecorp.lab |
| User | rlin |
| IP Address | DHCP |
| Gateway | 172.16.201.1 |
| DNS Server | 172.16.201.10 |

---

## Network Configuration

The workstation receives its network configuration via DHCP from the ECOIN pfSense firewall.

DHCP provides:

- IP Address
- Default Gateway
- DNS Server

The DHCP configuration was updated so that domain clients automatically receive the Active Directory DNS server (`172.16.201.10`) instead of the pfSense firewall.

This ensures clients can locate:

- Domain Controllers
- Kerberos services
- LDAP services
- Global Catalog servers

without requiring manual DNS configuration.

---

## Joining the Domain

After renaming the workstation to:

```
ECOIN-WRK-RLIN
```

the machine was joined to:

```
ecoin.ecorp.lab
```

using a domain account with permission to join computers to the domain.

After restarting, the workstation successfully authenticated against the ECOIN Domain Controller.

Verification:

```cmd
systeminfo | findstr Domain
```

Expected:

```
ecoin.ecorp.lab
```

---

## DNS Validation

Successful domain discovery was confirmed using:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

and

```cmd
nslookup ecoin.ecorp.lab
```

Both commands successfully located:

```
ECOIN-DC01
```

---

## Remote Desktop

Remote Desktop was enabled on the workstation.

The Windows firewall automatically enabled the required inbound rules.

Verification:

```powershell
Get-NetTCPConnection -LocalPort 3389
```

Expected:

```
LISTENING
```

---

## RSAT Installation

Remote Server Administration Tools (RSAT) were installed to allow management of Active Directory directly from the workstation.

Installation:

```powershell
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

RSAT provides tools such as:

- Active Directory Users and Computers
- Active Directory Administrative Center
- ADSI Edit
- Active Directory PowerShell Module

---

## Troubleshooting

### Unable to Join the Domain

Initial attempts to join the workstation failed with:

```
The specified domain either does not exist or could not be contacted.
```

Cause:

The workstation was using the pfSense firewall as its DNS server.

Resolution:

Configure DHCP to distribute the Domain Controller (`172.16.201.10`) as the DNS server for all domain clients.

---

### Remote Desktop Connection Failed

After enabling Remote Desktop, TCP port 3389 was reachable but authentication failed.

Testing confirmed:

- Port 3389 open
- RDP service listening
- Firewall rules enabled

The issue was that the standard domain user (`rlin`) did not have permission to log on using Remote Desktop.

Resolution:

Add the user to the local **Remote Desktop Users** group.

```powershell
Add-LocalGroupMember `
    -Group "Remote Desktop Users" `
    -Member "ecoin\rlin"
```

Remote Desktop connections then completed successfully.

---

## Validation

Verify current user:

```cmd
whoami
```

Expected:

```
ecoin\rlin
```

Verify current domain:

```cmd
echo %USERDNSDOMAIN%
```

Expected:

```
ECOIN.ECORP.LAB
```

Verify Domain Controller:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

Verify RDP:

```powershell
Get-NetTCPConnection -LocalPort 3389
```

---

## Lessons Learned

The workstation deployment highlighted several important concepts:

- Active Directory clients should always use Domain Controllers for DNS.
- DHCP is the preferred method of centrally configuring client DNS settings.
- Successful DNS resolution is essential for Kerberos authentication and domain joins.
- Enabling Remote Desktop alone does not grant users permission to log on remotely.
- Standard users must be members of the **Remote Desktop Users** group (or another authorised group) to establish RDP sessions.

The workstation now serves as the primary endpoint for user authentication, administrative tasks, and future offensive security exercises within the lab.