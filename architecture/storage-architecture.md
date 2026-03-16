# Storage Architecture

## Purpose

This document describes the storage design of the **Linux Production Infrastructure Platform** running on a **Dell PowerEdge R610** with **Proxmox VE 9.1**.

The storage architecture was designed to separate the hypervisor operating system, VM runtime storage, and file-based infrastructure storage. This separation improves operational clarity, reduces risk, and better reflects production-style virtualization design.

The platform uses two physical disks connected through a **PERC H700 RAID controller**:

- one **223 GB SSD** dedicated to the Proxmox system and primary VM runtime storage
- one **465 GB HDD** dedicated to secondary storage for backups, ISO images, templates, and future VM storage expansion

---

## Design Goals

The storage architecture was built to achieve the following goals:

- isolate the hypervisor operating system from bulk storage workloads
- separate VM runtime storage from backup and installation media storage
- support easier maintenance and troubleshooting
- allow future storage growth without redesigning the full platform
- demonstrate realistic infrastructure engineering practices for virtualization environments

---

## Storage Overview

### Physical Storage Layout

| Device | Size | Role |
|--------|------|------|
| SSD RAID0 Virtual Disk | 223 GB | Proxmox installation disk and primary VM runtime storage |
| HDD RAID0 Virtual Disk | 465 GB | Secondary storage for backups, ISO images, templates, and VM expansion |



### Logical Storage Layers

| Layer | Component | Purpose |
|-------|-----------|---------|
| Hardware layer | PERC H700 RAID controller | Presents physical disks as RAID virtual disks |
| Hypervisor system layer | ext4 + LVM on SSD | Hosts Proxmox operating system, swap, and local-lvm |
| Secondary storage layer | LVM + ext4 on HDD | Hosts file-based storage and expandable VM storage |
| Proxmox storage abstraction | local, local-lvm, hdd-files, hdd-vms | Provides storage targets for different content types |

---

## Physical Disk Design

### SSD System Disk

The SSD was selected as the primary hypervisor disk because it provides faster read and write performance for:

- hypervisor boot operations
- package management
- service startup
- VM runtime I/O

This disk hosts the Proxmox operating system and the default VM storage pool.

### HDD Secondary Disk

The HDD was reserved for file-oriented and bulk storage workloads, including:

- backups
- ISO images
- container templates
- snippets
- future VM disk expansion

This separation prevents backup and media storage from competing directly with the hypervisor system disk.

---

## RAID Architecture

The server uses a **Dell PERC H700** controller.

Each physical disk was presented as its own **RAID 0 virtual disk**:

| Virtual Disk | Underlying Disk | RAID Level | Purpose |
|--------------|-----------------|------------|---------|
| SSD_RAID0 | 223 GB SSD | RAID 0 | Hypervisor and primary VM storage |
| HDD | 465 GB HDD | RAID 0 | Secondary storage |

![Physical Storage Layout](../screenshots/hardware/RAID.png)

### Design Decision

RAID 0 was used here because each virtual disk maps to a single physical disk. In this design, RAID 0 does not provide redundancy; it provides controller-managed disk presentation to the operating system.

This is acceptable for a lab environment, but it should be clearly understood that:

- there is **no fault tolerance**
- disk failure would result in data loss on the affected virtual disk
- backups remain essential

---

## SSD Storage Architecture

The SSD hosts the Proxmox installation and default storage layers.

### Installer Layout

During installation, the following boot disk configuration was selected:

| Parameter | Value |
|----------|-------|
| Filesystem | ext4 |
| Total disk size | 223 GB |
| Swap | 8 GB |
| Root volume | 30 GB |
| Data volume | 150 GB |
| Free LVM space | 30 GB |

![Installer Layout](../screenshots/installation/disk-layout.png)

### Resulting Layout

| Component | Purpose |
|-----------|---------|
| `/boot` and EFI partitions | Boot support |
| `pve-root` | Hypervisor root filesystem |
| `pve-swap` | Swap |
| `pve-data` | Local LVM-thin storage for VM disks and containers |
| Free VG space | Reserved for future adjustment |

### Why This Layout Was Chosen

This layout keeps the operating system small and controlled while reserving most SSD capacity for virtualization workloads.

Benefits:

- root filesystem remains isolated from VM storage growth
- VM disks use faster SSD-backed storage
- reserved free space allows later adjustment if operational needs change

---

## HDD Storage Architecture

The HDD was configured as a separate storage domain after Proxmox installation.

### Initial State

After installation, the system detected the secondary disk as:

- `/dev/sdb`
- approximately 465 GB

The disk contained an existing partition that was removed before reuse.

### LVM Design on HDD

A dedicated volume group was created on the HDD:

- `VG_hhd`

Two logical volumes were created:

| Logical Volume | Size | Intended Role |
|----------------|------|---------------|
| `lv_hdd_files` | 200 GB | File-based Proxmox storage |
| `lv_hdd_vms` | 265 GB | Future VM / container storage expansion |

![LVM](../screenshots/proxmox-hdd/lsblk_initial.png)

### Filesystem Design

The `lv_hdd_files` logical volume was formatted with `ext4`.

This filesystem is mounted at:

- `/mnt/pve/hdd_files`

### Mount Persistence

Instead of using `/etc/fstab`, the mount was configured using a **systemd mount unit**.

