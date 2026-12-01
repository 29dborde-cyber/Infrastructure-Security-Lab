# Infrastructure Security Lab

A progressively built hands-on lab for infrastructure administration and security engineering.

## Purpose

Build a small, working infrastructure environment first. Understand, configure, validate, secure and document each component before adding complexity.

## Current host environment

| Component | Current information |
|---|---|
| Primary host | Desktop, 16 GB RAM |
| Hypervisor | Proxmox VE 9.3.1, bare metal |
| Admin workstation | Windows 10 laptop |
| Laptop RAM | Latest clarification says 12 GB; verify because an earlier assessment said 8 GB |
| Laptop storage | Limited |
| Desktop CPU, storage and NICs | To be inspected before VM sizing and network changes |

## Initial scope — Phase 1

- Existing Proxmox VE host — keep its current management configuration intact.
- One OPNsense VM — lab firewall, introduced after network inspection.
- One Windows Server VM — initially AD DS and DNS.
- One Ubuntu Server VM — Linux administration and hardening.
- One Windows client VM — domain-joined endpoint.
- Kali Linux — introduced when isolated security-testing targets are ready.

Deferred until the foundation is stable: second Domain Controller, MikroTik CHR R1/R2, Wazuh, Suricata, dedicated SQL Server and advanced multi-zone routing.

## Documentation

- [Current lab architecture and phased scope](docs/lab-architecture.md)
- [30-day learning plan](docs/30-day-plan.md)
- [Core concepts and official references](docs/core-concepts-and-resources.md)
- [Phase 1 build checklist](docs/phase-1-build-checklist.md)
- [Build and validation log](docs/build-log.md)

## Working method

Every milestone follows this sequence:

1. Understand the concept.
2. Inspect prerequisites and current state.
3. Plan the smallest safe change.
4. Implement one component.
5. Validate expected behavior.
6. Apply relevant security controls.
7. Record evidence, issues and lessons learned in GitHub.

## Safety and change-control principles

- Inspect Proxmox interfaces, bridges, routes, storage and resource usage before making changes.
- Preserve the existing Proxmox management path. Do not modify it without a verified recovery plan.
- Keep lab networks separate from the home network except through an explicitly designed and controlled gateway path.
- Do not expose Proxmox, firewall management, RDP, SSH, vulnerable targets or monitoring dashboards directly to the public internet.
- Use snapshots/backups before significant guest changes.
- Do not run all planned VMs simultaneously on the 16 GB host.
- Do not publish passwords, keys, tokens, public IPs or unredacted sensitive configuration.
- Use lab systems only for authorized testing.

This repository contains technical learning, lab architecture, implementation notes, validation evidence and security documentation only.
