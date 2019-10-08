# Introduction
Welcome to the "Package management" page! On this page, we're explaining the usage of Ataraxia Linux's package manager called "ne". ne is a simple package manager made for Ataraxia Linux. It used to be friendly wrapper for "dpkg" and compatible with CRUX Pkgfiles. ne compiles and installs "ports". ports are scripts which used by ne and intended to build and install packages automatically.

## Basic usage

### Installing packages
To build and install packages:
```
ne -E package1 package2 ... packageN
```
if you don't want dependencies:
```
ne -Ed package1 package2 ... packageN
```
If you want to do a build of a package without installation:
```
ne -En package1 package2 ... packageN
```
If you don't want to deal with conflicts and rebuild already existing package:
```
ne -Ef package1 package2 ... packageN
```

### Removing packages
Removing packages:
```
ne -R package1 package2 ... packageN
```
But you can remove packages with configuration files:
```
ne -P package1 package2 ... packageN
```

### Updating system
We want updated system. We're rolling release distribution!
First, you need to update ports tree:
```
reposync
```
Second, you can perform update:
```
ne -U
```

## And so on..
To get more info about ne:
```
ne -h (INCOMPLETE)
```

Enjoy using Ataraxia Linux!
