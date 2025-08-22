# ex-2-pp

task 2: STEP 1: create physical volume
1. Add 2 new disks
2. partition the disks
3. create physical volumes of 2 created partitions

STEP 2: create volume group 

STEP 3: Create Logical volume

STEP 4: Format and mount
1. mount it persistently
2. extend the size of xfs file system

# On host machine creating a new instance
multipass launch --name lvm-test --disk 20G --memory 2G
multipass shell lvm-test
STEP 1: Add Two New Disks to Multipass Instance
Since multipass instances are VMs, we need to simulate adding disks by creating disk image files:
sudo su -
# Create two disk image files
dd if=/dev/zero of=/tmp/disk1.img bs=1M count=1024  # 1GB
dd if=/dev/zero of=/tmp/disk2.img bs=1M count=1024  # 1GB

# Create loop devices
losetup /dev/loop1 /tmp/disk1.img
losetup /dev/loop2 /tmp/disk2.img

# Verify the devices
lsblk

STEP 2: Partition the Disks
# Partition first disk
fdisk /dev/loop1

# Inside fdisk (press these keys):
# n (new partition)
# p (primary)
# 1 (partition number) 
# Enter (accept default start)
# Enter (accept default end)
# t (change partition type)
# 8e (Linux LVM)
# w (write changes and exit)

# Partition second disk
fdisk /dev/loop2
# Repeat the same process

STEP 3: Create Physical Volumes
# Install LVM tools if not already installed
apt update && apt install -y lvm2

# Create physical volumes
pvcreate /dev/loop1
pvcreate /dev/loop2

# Verify physical volumes
pvdisplay
pvs

STEP 4: Create Volume Group
# Create volume group named 'demo_vg'
vgcreate demo_vg /dev/loop1 /dev/loop2

# Verify volume group
vgdisplay demo_vg
vgs

STEP 5: Create Logical Volume
# Create logical volume using 80% of available space
lvcreate -l 80%FREE -n demo_lv demo_vg

# Or create with specific size (e.g., 1.5GB)
# lvcreate -L 1.5G -n demo_lv demo_vg

# Verify logical volume
lvdisplay /dev/demo_vg/demo_lv
lvs

STEP 6: Format with XFS Filesystem
# Install XFS utilities
apt install -y xfsprogs

# Format the logical volume
mkfs.xfs /dev/demo_vg/demo_lv

# Verify the filesystem
blkid /dev/demo_vg/demo_lv

STEP 7: Mount and Make Persistent
Mount the Logical Volume
# Create mount point
mkdir -p /mnt/lvm_data

# Mount the logical volume
mount /dev/demo_vg/demo_lv /mnt/lvm_data

# Verify mount
df -h /mnt/lvm_data
ls -la /mnt/lvm_data/

Make it Persistent
# Get the UUID
blkid /dev/demo_vg/demo_lv

# Edit fstab
nano /etc/fstab

# Add this line (replace UUID with your actual UUID):
UUID=your-actual-uuid-here /mnt/lvm_data xfs defaults 0 2

# Test the fstab entry
umount /mnt/lvm_data
mount -a
df -h /mnt/lvm_data

STEP 8: Extend XFS Filesystem
When you want to expand the logical volume:
# First, extend the logical volume (add 500MB)
lvextend -L +500M /dev/demo_vg/demo_lv

# Or extend to use all free space
# lvextend -l +100%FREE /dev/demo_vg/demo_lv

# Extend the XFS filesystem to use the new space
xfs_growfs /mnt/lvm_data

# Verify the new size
df -h /mnt/lvm_data




