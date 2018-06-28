# Preparation
januslinux haven't any installation program. Every step you need to do manually. Installation process is very similar to [Arch Linux](https://www.archlinux.org).

## Writing image on USB
To be written

## Writing image on CD/DVD
To be written

# Connecting to the Internet
januslinux downloads and installs packages from the Internet. So, let's configure network.

### Listing available devices
You need to be sure what interface you will use. It affect on network card what you will use for connection. To list available interfaces use this command:
```
ifconfig -a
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

# Partitioning
januslinux have 2 programs for disk partitioning `cfdisk` and `fdisk`. We will use `cfdisk`. To start partitioning use this command:
```
cfdisk -z /dev/[your device]
```
You need to have two partitions for `/boot` and `/`.

For `/boot` you should allocate 512M+ and make this partition bootable.

For `/` you may allocate any size.

# Format partitions
To format `/boot` partition you should use this command:
```
mkfs.ext2 /dev/[/boot partition]
```
To format `/` partition you should use this command:
```
mkfs.ext4 /dev/[/ partition]
```

# Mounting partitions
To mount `/` partition use this command:
```
mount /dev/[/ partition] /mnt
```
To mount `/boot` partition use this command:
```
mkdir -p /mnt/boot
mount /dev/[/boot partition] /mnt/boot
```

# Installing base system
Let's install base packages. Choose bootloader:
```
syslinux - bootloader for BIOS
efibootmgr - bootloader for EFI
```
Install base packages:
```
pacstrap /mnt base [your bootloader] --root /mnt
```

# Basic system configuration for boot
Generating /etc/fstab
```
genfstab -U /mnt >> /mnt/etc/fstab
```

# Installing bootloader
januslinux uses syslinux as BIOS bootloader. To install that you need use these commands:
```
extlinux --install /mnt/boot/syslinux
dd if=/usr/share/syslinux/mbr.bin of=/dev/[your device] bs=440
```

# Configuring bootloader
To configure bootloader use this command:
```
vi/vim/nano/rnano /mnt/boot/syslinux/syslinux.cfg
```
and replace "*root device*" to "[/ partition]".

# Copying network configuration(optional):
To do this action use these commands:
```
rm -rf /mnt/etc/network/interfaces
cp /etc/network/interfaces /mnt/etc/network/interfaces
```

# Setting root password(optional):
To do this action use these commands:
```
yes [your password] | chroot /mnt /usr/bin/passwd
```

# Congratulation
You've installed januslinux on your hard drive or solid state drive! Explore and enjoy!