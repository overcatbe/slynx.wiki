<!-- made by tools/handbook from handbook/start.txt in the slynx repository: change it there -->

# Getting started: the first steps

slynx is a desktop for X11: window manager, menu, bar, terminal, file manager, editor, mail & one program for all settings, in one look.

## Start slynx

| Command |  |
| --- | --- |
| `slynx` | on the console: start X with slynx |
| `startx` | the same, after choosing slynx in xwmconfig |


In a login manager such as SDDM or LightDM slynx is in the list of sessions. Log out is in the menu under Session. The first login opens a terminal; what starts later is set under *Startup*.

One person at a time: slynx has no Switch user. The AI servers are made for one person per computer. To change the user, log out or restart.

## The desktop

The desktop is empty, without icons.

| Key |  |
| --- | --- |
| **Super** | [slynxcontrol](slynxcontrol): programs, windows, system |
| **Right click on the desktop** | [slynxnav](slynxnav): the menu |
| **Pointer at the bottom edge** | [slynxbar](slynxbar): the bar, hidden by default |
| **Ctrl+Alt+T** | terminal |
| **Super+E** | file manager |


## Windows

Drag the title bar to move a window, drag just outside its edge to resize it. Buttons on the right: pin, minimise, maximise, close. All keys & workspaces are described under [slynx-wm](slynx-wm).

With several monitors a workspace spans all of them. A window is maximised on its own monitor, a new one opens on the monitor with the pointer. slynxbar is on the main monitor.

## Settings

All settings are in [slynxsys](slynxsys). Its search also finds related words such as wifi, battery, font.

## Use only the programs

slynx is installed as a whole, but it doesn't have to be the desktop. All programs run on any X11 desktop, such as Xfce or KDE Plasma on X11, & appear in its menu. The desktop in use stays as it is: its colours, fonts, keys, keyring, chosen default programs aren't changed. slynx keeps its settings in its own folders. Bar, notifications, power management & keyring of slynx start only in a slynx session.

The installation itself adds only:

- the programs in the menu & under Open with
- slynx as a session in the login manager
- services for firewall, traffic guard, charge limit, all switched off
- on Debian three optional lines in the PAM configuration, without effect until the keyring is activated

Show in folder in browsers opens millerSX only if it is chosen for folders, see [millerSX](millerSX).

Some settings, such as keys or workspaces, work only in a slynx session; [slynxsys](slynxsys) lists them. Every file outside slynx's own folders is listed under [Files](Files).

## Keys in every text field

| Key |  |
| --- | --- |
| **Shift + arrow keys, Home, End** | select |
| **Ctrl+A** | select all |
| **Ctrl+C, Ctrl+X, Ctrl+V** | copy, cut, paste |
| **Ctrl+←, Ctrl+→** | previous, next word |
| **Middle click** | paste the selected text |


Tab moves between the elements of a window, Space or Enter activates them.

## If something goes wrong

| File |  |
| --- | --- |
| `~/.local/state/slynx/session.log` | log of the session, the previous one is session.log.old |
