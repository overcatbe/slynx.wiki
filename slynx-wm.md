<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynx-wm: the windows

Draws the windows' frames and title bars and puts them on the screen without tearing. Drag a
title bar to move a window. A right click on the desktop opens the menu, a tap on Super opens
slynxcontrol.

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

All programs: [Programs](Programs)
