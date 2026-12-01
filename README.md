# Infrastructure Security Lab

A hands-on repository for learning infrastructure administration and security engineering through a small Proxmox-based lab.

## Topic 1 — Lab Foundation and Networking

- [Learning](docs/topic-01/learning.md) — concepts, terminology and core knowledge.
- [Setup](docs/topic-01/setup.md) — lab components, architecture diagram, topology and setup notes.

## Reference

- [Core concepts and official resources](docs/core-concepts-and-resources.md)
- [Build and validation log](docs/build-log.md)

## Current environment

| Component | Current information |
|---|---|
| Primary host | Desktop, 16 GB RAM |
| Hypervisor | Proxmox VE 9.3.1, bare metal |
| Admin workstation | Windows 10 laptop |
| Laptop RAM | Latest clarification says 12 GB; verify because an earlier assessment said 8 GB |
| Laptop storage | Limited |
| Desktop CPU, storage and NICs | To be inspected |

## Documentation method

For each topic, keep two main sections:

1. **Learning** — concepts and technical knowledge.
2. **Setup** — architecture diagram, implementation notes, validation and troubleshooting.

Do not add time-based study plans or broad roadmaps to the topic documentation. Add practical evidence as the lab is actually built.

## Safety principles

- Inspect Proxmox networking, storage and resource usage before making changes.
- Preserve the existing Proxmox management path.
- Keep lab networks separate from the home network except through a deliberately designed gateway path.
- Do not expose management interfaces or vulnerable targets directly to the public internet.
- Do not publish passwords, keys, tokens, public IPs or sensitive configuration.
- Use lab systems only for authorized testing.

This repository contains technical learning and lab documentation only.
