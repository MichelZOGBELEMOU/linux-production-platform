# Network Architecture

## Overview

This document describes the network architecture of the **Linux Production Infrastructure Platform**.

The infrastructure network is designed to simulate a realistic production-style environment where infrastructure services operate on isolated networks while administrators access systems through a dedicated management network.

The architecture combines:

- physical networking
- Proxmox virtualization networking
- a virtual infrastructure router
- segmented infrastructure service networks

The design introduces two routing layers:

1. **Router B** — provides the management network and connects administrative devices to the lab.
2. **VyOS Router VM** — routes traffic between the management network and the internal infrastructure server network.

---

# High-Level Network Topology

```text
The lab environment uses a layered architecture combining physical and virtual networking.
Internet
│
Router A (Home Router)
│
Router B (Lab Router)
│
Management Network (10.10.0.0/24)
│
├── Desktop
├── Laptop
└── Proxmox Hypervisor
│
│ vmbr0 (Management Bridge)
│
VyOS Router VM
│
│ vmbr1 (Infrastructure Bridge)
│
Server Network (10.20.0.0/24)
│
├── monitoring01
├── logging01
├── web01
├── web02
├── loadbalancer01
└── backup01
```


This topology allows administrative systems to reach infrastructure servers while keeping internal service traffic isolated.

---

# Network Segments

The environment contains three primary network segments.

| Network | Subnet | Purpose |
|-------|--------|--------|
| Home Network | 192.168.0.0/24 | Household devices and internet connectivity |
| Management Network | 10.10.0.0/24 | Administrative access to infrastructure |
| Server Network | 10.20.0.0/24 | Infrastructure services |

Each network has a specific operational role.

---

# Router B — Lab Management Router

Router B provides the **management network (10.10.0.0/24)** used to administer the infrastructure environment.

Devices directly connected to Router B include:

- Desktop workstation
- Laptop
- Proxmox hypervisor

Router B performs the following roles:

- provides the management network
- isolates the lab environment from the home network
- routes administrative traffic to infrastructure servers through the VyOS router

---

# Static Route to the Infrastructure Network

The infrastructure server network **10.20.0.0/24** is located behind the VyOS router.

Router B therefore requires a **static route** that forwards traffic destined for the infrastructure network to the VyOS router.

Static route configuration on Router B:
``` text
Destination Network: 10.20.0.0
Subnet Mask: /24
Gateway: 10.10.0.81
```

In this configuration:

- `10.20.0.0/24` represents the **server infrastructure network**
- `10.10.0.81` is the **VyOS management interface connected to vmbr0**

This route instructs Router B to send all traffic for the server network to the VyOS router.

### Router B Static Route Configuration

![Router B Static Route](../screenshots/network/routerb-vyos-route.png)

---

# Proxmox Networking

The Proxmox hypervisor provides the virtualization environment and internal networking for infrastructure virtual machines.

Networking is implemented using **Linux bridge interfaces**.

Two bridges are used in the infrastructure platform.

---

## vmbr0 — Management Bridge

`vmbr0` connects virtual machines to the **management network**.

Characteristics:

- attached to the physical Proxmox NIC
- connected to Router B
- part of the **10.10.0.0/24 management network**

Virtual machines connected to vmbr0 can communicate with administrative systems.

Example usage:

- VyOS management interface
- infrastructure administrative access

![Proxmox Bridge](../screenshots/network/proxmox-bridges.png)

---

## vmbr1 — Infrastructure Server Network

`vmbr1` provides an **internal virtual network** used by infrastructure services.

Characteristics:

- internal Proxmox bridge
- not connected to any physical interface
- hosts the **10.20.0.0/24 infrastructure network**

Infrastructure services connected to this bridge include:

- monitoring01
- logging01
- web01
- web02
- loadbalancer01
- backup01

This network isolates service communication from the management network.

---

# VyOS Router Architecture

The **VyOS router VM** provides routing between the management network and the infrastructure server network.

VyOS contains two primary interfaces.

```text
eth0 → vmbr0 → Management Network (10.10.0.0/24)

eth1 → vmbr1 → Server Network (10.20.0.0/24)
```
![VYOS ROUTER INTERFACES](../screenshots/network/vyos-interfaces.png)

# Management Network

The **management network (10.10.0.0/24)** is used by administrators to manage infrastructure systems.

Typical systems on this network include:

- Desktop workstation
- Laptop
- Proxmox management interface
- SSH access to infrastructure servers
- monitoring dashboards

Administrative traffic flows through Router B and VyOS to reach infrastructure systems.

---

# Server Infrastructure Network

The **server network (10.20.0.0/24)** hosts infrastructure services.

Examples of systems deployed on this network include:

- monitoring platform
- centralized logging server
- web servers
- load balancer
- backup server

Servers communicate internally and use the VyOS router to reach the management network.

---

# Traffic Flow Example

Administrative access to a server follows this path:

```text
Desktop / Laptop
│
Router B
│
Static Route → VyOS (10.10.0.81)
│
VyOS Router
│
vmbr1
│
Target Server (10.20.0.x)
```

The static route on Router B ensures that traffic destined for the infrastructure network reaches the VyOS router.

---

# Connectivity Verification

Connectivity between infrastructure components can be verified using standard network diagnostic tools:

- ping
- ip route

These tools confirm correct routing between the management network and the infrastructure server network.

![Verification](../screenshots/network/verification.png)

---

# Current Deployment State

| Component | Status |
|----------|--------|
| Router B management network | Operational |
| Proxmox virtualization platform | Operational |
| vmbr0 management bridge | Operational |
| vmbr1 infrastructure bridge | Operational |
| VyOS router | Operational |
| Static route to server network | Configured |
| Infrastructure network connectivity | Operational |

The infrastructure network is now ready to support additional services such as logging, load balancing, and backup infrastructure.

---

# Summary

The Linux Production Infrastructure Platform uses a **layered network architecture** that separates administrative access from infrastructure service traffic.

The architecture consists of:

- Router A providing home internet connectivity
- Router B providing the lab management network
- Proxmox virtualization networking
- a VyOS router controlling infrastructure routing
- an isolated infrastructure server network

This design mirrors real-world infrastructure deployments and provides a scalable foundation for the lab platform.
