# Introduction
Welcome to the "Package management" page! On this page, we're explaining the usage of Ataraxia Linux's package manager called "neko". neko is a simple package manager made for Ataraxia Linux. It used to be friendly package manager compatible with CRUX Pkgfiles. neko compiles and installs "ports". ports are scripts which used by neko and intended to build and install packages automatically.

## Basic usage

### Installing packages
To build and install or just install packages:
```
emerge - build and install
install - just install package
```
```
neko emerge/install package1 package2 ... packageN
```
if you don't want dependencies:
```
neko emerge/install -d package1 package2 ... packageN
```
If you want to do a build of a package without installation:
```
neko emerge/install -n package1 package2 ... packageN
```
If you don't want to deal with conflicts and rebuild already existing package:
```
neko emerge/install -f package1 package2 ... packageN
```

### Removing packages
Removing packages:
```
neko remove package1 package2 ... packageN
```

### Updating system
We want updated system. We're rolling release distribution!
First, you need to update ports tree:
```
reposync
```
Second, you can perform update:
```
neko upgrade
```

## Masking packages
If you want to ignore or don't want to upgrade specific packages, add them in `/etc/neko/mask`
For example
```
gcc
musl
linux
xorg-server
```

## And so on..
To get more info about neko:
```
neko help
```

Enjoy using Ataraxia Linux!
