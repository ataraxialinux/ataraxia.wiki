# Introduction

januslinux is fast and mini Linux distribution. One goal of januslinux is provide opportunity to cross-compile and bootstrap bootable filesystem and raw image (WIP). januslinux's build system is very simple. It's very similar to CLFS.

# Preparation

## Installing host packages
I'll use Debian as host Linux distribution. I'll recommend to use Debian sid or testing. Here is command to install host packages:
```
apt-get install build-essential gcc-multilib g++-multilib m4 wget gawk bc bison flex libelf-dev libssl-dev texinfo python3 python2 meson ninja-build cmake perl libtool autoconf automake autopoint gperf bsdtar libarchive-dev fakeroot re2c xorriso -y
```
But if you use ArchLinux you should install these packages:
```
pacman -S m4 wget gawk bc bison flex elfutils texinfo python python2 meson ninja re2c cmake perl libtool autoconf automake gettext gperf libarchive fakeroot base-devel
```

## Installing pacman package manager
First you need pacman package manager because januslinux using it. Here is instruction to build that. All actions should be performed as root.

```
mkdir -p /tmp/pacman
wget https://sources.archlinux.org/other/pacman/pacman-5.0.2.tar.gz
tar -xf pacman-5.0.2.tar.gz
cd pacman-5.0.2/
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --disable-nls
make -j$($expr (nproc) + 1) && make -C contrib -j$(expr $(nproc) + 1)
make install -j$(expr $(nproc) + 1) && make -C contrib install -j$(expr $(nproc) + 1)
```

## Sudo, don't ask for password!
januslinux uses sudo to perform some actions as root. So as not to bother entering a password we'll disable asking for that. Run this command as root: `nano /etc/sudores` and add this sting to file:
```
*your username* ALL=(ALL) NOPASSWD: ALL
```
And save that!

## dash is too bad!
We're going to replace symlink `/bin/sh`. Debian uses `dash` as `/bin/sh` symlink instead of `bash`. Let's fix that!
You should perform this action as root.
```
cd /bin
rm -rf sh
ln -sf bash sh
```

# Building
This is second stage of building of januslinux. It's very easy to do. For that you **MUST** login as **YOUR** user. januslinux supports 3 architectures:
```
x86_64 - 64-bit x86 architecture
aarch64 - 64-bit ARM architecture
armhf - 32-bit ARM (armv7l hard float) architecture
```
You should build januslinux via this command:
```
BARCH=[supported architecture] ./mk repository
```
While januslinux builds I advice you to watch movie (or anime hehe) or do something another. When it finished I'll congratulate with success! So you've built januslinux. Enjoy!

# Building image
This is the final stage of building of januslinux. You should build januslinux's *.iso image via this command:
```
BARCH=[supported architecture] ./mk image
```