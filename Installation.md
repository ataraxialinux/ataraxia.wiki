# Introduction
Welcome to the "Installation:" page! In this page we are explaining installation method of Ataraxia Linux for x86 and PowerPC-based PCs. Installation of Ataraxia Linux is very similar to Gentoo or Arch installation method.


# Pre-installation

## Verify image
Ataraxia Linux team provides a PGP keys to sign images. If you want to verify image, you should use GnuPG. Don't forget to add our public key to check signature.
Check integrity of iso file:
```
gpg --with-fingerprint ataraxialinux-[CPU architecture].iso.sig ataraxialinux-[CPU architecture].iso
```
Same with stage archive:
```
gpg --with-fingerprint ataraxialinux-[CPU architecture].tar.zst ataraxialinux-[CPU architecture].tar.zst
```

## Boot into Live CD
You should write Ataraxia's .iso image on your installation media. You can use your favorite method of doing this. After that, boot from your installation media.

## Listing keyboard layouts
Ataraxia Linux supports many keyboard layouts. By default it uses American keyboard layout. To list them you should use this command:
```
ls /usr/share/keymaps/**/*.map.gz | less
```

## Setting up your keyboard layout
If you don't have keyboard with American layout you should set keyboard layout via this command:
```
loadkeys [your layout]
```

## Checking for EFI support [x86-only]
Ataraxia Linux supports EFI. To check for EFI use this command:
```
ls /sys/firmware/efi/efivars
```

## Listing network interfaces
Ataraxia Linux supports networking. To list available network devices use this command:
```
ifconfig -a | less
```

## Setting up network for dhcp
Ataraxia Linux uses perp services to setup network. To setup your dhcp connection go to `/etc/perp` and copy `udhcpc` directory to `udhcpc-[interface]` and run following commands:
```
perpctl A udhcpc-[interface]
perpctl u udhcpc-[interface]
```
For static networks you should modify `/etc/rc.d/rc.local` by adding following lines and run it:
```
ip addr add [your router address]/[your mask, usually it's 24] dev [interface] broadcast +
ip link set [interface] up
ip route add default via [your gateway]
```
For wireless networks, modify `/etc/wpa_supplicant/wpa_supplicant.conf` by adding this lines:
```
network={
		ssid="[put your network name]"
		psk="[put your network password]"
}
```
Go to `/etc/perp` and copy `wpa_supplicant` directory to `wpa_supplicant-[interface]` and run following commands:
```
perpctl A wpa_supplicant-[interface]
perpctl u wpa_supplicant-[interface]
```

## Partition the disks
Ataraxia Linux have two partition programs `cfdisk`, `fdisk` and `gptfdisk`. To list disks use this command:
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
mkfs.fat -F32 /dev/[your boot partition]
```

### Format root partition
Root partition should be format with `reiser4` filesystem. To do this use this command:
```
mkfs.reiser4 /dev/[your root partition]
```

### Format home partition (optional)
Home partition also should be formatted as `reiser4` filesystem. To do this use this command:
```
mkfs.reiser4 /dev/[your home partition]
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
mkdir -p /mnt/boot/EFI
mount /dev/[boot partition] /mnt/boot/EFI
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
Ataraxia Linux have pre-compiled rootfs. It's called stage archive.

## Download stage archive
To download stage archive use this command:
```
cd /mnt
curl -C - -L -O https://github.com/ataraxialinux/ataraxia/releases/download/[release]/ataraxialinux-[CPU architecture].tar.zst
```

## Unpack stage archive
To unpack stage archive use this command:
```
tar -xvf ataraxialinux-[CPU architecture].tar.zst -C /mnt
```

## Configuring fstab
To make Ataraxia Linux bootable you should generate `/etc/fstab` file:
```
/dev/[boot partition]		/boot		ext2		noauto,noatime			1 2
/dev/[root partition]		/		reiser4		defaults,noatime		0 0
/dev/[home partition]		/home		reiser4		defaults,noatime		0 0
/dev/[swap partition]		none		swap		defaults			0 0
```

# Entering chroot
```
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /dev /mnt/dev
mount --bind /run /mnt/dev

cp /etc/rc.conf /mnt/etc/rc.conf

chroot /mnt /bin/mksh
```

# Syncing local tree
Ataraxia Linux is a source-based Linux distribution. It uses `ne` to install ports. So we need get them:
```
reposync
```

# Basic configuration
Ataraxia Linux provides 'vi' as it's default text editor. You have to edit `/etc/rc.conf` for basic configuration.

# Package manager configuration
Edit `/etc/ne/config` to enable use of all of your CPU cores for compilation.

# Extra network configuration:
Edit `/etc/hosts`
```
127.0.0.1	localhost.localdomain		localhost
::1		localhost.localdomain		localhost
127.0.1.1	*myhostname.localdomain*	*myhostname*
```

# Changing root password
This is optional step:
```
passwd
```

# Creating user:
```
adduser [your user]
```
And add your use to specific group:
```
addgroup [your user] [group]
```
You have to add your use in *users* group


# Final steps
The main bootloader is:
```
grub - bootloader for x86 and PowerPC. Supports EFI and BIOS (for x86).
```
Installing grub on your system:
```
ne -E grub
```
and if you have EFI system:
```
ne -E efibootmgr grub
```
To install grub on your device (for x86):
```
grub-install /dev/[device]
```
For EFI users:
```
grub-install --target=[x86_64 or i386]-efi  --bootloader-id=grub_uefi --recheck
```
EFI users should use this (for PowerPC):
```
grub-install
```
And update configuration:
```
grub-mkconfig -o /boot/grub/grub.cfg
```

Now, exit chroot environment:
```
exit
```
Unmount everything:
```
umount /mnt/proc
umount /mnt/sys
umount /mnt/dev
umount /mnt/run
umount /mnt/boot
umount /mnt/home
umount /mnt

swapoff /dev/[swap partition]
```
and reboot:
```
reboot
```

# Congratulation
You have installed Ataraxia Linux on your computer. Explore!