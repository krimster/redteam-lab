# Red Team Lab

## Overview

This repository documents the design, implementation, and maintenance of my personal Red Team laboratory built in Proxmox.

The objective of this project is to build a realistic enterprise environment for learning, testing, and documenting offensive security techniques in a safe and isolated environment.

Rather than simply following a course, this lab is being designed as a long-term platform that can be expanded over time with additional infrastructure, Active Directory services, command-and-control frameworks, vulnerable systems, and defensive controls.

The repository serves both as technical documentation for the lab and as a record of the engineering decisions made while building it.

---

## Objectives

* Build a multi-network enterprise lab using Proxmox.
* Design segmented networks using pfSense firewalls.
* Deploy multiple Active Directory domains.
* Practice realistic Red Team techniques in a controlled environment.
* Learn enterprise networking, routing, firewalling, and Windows infrastructure.
* Document architecture, troubleshooting, and design decisions.
* Maintain the lab as an evolving long-term project.

---

## Current Architecture

The lab currently consists of three isolated environments connected through pfSense firewalls.

* **ATTACK** – Red Team infrastructure and operator workstations.
* **ECOIN** – Simulated corporate environment.
* **ECORP** – Parent Active Directory environment.

Each environment is independently routed and managed, allowing realistic network segmentation and controlled communication between networks.

---

## Technologies

* Proxmox VE
* pfSense
* Windows Server 2019
* Windows 10 / Windows 11
* Kali Linux
* Active Directory Domain Services
* DNS
* DHCP
* Mythic C2 (planned)
* Apollo Agent (planned)

---

## Repository Structure

* **architecture/** — Network diagrams and IP addressing.
* **pfsense/** — Firewall configuration and routing.
* **active-directory/** — Domain deployment and trust relationships.
* **mythic/** — Command-and-control configuration.
* **notes/** — Troubleshooting notes and lessons learned.
* **screenshots/** — Supporting images used throughout the documentation.

---

## Design Principles

The lab is built around a few guiding principles:

* Keep each network logically separated.
* Document every architectural decision.
* Prefer maintainable solutions over quick fixes.
* Treat the lab as production infrastructure rather than a collection of virtual machines.
* Continuously improve the design as new technologies are introduced.

---

## Project Status

The lab is under active development and will continue to evolve as additional services, domains, attack infrastructure, and scenarios are added.
