# Introduction

januslinux is fast and mini Linux distribution. One goal of januslinux is provide opportunity to cross-compile and bootstrap bootable filesystem and raw image (WIP). januslinux's build system is very simple. It's very similar to CLFS.

# Preparation

## Installing host packages
I'll use Debian as host Linux distribution. I'll recommend to use Debian sid or testing. Here is command to install host packages:
```
apt-get install build-essential gcc-multilib g++-multilib m4 wget gawk bc bison flex libelf-dev libssl-dev texinfo python3 python meson ninja-build cmake perl libtool autoconf automake autopoint gperf bsdtar libarchive-dev fakeroot re2c pkg-config xorriso curl git syslinux-utils -y
```

## Installing npkg package manager
First you need pacman package manager because januslinux using it. Here is instruction to build that. All actions should be performed as root.

```
mkdir -p /tmp/npkg
cd /tmp/npkg
wget https://github.com/protonesso/npkg/archive/0.1.2.tar.gz
tar -xf 0.1.2.tar.gz
cd npkg-0.1.2
make PREFIX=/usr install -j$(expr $(nproc) + 1)
```

## dash is too bad!
We're going to replace symlink `/bin/sh`. Debian uses `dash` as `/bin/sh` symlink instead of `bash`. Let's fix that!
You should perform this action as root.
```
cd /bin
rm -rf sh
ln -sf bash sh
```

# Building
This is second stage of building of januslinux. It's very easy to do. For that you **MUST** login as **ROOT**. januslinux supports 7 architectures:
```
x86_64  - 64-bit x86 architecture
aarch64 - 64-bit ARM architecture
i686    - 32-bit x86 architecture
armv7h  - 32-bit ARM architecture version 7 hard float
armv6h  - 32-bit ARM architecture version 6 hard float
mipsel  - 32-bit MIPS architecture (little endian)
mips    - 32-bit MIPS architecture (big endian)
```
You should build januslinux temporary system via this command:
```
BARCH=[supported architecture] ./mk bootstrap
```
While januslinux builds I advice you to watch movie (or anime hehe) or do something another. When it finished I'll congratulate with success! So you've built januslinux. Enjoy!

# Entering chroot
To build januslinux you should enter chroot. To do this use this command:
```
./mk enter-chroot
```

# Building final system
You need have entered chroot to do that! To build final system of januslinux use this command:
```
build-final-system
```

# Building image
This is the final stage of building of januslinux. You should build januslinux's *.iso image via this command:
```
BARCH=[supported architecture] ./mk image
```

# Building stage archive
This is the second final stage of building of januslinux. You should build januslinux's stage archive image via this command:
```
BARCH=[supported architecture] ./mk stage
```