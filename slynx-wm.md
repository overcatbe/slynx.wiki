<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynx-wm: the windows

Draws the windows' frames and title bars and puts them on the screen without tearing. Drag a
title bar to move a window. A right click on the desktop opens the menu, a tap on Super opens
slynxcontrol.

A window's menu: a right click on its title bar, on its button on a bar, or Alt+Space. Minimise,
Maximise (Restore), Fullscreen, Move and Resize (with the arrow keys, Enter: for a window you can't
grab), To workspace, Always on top (the pin), On every workspace, Add to a bar…, Close.

A title bar never leaves the screen at the top: a window stops there (or under a bar at the top),
also when a program places itself; at the bottom its title bar stays above a bar, at the sides a
part of it stays on the screen. Fullscreen windows aside.

Workspaces: one to start with, up to eight (slynxsys → Appearance → Workspaces). Ctrl+Alt+← and → or
Ctrl+Alt+1 … 8 change between them; with Shift the window you're in goes along.

Tiling: a workspace can have a template, set on the same page: halves, top and bottom, thirds or
2×2. Drag the lines in the picture until it fits, choose a program for each zone (a terminal also
gets a folder), Apply. From then on:

- at login those programs start in their zones (4 terminals waiting on workspace 2);
- a zone's program goes into its zone; anything else you open there takes an empty zone, else a
  tab in the zone you work in;
- several windows in one zone are a stack: tabs in the title bar, a click or Super+PgUp / PgDn
  switches;
- nothing floats on a workspace with a template: drag a window (or one tab of a stack) to another
  zone, it lights up, let go and it's there;
- the window menu (Alt+Space) has To workspace → Workspace 2 → Zone 1 … 4;
- Gap: room between the zones and round them (0 … 32 px); a right click there opens the menu.

Starting again means starting the program again, not its tabs, open files or ssh sessions. Remove
template is a real reset: the workspace's windows close and its setup is forgotten.

Firefox comes without a title bar: it draws its tabs up there, so it gets no slynx frame and can't
be dragged into a zone. Switch its title bar on: a right click on its tabs → Customize Toolbar… →
tick Title Bar (bottom left).

All programs: [Programs](Programs)
