# Infrastructure Security Lab

A practical, progressively built enterprise-style lab for learning infrastructure administration and security engineering.

## Lab objectives

- Build and troubleshoot core network services.
- Administer Windows Server, Active Directory, DNS and Group Policy.
- Administer Linux servers, SSH, services, permissions and logs.
- Implement network segmentation, firewall policy and host hardening.
- Progress toward centralized logging, SIEM, IDS/IPS and vulnerability management.
- Document configurations, test results, security decisions and troubleshooting.

## Current lab environment

| Component | Current information |
|---|---|
| Primary host | Desktop, 16 GB RAM |
| Hypervisor | Proxmox VE 9.3.1, bare metal |
| Secondary workstation | Older Windows 10 laptop; user reports 12 GB RAM in latest hardware note |
| Laptop storage | Limited |
| Desktop CPU and storage | To be verified before final resource allocation |

> Hardware note: An earlier assessment selected 8 GB for the laptop, while the later written clarification says 12 GB. Treat 12 GB as provisional until verified. Do not assume desktop CPU, disk capacity, storage type or network-interface count.

## Documentation map

- [Lab architecture and resource plan](docs/lab-architecture.md)
- [30-day learning and execution plan](docs/30-day-plan.md)
- [Core concepts and official references](docs/core-concepts-and-resources.md)

## Operating principles

1. Inspect the existing Proxmox configuration before making changes.
2. Preserve the current Proxmox management connection.
3. Keep lab networks isolated from the home/production network.
4. Do not expose lab management interfaces or vulnerable targets directly to the internet.
5. Use snapshots/backups before significant configuration changes.
6. Allocate resources according to measured host capacity; do not overcommit critical workloads.
7. Use official vendor documentation and protocol standards as primary references.
8. Record commands, expected results, actual results and troubleshooting notes.

## Learning workflow

For each topic:

1. Understand the underlying concept.
2. Implement it in the lab.
3. Validate normal operation.
4. Apply a relevant security control.
5. Test failure or misconfiguration safely.
6. Troubleshoot and document the result.
7. Explain the design and trade-offs.

## Scope

This repository is limited to technical learning, lab architecture, infrastructure administration, security controls, practical exercises and technical documentation.
