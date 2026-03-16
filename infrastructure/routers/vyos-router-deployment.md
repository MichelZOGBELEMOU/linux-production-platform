# VyOS Router Deployment

# Purpose

The VyOS router provides Layer 3 routing and network segmentation within the homelab infrastructure platform.

It separates the infrastructure server network from the management network while providing controlled outbound internet access through NAT.

This design mirrors a common enterprise pattern where internal server networks are isolated behind a dedicated routing layer rather than being directly exposed on the management network.

---

# Overview

This document describes the deployment and configuration of the VyOS router used to segment the homelab infrastructure network.

The router provides:

• network segmentation between management and server networks  
• routing between internal subnets  
• NAT for outbound internet access  
• the default gateway for all infrastructure servers  

The router acts as the **internal infrastructure gateway**, routing traffic between the server network and the upstream management network.

---

# Network Architecture

The router connects two internal networks.

| Network | Purpose |
|--------|--------|
| 10.10.0.0/24 | management network |
| 10.20.0.0/24 | server infrastructure network |

High-level architecture:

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
   │
Admin PC
   │
Proxmox Host (10.10.0.2)
   │
   ├── vmbr0 (Management Bridge)
   │       │
   │       └── VyOS Router (eth0)
   │
   └── vmbr1 (Server Bridge)
           │
           ├── VyOS Router (eth1)
           ├── monitoring01
           ├── dns01
           ├── web01
           ├── web02
           └── backup01

──────────── 10.20.0.0/24 ────────────
Infrastructure Server Network
```

---

# Router Role in the Infrastructure

The VyOS router acts as the boundary between the management environment and the server infrastructure network.

Responsibilities include:

• routing between internal subnets  
• providing the default gateway for infrastructure servers  
• performing outbound NAT for internet access  
• isolating the server network from the management network  

This layered design allows services to operate on a dedicated internal network while still allowing controlled external connectivity.

---

# Downloading the VyOS Image

The VyOS installation image was downloaded through the Proxmox interface using the **Download from URL** option.

Image used:

```
vyos-2026.02-generic-amd64.iso
```



Screenshot:

![](../../screenshots/router/vyos-download.png)

---

# Creating the Internal Virtual Switch

A second Proxmox bridge was created to host the internal server network.

Bridge configuration:

| Bridge | Purpose |
|------|------|
| vmbr0 | management network |
| vmbr1 | internal server network |

Important design detail:

`vmbr1` has **no physical NIC attached**.

It acts as an **internal virtual switch used by virtual machines**.




# Proxmox Network Configuration

The resulting Proxmox bridge layout:

| Bridge | Address | Function |
|------|------|------|
| vmbr0 | 10.10.0.2 | management bridge |
| vmbr1 | none | internal server network |

Screenshot location:

```
screenshots/network/proxmox-network-overview.png
```

Screenshot:

![alt text](../../screenshots/router/proxmox-network-overview.png)

---

# Creating the VyOS Virtual Machine

A virtual machine was created in Proxmox to host the router.

Configuration:

| Setting | Value |
|------|------|
| VM Name | vyos-router1 |
| CPU | 2 cores |
| Memory | 2 GB |
| Disk | 8 GB |
| OS | Linux |



Screenshot:

![alt text](../../screenshots/router/vyos-vm-creation.png)

---

# Network Interface Assignment

The VM was configured with two virtual network interfaces.

| Interface | Bridge | Purpose |
|------|------|------|
| net0 | vmbr0 | upstream / management network |
| net1 | vmbr1 | server infrastructure network |



Screenshot:

![alt text](../../screenshots/router/vyos-network-interfaces.png)

---

# Installing VyOS

VyOS was installed from the ISO using the command:

```
install image
```

The installation used the default disk:

```
/dev/sda
```

After installation, the system was rebooted to boot from the installed image.


Screenshot:

![alt text](../../screenshots/router/vyos-installation-2.png)

---

# Configuring the Upstream Interface

The upstream interface connects the router to the management network.

Configuration commands:

```
configure
set interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 description 'OUTSIDE'
commit
save
```

Result:

```
eth0 → 10.10.0.81/24
```


---

# Configuring the Infrastructure Network Interface

The second interface acts as the gateway for the server infrastructure network.

Configuration:

```
configure
set interfaces ethernet eth1 address 10.20.0.1/24
set interfaces ethernet eth1 description 'INSIDE'
commit
save
```

Result:

```
eth1 → 10.20.0.1/24
```

---

# Configuring NAT

NAT was configured to allow servers on the infrastructure network to access external networks through the OUTSIDE interface.

Configuration:

```
configure
set nat source rule 100 outbound-interface name 'eth0'
set nat source rule 100 source address '10.20.0.0/24'
set nat source rule 100 translation address masquerade
commit
save
```

Verification command:

```
show nat source rules
```

Expected result:

```
10.20.0.0/24 → masquerade → eth0
```


Screenshot:

![alt text](../../screenshots/router/vyos-nat-rules.png)

---

# Interface Verification

Interface status was verified using:

```
show interfaces
```

Expected result:

| Interface | Address | Role |
|------|------|------|
| eth0 | 10.10.0.81 | upstream |
| eth1 | 10.20.0.1 | infrastructure gateway |


---

# Result

The VyOS router now provides:

• routing between management and infrastructure networks  
• NAT for internet access  
• a dedicated gateway for infrastructure servers  

Infrastructure servers use the following default gateway:

```
Default Gateway: 10.20.0.1
```

The router forms the **network boundary for the internal server platform**, enabling the deployment of infrastructure services such as:

• DNS services  
• monitoring platforms  
• centralized logging  
• load-balanced web services  
• backup infrastructure  

---

# Troubleshooting

## Servers cannot reach the internet

Check the server gateway configuration:

```
ip route
```

Verify NAT rules:

```
show nat source rules
```

Check interface status:

```
show interfaces
```

Test connectivity from the router:

```
ping 10.10.0.1
ping 8.8.8.8
```

---

# Infrastructure Impact

This router deployment establishes the **network foundation of the Linux Production Infrastructure Platform**.

It enables the creation of a segmented infrastructure environment where services can operate securely on an internal network while still maintaining controlled external connectivity.