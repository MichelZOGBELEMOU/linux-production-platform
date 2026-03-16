# Proxmox HDD Storage Configuration

## Overview

This document describes the configuration of a secondary HDD used for storage in the Proxmox hypervisor environment.

The storage was designed to separate the hypervisor system  ssd disk from bulk hdd storage used for:

- vm disk images extension
- backups
- ISO images
- container templates

The configuration uses **LVM logical volumes** and a **systemd mount unit** to provide persistent and structured storage management.

---

# System Context

Host: Dell PowerEdge R610  
Hypervisor: Proxmox VE 9.1  
System Disk: 223 GB SSD  
Secondary Disk: 465 GB HDD  
RAID Controller: Dell PERC H700

---

# Storage Design

## Disk Layout

| Disk | Purpose |
|-----|------|
| SSD | Hypervisor system |
| HDD | Secondary storage |

The HDD is divided into two logical volumes.

| Logical Volume | Size | Purpose |
|---|---|---|
| lv_hdd_files | 200G | backups / ISO / templates |
| lv_hdd_vms | 265G | non critical VM disks |

---

# Repository Configuration

The enterprise Proxmox repository requires a paid subscription.

For the lab environment, the enterprise repository was disabled and replaced with the **no-subscription repository**.

## Inspect Existing Repository Configuration

```bash
ls /etc/apt/sources.list.d/
cat /etc/apt/sources.list.d/pve-enterprise.sources
cat /etc/apt/sources.list.d/debian.sources
```

## Repository Configuration Inspection


---

## Disable Enterprise Repository

```bash
mv /etc/apt/sources.list.d/pve-enterprise.sources \
/etc/apt/sources.list.d/pve-enterprise.sources.bak
```

---

## Add No-Subscription Repository

```bash
nano /etc/apt/sources.list.d/pve-no-subscription.sources
```

Content:

```text
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```


---

# Initial Storage Verification

Verify the current disk layout.

```bash
lsblk
```

Expected devices:

| Device | Size | Role |
|------|------|------|
| /dev/sda | 223G | Proxmox system disk |
| /dev/sdb | 465G | Secondary storage |

### Screenshot

![alt text](../../screenshots/proxmox-hdd/lsblk_initial.png)
---

# Disk Preparation

The HDD contained an existing partition that prevented LVM initialization.

Attempting to create a physical volume resulted in:

```
Cannot use /dev/sdb: device is partitioned
```



---

# Remove Existing Partition

Use `fdisk` to remove the existing partition.

```bash
fdisk /dev/sdb
```
---

# LVM Configuration

## Create Physical Volume

```bash
pvcreate /dev/sdb
```

## Create Volume Group

```bash
vgcreate VG_hhd /dev/sdb
```

# Logical Volume Creation

Two logical volumes were created.

## File Storage Logical Volume

```bash
lvcreate -L 200G VG_hhd --name lv_hdd_files
```


---

## VM Storage Logical Volume

```bash
lvcreate -L 265G VG_hhd --name lv_hdd_vms
```


---

# Verify LVM Layout

```bash
lvs
vgs
lsblk
```

### Screenshot

![alt text](../../screenshots/proxmox-hdd/lblk2.png)
---

# Filesystem Creation

The logical volume used for file storage was formatted with ext4.

```bash
mkfs -t ext4 /dev/mapper/VG_hhd-lv_hdd_files
```

---

# Mount Point Creation

Create a directory to mount the filesystem.

```bash
mkdir -p /mnt/pve/hdd_files
```

---

# Persistent Mount Configuration

A **systemd mount unit** was used instead of `/etc/fstab`.

File created:

```
/etc/systemd/system/mnt-pve-hdd_files.mount
```

Configuration:

```ini
[Unit]
Description=lv_hdd_files Mount
After=network.target

[Mount]
What=/dev/mapper/VG_hhd-lv_hdd_files
Where=/mnt/pve/hdd_files
Type=ext4
Options=defaults

[Install]
WantedBy=multi-user.target
```

---

# Validate Mount Unit

```bash
systemd-analyze verify /etc/systemd/system/mnt-pve-hdd_files.mount
```

### Screenshot

![alt text](../../screenshots/proxmox-hdd/status.png)
---

# Activate Mount

```bash
systemctl daemon-reload
systemctl enable --now mnt-pve-hdd_files.mount
```

Verify:

```bash
lsblk
```


# Proxmox Storage Integration

The directory storage was added through the Proxmox web interface.

| Setting | Value |
|------|------|
| ID | hdd-files |
| Path | /mnt/pve/hdd_files |

Content types enabled:

- Backup
- Import
- ISO images
- Snippets

### Screenshot

![alt text](../../screenshots/proxmox-hdd/directory.png)
---

# Backup Retention Policy

Retention policy configured:

| Retention Type | Value |
|------|------|
| Keep Last | 7 |
| Keep Daily | 4 |
| Keep Monthly | 3 |

### Screenshot
![alt text](../../screenshots/proxmox-hdd/backup.png)

---

# Final Storage Layout

```
SSD
 └── Proxmox system
 └── LVM thin pool

HDD
 ├── lv_hdd_files (ext4)
 │   └── backups / iso / templates
 └── lv_hdd_vms (LVM)
     └── VM disks
```

### Screenshot
![alt text](../../screenshots/proxmox-hdd/storage-overview.png)
---

# Operational Rationale

## Separation of System and Storage

Keeping the hypervisor on the SSD while using the HDD for bulk storage improves:

- performance isolation
- operational safety
- easier troubleshooting
- better storage organization

---

## Use of LVM

LVM allows:

- flexible storage resizing
- separation of storage roles
- enterprise-style storage administration
- easier expansion later

---

## Use of ext4

ext4 was selected because it is:

- stable
- widely supported
- simple to administer
- appropriate for directory storage in Proxmox

---

## Use of systemd Mount Units

Using a systemd mount unit instead of `/etc/fstab` provides:

- explicit service management
- validation using `systemd-analyze`
- clearer dependency control

---

# Result

The hypervisor now uses a **two-tier storage architecture**:

| Storage | Role |
|------|------|
| SSD | Proxmox system |
| LVM-thin | VM runtime disks |
| HDD directory | backups and ISO storage |
| HDD LVM | additional VM storage |


