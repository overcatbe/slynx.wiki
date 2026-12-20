<!-- made by tools/handbook from handbook/slynxcontrol.txt in the slynx repository: change it there -->

# slynxcontrol: everything on the Super key

Full-screen overview of programs, windows, system. Opened with Super, another key set under
*Keys*, or a tap on [slynxhandle](slynxhandle).

## What it shows

- Pinned: programs selected in slynxsys
- All apps: every program, page by page
- Settings: opens slynxsys
- Windows: a live picture of each window on all workspaces, W2 is the workspace number. Minimised windows
  are included. At most 16, the last card counts the rest
- System: date, time, CPU, memory, disk, heat, GPU, battery, volume, network, tray
- Messages: the last three notifications
- Clipboard: the last five copied texts, if the history of [slynxclip](slynxclip) is on

A click on volume, network or the CPU & memory display opens its page in slynxsys.

## Keys

| Key |  |
| --- | --- |
| **Tab** | move |
| **Enter, Space** | choose |
| **PgUp, PgDn** | pages of All apps |
| **Super, Esc, click on empty space** | close |


## Tray

| Key |  |
| --- | --- |
| **Click** | open the program |
| **Middle click** | the program's second action |
| **Right click, Menu key** | the menu of the icon |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/control.conf` | the pinned programs |
