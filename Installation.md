# Introduction
Welcome to the "Installation:" page! In this page we are explaining installation method of januslinux for x86 and PowerPC-based PCs. Installation of januslinux is very similar to Gentoo or Arch installation method.


# Pre-installation

## Listing keyboard layouts
januslinux supports many keyboard layouts. By default it uses American keyboard layout. To list them you should use this command:
```
ls /usr/share/kbd/keymaps/**/*.map.gz
```

## Setting up your keyboard layout
If you haven't keyboard with American layout you should set keyboard layout via this command:
```
loadkeys [your layout]
```

## Checking for EFI support [x86]
januslinux supports EFI. To check for EFI use this command:
```
ls /sys/firmware/efi/efivars
```

## Listing network interfaces
januslinux supports networking. To list available network devices use this command:
```
ifconfig -a
```
But if you have small screen use this command:
```
ifconfig -a | less
```

## Setting up network for dhcp
januslinux uses ifup/ifdown scripts. To setup your dhcp connection add these strings to `/etc/network/interfaces`:
```
auto lo [your interface]
iface lo inet loopback
iface [your interface] inet dhcp
```
And restart network configuration using this command:
```
ifup -a
```

## Setting up static network
januslinux uses ifup/ifdown scripts. To setup your static connection add these strings to `/etc/network/interfaces`:
```
auto lo [your interface]
iface lo inet loopback
iface [your interface] inet static
address [your address]
netmask [your netmask for example 255.255.255.0]
gateway [your gateway]
```
And restart network configuration using this command:
```
ifup -a
```

## Setting up wireless network
To be written

## Setting up ipv6
To be written

## Partition the disks
januslinux have two partition programs `cfdisk`, `fdisk` and `gptfdisk`. To list disks use this command:
To start partitioning use this command:
```
cfdisk /dev/[your drive]
```
For people who use GPT partition table:
```
gdisk /dev/[your drive]
```

## Format the partitions
You should have at least 1 partition for `/`. But you can add partitions for `/boot/`, `/home/` and `swap`.

### Format boot partition
If you decided to make `/boot/` partition use this command: (It's optional in general, but required for EFI users)
```
mkfs.ext2 /dev/[your boot partition]
```
For EFI users:
**WARNING**: Don't forget to change partition type to `EFI System Partition (ESP)`!
```
mkfs.vfat /dev/[your boot partition]
```

### Format root partition
Root partition should be format as `ext4` filesystem. To do this use this command:
```
mkfs.ext4 /dev/[your root partition]
```

### Format home partition (optional)
Home partition should be format as `ext4` filesystem. To do this use this command:
```
mkfs.ext4 /dev/[your home partition]
```

### Making swap partition (optional)
To make swap partition use this command:
```
mkswap /dev/[your swap partition]
```

## Mount file systems
In order you should to mount boot and root partitions. Mount partitions order:
```
1. Mount root partition
2. Creating directory for boot partition
3. Mount boot partition in boot directory
```

### Mount root partition:
```
mount /dev/[root partition] /mnt
```

### Mount boot partition:
```
mkdir -p /mnt/boot
mount /dev/[boot partition] /mnt/boot
```
**WARNING:** use this if you're EFI user
```
mkdir -p /mnt/boot/efi
mount /dev/[boot partition] /mnt/boot/efi
```

## Mount optional file systems
In order you should to mount home and swap partitions. Mount partitions order:
```
1. Creating directory for home partition
2. Mount home partition in home directory
3. Mount swap partition
```

### Mount home partition:
```
mkdir -p /mnt/home
mount /dev/[home partition] /mnt/home
```

### Mount swap partition:
```
swapon /dev/[swap partition]
```


# Installing stage archive
januslinux have pre-compiled rootfs. It's called stage archive.

## Download stage archive
To download stage archive use this command:
```
cd /mnt
curl -C - -L -O https://github.com/JanusLinux/janus/releases/download/[release]/januslinux-[release]-[architecture].tar.xz
```

## Unpack stage archive
To unpack stage archive use this command:
```
tar -xvf januslinux-[release]-[architecture].tar.xz -C /mnt
```

## Generating fstab
To make januslinux bootable you should generate `/etc/fstab` file. To do this use this command:
```
genfstab -U /mnt >> /mnt/etc/fstab
```

# Entering chroot
To enter chroot we need to mount basic file systems. To do this use this command:
```
mount -t proc proc /mnt/proc
mount -t sysfs none /mnt/sys
mount --bind /dev /mnt/dev
mount --bind /tmp /mnt/tmp
mount --bind /run /mnt/run
```
And then you can enter chroot using this command:
```
chroot /mnt /bin/mksh
```

# Syncing local tree
januslinux is a source-based Linux distribution. It uses `prt-get` to install ports. So we need get them:
```
reposync
```

# Basic configuring
januslinux have two text editors `vi` and `nano`. You need to edit this files:
```
/etc/hostname  - To configure host name
/etc/keymap    - To configure keymap. Just add your keymap that you've chosen in pre-installation process. (Optional)
/etc/font      - To configure console font. (Optional)
```

# Changing root password
This is optional step, but if you need it use this command:
```
passwd
```


# Final steps
The main bootloader is:
```
grub - bootloader for x86 and PowerPC. Supports EFI and BIOS (for x86).
```
Installing grub on your system:
```
prt-get depinst grub
```
To install grub on your device:
```
grub-install /dev/[device]
```
EFI users should use this:
```
grub-install
```
And update configuration:
```
grub-mkconfig -o /boot/grub/grub.cfg
```

# Congratulation
You have installed januslinux on your computer. Explore!
