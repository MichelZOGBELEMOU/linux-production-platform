# DNS Architecture

## Overview

This document describes the **Domain Name System (DNS) architecture** used in the **Linux Production Infrastructure Platform**.

DNS provides centralized hostname resolution for systems within the infrastructure environment.  
It allows servers and services to communicate using **stable hostnames instead of IP addresses**, improving infrastructure management and service discovery.

The DNS service is implemented using **BIND9** running on a dedicated Linux virtual machine hosted on the Proxmox hypervisor.

This server acts as the **authoritative DNS server for the internal infrastructure domain** and also performs recursive lookups for external domains.

---

# DNS Infrastructure Context

| Component | Value |
|---|---|
| Domain | `home.lab` |
| DNS Server | `dns1.home.lab` |
| IP Address | `10.20.0.10` |
| Platform | Debian VM |
| DNS Software | BIND9 |
| Network | Management Network (`10.10.0.0/24`) |

All infrastructure hosts use this DNS server for internal hostname resolution.

---

# DNS Network Placement

The DNS server is located on the **infrastructure network**.

```
Infrastructure Network
10.20.0.0/24
│
├── dns1.home.lab
├── monitoring01.home.lab
├── web-01.home.lab
└── infrastructure servers
```

Infrastructure systems query the DNS server to resolve hostnames for internal services.

---

# DNS Zones

The DNS server manages two types of zones.

| Zone Type | Purpose |
|---|---|
| Forward Zone | Resolves hostnames to IP addresses |
| Reverse Zone | Resolves IP addresses to hostnames |

Configured zones include:

```
home.lab
0.20.10.in-addr.arpa
```

These zones allow the infrastructure to support both **forward DNS resolution** and **reverse DNS lookups**.

---

# DNS Resolution Flow

DNS queries follow the path below.

```
Client System
     │
DNS Query
     │
dns1.home.lab (BIND9)
     │
 ├── Internal Zone Resolution
 └── Recursive Resolution → Internet
```

Resolution process:

1. Client sends DNS query.
2. DNS server checks the internal zone.
3. If the record exists internally, it responds directly.
4. If not, the server performs recursive resolution to external DNS servers.

---

# DNS Integration with DHCP

The network router provides DNS configuration to clients through **DHCP**.

Clients automatically receive:

```
DNS Server → 10.20.0.10
```

This ensures that all infrastructure systems consistently use the internal DNS server.

---

# Infrastructure Hostname Resolution

The DNS server maintains records for infrastructure hosts.

Example records include:

| Hostname | IP Address |
|---|---|
| dns1.home.lab | 10.20.0.10 |
| ubuntu-desktop.home.lab | 10.10.0.10 |
| ubuntu-laptop.home.lab | 10.10.0.11 |
| r610.home.lab | 10.10.0.2 |

These records allow systems to communicate using hostnames rather than direct IP addresses.

Example query:

```
dig @10.20.0.10 ubuntu-desktop.home.lab
```

---

# Reverse DNS Resolution

Reverse DNS enables the infrastructure to resolve IP addresses back to hostnames.

Example:

```
dig -x 10.10.0.2 @10.20.0.10
```

Result:

```
r610.home.lab
```

Reverse lookups are useful for:

- troubleshooting
- monitoring systems
- logging systems
- infrastructure diagnostics

---

# Role of DNS in the Infrastructure

The DNS service is a core infrastructure component that supports multiple systems.

Examples include:

- monitoring systems resolving infrastructure hosts
- administrators connecting to servers via hostname
- infrastructure services communicating internally
- logging systems identifying hosts

Using DNS improves operational clarity and simplifies infrastructure management.

---

# Current Deployment Status

| Component | Status |
|---|---|
| BIND DNS Server | Running |
| Forward DNS Zone | Operational |
| Reverse DNS Zone | Operational |
| DHCP DNS Integration | Operational |
| Infrastructure Host Records | Configured |

The DNS server currently provides reliable name resolution for the infrastructure environment.

---

# Related Documentation

Additional DNS configuration details are documented separately.

```
services/dns/
├── README.md
└── zone-files.md
```

| File | Description |
|---|---|
| README.md | DNS service deployment and configuration |
| zone-files.md | Forward and reverse DNS zone configuration |

---

# Summary

The Linux Production Infrastructure Platform uses an internal **BIND9 DNS server** to provide centralized name resolution for the infrastructure network.

The DNS server supports:

- forward hostname resolution
- reverse DNS lookups
- recursive resolution for external domains
- DHCP integration

This architecture enables reliable service discovery and reflects common practices used in real infrastructure environments.
