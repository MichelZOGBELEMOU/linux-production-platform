# Incident 001 — Systemd Mount Unit Not Mounted at Boot

## Summary

A systemd mount unit responsible for mounting the logical volume `lv_hdd_files` failed to activate during system boot.  
The logical volume existed and the filesystem was healthy, but the mount point `/mnt/pve/hdd_files` remained unmounted after reboot.

Investigation revealed that the mount unit had incorrect systemd target dependencies, creating a boot ordering conflict involving `network.target` and `local-fs.target`.  
The issue was resolved by simplifying the unit configuration and attaching the mount only to `local-fs.target`.

---

## Infrastructure Context

Host  
Proxmox Hypervisor (Dell PowerEdge R610)

Filesystem  
ext4

Logical Volume

```
/dev/mapper/VG_hdd-lv_hdd_files
```

Mount Point

```
/mnt/pve/hdd_files
```

Systemd Mount Unit

```
/etc/systemd/system/mnt-pve-hdd_files.mount
```

---

## Symptoms

After reboot, the logical volume was present but the filesystem was not mounted.

Verification command:

```
lsblk
```

Output showed the logical volume but no associated mount point.

Checking the mount unit:

```
systemctl status mnt-pve-hdd_files.mount
```

Result:

```
Active: inactive (dead)
```

This indicated that the mount unit did not activate during system boot.

---

## Investigation

The systemd journal logs were inspected:

```
journalctl -u mnt-pve-hdd_files.mount
```

Relevant log entries:

```
local-fs.target: Found ordering cycle on networking.service/stop
local-fs.target: Found dependency on network.target/stop
local-fs.target: Found dependency on mnt-pve-hdd_files.mount/stop
local-fs.target: Job networking.service/stop deleted to break ordering cycle
```

These messages indicate that systemd detected a dependency ordering cycle during boot.

When such cycles occur, systemd automatically removes one job in the dependency chain to break the cycle.  
In this case, the mount job was skipped.

The mount unit configuration was then inspected:

```
systemctl cat mnt-pve-hdd_files.mount
```

The configuration showed that the mount unit was attached to multiple boot targets.

---

## Root Cause

The mount unit contained the following installation configuration:

```
After=network.target
[Install]
WantedBy=multi-user.target
```

Mount units representing local filesystems should normally attach only to:

```
local-fs.target
```

Associating the mount unit with `multi-user.target` introduced an unnecessary dependency relationship during the boot process.  
This contributed to a dependency ordering conflict involving:

- `network.target`

Systemd resolved the cycle by removing one of the jobs, which resulted in the mount operation being skipped during boot.

---

## Resolution

The mount unit configuration was simplified to remove unnecessary targets.

Correct configuration:

```
[Install]
WantedBy=local-fs.target
```

Unnecessary dependencies on network and service-level targets were removed.

The systemd configuration was reloaded:

```
systemctl daemon-reload
```

The system was then rebooted to validate the correction.

---

## Verification

After reboot, the mount unit activated successfully.

Verification commands:

```
systemctl status mnt-pve-hdd_files.mount
```

Result:

```
Active: active (mounted)
```

Confirming the filesystem mount:

```
mount | grep hdd_files
```

The filesystem was successfully mounted at:

```
/mnt/pve/hdd_files
```

---

## Lessons Learned

Key operational insights from this incident:

- Local filesystem mounts should be attached to `local-fs.target`
- Associating mount units with higher-level targets such as `multi-user.target` can introduce unnecessary dependencies
- Systemd automatically removes jobs when dependency cycles occur
- Boot-time issues are often best diagnosed using `journalctl` logs
- Simplifying systemd unit dependencies can resolve complex boot ordering conflicts

---

## Screenshots


