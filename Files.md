<!-- made by tools/handbook from handbook/files.txt in the slynx repository: change it there -->

# Files: what slynx writes outside its own folders, how it is removed

The files of each program are listed in its own text.

## During a slynx session

Written at login & with every change of the theme, removed at logout. The previous content is restored, so other desktops look as before. After a crash /etc/xdg/autostart/slynx-leave.desktop does that when another desktop starts.

| File |  |
| --- | --- |
| `~/.config/gtk-3.0/gtk.css, gtk-4.0/gtk.css` | a marked block at the end |
| `~/.config/fontconfig/conf.d/50-slynx.conf` | how text is drawn |
| `~/.config/kdeglobals` | colours & fonts for Qt & KDE |


With slynx's colours in other desktops too they stay.

## Permanent

| File |  |
| --- | --- |
| `~/.local/share/color-schemes/slynx.colors` | the colours for KDE programs |
| `~/.config/user-dirs.dirs` | created with missing home folders by xdg-user-dirs-update |


Only if a function is used:

| File |  |
| --- | --- |
| `~/.config/mimeapps.list` | default programs |
| `~/.config/gtk-3.0/bookmarks` | bookmarks of millerSX |
| `~/.local/share/icons/slynx-colors` | icons for GTK |
| `~/.local/share/dbus-1/services/` | the keyring, valid in other desktops too |
| `~/.local/share/dbus-1/services/org.freedesktop.FileManager1.service` | Show in folder in browsers, while millerSX or millerX is chosen for folders, checked at every login to slynx; valid in every desktop |


## System

Written by the installation:

| File |  |
| --- | --- |
| `/etc/rc.d/rc.slynx-guard` | traffic guard, not executable: off |
| `/etc/rc.d/rc.slynx-charge-limit` | charge limit at boot, not executable: off |
| `/etc/rc.d/rc.slynx-net` | slynx-net at boot, not executable: off |
| `/etc/rc.d/rc.local, rc.local_shutdown` | a block for each of them, without effect while they are off |
| `slynx-guard.service, slynx-firewall.service, slynx-charge-limit.service, slynx-net.service` | with systemd, not enabled |
| `common-auth, common-password, common-session in /etc/pam.d` | Debian only: one optional line each for the keyring |


Written in slynxsys after the root password:

| File |  |
| --- | --- |
| `/etc/slynx/firewall.conf, /etc/rc.d/rc.firewall` | firewall |
| `/etc/slynx-guard/never, /var/log/slynx-guard.log` | traffic guard |
| `/etc/slynx/net/, /var/log/slynx-net.log` | slynx-net: saved networks, VPNs with their keys |
| `/etc/ssh/sshd_slynx.conf` | SSH, with one Include line in sshd_config |
| `/etc/pam.d/sshd` | one line for phone codes |
| `/etc/pam.d/system-auth` | three optional lines for the keyring |
| `slynx.json in the policies of the browser` | blocked extensions |
| `/etc/wireguard/name.conf` | new WireGuard tunnels |
| `/usr/share/X11/xkb/symbols/name` | own keyboard layouts |


## Remove slynx

slynx-clean removes this. It has to run before the package is removed, once as the user, once as root.

| Command |  |
| --- | --- |
| `slynx-clean` | show what would be removed |
| `slynx-clean --do` | remove it |
| `slynx-clean --do --own` | also slynx's own folders, after a question |


--own deletes all of the user's data in these folders: mailboxes, passwords, the keyring, calendars, contacts, the voices of slynxvoice, the looks, LoRAs & pictures of slynxart; as root the networks & VPNs of slynx-net too. Export them first. \~/AIcoveSX, \~/slynxmedia & \~/models are never touched.
