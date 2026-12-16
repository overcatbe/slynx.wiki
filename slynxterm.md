<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxterm: the terminal

One window, one shell, no tabs. Font, colours and what the right click does are set in
slynxsys → Programs → slynxterm, and where a new one starts (Start in:
home, Desktop or a folder of yours). Opened in a folder (millerSX, New window) it starts there.

Its colours are a terminal theme of their own, apart from the desktop theme (changing or importing a
desktop theme never touches them): Night, Paper, Solarized dark and light, Haze and Mist (soft, pastel), slynx,
Mars, Theme
colours (follows the desktop theme), your saved ones, or your own: turn the wheel
(a harmony, dark or light; red and green stay the desktop theme's danger and ok, they mean
something), or change any of its colours (a warning shows where one is hard to read). A preview
says hello as you go; Save as…, Import… and Export… share them as small files. "Code in these
colours too" gives slynxedit, AIcoveSX's editors and millerSX's Compare the same colours (keywords
blue, types cyan, strings green, numbers yellow, comments quiet); off, code keeps the desktop
theme's. It understands everything a modern terminal program needs
(vim, mc, htop and the like, colours, the mouse), keeps 5 000 lines to scroll back (up to 50 000,
as set in slynxsys), and copies and pastes like other X programs: select with the mouse, paste with
the middle button, or use Ctrl+Shift+C and Ctrl+Shift+V. More than a screen: drag past the top or
bottom and it scrolls on (faster the further out), or click where it starts, scroll, and Shift+click
where it ends. Ctrl+Shift+F finds text in the scrollback,
Ctrl+click opens an address (http, https, www) in your browser, and Ctrl+plus, Ctrl+minus and
Ctrl+0 make the text bigger, smaller and as it was. A link under the mouse is underlined, also one
that runs on over several lines, and the links programs give (`ls --hyperlink`, gcc, git: text
that stands for an address) show their real address beside them; Ctrl+click opens those too, but
only for a browser, mail or a file on this machine.

`slynxterm -d folder` starts in that folder, `slynxterm -e command` runs a command in it.

On the **Features** tab in slynxsys: an **own start command** instead of your shell (`bash -l`,
`tmux new -A -s main`, `ssh myserver` …; a program slynx asks for, such as ssh from slynxsys or an
update, still starts that one; if your command fails, the window stays and says how it ended), and
**suggestions as you type** (bash): the rest of a command, quiet after the cursor, from what you typed
in that window, your bash history, then slynx's own list of common commands. → takes it; it's never
run by itself. bash marks its prompt for this on its own (nothing is written into your .bashrc);
where there are no marks (another shell, a password prompt, vim, ssh, tmux) nothing is suggested.

All programs: [Programs](Programs)
