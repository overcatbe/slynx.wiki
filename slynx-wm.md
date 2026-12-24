<!-- made by tools/handbook from handbook/slynx-wm.txt in the slynx repository: change it there -->

# slynx-wm: the window manager

Window manager with a built-in compositor: frames, title bars, workspaces, tiling, vsync without tearing.

## Mouse

| Key |  |
| --- | --- |
| **Drag the title bar** | move |
| **Drag just outside the frame** | resize |
| **Alt + left drag, right drag** | move, resize anywhere in the window |
| **Double click on the title** | maximise, restore |
| **□ with the middle button, right button** | maximise the height only, the width only |
| **The pin** | always on top |
| **Right click on the title bar** | window menu |
| **Right click on the desktop** | [slynxnav](slynxnav) |


Alt + drag can be switched off under *Keys*, for programs such as Blender that use it themselves.

## Keys

All but the last group can be changed under *Keys*, own keys with commands are added there too, up to 16.

| Key |  |
| --- | --- |
| **Super** | slynxcontrol |
| **Alt+F1, Ctrl+Esc** | the menu |
| **Alt+F2** | run a command |
| **Ctrl+Alt+T** | terminal |
| **Super+E** | file manager |
| **Super+L, Ctrl+Alt+L** | lock the screen |
| **Ctrl+Alt+Delete** | log out, restart, shut down |
| **Ctrl+Shift+Esc** | task manager |
| **Alt+F4** | close the window |
| **Alt+Space** | window menu |
| **Super+D** | show the desktop, again: the windows |
| **Super+↑** | maximise |
| **Super+↓** | restore, then minimise |
| **Super+←, Super+→** | left, right half |
| **Super+PgDn, Super+PgUp** | next, previous window in a zone |
| **Alt+F10** | maximise, restore |
| **Alt+F11** | full screen |
| **Alt+F7, Alt+F8** | move, resize with the arrow keys; Shift: one pixel, Enter: done, Esc: cancel |


Fixed:

| Key |  |
| --- | --- |
| **Alt+Tab, Alt+Shift+Tab** | switch windows; held: with previews |
| **Print** | screenshot |
| **Super+Shift+S** | screenshot of a region |
| **Ctrl+Alt+←, Ctrl+Alt+→, Ctrl+Alt+1 to 8** | switch workspace; with Shift the window is moved along |
| **Ctrl+Alt+Esc** | release a mouse or keyboard blocked by a program |
| **Media keys** | volume, mute, microphone, touchpad, brightness |


## Screens

Screens arranged anew (another one left of or above the main one): every window moves with its own screen, stays where it was on it.

## Window menu

Minimise, Maximise, Fullscreen, Move, Resize, To workspace, Always on top, On every workspace, Add to a bar…, Change icon…, Close.

## Workspaces, tiling

One to eight workspaces. A workspace is free or has a template of zones: Halves, Top and bottom, Thirds, 2×2. The lines between the zones are dragged in the picture. A program can be set for each zone, for a terminal a folder too. It starts in its zone at login.

On a workspace with a template:

- a new window opens in the zone of its program, else in an empty zone, else as a tab in the active zone
- several windows in a zone are tabs in the title bar
- dragging a window or a tab moves it to another zone
- the size of a window is that of its zone
- dialogs, windows of a fixed size, fullscreen games stay outside the zones
- with several monitors the template is valid on each of them

Remove template … closes the windows of the workspace & deletes its setup.

Programs that draw their own title bar, such as Firefox, have no frame. In Firefox Title Bar under Customize Toolbar… switches to the frame of slynx.

## Full screen

A window in full screen is drawn without the compositor: less latency, the frame rate of the program, variable refresh rate if the monitor supports it.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **How many** | 1 to 8 workspaces | 1 |
| **Alt+Tab: windows of all workspaces** | on, off | off |
| **Scroll on the desktop changes workspace** | on, off | off |
| **Template for, Shape** | Free, Halves, Top and bottom, Thirds, 2×2 | Free |
| **Gap** | 0 to 24 pt between zones | 0 |


Under *Appearance, Screen*:

| Setting | What it can be | Default |
| --- | --- | --- |
| **Edge snapping** | a window dropped at the top edge is maximised, at the side it takes that half | off |
| **Hide title bar when maximised** | Alt+F10, Super+↓ or Restore in the window's menu on slynxbar bring the window back | off |
| **Bypass compositor in fullscreen** | on, off | on |
| **Minimise on focus loss** | fullscreen windows | on |
| **Limit frame rate** | needs slynxcap, an experimental Xorg module | off |


Soft shadows & fading windows are part of the theme.

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/wm` | settings |
| `~/.config/slynx/keys` | changed keys |
