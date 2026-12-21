<!-- made by tools/handbook from handbook/slynxnav.txt in the slynx repository: change it there -->

# slynxnav: the menu

Root menu in the style of Blackbox & Fluxbox, edited in slynxsys. A right click on the empty desktop opens
it at the pointer.

## The menu

- slynxsys
- the user's programs & categories
- the bottom: Run…, Open terminal here, Create folder…, Create file… (on the desktop), Lock screen … Shut down; at
  first in Tools, Session
- Show all: every installed program, until the menu closes
- Nav settings…

Log out, Restart, Shut down ask first. Actions the machine doesn't support are left out.

## Edit the menu

On the left all installed programs, on the right the menu as it will be. Apply saves it.

- tick a program or drag it over: it is added to the menu
- drag inside the menu: change the order, move into a category; a category into another one (one level deep: Games ▸ Emulators ▸ programs)
- right click: New category, New category in "Games"…, Rename, Icon…, Remove from menu; the programs stay installed
- under the line, the bottom: its rows on their own or in categories, as above. Remove category lets its rows out; the
  rows themselves can't be removed
- ★ marks programs installed since the last visit

## Keys

| Key |  |
| --- | --- |
| **↑, ↓** | move |
| **→ , ←** | open, close a submenu |
| **Home, End, PgUp, PgDn** | jump |
| **Enter, Space** | choose |
| **Esc** | close |


A menu longer than three quarters of the screen scrolls with the wheel, the arrows at its ends or the keys.

## Commands

For own keys:

| Command |  |
| --- | --- |
| `slynxnav --run` | run a command; In a terminal is optional |
| `slynxnav --session` | the session dialog |
| `slynxnav --lock` | lock the screen |
| `slynxnav --files` | open the file manager |


## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **Icons in the menu** | on, off | off |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/nav.conf` | the menu |
| `~/.config/slynx/nav` | settings |
