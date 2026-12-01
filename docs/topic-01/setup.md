# Topic 1 — Setup

## 1. Objective

Prepare the existing Proxmox host for a small infrastructure-security lab. This document describes the intended topology; it is not authorization to change the current Proxmox network configuration.

## 2. Current environment

| Component | Information |
|---|---|
| Hypervisor | Proxmox VE 9.3.1, bare metal |
| Host memory | 16 GB RAM |
| Admin workstation | Windows 10 laptop |
| Laptop memory | Latest note says 12 GB; verify against earlier 8 GB assessment |
| Upstream network | Home router provides internet connectivity |
| Virtual network devices | OPNsense VM; MikroTik CHR R1/R2 deferred |

Desktop CPU, physical storage, storage backend, free capacity, NIC count and existing bridge configuration must be inspected before VM creation or network changes.

## 3. Initial logical architecture

The home router is the upstream internet gateway (ISP-side connection for this lab). Proxmox hosts the lab VMs. OPNsense will provide the lab firewall/gateway function after the host networking has been inspected and the virtual NIC mapping has been designed.

```text
                  INTERNET
                      |
                +-------------+
                | Home Router |
                | Upstream ISP|
                +-------------+
                      |
              Existing host uplink
                      |
          +---------------------------+
          |         PROXMOX VE        |
          |                           |
          |   Existing management     |
          |   network (PRESERVE)      |
          |                           |
          |   Isolated lab network    |
          |            |              |
          |       +----------+        |
          |       | OPNsense |        |
          |       | Firewall |        |
          |       +----+-----+        |
          |            |              |
          |       Initial lab LAN    |
          |            |              |
          |    +-------+--------+     |
          |    |       |        |     |
          |  Windows Ubuntu  Windows  |
          |  Server  Server   Client  |
          |  AD/DNS  Linux    Domain  |
          |                   joined  |
          |                           |
          |  Later: Kali, Web/SQL,    |
          |  DC2, Wazuh, Suricata,    |
          |  MikroTik CHR R1/R2       |
          +---------------------------+
```

This is a logical target diagram. The exact Proxmox bridge names, OPNsense WAN attachment and physical interface mapping are not yet known. Do not assume that the current management bridge can safely be reused.

## 4. Initial virtual machines

| VM | Initial purpose | Provisional resources |
|---|---|---|
| OPNsense | Lab firewall and gateway | 2 vCPU, 1–2 GB RAM |
| Windows Server | AD DS and DNS | 2 vCPU, 4 GB RAM |
| Ubuntu Server | Linux administration | 2 vCPU, 2 GB RAM |
| Windows client | Domain-joined endpoint | 2 vCPU, 3–4 GB RAM |

These are planning estimates only. Verify the guest OS requirements, host resources and available storage first. Do not run all VMs simultaneously if doing so leaves insufficient resources for Proxmox.

## 5. Deferred components

- MikroTik CHR R1 and R2 — RouterOS routing practice after the basic path works.
- Second Domain Controller — after the first AD DS/DNS deployment is understood.
- Kali Linux — when isolated, authorized test targets are ready.
- Web and SQL servers — when application-tier learning begins.
- Wazuh and Suricata — after reviewing host capacity and network traffic visibility.
- Multiple VLANs/security zones — when a specific learning exercise requires them.

## 6. Host discovery — read-only

Run these commands in the Proxmox shell. They inspect the host and do not intentionally change its configuration.

```bash
pveversion -v
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
df -h
pvesm status
ip -br addr
ip route
bridge link
```

Review the output locally and record only sanitized summaries:

- Proxmox version and node status.
- CPU model and core count.
- Total and available RAM.
- Disk capacity and storage backend.
- Available storage capacity.
- Physical interfaces and Linux bridges.
- Which bridge carries Proxmox management.
- Default route and subnet relationship.
- Existing VMs and resource allocations.

Do not commit public IPs, MAC addresses, credentials, keys, tokens or unredacted network configuration.

## 7. Setup sequence

1. Inspect the existing Proxmox host and management network.
2. Confirm storage capacity and VM resource budget.
3. Check that the proposed lab subnet does not overlap the home LAN or VPN routes.
4. Design an isolated lab connection while preserving the management bridge.
5. Review the OPNsense WAN/LAN virtual NIC mapping.
6. Only after review, implement the lab network and deploy OPNsense.
7. Validate firewall behavior and controlled outbound access.
8. Deploy the Windows Server, Ubuntu Server and Windows client as required.

## 8. Validation notes

| Test | Expected result | Actual result |
|---|---|---|
| Proxmox management access | Remains available | Pending |
| Lab subnet overlap check | No overlap | Pending |
| OPNsense lab gateway | Reachable from lab VM | Pending |
| Controlled outbound access | Only intended traffic allowed | Pending |
| Windows client domain connectivity | Validated after AD DS setup | Pending |
| Ubuntu administration | Controlled SSH/access works | Pending |

## 9. Change-control rule

No Proxmox bridge, physical NIC, management IP or default-route changes until the current configuration and recovery path are understood and reviewed.
