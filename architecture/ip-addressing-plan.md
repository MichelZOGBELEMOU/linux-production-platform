# IP Addressing Plan

## Overview

This document defines the IP addressing scheme used in the homelab infrastructure platform.

The goal of the addressing plan is to:

- provide clear network segmentation
- ensure predictable infrastructure addressing
- simplify troubleshooting
- simulate real enterprise infrastructure practices

The infrastructure environment uses two internal networks to separate administrative access from infrastructure services.

| Network | Purpose |
|--------|--------|
| 10.10.0.0/24 | Management Network |
| 10.20.0.0/24 | Server Infrastructure Network |

---

# Network Topology

The infrastructure uses a segmented architecture where administrative devices access the environment through the management network, while infrastructure services run on a dedicated server network.

```
Internet
   │
Router A
192.168.0.0/24
   │
Router B
10.10.0.1
   │
──────────── 10.10.0.0/24 ────────────
Management Network

Desktop
Laptop
Proxmox Host (10.10.0.2)

   │
VyOS Router
eth0: 10.10.0.81
eth1: 10.20.0.1
   │
──────────── 10.20.0.0/24 ────────────
Server Infrastructure Network
```

![INFRASTRUCTURE](../diagrams/linux-infra-diagram.png)

---

# Subnet Definition

| Network | Subnet Mask | Gateway |
|------|------|------|
| 10.10.0.0 | /24 | 10.10.0.1 |
| 10.20.0.0 | /24 | 10.20.0.1 |

---

# Address Allocation Strategy

The infrastructure uses different address assignment strategies depending on the network role.

## Management Network (10.10.0.0/24)

This network hosts administrator devices and the Proxmox management interface.

IP assignment method:

**DHCP**

DHCP is provided by **Router B**.

This reflects common office network environments where user devices dynamically obtain addresses.

Example devices on this network:

- administrator desktop
- administrator laptop
- Proxmox hypervisor management interface

Example:

| Device | Address Method |
|------|------|
| Desktop | DHCP Reservation|
| Laptop | DHCP |
| Proxmox Host | DHCP Reservation |

Using DHCP reservations ensures predictable addressing while maintaining centralized IP management.

---

## Server Infrastructure Network (10.20.0.0/24)

This network hosts infrastructure services.

IP assignment method:

**Static IP addressing**

Static addressing ensures that infrastructure services remain reachable at predictable addresses.

This approach is typical in production environments where services such as DNS, monitoring, and logging must remain consistently accessible.

---

# Infrastructure Host Address Allocation

| Hostname | Service | IP Address | Gateway | DNS |
|--------|--------|--------|--------|--------|
| vyos-router | Infrastructure Gateway | 10.20.0.1 | - | - |
| dns01 | DNS Server | 10.20.0.10 | 10.20.0.1 | 10.20.0.10 |
| monitoring01 | Prometheus / Grafana | 10.20.0.20 | 10.20.0.1 | 10.20.0.10 |
| logging-01 | Loki Log Server | 10.20.0.30 | 10.20.0.1 | 10.20.0.10 |
| web-01 | Web Server | 10.20.0.40 | 10.20.0.1 | 10.20.0.10 |
| web-02 | Web Server | 10.20.0.41 | 10.20.0.1 | 10.20.0.10 |
| lb-01 | Load Balancer | 10.20.0.50 | 10.20.0.1 | 10.20.0.10 |
| backup-01 | Backup Server | 10.20.0.60 | 10.20.0.1 | 10.20.0.10 |

---

# Reserved Address Ranges

The server network uses reserved address blocks to simplify infrastructure organization and allow future expansion.

| Address Range | Purpose |
|------|------|
| 10.20.0.1 | Network Gateway |
| 10.20.0.10 – 10.20.0.19 | Core Infrastructure |
| 10.20.0.20 – 10.20.0.39 | Observability Services |
| 10.20.0.40 – 10.20.0.49 | Application Servers |
| 10.20.0.50 – 10.20.0.59 | Load Balancing |
| 10.20.0.60 – 10.20.0.69 | Backup Infrastructure |
| 10.20.0.200 – 10.20.0.254 | Future Expansion |

This structure helps maintain logical service grouping as the infrastructure grows.

---

# Gateway Configuration

The **VyOS router** acts as the routing boundary between the management and infrastructure networks.

| Device | Interface | Address |
|------|------|------|
| vyos-router | eth0 | 10.10.0.81 |
| vyos-router | eth1 | 10.20.0.1 |

The router provides:

- routing between subnets
- NAT for outbound internet access
- network segmentation

---

# DNS Configuration

All infrastructure servers use the internal DNS server.

| Parameter | Value |
|------|------|
| DNS Server | 10.20.0.10 |
| Domain | home.lab |

Example internal hostname resolution:

```
web-01.home.lab
monitoring01.home.lab
dns01.home.lab
```

This allows infrastructure services to communicate using stable hostnames instead of raw IP addresses.

---

# Example Server Network Configuration

Example static network configuration using **systemd-networkd**.

```yaml
[Match]
Name=ens18
Type=ether

[Network]
Address=10.20.0.10/24
Gateway=10.20.0.1
Domains=home.lab
DNS=10.20.0.10

```

---

# Design Rationale

Several design decisions were made when defining this addressing plan.

## Network Segmentation

Separating the management network from the server infrastructure network improves:

- operational clarity
- security isolation
- troubleshooting efficiency

Administrative traffic remains isolated from production service traffic.

---

## Static Infrastructure Addressing

Critical services use static addresses to guarantee:

- predictable service discovery
- stable monitoring targets
- consistent DNS configuration
- reliable service dependencies

---

## Dedicated Routing Gateway

The VyOS router provides a controlled routing boundary between networks and handles:

- internal subnet routing
- outbound NAT
- traffic segmentation

---

# Future Network Expansion

The addressing plan allows future infrastructure growth.

Potential additions include:

- container orchestration nodes
- CI/CD servers
- internal package repositories
- development environments

Additional subnets may be introduced if the infrastructure expands beyond the current server network.

---

# Verification

After configuring servers, connectivity can be validated with the following commands.

```
ip a
ip route

ping 10.20.0.1
ping 10.20.0.10
ping 8.8.8.8
```

These checks confirm:

- correct interface configuration
- gateway reachability
- DNS accessibility
- external network connectivity

---

# Summary

The infrastructure platform uses a segmented addressing architecture consisting of:

- a **DHCP-based management network (10.10.0.0/24)**
- a **statically addressed server infrastructure network (10.20.0.0/24)**
- a **VyOS router acting as the routing boundary and gateway**

This design reflects common practices used in enterprise infrastructure environments and provides a stable foundation for deploying services such as DNS, monitoring, logging, load balancing, and backup systems.
