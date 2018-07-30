# Introduction
Welcome to the "Package management" page! On this page, we're explaining the usage of januslinux's package manager called "npkg". npkg is a simple package manager made for januslinux. npkg is a fork of CRUX's package manager called "pkgutils". To make the usage of npkg simpler, we're using a fronted to npkg/pkgutils called "prt-get". prt-get compiles and installs "ports". ports are scripts which used by npkg/pkgutils and prt-get and intended to build packages.

## Basic usage

### Installing packages
For comfort, we going to use fronted called "prt-get".
To install packages without dependencies, you should use this command:
```
prt-get install package1 package2 etc.
```
But some packages need dependencies for build time and runtime. To install package with dependencies, you should use this command:
```
prt-get depinst package1 package2 etc.
```

### Removing packages
TODO