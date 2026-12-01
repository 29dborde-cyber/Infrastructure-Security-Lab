# Lab Architecture — Progressive Build

## 1. Design objective

Build a small, functional infrastructure environment on the existing Proxmox host. Add one capability at a time and document its configuration, validation and security implications.

This is a learning lab, not a production network. The initial design deliberately avoids unnecessary routers, security products and network zones.

## 2. Confirmed environment

| Component | Confirmed information |
|---|---|
| Primary host | Desktop with 16 GB RAM |
| Hypervisor | Proxmox VE 9.3.1 installed bare metal |
| Admin workstation | Windows 10 laptop |
| Laptop memory | Latest clarification says 12 GB; verify because an earlier assessment said 8 GB |
| Laptop storage | Limited |
| Desktop CPU, storage and NIC count | Not yet verified |

All planned network devices and servers are intended to run as VMs inside Proxmox. The home router is the upstream internet gateway and acts as the lab's ISP-side connection.

The user has MikroTik CHR R1, MikroTik CHR R2 and OPNsense VM in mind. All are virtual. MikroTik CHR instances are deferred from the initial build so the first routing and firewall path remains easy to understand. They will be introduced later for real-world RouterOS configuration, routing protocols and branch-network scenarios.

## 3. Phase 1 target topology

This is a conceptual target only. It does not describe the current Proxmox bridge configuration, which must be inspected before changes.

```text
                  INTERNET
                      |
                HOME ROUTER
             (upstream / ISP side)
                      |
          Existing Proxmox host uplink
                      |
                  PROXMOX VE
                      |
             Isolated lab connection
                      |
                  OPNsense
              (lab gateway/firewall)
                      |
               Initial lab LAN
                      |
          +-----------+-----------+
          |           |           |
       Windows     Ubuntu      Windows
       Server      Server      Client
       AD/DNS      Linux       Domain joined
          |
       (Later)
       DC2, Web, SQL, Wazuh,
       Suricata, Kali, MikroTik CHR
```

Important: the physical/virtual attachment of the OPNsense WAN interface and the exact bridge design are not finalized. The existing Proxmox management bridge must not be repurposed or changed without inspecting the live configuration and confirming a recovery path.

## 4. Initial component responsibilities

| Component | Phase 1 responsibility |
|---|---|
| Proxmox VE | Hypervisor, VM lifecycle and virtual networking |
| Home router | Upstream connectivity to the internet |
| OPNsense VM | Lab firewall and gateway; controlled lab egress |
| Windows Server VM | Initially AD DS and DNS; DHCP can be evaluated after core DNS/domain operation |
| Ubuntu Server VM | Linux administration, SSH, services, permissions and logs |
| Windows client VM | Domain-joined user endpoint and client-side testing |
| Windows 10 laptop | Administration workstation for Proxmox UI, SSH, documentation and local tools |

## 5. Initial networking principles

1. Preserve the existing Proxmox management network and management IP.
2. Build a separate lab network/bridge only after inspecting the current host configuration.
3. Use the home router as the upstream gateway; do not treat it as an internal lab router.
4. Place OPNsense between the lab and its upstream path when the topology has been validated.
5. Start with one lab LAN. Introduce separate user, server, application, security and testing zones only when there is a clear exercise that needs them.
6. Do not assume that a separate IP subnet by itself provides isolation; virtual switching and firewall policy must enforce the boundary.
7. Avoid inbound port forwarding from the home router to lab services. Lab internet access should be outbound and controlled.
8. Check that the chosen lab subnet does not overlap with the home LAN, VPN routes or other connected networks.

## 6. Phase 1 VM inventory

These are provisional starting estimates, not instructions to create VMs immediately. Confirm CPU, physical disk capacity, storage backend, available space, guest OS requirements and Proxmox overhead first.

| VM | Initial planning RAM | Planning vCPU | Role |
|---|---:|---:|---|
| OPNsense | 1–2 GB | 2 | Firewall/gateway |
| Windows Server | 4 GB | 2 | AD DS and DNS |
| Ubuntu Server | 2 GB | 2 | Linux administration |
| Windows client | 3–4 GB | 2 | Domain endpoint |

The combined allocation is not a recommendation to run every VM concurrently. The host has 16 GB RAM, so run only the guests needed for the current exercise and leave memory for Proxmox and host services. Windows 11 guest suitability depends on the available host resources and guest requirements; verify before choosing the client OS.

### Deferred components

| Component | Why deferred |
|---|---|
| Second Domain Controller | Add after AD DS, DNS and domain client operation are understood |
| MikroTik CHR R1/R2 | Add as a separate RouterOS routing module after basic gateway/firewall operation |
| Wazuh | Resource intensive; add after core logging and sizing review |
| Suricata | Add after deciding how the sensor will receive relevant traffic |
| Kali Linux | Add when isolated, authorized targets and test scenarios are ready |
| Web and SQL servers | Add as a separate application-tier exercise after core network and identity services |
| VLANs / multiple security zones | Add incrementally when there is a specific segmentation objective |

## 7. Network inspection before implementation

Run these read-only commands on the Proxmox host and review the output locally:

```bash
ip -br addr
ip route
bridge link
cat /etc/network/interfaces
free -h
lsblk
df -h
pvesm status
```

Record only sanitized information in GitHub:

- Interface names and whether they are physical or bridges.
- Which bridge currently carries Proxmox management.
- Management subnet and default-gateway relationship (redact public or sensitive addresses).
- Available memory.
- Disk model/capacity at a high level and storage backend.
- Available storage capacity.
- Existing VM inventory and allocated resources.

Do not publish credentials, keys, tokens, public IPs, MAC addresses or complete unredacted network configuration.

## 8. Later expansion path

Expand only after the prior stage is working and documented:

- **Stage 2 — Identity and endpoint security:** GPO, account separation, auditing, Windows Defender Firewall, Linux hardening and secure SSH.
- **Stage 3 — Application infrastructure:** Web server and SQL server, with restricted web-to-database access.
- **Stage 4 — Security monitoring:** Sysmon, Wazuh and Windows/Linux log collection.
- **Stage 5 — Network detection:** Suricata and a verified traffic visibility/mirroring design; Wireshark for packet analysis.
- **Stage 6 — RouterOS and advanced routing:** MikroTik CHR R1/R2, static routing, OSPF, VLANs, NAT, branch simulation and failover.
- **Stage 7 — Security testing:** Kali Linux and authorized, isolated application/host targets.

## 9. Completion criteria for Phase 1

- [ ] Proxmox host and existing management network inventoried.
- [ ] CPU, memory, storage backend and free disk capacity recorded.
- [ ] Lab subnet checked for overlap.
- [ ] Isolated lab networking design reviewed before changes.
- [ ] OPNsense deployed with correctly mapped interfaces.
- [ ] Lab client has controlled outbound connectivity if required.
- [ ] Windows Server AD DS and DNS configured and validated.
- [ ] Windows client joined to the domain.
- [ ] Ubuntu Server reachable using controlled administration.
- [ ] Basic firewall and host security controls documented.
- [ ] Configuration, validation and troubleshooting evidence committed to GitHub.
