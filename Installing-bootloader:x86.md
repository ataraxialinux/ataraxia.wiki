# Introduction
This page tells how to install bootloader in januslinux. It's very easy to do that.


# Available bootloaders
januslinux have these bootloaders:
```
syslinux - BIOS bootloader
efibootmgr - EFI bootloader
```


# Installing syslinux
You need have installed `syslinux` package. So let's go!
To install `syslinux` on your drive use this commands:
```
extlinux --install /boot/syslinux
```
And applying changes on your drive:
```
dd if=/usr/share/syslinux/mbr.bin of=/dev/[your drive] bs=440
```
**ATTETION!**
If your root partition is not `sda2` please replace it in `/boot/syslinux/syslinux.cfg` to your root partition!

**ATTETION!**
If you have installed bootloader on portable drive (USB flash drive, SD card etc.) you should add `rootwait` in `APPEND` string!


# Installing efibootmgr
You need have installed `efibootmgr` package. So let's go!
To install `syslinux` on your drive use this commands:
```
efibootmgr -d /dev/[your drive] -p [number of your ESP partition] -c -L "januslinux" -l /vmlinuz -u "root=/dev/[your root partition] ro quiet"
```
**ATTETION!**
If you have installed bootloader on portable drive (USB flash drive, SD card etc.) you should use this command:
```
efibootmgr -d /dev/[your drive] -p [number of your ESP partition] -c -L "januslinux" -l /vmlinuz -u "root=/dev/[your root partition] rootwait ro quiet"
```