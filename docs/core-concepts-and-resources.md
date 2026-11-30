# Core Concepts and Official Learning Resources

Use vendor documentation and standards as primary references. Product interfaces and requirements change, so check the documentation version that matches the installed release.

## Networking fundamentals

| Concept | Official reference |
|---|---|
| TCP/IP host requirements and architecture | [RFC 1122 — Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) |
| Private IPv4 address ranges | [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) |
| TCP | [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) |
| UDP | [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) |
| DNS concepts and implementation | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035) |
| DHCP | [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) |
| Wireshark packet analysis | [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) |
| Cisco networking learning | [Cisco Networking Academy](https://www.netacad.com/) |

## Proxmox virtualization

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE Network Configuration](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysadmin_network_configuration)
- [Proxmox VE Storage](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage)

Check the documentation corresponding to the installed Proxmox VE release before applying configuration changes.

## Windows Server and Active Directory

- [Windows Server documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [DNS on Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-top)
- [Group Policy documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-policy-recommendations)
- [Windows Server evaluation downloads](https://www.microsoft.com/en-us/evalcenter/)

Use a supported evaluation image and verify its licensing and evaluation terms.

## Windows endpoint

- [Windows 11 specifications and system requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Windows client documentation](https://learn.microsoft.com/en-us/windows/)

## Linux and Ubuntu Server

- [Ubuntu Server documentation](https://ubuntu.com/server/docs)
- [Ubuntu Server tutorials](https://ubuntu.com/server/tutorials)
- [Ubuntu OpenSSH documentation](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
- [Ubuntu firewall documentation](https://ubuntu.com/server/docs/how-to/security/firewalls/)
- [Ubuntu security documentation](https://ubuntu.com/security)

## Firewall and network security

- [Netgate pfSense documentation](https://docs.netgate.com/pfsense/en/latest/)
- [Netgate pfSense installation guide](https://docs.netgate.com/pfsense/en/latest/install/)
- [Netgate firewall rules](https://docs.netgate.com/pfsense/en/latest/firewall/)
- [Netgate VLAN configuration](https://docs.netgate.com/pfsense/en/latest/vlan/)

## SIEM, endpoint monitoring and network detection — later phase

- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html)
- [Microsoft Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Suricata documentation](https://docs.suricata.io/en/latest/)
- [Suricata user guide](https://docs.suricata.io/en/latest/userguide/index.html)

Check current hardware sizing guidance before deploying Wazuh on a 16 GB virtualization host.

## Security principles and control frameworks

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-123 — Guide to General Server Security](https://csrc.nist.gov/pubs/sp/800/123/final)
- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)

## How to use these resources

1. Read the relevant official concept documentation before implementation.
2. Match instructions to the exact product/version in the lab.
3. Record the source URL and the date reviewed in lab notes.
4. Do not copy configuration blindly; understand the security impact.
5. Validate the result in the isolated lab and document evidence.
