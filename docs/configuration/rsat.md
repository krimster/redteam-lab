# Remote Server Administration Tools (RSAT)

## Overview

Remote Server Administration Tools (RSAT) provide the management consoles and PowerShell modules required to administer Windows Server roles from a Windows workstation.

Rather than logging on to a domain controller for every administrative task, RSAT allows administrators to manage Active Directory and other server roles remotely.

This is considered a security best practice, as it reduces interactive logons to domain controllers.

---

## Purpose

Within this lab, RSAT is installed on the ECOIN Windows 10 workstation to allow domain administration without requiring an RDP session to the domain controller.

Typical administrative tasks include:

- Managing Active Directory Users and Computers
- Managing DNS
- Managing Group Policy
- Managing DHCP
- Managing Certificate Services
- Executing Active Directory PowerShell cmdlets

---

## Installation

RSAT can be installed from an elevated PowerShell prompt.

Install all available RSAT components:

```powershell
Get-WindowsCapability -Name RSAT* -Online |
    Add-WindowsCapability -Online
```

Alternatively, install only Active Directory tools:

```powershell
Add-WindowsCapability `
    -Online `
    -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

---

## Verify Installation

List installed RSAT components:

```powershell
Get-WindowsCapability -Name RSAT* -Online
```

Installed features should report:

```
State : Installed
```

---

## Launching the Tools

Once installed, RSAT tools are available from the Windows Start Menu.

Examples include:

- Active Directory Users and Computers
- Active Directory Administrative Center
- DNS Manager
- Group Policy Management
- DHCP Manager

PowerShell modules are also installed automatically.

---

## Active Directory PowerShell

Verify the Active Directory module is available:

```powershell
Get-Module ActiveDirectory -ListAvailable
```

Import the module:

```powershell
Import-Module ActiveDirectory
```

Example commands:

```powershell
Get-ADUser rlin
```

```powershell
Get-ADComputer
```

```powershell
Get-ADGroup
```

```powershell
Get-ADOrganizationalUnit
```

---

## Why RSAT?

Without RSAT, administrators typically manage Active Directory by connecting directly to a domain controller using Remote Desktop.

While this works in a lab environment, enterprise environments generally avoid using domain controllers as daily administration workstations.

Installing RSAT allows administration to be performed securely from a standard management workstation while leaving the domain controllers dedicated to directory services.

---

## Lessons Learned

The course introduced RSAT as the preferred method for administering Active Directory.

Although many tasks can be completed directly on a domain controller, using RSAT more closely reflects enterprise administration practices and reduces the need for interactive logons to critical infrastructure.