# What do DEs consist of?

## Hardware enablement

| Function | UI examples in other OSes | UI examples in Linux | Linux services |
| --- | --- | --- | --- |
| Keyboard/touchpad/mouse configuration | macOS settings applet | GNOME keyboard settings, KDE keyboard settings | libinput, libxkbcommon |
| Advanced input configuration | Manufacturer's apps | solaar, logiops | logid |
| Thunderbolt | ? | boltctl | libbolt |
| Monitors configuration | macOS settings applet | GNOME display settings, KDE display settings, `kanshi` | libdrm, wlroots |
| Dynamic network configuration | macOS network icon, settings applet| `nmtui`, NM GNOME, KDE applets | NetworkManager |
| Dynamic Bluetooth configuration: input, audio output | macOS Bluetooth icon, settings applet | Bluetooth applet in GNOME, KDE, `bluetoothctl` | Bluez |
| Audio settings, routing | macOS audio icon, settings applet | Audio applet in GNOME, KDE, `pavucontrol` | Pulseaudio, Pipewire |
| Camera management, routing | ? | ? | Pipewire |
| Storage management | macOS Finder sidebar, automount, `diskutil`, FileVault | GNOME, KDE storage manager, ? | udisks, luks |
| Color management | macOS settings applet | GNOME color settings | FIXME, `colord` |
| Printing | macOS settings applet, spool app | FIXME | CUPS |
| Charging | macOS charging icon | FIXME | upower |

## Application multiplexing

If a computer runs a single application it can monopolize input/output resources. If several applications need to be run simultaneously then some kind of multiplexing and coordination is required.

| Function | UI examples in other OSes | UI examples in Linux | Linux services |
| --- | --- | --- | --- |
| Display several applications at once | Quartz Compositor | GNOME shell, KWin, sway, VT | wlroots |
| Clipboard | -- | -- | wlroots |
| D&D | -- | -- | wlroots |
| Status icons | Windows tray | -- | FIXME (what does GNOME use?) |
| Lock screen | Quartz lock screen | swaylock | ? |
| Login screen | Quarts login screen | gdm | ? |

## Multi-user support

| Function | UI examples in other OSes | UI examples in Linux | Linux services |
| --- | --- | --- | --- |
| Seat management | macOS login, user switch screens | VT, GDM | logind |

## Application services

There are services applications may provide by themselves, however having a single provider improves DE UX.

| Function | UI examples in other OSes | UI examples in Linux | Linux services |
| --- | --- | --- | --- |
| Application launcher | macOS Spotlight, Dock | GNOME Dock, KDE main menu, `dmenu` | systemd |
| Notifications | FIXME | FIXME | FIXME (what does GNOME use?) |
| Secrets | macOS Keychain | GNOME keyring | maybe `pass` |

## Tangential

| Function | UI examples in other OSes | UI examples in Linux | Linux services |
| --- | --- | --- | --- |
| Backup | Time Machine | FIXME | FIXME |
| File Manager | Finder | Nautilus | -- |
| FTS | macOS Spotlight | -- | -- |
| Clocks | macOS clock | FIXME | -- |