This design improves consistency with modern Linux service management and makes the mount easier to verify and manage using systemd tooling.

---

## Proxmox Storage Roles

The platform uses multiple Proxmox storage targets, each with a distinct purpose.

### `local`

Type:

- Directory storage on the system disk

Used for:

- backups
- ISO images
- container templates
- import files

### `local-lvm`

Type:

- LVM-thin storage on SSD

Used for:

- VM disk images
- container root disks

This is the primary runtime storage pool.

### `hdd-files`

Type:

- Directory storage on HDD-backed ext4 filesystem

Used for:

- backups
- ISO images
- snippets
- imports
- container templates

This storage is intended for file-based content rather than active VM block storage.

### `hdd-vms`

Type:

- LVM storage on HDD logical volume

Used for:

- VM disk images
- containers

This provides additional capacity for workloads that do not require SSD speed.

---

## Storage Tiering Strategy

The design creates basic storage tiers inside the homelab platform.

### Tier 1: SSD Runtime Tier

Used for:

- Proxmox system components
- active VM disks
- container disks

Characteristics:

- lower latency
- better responsiveness
- suitable for frequently accessed workloads

### Tier 2: HDD Capacity Tier

Used for:

- backups
- ISO images
- templates
- less performance-sensitive VM storage

Characteristics:

- larger capacity
- lower performance
- suitable for bulk and archival-style storage

---

## Architecture Diagram

```text
Physical Layer
┌─────────────────────────────────────────────┐
│ Dell PowerEdge R610                         │
│ PERC H700 RAID Controller                   │
├─────────────────────────────────────────────┤
│ Virtual Disk 0: SSD_RAID0   223 GB          │
│ Virtual Disk 1: HDD         465 GB          │
└─────────────────────────────────────────────┘

SSD System Disk (/dev/sda)
┌─────────────────────────────────────────────┐
│ EFI / Boot partitions                       │
│ pve-root   30G                              │
│ pve-swap    8G                              │
│ pve-data  150G  (LVM-thin)                  │
│ free       30G                              │
└─────────────────────────────────────────────┘
                │
                ├── local        → ISO / backup / template
                └── local-lvm    → VM disks / containers

HDD Secondary Disk (/dev/sdb)
┌─────────────────────────────────────────────┐
│ VG_hhd                                      │
│ ├── lv_hdd_files   200G  → ext4             │
│ └── lv_hdd_vms     265G  → LVM storage      │
└─────────────────────────────────────────────┘
                │
                ├── hdd-files   → backup / ISO / snippets / templates
                └── hdd-vms     → VM disks / containers
```


## Operational Rationale

### Why Separate System and Secondary Storage

Keeping the hypervisor on the **SSD** while moving bulk storage functions to the **HDD** improves:

- storage organization
- troubleshooting clarity
- operational safety
- future scalability

For example, if backups consume large amounts of space, the impact is isolated from the root filesystem.

---

### Why Use LVM on the HDD

LVM was used instead of creating a single fixed filesystem directly on the disk because LVM provides:

- flexible logical volume management
- easier future resizing
- clearer separation of file storage and VM storage
- a more realistic enterprise-style administration model

---

### Why Use ext4 for File Storage

`ext4` was selected for the file-based HDD storage because it is:

- stable
- simple to administer
- well understood
- appropriate for directory-based storage in Proxmox

---

### Why Use a systemd Mount Unit

A systemd mount unit was used to make the mount configuration explicit and consistent with the rest of the service-managed Linux environment.

Benefits include:

- validation with `systemd-analyze verify`
- clearer service dependency handling
- easier operational management through systemd

---

## Verification

The storage architecture was validated using:

- `lsblk` to confirm disk and logical volume layout
- `pvs`, `vgs`, and `lvs` to validate LVM state
- `mkfs.ext4` to create the file-based filesystem
- `systemd-analyze verify` to validate the mount unit
- Proxmox storage configuration view to confirm integration
- successful mount verification at `/mnt/pve/hdd_files`

![Verification](../screenshots/proxmox-hdd/final_lsblk.png)

---

## Risks and Constraints

This design has several important constraints.

### No Disk Redundancy

Both virtual disks are **single-disk RAID 0 virtual disks**. This means:

- no hardware redundancy
- disk failure causes data loss on the affected storage tier

---

### Lab-Oriented Design

This architecture is appropriate for a **homelab and portfolio environment**, but production systems would often include:

- mirrored or redundant storage
- backup replication
- monitoring and alerting on storage health
- more formal capacity planning

---

### Naming Consistency

The volume group name `VG_hhd` works functionally but should later be standardized to a more consistent naming convention such as:

- `vg_hdd`
- `vg_storage`

This improves readability and professionalism.

---

## Current Result

The platform now provides:

- a dedicated **SSD-backed hypervisor and VM runtime layer**
- a separate **HDD-backed storage layer** for file content and VM expansion
- persistent mount management through **systemd**
- **Proxmox-integrated storage targets** aligned to distinct operational purposes

This storage design supports the next stages of the infrastructure platform, including:

- VM deployment
- ISO management
- backup workflows
- service hosting
- future operational runbooks

---

## Next Steps

The next storage-related documentation should include:

- backup strategy and retention policy
- VM placement decisions across storage tiers
- restore procedures
- storage monitoring and capacity checks
- incident documentation for disk, mount, or storage failures
