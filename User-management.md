# Introduction
Welcome to the "User management" page! On this page, we're explaining the usage of Ataraxia GNU/Linux-Libre's user utilities. Since Ataraxia GNU/Linux-Libre uses busybox as it's userland by default, it has a bit different commands for user management.

# Adding users
Adding users in Ataraxia made very simple! You just have to use `adduser` command:
```
adduser [your user]
```
And it will automatically ask for password, but you can hit "Enter" key multiple times to avoid using of passwords.

# Deleting users
Deleting users is also very simple:
```
deluser [your user]
```

# Adding users in groups
Adding users in groups also made simple as possible:
```
addgroup [your user] [your group]
```

# Deleting users from groups
It's same as adding users in group, but command called `delgroup`:
```
delgroup [your user] [your group]
```

# doas configuration
Doas configuration can be managed by `/etc/doas.conf`. Here is an example of it:
```
permit :wheel
permit nopass [your user]
```
Remember that your user should be in `wheel` group. For more information about doas configuration: https://man.openbsd.org/doas.conf