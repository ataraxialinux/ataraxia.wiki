# Introduction
Welcome to the "Desktop Environment" page! On this page, we're explaining the installation of desktop environment in Ataraxia GNU/Linux-Libre.

# Available desktops
There is a few desktop environments supported by Ataraxia team.

| Desktop/WM     | Is supported?   |
| -------------- | ---------------:|
| twm            |       yes       |
| weston         |       yes       |
| dwm            |       yes       |
| icewm          |       yes       |
| scrotwm        |       yes       |
| bspwm          |       yes       |
| openbox        |       yes       |
| i3             |       yes       |
| i3-gaps        |       yes       |
| sway           |       yes       |
| enlightenment  |       yes       |
| Xfce           |       yes       |
| GNOME          | yes, apps are in progress |
| Cinnamon       |       no        |
| MATE           |       no        |
| LXDE           |       no        |
| KDE            |   not planned   |
| LXQT           |   not planned   |

# Adding user to required groups
Before installing X11 you have to add your user in `video` and `input` group. [Read this article to manage user groups.](https://github.com/ataraxialinux/ataraxia/wiki/User-management)

# Installing X11
X11 installation is very easy.
```
neko install xorg-server xinit xf86-video-[your driver] xf86-input-libinput
```

# Installing ConsoleKit
ConsoleKit is very useful to track user sessions.
```
neko install consolekit2
```

# Installing Xfce
Xfce is a simple and lightweight desktop environment. First, you have to install the xfce metapackage
```
neko install xfce
```
But if you need bare minimal Xfce you can use `xfce-core` metapackage
```
neko install xfce-core
```

After installation you have to update perp configuration
```
perpctl A dbus
perpctl A consolekit (if installed)
perpctl A lxdm (if installed)
```

# Installing GNOME
GNOME is a full-featured desktop environment. It makes your life easier and productive. GNOME is a recommended for Ataraxia GNU/Linux-Libre. First, install the metapackage:
**NOTE: the `gnome` metapackage will be done as soon as possible!**
```
neko install gnome-core
```
Next step will be service configuration:
```
perpctl A dbus
perpctl A consolekit
perpctl A networkmanager
perpctl A accounts-daemon
perpctl A lxdm (if installed)
```

# Modifying .xinitrc
Before starting X11 we have to make .xinitrc file:
```
nano ~/.xinitrc
```
The we should add following lines:
```
exec ck-launch-session [gnome-session/startxfce4/enlightenment_start/or session command for your window manager]
```

# Starting X11
Finally! We can start X11 by using `startx`:
```
$ startx
```

Enjoy!