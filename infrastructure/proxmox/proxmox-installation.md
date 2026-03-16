# Proxmox VE Installation

## Purpose

This document describes the installation of **Proxmox VE 9.1** on the Dell PowerEdge R610 used as the hypervisor platform for the **Linux Production Infrastructure Lab**.

The objective of this installation is to provide a stable virtualization platform for hosting the lab infrastructure, including routing, monitoring, logging, web services, and backup systems.

---

# Installation Objectives

The installation was designed to achieve the following goals:

- deploy a dedicated hypervisor platform
- separate the hypervisor system disk from secondary storage
- configure a static management IP address
- prepare the platform for virtual machine deployment
- establish the foundation for future infrastructure services

---

# Installation Media Preparation

The Proxmox VE installation image was downloaded and verified before deployment.

Checksum verification was performed to confirm image integrity:

```bash
sha256sum proxmox-ve_9.1-1.iso
```
After verification, a bootable USB installer was created.

Command used to write the image:
```bash
sudo dd if=~/Downloads/proxmox-ve_9.1-1.iso of=/dev/sdj bs=4M status=progress conv=fdatasync
```

This ensured the installation media was correctly prepared for bare-metal deployment.


---

# Boot and Installer Launch

The server was configured to boot from USB installation media through the BIOS boot menu.

Once the system booted successfully from the installer, the Proxmox VE installation environment was launched.

![alt text](../../screenshots/installation/proxmox-boot.png)

---

# Installation Target Disk

The Proxmox system was installed on the 223 GB SSD presented by the RAID controller as a virtual disk.

This SSD was selected as the primary installation target in order to:

dedicate faster storage to the hypervisor operating system

separate system storage from larger-capacity VM and backup storage

simplify storage management and operational maintenance


---

# Filesystem and Disk Layout
| Component  | Size   |
| ---------- | ------ |
| Total Disk | 223 GB |
| Swap       | 8 GB   |
| Root       | 30 GB  |
| Data       | 150 GB |
| Free LVM   | 30 GB  |


This layout provides:

- sufficient root space for the hypervisor operating system

- dedicated Proxmox data storage

- reserved free space for future storage adjustments

![alt text](../../screenshots/installation/disk-layout.png)
---

# Administrative Configuration

 The administrative account was configured during installation.

This included:

- root password definition

- administrative email address

- These settings establish the initial management identity of the hypervisor platform.

---

# Management Network Configuration

The Proxmox management interface was configured with a static IP address.

| Parameter     | Value         |
| ------------- | ------------- |
| Hostname      | r610.home.lab |
| Management IP | 10.10.0.2     |
| Subnet        | /24           |
| Gateway       | 10.10.0.1     |
| DNS Server    | 10.20.0.10    |

---

# Installation Summary and Deployment

Before final deployment, the installer summary was reviewed to validate:

target disk selection

filesystem configuration

hostname

management IP settings

This final review reduced the risk of installation mistakes before writing the configuration to disk.

![alt text](../../screenshots/installation/summary.png)

---

# Installation Completion

After configuration review, the installer copied the Proxmox VE system to disk and completed the deployment.

The server then rebooted into the newly installed Proxmox environment.

---

# Post-Installation Verification

After first boot, the installation was verified from the system console.

Command used:

```bash
pveversion -v

proxmox-ve: 9.1.0
kernel: 6.17.2-1-pve
```
This confirmed that the Proxmox hypervisor and kernel were successfully installed.

The Proxmox web management interface was accessible at:
```bash
https://10.10.0.2:8006
```
![alt text](../../screenshots/installation/web-ui.png)

---

## Initial Result

The installation completed successfully and produced a functioning hypervisor platform with:

- Proxmox VE 9.1 installed on the SSD system disk
- static management networking
- accessible web administration interface
- readiness for post-install storage and VM configuration

This installation established the virtualization foundation for the Linux production infrastructure lab.

---

## Design Decisions

Several design choices were made during installation:

### SSD for the Hypervisor System

The SSD was used for the Proxmox installation in order to improve responsiveness and isolate the operating system from bulk VM storage.

### Static Management IP

A static IP address was assigned to ensure predictable access for browser-based administration and SSH connectivity.

### ext4 Filesystem

The initial installation used ext4 for simplicity, stability, and ease of administration during the early infrastructure build phase.

### Reserved Free LVM Space

Free LVM space was intentionally preserved to support later storage adjustments without immediate repartitioning.

---

## Verification Checklist

The following checks were completed after installation:

- installer completed successfully
- system booted from local RAID virtual disk
- Proxmox console login succeeded
- `pveversion -v` returned expected output
- web interface reachable at `https://10.10.0.2:8006`
- management network configuration matched design values

---

## Summary

Proxmox VE 9.1 was successfully installed on the Dell PowerEdge R610 and configured as the hypervisor platform for the Linux Production Infrastructure Lab.

The installation included:

- verified installation media
- SSD-based system deployment
- structured disk allocation
- static management networking
- successful post-install validation

This system now serves as the virtualization foundation for the infrastructure environment and is ready for storage expansion, VM deployment, and service integration.

