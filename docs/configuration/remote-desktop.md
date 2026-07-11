# Remote Desktop Configuration

## Overview

Remote Desktop Protocol (RDP) is used throughout the lab to administer Windows systems from other hosts, including the Kali attack machine.

The lab uses RDP to simulate remote administration of workstations and servers in an enterprise environment.

---

## Enabling Remote Desktop

Remote Desktop can be enabled using the Windows GUI:

```
Settings
    → System
        → Remote Desktop
            → Enable Remote Desktop
```

Alternatively, PowerShell can be used:

```powershell
Set-ItemProperty `
    -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" `
    -Name fDenyTSConnections `
    -Value 0
```

---

## Firewall Configuration

Enabling Remote Desktop automatically enables the required Windows Firewall rules.

Verify using:

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Expected output:

- Remote Desktop - User Mode (TCP-In)
- Remote Desktop - User Mode (UDP-In)

Both should be enabled.

---

## Verify the RDP Service

Confirm that the service is listening:

```powershell
Get-NetTCPConnection -LocalPort 3389
```

Expected output:

```
State : Listen
LocalPort : 3389
```

---

## User Permissions

Only members of the following groups can connect using RDP:

- Administrators
- Remote Desktop Users

To view members:

```powershell
Get-LocalGroupMember "Remote Desktop Users"
```

To add a domain user:

```powershell
Add-LocalGroupMember `
    -Group "Remote Desktop Users" `
    -Member "ECOIN\rlin"
```

---

## Verify Domain Membership

Before troubleshooting RDP, confirm the workstation is correctly joined to the domain.

```cmd
whoami
```

Example:

```
ecoin\rlin
```

Verify the current domain:

```cmd
systeminfo | findstr /B /C:"Domain"
```

Example:

```
Domain: ecoin.ecorp.lab
```

Verify domain controller discovery:

```cmd
nltest /dsgetdc:ecoin.ecorp.lab
```

---

## Connectivity Testing

Verify the RDP port is reachable from Kali:

```bash
nc -zv 172.16.201.101 3389
```

Expected output:

```
3389 open
```

This confirms:

- Routing is functioning.
- Firewall rules permit the connection.
- The RDP service is listening.

---

## Troubleshooting

### Issue 1 – Connection Failed

Initially, FreeRDP reported:

```
ERRCONNECT_CONNECT_TRANSPORT_FAILED
```

Investigation showed:

- Routing between ATTACK and ECOIN had not yet been configured.
- A dedicated transit network and static routes resolved the issue.

---

### Issue 2 – Kerberos Errors

FreeRDP initially reported:

```
Cannot find KDC for realm ECOIN.ECORP.LAB
```

This occurred because Kali was using the ATTACK pfSense (`172.16.200.1`) as its DNS server.

The ECOIN Active Directory DNS server was queried directly to verify that Kerberos SRV records existed:

```bash
nslookup -type=SRV _kerberos._tcp.ecoin.ecorp.lab 172.16.201.10
```

The query returned the expected domain controller, confirming that Active Directory DNS was functioning correctly.

---

### Issue 3 – User Not Authorized

Even after connectivity and DNS issues were resolved, the RDP connection was immediately closed.

Verification showed:

- TCP port 3389 was open.
- The Remote Desktop service was listening.
- Windows Firewall rules were enabled.

The remaining issue was user authorization.

Running:

```powershell
Get-LocalGroupMember "Remote Desktop Users"
```

returned no members.

After adding the domain user:

```powershell
Add-LocalGroupMember `
    -Group "Remote Desktop Users" `
    -Member "ECOIN\rlin"
```

Remote Desktop connections succeeded immediately.

---

## Lessons Learned

A successful RDP deployment depends on several independent components:

- IP connectivity
- Routing
- Firewall rules
- DNS resolution
- Domain controller discovery
- RDP service availability
- User authorization

Testing each layer individually made it possible to isolate the problem quickly.

In this case, the final issue was not networking but insufficient local permissions, as the domain user had not yet been granted the right to log on using Remote Desktop.