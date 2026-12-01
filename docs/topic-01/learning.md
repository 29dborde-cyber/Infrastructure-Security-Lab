# Topic 1 — Learning

## 1. Network communication fundamentals

A network allows systems to exchange data using agreed protocols and addressing.

### OSI reference model

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, HTTPS, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, encryption and compression concepts | TLS-related presentation functions, formats |
| 5 | Session | Establishes and manages communication sessions | Session control concepts |
| 4 | Transport | End-to-end transport between processes | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks | IPv4, IPv6, ICMP |
| 2 | Data Link | Local-link delivery and frame addressing | Ethernet, MAC, ARP |
| 1 | Physical | Transmission of bits over a medium | Copper, fibre, radio |

The OSI model is a conceptual reference model used to reason about network functions and troubleshooting.

### TCP/IP model

| TCP/IP layer | Approximate OSI mapping | Responsibility |
|---|---|---|
| Application | OSI 5–7 | Application protocols and data representation |
| Transport | OSI 4 | Process-to-process transport |
| Internet | OSI 3 | IP addressing and routing |
| Network Access | OSI 1–2 | Local network delivery and physical transmission |

The TCP/IP model describes the practical protocol architecture used by the internet. The OSI model remains useful for learning and troubleshooting.

## 2. IP address, MAC address and port

- **IP address:** Logical address used to identify an interface across IP networks.
- **MAC address:** Link-layer address used for local network delivery on technologies such as Ethernet.
- **Port:** Transport-layer identifier used to direct traffic to a service or process.

Example: `192.168.30.10:443` represents an IP address and port. For a complete transport endpoint, specify the protocol too, such as TCP/443.

## 3. Same-subnet and routed communication

When two hosts are in the same IP subnet, a sender can deliver the frame directly to the destination's link-layer address.

When the destination is outside the local subnet, the sender forwards the packet to its configured default gateway. The router then makes a forwarding decision.

Simplified routed path:

```text
Client
  |
  | IP packet for a remote subnet
  v
Default Gateway
  |
  | Routing decision / policy
  v
Destination Network
  |
  v
Server
```

A firewall may enforce policy at the gateway or another point along the path. Routing and firewalling are related but distinct functions.

## 4. Encapsulation

As data moves down the network stack, each layer adds information needed by the corresponding protocol.

Simplified view:

```text
Application data
      |
      v
TCP/UDP segment
      |
      v
IP packet
      |
      v
Ethernet frame
      |
      v
Bits on the medium
```

At the receiving host, the process is reversed as each layer processes and removes its corresponding header.

## 5. DNS and basic connectivity

DNS resolves names to resource records, commonly mapping a hostname to an IP address. A successful DNS lookup does not by itself prove that the destination application is reachable.

Use separate tests to isolate layers:

- `ping` — tests ICMP reachability where permitted.
- `nslookup` — queries DNS.
- `tracert` — shows the routed path as observed by Windows.
- `Test-NetConnection host -Port 443` — tests TCP connectivity to a specific port.
- `arp -a` — displays the local ARP cache.
- `route print` — displays the Windows routing table.

## 6. Security relevance

Networking fundamentals are prerequisites for infrastructure security work:

- Identify source and destination systems during an investigation.
- Understand which gateway and firewall a packet traverses.
- Distinguish DNS failure from routing or application failure.
- Identify exposed services and listening ports.
- Understand why segmentation and access-control rules matter.
- Interpret packet captures and security telemetry.

## 7. Official references

- [RFC 1122 — Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 1918 — Private IPv4 Address Allocation](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)

## 8. Learning evidence

Record notes and evidence here as the topic is studied:

- Concept notes:
- Command outputs (sanitized):
- Packet-capture observations:
- Questions / points to revisit:
