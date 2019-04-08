# Introduction
Welcome to the "Package management" page! On this page, we're explaining the usage of Ataraxia Linux's package manager called "pkgutils". pkgutils is a simple package manager made for Ataraxia Linux. It's our for of [CRUX's](https://crux.nu/) pkgutils. To make the usage of pkgutils simple, we're using a fronted for pkgutils called "prt-get". prt-get compiles and installs "ports". ports are scripts which used by pkgutils and prt-get and intended to build and install packages automatically.

## Basic usage

### Installing packages
We're going to use fronted called "prt-get".
To install packages without dependencies:
```
prt-get install package1 package2 ... packageN
```
But some packages need dependencies for build time and runtime. To install package with dependencies:
```
prt-get depinst package1 package2 ... packageN
```

### Removing packages
Like a normal package manager prt-get can remove packages:
```
prt-get remove package1 package2 ... packageN
```

### Updating specific package
If you don't want to update whole system, but want latest version of specific package:
```
prt-get update package1 package2 ... packageN
```
It useful when you need to recompile package to get extra functions.

### Updating system
We want updated system. We're rolling release distribution!
First, you need to update ports tree:
```
reposync
```
Second, you can perform update:
```
prt-get sysup
```

## And so on..
To get more info about prt-get:
```
prt-get help
```

Enjoy using Ataraxia Linux!
