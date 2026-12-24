<!-- made by tools/handbook from handbook/slynxsys.txt in the slynx repository: change it there -->

# slynxsys: all settings

One window for all settings of slynx & of the machine. The programs have no settings windows of their own.

## The window

Areas on the left, the pages of an area as tabs or as a second column. The search finds pages by name, area or related words such as dpi, port, ssh. Changes are kept with Apply, Revert returns to the saved state. Changes that aren't applied are dropped when the page is left. Pages without Apply save at once.

Windows with fields, such as a connection, a tool, a tunnel or a password, ask when they are closed with changes that aren't saved: Keep editing, Close without saving. Cancel closes without asking.

| Key |  |
| --- | --- |
| **↑, ↓** | the pages; in a page without a list or field: scroll |
| **→ , ←** | into the second column, back |
| **Tab, Shift+Tab** | next, previous part of the window |
| **PgUp, PgDn** | scroll the page |


slynxsys runs as the user. Actions that need root are done by slynx-roothelper after the root password, one at a time.

## The areas

- [Appearance](slynxsys-appearance): themes, fonts, screens, workspaces, touch, language
- Programs: default programs & the settings of each program, described in its own text
- [System](slynxsys-system): input, keys, sound, network, power, hardware, disks, processes, startup
- [Tools, Server](slynxsys-server): own tools, web servers, WireGuard, remote machines
- [AI](slynxsys-ai): models, pictures, voice, speech recognition, search, other machines
- [Security](slynxsys-security): ports, SSH, browsers, firewall, updates, keyring
- Documentation: this Handbook, the icons, About slynx with the version for bug reports

## Default programs

*Programs, Defaults* sets which program opens a kind of file. The choice is valid for all desktops. Other… lists every installed program.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Text and code** | any program | slynxedit |
| **Web browser** | any program | not set by slynx |
| **Mail** | any program | slynxmail |
| **Calendar** | any program | slynxcal |
| **Folders** | any program | millerSX |
| **Terminal** | any terminal | slynxterm |
| **Compare files** | any program | slynxedit |
| **Pictures, PDF** | any program | slynxview |
| **Videos, Music** | any program | not set by slynx |
| **Documents, Spreadsheets, Presentations** | any program | the installed office suite |


## In other desktops

slynxsys runs on any X11 desktop. Some settings are read only by parts that start with a slynx session; their pages say so there.

Only in slynx:

- Keys, Workspaces, Startup (At login, On demand), Frame rate limit
- Appearance: the desktop background, title bars, shadows & fading windows, edge snapping, full screen, the GTK theme, the colours & fonts for GTK & Qt programs, the handle for touch screens
- Language & locale: the locale for other programs. The language of slynx itself is valid everywhere
- Power: everything about idle, lid, power button, low battery, the brightness at login
- Bluetooth: Off at login. Disks: the warning when a disk is full. SSH: Start ssh-agent at login
- the Print & snip keys of slynxshot

Only until logout: keyboard, mouse, touchpad, screens.

To be started by the user: slynxbar, slynxsaver, slynxkbd.

Everything else works in every desktop.

## Commands

| Command |  |
| --- | --- |
| `slynxsys` | open the window |
| `slynxsys --page security/ssh` | open a page, also with a tab |
| `slynxsys --list` | list all pages |
| `slynxsys --version` | version, build, system |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/` | all settings of slynx, plain text |
| `~/.config/mimeapps.list` | default programs |
