# Proxmox Windows Server Template

## Overview

This document describes the process used to create a reusable Windows Server 2019 template for Proxmox.

The template is generalized using Microsoft's Sysprep utility before conversion into a Proxmox template. This ensures every cloned virtual machine receives a unique machine identity during its first boot.

---

## Why Sysprep?

Windows installations contain machine-specific information including:

- Machine SID
- Computer identity
- Windows activation state
- Event logs
- Hardware information
- Cached configuration

Cloning a Windows installation without first running Sysprep can result in:

- Duplicate machine identities
- Active Directory deployment failures
- Authentication problems
- Replication issues
- Unpredictable behaviour when promoting domain controllers

Generalizing the image removes this information and prepares Windows for first boot.

---

## Template Creation Process

1. Install Windows Server 2019.
2. Install VirtIO drivers.
3. Install QEMU Guest Agent.
4. Install Windows Updates.
5. Remove temporary files (optional).
6. Run Sysprep using the Generalize option.
7. Shut down the virtual machine.
8. Convert the VM into a Proxmox template.

---

## Running Sysprep

Launch:

```text
C:\Windows\System32\Sysprep\Sysprep.exe
```

Select:

- Enter System Out-of-Box Experience (OOBE)
- Generalize ✔
- Shutdown

After the VM powers off, convert it into a Proxmox template.

---

## Deploying New Virtual Machines

New servers should always be deployed by cloning the generalized template.

After the first boot:

1. Complete the Windows Out-of-Box Experience (OOBE).
2. Configure the Administrator password.
3. Rename the server.
4. Configure networking.
5. Install server roles as required.
6. Join or create an Active Directory domain.

---

## Validation

After cloning a new server, verify:

```cmd
hostname
```

```cmd
whoami
```

```cmd
wmic useraccount where name='Administrator' get sid
```

The machine SID should be different from every other server in the environment.

---

## Lessons Learned

During the initial deployment, virtual machines were cloned from a Windows installation that had **not** been generalized.

Although the cloned servers appeared to function correctly, both machines shared the same machine SID. This caused repeated failures when creating the child Active Directory domain, producing errors such as:

- "Verification of user credential permissions failed."
- "The server is not operational."

The issue was resolved by recreating the Windows template, running Sysprep with the **Generalize** option, and redeploying all domain controllers from the new template.

This experience highlighted the importance of preparing Windows images correctly before using them as deployment templates.


## Best Practices

- Never promote a VM cloned from a non-generalized template.
- Keep the template powered off after Sysprep.
- Apply Windows Updates before creating the template.
- Install VirtIO drivers and the QEMU Guest Agent before Sysprep.
- Configure networking after cloning, not in the template.
- Perform role-specific configuration only after the VM has been deployed.