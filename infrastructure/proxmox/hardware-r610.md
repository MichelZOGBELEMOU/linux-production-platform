# Hardware Platform — Dell PowerEdge R610

## Purpose

This document describes the physical server used as the hypervisor platform for the **Linux Production Infrastructure Lab**.

The server runs **Proxmox VE** and hosts the virtual machines used to simulate a production infrastructure environment, including networking, monitoring, logging, and application services.

This layer represents the **physical infrastructure foundation** of the platform.

---

# Server Overview

| Component | Specification |
|----------|--------------|
| Model | Dell PowerEdge R610 |
| Form Factor | 1U Rack Server |
| CPU | 2 X Intel Xeon E5645 |
| CPU Frequency | 2.40 GHz |
| Memory | 64 GB DDR3 ECC |
| RAID Controller | Dell PERC H700 |
| Network Interfaces | 4 × Gigabit Ethernet |
| Remote Management | Dell iDRAC |

---

# Hardware Verification

Before installing the hypervisor, the hardware configuration was verified through the BIOS and iDRAC remote console.

The verification included:

- CPU virtualization support
- memory availability
- RAID controller detection
- boot device configuration

### Screenshot


![](../../screenshots/hardware/sysinfo.png)

---

# RAID Storage Configuration

Storage is managed using the **Dell PERC H700 RAID controller**.

Two RAID virtual disks were created to separate the system disk from data storage.

| Virtual Disk | Physical Device | Size | Purpose |
|--------------|----------------|------|--------|
| Virtual Disk 0 | SSD | 223 GB | Hypervisor system disk and VMS |
| Virtual Disk 1 | HDD | 465 GB | storage and backups extension vms |

---

## RAID Configuration Interface

The RAID configuration was performed using the **PERC H700 BIOS Configuration Utility**.

### Screenshot

![alt text](../../screenshots/hardware/RAID.png)

---

# BIOS Configuration

The BIOS settings were reviewed to ensure the server is optimized for virtualization workloads.

Key configuration parameters include:

| Setting | Value |
|-------|------|
| 64-bit Mode | Enabled |
| Virtualization Technology | Enabled |
| Hardware Prefetcher | Enabled |
| Adjacent Cache Line Prefetch | Enabled |
| DCU Streamer Prefetcher | Enabled |
| Execute Disable | Enabled |

These settings allow the hypervisor to efficiently run multiple virtual machines.

### Screenshot

![alt text](../../screenshots/hardware/CPU.png)



---

# Boot Configuration

During installation the boot sequence was temporarily configured to prioritize USB installation media.

Boot order during installation:

1. USB installation media
2. RAID virtual disk

After installation, the system boots directly from the RAID controller virtual disk.

### Screenshot

![alt text](../../screenshots/hardware/boot-sequence.png)

---

# Network Interfaces

The Dell PowerEdge R610 provides four onboard Gigabit Ethernet interfaces.

These interfaces allow future network segmentation, including:

- management network
- VM bridge networks
- monitoring traffic
- infrastructure services

Initial hypervisor management interface configuration:

| Parameter | Value |
|----------|------|
| Hostname | r610.home.lab |
| Management IP | 10.10.0.2 |
| Subnet | /24 |
| Gateway | 10.10.0.1 |
| DNS | 10.20.0.10 |

---

# Remote Management (iDRAC)

The server is managed remotely using **Dell iDRAC**, which provides:

- remote console access
- remote power management
- BIOS configuration access
- remote installation media mounting

This capability allows full system deployment without physical access to the server.

### Screenshot

![alt text](../../screenshots/hardware/start.png)

---

# Role in the Infrastructure Platform

The Dell PowerEdge R610 acts as the **virtualization layer** of the infrastructure lab.

The hypervisor hosts multiple virtual machines including:

- router VM
- monitoring server
- logging server
- web servers
- backup services

This platform enables experimentation with:

- infrastructure architecture
- service deployment
- monitoring systems
- incident troubleshooting

---

# Summary

The Dell PowerEdge R610 provides an enterprise-grade hardware platform capable of supporting a multi-service infrastructure environment.

The combination of:

- enterprise server hardware

- hardware RAID storage

- virtualization through Proxmox

- remote management via iDRAC

creates a stable foundation for building and operating the Linux infrastructure platform.
