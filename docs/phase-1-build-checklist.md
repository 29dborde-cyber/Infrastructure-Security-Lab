# Phase 1 — Build Checklist

## Goal

Establish a small lab with Proxmox, OPNsense, one Windows Server, one Ubuntu Server and one Windows client. Do not deploy every planned VM at once.

## Gate 0 — Host discovery (no configuration changes)

- [ ] Confirm Proxmox VE version and node status.
- [ ] Record CPU model/core count.
- [ ] Record total and available RAM.
- [ ] Identify physical disks and capacities.
- [ ] Identify Proxmox storage backend(s) and free space.
- [ ] Identify physical NICs, Linux bridges, management IP and default route.
- [ ] Identify existing VMs and their resource allocations.
- [ ] Confirm a recovery route if network changes are ever required.
- [ ] Check that the proposed lab subnet does not overlap home/VPN networks.

Read-only commands:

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
cat /etc/network/interfaces
```

Do not publish raw command output without reviewing and redacting sensitive details.

**Gate 0 exit condition:** Host resources and current network/storage topology are understood. No bridge or management changes have been made.

## Gate 1 — Network design review

- [ ] Select a non-overlapping lab subnet.
- [ ] Decide which Proxmox bridge remains management-only.
- [ ] Design a separate isolated lab connection.
- [ ] Decide how OPNsense WAN and LAN virtual NICs will connect.
- [ ] Confirm that the home router remains the upstream internet gateway.
- [ ] Define the intended outbound-only internet policy.
- [ ] Review the design and recovery plan before applying changes.

**Gate 1 exit condition:** The path from lab VM to OPNsense to home router is clear, and the management network remains protected.

## Gate 2 — OPNsense

- [ ] Confirm VM resource requirements and image checksum/source.
- [ ] Create OPNsense VM only after Gate 1 approval.
- [ ] Map virtual NICs to the intended bridges.
- [ ] Configure WAN/LAN without exposing the management UI publicly.
- [ ] Validate client-to-gateway connectivity.
- [ ] Validate permitted outbound traffic.
- [ ] Validate blocked traffic and firewall logs.
- [ ] Document rules and test evidence.

## Gate 3 — Windows Server and domain

- [ ] Deploy one supported Windows Server evaluation VM.
- [ ] Set hostname and static lab IP.
- [ ] Configure DNS prerequisites.
- [ ] Install AD DS and create a lab domain.
- [ ] Validate DNS and domain controller health.
- [ ] Create test OUs, groups and standard/admin test accounts.
- [ ] Document baseline configuration.

## Gate 4 — Windows client

- [ ] Deploy one supported Windows client VM.
- [ ] Configure it to use the lab Domain Controller for DNS.
- [ ] Join the lab domain.
- [ ] Validate domain sign-in and Group Policy processing.
- [ ] Review relevant Windows security events.

## Gate 5 — Ubuntu Server

- [ ] Deploy Ubuntu Server LTS.
- [ ] Configure hostname, IP and DNS.
- [ ] Create least-privilege user and sudo access.
- [ ] Apply updates.
- [ ] Configure controlled SSH administration.
- [ ] Review authentication and service logs.
- [ ] Apply a basic host firewall policy and validate access.

## Phase 1 evidence required

- Architecture diagram.
- Sanitized host inventory.
- VM inventory and resource allocation.
- IP address plan.
- OPNsense interface and firewall-rule summary.
- AD DS/DNS validation.
- Domain-join validation.
- Ubuntu hardening and SSH validation.
- Troubleshooting notes and lessons learned.

## Change-control rule

Do not proceed to the next gate if the previous gate is not understood, validated and documented. Preserve the existing Proxmox management path throughout.
