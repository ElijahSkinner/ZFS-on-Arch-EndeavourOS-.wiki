
# Generic ZFS Setup Guide for Linux (EndeavourOS / Arch)

This is a fill-in-the-blank guide for creating a ZFS pool with mirrored drives, optional hot spare, and mounting additional smaller drives individually.

## Notes:
`<drive1>` … `<drive5>` - drives for the main pool

`<pool_name>` - name for your ZFS pool (e.g., media)

`<dataset1>`, `<dataset2>` - datasets for organization (e.g., projects, games)

`<small_drive1>` - individually mounted drives

Snapshots help rollback edits and prevent accidental data loss

```bash
#Update your system
sudo pacman -Syu

#Install ZFS packages
sudo pacman -S zfs-dkms zfs-utils

#Load the ZFS kernel module
sudo modprobe zfs

#List all drives
lsblk

#Wipe old partitions on the drives for the main pool
# WARNING: This will erase ALL DATA on these drives
sudo wipefs -a /dev/<drive1> /dev/<drive2> /dev/<drive3> /dev/<drive4> /dev/<drive5>

#Create the ZFS pool with mirrored pairs and optional hot spare
sudo zpool create -f <pool_name> \
  mirror /dev/<drive1> /dev/<drive2> \
  mirror /dev/<drive3> /dev/<drive4> \
  spare /dev/<drive5>

#Set recommended pool properties
sudo zfs set compression=lz4 <pool_name>
sudo zfs set atime=off <pool_name>

#Create datasets for organization
sudo zfs create <pool_name>/<dataset1>
sudo zfs create <pool_name>/<dataset2>
sudo zfs create <pool_name>/<dataset3>

#(Optional) Set properties per dataset
sudo zfs set compression=lz4 <pool_name>/<dataset1>
sudo zfs set atime=off <pool_name>/<dataset1>

#Verify the pool and status
zpool status
zpool list

#Mount additional smaller drives individually
sudo mkfs.xfs /dev/<small_drive1>
sudo mkdir -p /mnt/<mount_point1>
sudo mount /dev/<small_drive1> /mnt/<mount_point1>

# Repeat for other small drives
# sudo mkfs.xfs /dev/<small_drive2>
# sudo mkdir -p /mnt/<mount_point2>
# sudo mount /dev/<small_drive2> /mnt/<mount_point2>

# Optional: Auto-mount at boot
# sudo blkid /dev/<small_drive1>  # Get UUID
# Add to /etc/fstab:
# UUID=<uuid> /mnt/<mount_point1> xfs defaults 0 0

#Take an initial snapshot (optional but recommended)
sudo zfs snapshot <pool_name>/<dataset1>@initial

```
### 5-Drive ZFS pool layout:
```
        ZFS Pool: <pool_name>
   ================================

       Mirror 1          Mirror 2
   ----------------   ----------------
   | Drive 1 |         | Drive 3 |
   | Drive 2 |         | Drive 4 |
   ----------------   ----------------
        |                   |
        +------ striped ------+
               (usable storage = 2 drives)

Hot Spare:
   ----------------
   | Drive 5 |
   ----------------
   (automatically replaces a failed drive in either mirror)
