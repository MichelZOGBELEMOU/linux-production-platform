# Incident INC-004 — Proxmox LVM Storage Reported as Full

## Incident Metadata

Incident ID: INC-004  
System: Proxmox Hypervisor  
Component: LVM Storage  
Severity: Medium  
Status: Resolved  

---

# Incident Summary

During the configuration of additional HDD storage on the Proxmox host, the storage was reported as **99.95% used**, even though no virtual machines or data had been created on the disk.

This prevented the creation of new VM disks on the storage.

Proxmox displayed:

```
Usage: 99.95% (499.29 GB of 499.55 GB)
```

---

# Environment

Host: Proxmox VE 9  
Disk: `/dev/sdb` (~465 GB)

Initial storage architecture:

```
/dev/sdb
└─ VG_hdd
   ├─ lv_hdd_files 200G
   └─ hhd-vms 265G
```

The Proxmox storage entry was configured as:

Type: LVM  
Content: Disk image, Container

---

# Symptoms

The Proxmox web interface reported the storage as almost completely full even though no VM disks had been created.

This prevented Proxmox from allocating new virtual machine disks.

Screenshot:

```
[Screenshot: Proxmox storage showing disk usage near 100%]
```

---

# Investigation

The storage layout was inspected using standard Linux LVM tools.

Command:

```
sudo lvs
```

Result:

```
LV           VG      Attr       LSize
hhd-vms      VG_hdd  twi-a-tz-- 265.11g
lv_hdd_files VG_hdd  -wi-ao---- 200.00g
```

Screenshot:

```
[Screenshot: lvs command showing logical volumes]
```

Analysis showed that the entire disk capacity had already been allocated to logical volumes.

```
200G lv_hdd_files
265G hhd-vms
----------------
≈465G total
```

As a result, the volume group had **no free extents** available.

From the Proxmox perspective, the storage therefore appeared fully allocated.

---

# Root Cause

The issue occurred because a logical volume (`hhd-vms`) had been manually created to reserve space for virtual machines.

However, when Proxmox storage is configured as **LVM storage**, Proxmox expects **free space in the volume group** in order to dynamically create logical volumes for VM disks.

Since all disk space had already been allocated to manually created logical volumes, Proxmox had no capacity available to create VM disk volumes.

---

# Resolution

The unused logical volume was removed to return free extents to the volume group.

Command executed:

```
sudo lvremove /dev/VG_hdd/hhd-vms
```

Screenshot:

```
[Screenshot: lvremove command removing logical volume]
```

After removal, the storage layout became:

```
/dev/sdb
└─ VG_hdd
   └─ lv_hdd_files 200G
```

The remaining free space in the volume group was then used to create an **LVM thin pool** for VM disks.

Command executed:

```
sudo lvcreate -l 100%FREE -T VG_hdd/vm-thinpool
```

Screenshot:

```
[Screenshot: lvcreate command creating thin pool]
```

---

# Proxmox Storage Reconfiguration

The old storage entry was removed from the Proxmox storage configuration.

Screenshot:

```
[Screenshot: removing old hdd-vms storage entry]
```

A new **LVM-Thin storage** was then created in Proxmox.

Configuration:

```
ID: hdd-vms
Volume Group: VG_hdd
Thin Pool: vm-thinpool
Content: Disk image, Container
```

Screenshot:

```
[Screenshot: Proxmox add LVM-thin storage configuration]
```

---

# Final Architecture

The corrected storage architecture is now:

```
/dev/sdb
└─ VG_hdd
   ├─ lv_hdd_files 200G
   │  └─ ext4 filesystem
   │  └─ mounted at /mnt/pve/hdd_files
   │
   └─ vm-thinpool
      └─ thin provisioned VM disks
```

This architecture separates:

• file storage (ISO images, backups, templates)  
• virtual machine block storage

---

# Verification

The configuration was validated using:

```
lvs
vgs
lsblk
pvesm status
```

Proxmox confirmed that the storage was operational.

Screenshot:

```
[Screenshot: Proxmox storage summary showing available capacity]
```

---

# Lessons Learned

Key operational insights from this incident:

• Proxmox LVM storage requires **free space in the volume group**  
• Proxmox should manage logical volumes used for VM disks  
• Thin provisioning with **LVM-Thin** is the preferred model for virtualization storage  
• Pre-allocating logical volumes can prevent virtualization platforms from managing storage dynamically

---

# Preventive Measures

Future storage deployments will follow this process:

1. Create physical volume
2. Create volume group
3. Create filesystem logical volumes if needed
4. Leave free space for virtualization storage
5. Use **LVM-Thin pools** for VM disk allocation

---

# Operational Insight

Virtualization platforms such as **Proxmox, VMware, and KVM environments** must control logical volume creation in order to dynamically allocate virtual machine disks.

Understanding this distinction is critical when designing production virtualization storage systems.
