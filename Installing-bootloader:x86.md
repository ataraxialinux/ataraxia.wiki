# Introduction
This page tells how to install bootloader in januslinux. It's very easy to do that.


# Available bootloaders
januslinux have these bootloaders:
```
syslinux - BIOS bootloader
efibootmgr - EFI bootloader
```


# Installing syslinux
You need have installed package of `syslinux`. So let's go!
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