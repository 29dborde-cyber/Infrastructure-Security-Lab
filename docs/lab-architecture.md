# Lab Architecture and Resource Plan

## 1. Design decisions

- **Primary hypervisor:** Existing desktop running Proxmox VE 9.3.1 on bare metal.
- **Primary host memory:** 16 GB RAM.
- **Secondary workstation:** Older Windows 10 laptop, limited disk; latest user clarification says 12 GB RAM (verify because an earlier assessment said 8 GB).
- **No replacement hypervisor:** Keep the existing Proxmox installation.
- **No destructive changes:** Inspect and document current network/storage configuration before editing it.

The desktop is the primary VM host because it has more memory and already runs Proxmox. Use the laptop as an administration workstation for the Proxmox web UI, SSH, browser-based consoles and documentation. Do not make the laptop a VM host unless a later resource assessment justifies it.

## 2. Logical target topology

The following is a target design, not a statement that these bridges or VLANs already exist.

```text
                         Internet
                            |
                     Existing home router
                            |
                 Existing Proxmox management NIC
                            |
                       Proxmox VE
                       Desktop host
                            |
             +--------------+----------------+
             |                               |
       Management network              Isolated lab bridge
       Existing connection                    |
             |                              pfSense
       Laptop / admin UI                       |
                                      +-------+--------+
                                      |       |        |
                                    USERS  SERVERS  SECURITY
                                      |       |        |
                                   Win 11  Windows   Wazuh
                                   client  Server     (later)
                                           AD DS
                                           DNS
                                             |
                                         Ubuntu
                                         Server
```

### Network zones and addressing proposal

These subnets are proposed for the isolated lab. Confirm they do not overlap with the existing home LAN, VPN routes or other networks before use.

| Zone | Proposed subnet | Gateway | Purpose |
|---|---|---|---|
| Management | 192.168.10.0/24 | Existing management gateway; do not change | Proxmox administration |
| Users | 192.168.20.0/24 | 192.168.20.1 | Windows client network |
| Servers | 192.168.30.0/24 | 192.168.30.1 | Domain Controller and Linux server |
| Security | 192.168.40.0/24 | 192.168.40.1 | Monitoring and security tools |

Example lab addresses:

| Device | Proposed address |
|---|---|
| pfSense user interface | 192.168.20.1 |
| pfSense server interface | 192.168.30.1 |
| pfSense security interface | 192.168.40.1 |
| Windows Server / Domain Controller | 192.168.30.10 |
| Ubuntu Server | 192.168.30.20 |
| Windows client | 192.168.20.10 |
| Wazuh server (later) | 192.168.40.10 |

The management subnet is not to be reconfigured as part of the initial lab build. Use a dedicated isolated bridge and firewall-controlled interfaces for lab traffic. A separate IP subnet alone does not provide isolation; enforce separation with virtual switching and firewall rules.

## 3. Proxmox network design

A possible naming convention is:

- Existing management bridge: retain its current name and configuration (often `vmbr0`, but verify).
- Isolated lab bridge: create only after inspecting the host; a proposed name is `vmbr1`.
- pfSense WAN-side virtual NIC: connect only to a deliberately selected upstream network if outbound access is required.
- pfSense LAN-side virtual NICs: connect to isolated lab networks.

Do not assume the current host uses `vmbr0`, a particular physical NIC, or a particular storage backend. Inspect first:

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

These are inspection commands. Do not paste unredacted public IPs, credentials, tokens or sensitive network details into public documentation.

## 4. VM inventory and staged resource allocation

The allocations below are planning values. Confirm guest OS requirements, available physical memory, CPU capability and disk capacity before creating VMs.

| VM | vCPU | Initial RAM | Virtual disk | Role |
|---|---:|---:|---:|---|
| pfSense | 2 | 1 GB | 16 GB | Lab routing and firewall |
| Windows Server | 2 | 4 GB | 80 GB | AD DS, DNS, Group Policy |
| Windows 11 client | 2 | 4 GB | 64 GB | Domain-joined endpoint |
| Ubuntu Server | 2 | 2 GB | 32 GB | Linux server and services |
| Wazuh | 2–4 | 6–8 GB | 100 GB+ | SIEM, introduced later |

### 16 GB host operating strategy

Do not run every VM at once. Keep memory for Proxmox, filesystem/cache and host services. Avoid memory overcommit for critical Windows workloads.

Suggested staged use:

- **Stage A:** Proxmox inspection and isolated bridge preparation; no guest workload required.
- **Stage B:** Windows Server (4 GB) plus Windows client (4 GB) for AD exercises; start pfSense only when required and account for host overhead.
- **Stage C:** Windows Server (4 GB) plus Ubuntu (2 GB); stop the Windows client when not needed. Run pfSense (1 GB) only for routing exercises.
- **Stage D:** Security exercises with a carefully selected subset of guests. Wazuh is deferred until memory capacity is available, other guests are stopped, or a second host/cloud resource is approved.

A full Wazuh deployment alongside all infrastructure VMs is not the initial 16 GB host target. Review current Wazuh sizing guidance before deployment.

## 5. Storage policy

Before provisioning, inspect:

- Physical disk capacity and health.
- Proxmox storage backend (LVM-thin, ZFS, directory or other).
- Available capacity and existing usage.
- SSD/HDD characteristics.
- Backup destination and recovery method.

Use appropriately sized virtual disks and monitor actual consumption. Thin provisioning does not remove the need for sufficient physical free space. Do not consume all free storage with preallocated virtual disks or snapshots.

## 6. Security boundaries

- Keep Proxmox management reachable only from the trusted management network.
- Do not expose Proxmox, pfSense management, RDP, SSH or SIEM dashboards directly to the public internet.
- Keep intentionally vulnerable targets on isolated networks without unrestricted outbound access.
- Default-deny inter-zone traffic; add only documented, required flows.
- Permit DNS, domain authentication, management and monitoring traffic only where required.
- Use snapshots before risky changes and maintain backups outside the VM's own virtual disk.
- Never test against systems or networks without explicit authorization.

## 7. Build sequence

1. Inventory host CPU, RAM, disks, NICs, bridges, routes and storage.
2. Confirm current management access and recovery path.
3. Check proposed lab subnets for overlap.
4. Create an isolated virtual bridge without altering management networking.
5. Deploy pfSense with carefully mapped virtual NICs.
6. Create server and user networks and validate isolation.
7. Deploy Windows Server and configure AD DS/DNS.
8. Deploy Windows client and join the domain.
9. Deploy Ubuntu and configure secure administration.
10. Add host logging, Sysmon and Wazuh/Suricata in later phases.

## 8. Validation checklist

- [ ] Proxmox management access remains available.
- [ ] Lab bridge is isolated from the management bridge.
- [ ] Lab subnets do not overlap existing networks.
- [ ] pfSense interfaces are mapped correctly.
- [ ] Default-deny firewall policy is in place.
- [ ] Only required inter-zone traffic is allowed.
- [ ] Windows client resolves the AD DNS zone and joins the domain.
- [ ] Linux server has controlled network and SSH access.
- [ ] Logs are generated and can be inspected.
- [ ] Backup and restore procedure is tested.
