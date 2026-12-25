<!-- made by tools/handbook from handbook/slynxedit.txt in the slynx repository: change it there -->

# slynxedit: the editor

Editor for code & text: tabs, a folder tree, syntax colours, side by side comparison. Up to 24 files in one window.

## Start

| Command |  |
| --- | --- |
| `slynxedit` | a new document |
| `slynxedit folder` | the folder as a tree on the left |
| `slynxedit file …` | open files; if slynxedit is open already, as tabs there |
| `slynxedit --new-window` | a window of its own |
| `slynxedit --compare file file` | compare two files |


## Keys

| Key |  |
| --- | --- |
| **Ctrl+N, Ctrl+O** | new file, open a file |
| **Ctrl+S, Ctrl+Shift+S** | save, save as |
| **Ctrl+R** | reload from the disk |
| **Ctrl+W, middle click on the tab** | close the file |
| **Ctrl+Q** | close the window |
| **Ctrl+Tab, Ctrl+Shift+Tab** | next, previous file |
| **Ctrl+F** | find: Enter next, Shift+Enter previous, Esc closes |
| **Ctrl+H** | find & replace |
| **Ctrl+Shift+F** | search the folder |
| **Ctrl+G** | go to a line |
| **Ctrl+B** | show or hide the folder |
| **↑, ↓, Enter** | in the folder: move, open |
| **Ctrl+\\** | column view |
| **F4** | terminal below the file |
| **F10** | wrap long lines |
| **Ctrl+plus, Ctrl+minus, Ctrl+0** | zoom, reset |
| **Ctrl+,** | settings |


In the text:

| Key |  |
| --- | --- |
| **Ctrl+Z** | undo |
| **Ctrl+Y, Ctrl+Shift+Z** | redo |
| **Ctrl+/, Ctrl+#** | comment on or off |
| **Ctrl+D** | duplicate the lines |
| **Alt+↑, Alt+↓** | move the lines |
| **Tab, Shift+Tab** | indent, unindent |
| **Home** | first character, again: start of the line |
| **Ctrl+Home, Ctrl+End** | start, end of the file |
| **Ctrl+←, Ctrl+→** | previous, next word |
| **Double click, triple click** | select a word, the line |
| **Drag** | select; past the top or bottom edge it scrolls on |


## Files

A • marks unsaved changes; closing asks. A file changed on the disk by another program is reloaded. If it has unsaved changes here, nothing is overwritten: Reload takes the version from the disk, Save keeps the one in the editor.

Saving a file that needs root prompts for the root password through polkit and keeps permission for that tab's file alone for up to 5 minutes idle or until the tab closes. Another root file prompts again.

Encoding (UTF-8, Latin-1) & line endings (LF, CRLF) stay as they are in the file. Text, Encoding or Line endings changes them with the next save.

A right click in the tree: New file…, New folder…, Rename…, Move to trash, Copy path, Show in millerSX, Open terminal here.

## Tabs, column view

Column view shows two files side by side, each column has its own tabs. A tab can be dragged: within the row, to the other column, to another slynxedit window, to the desktop for a window of its own. Unsaved changes are kept.

## Compare

In column view Compare marks the differences between the two files, as they are in the editor. Both scroll together.

| Key |  |
| --- | --- |
| **F7, F8** | previous, next change |
| **Alt+←, Alt+→** | copy the change to the left, to the right |


Ctrl+Z undoes it, nothing is written before saving. Text, Differences as a .diff shows them like diff -u.

For a .new file on Slackware: select both files in millerSX, right click, Compare. The installed file is on the left. For /etc open the folder as root first.

## Languages

C, Shell, Python, PHP, JavaScript, CSS, HTML, Lua, Markdown, JSON, conf & ini, Diff, Perl, YAML, SQL, Rust, Go, BBCode. The language is recognised by the file name; a right click on the tab, Colours selects another one. The colours come from the theme, or from the terminal theme if set in [slynxterm](slynxterm).

## Suggestions

Off by default. After two letters at the end of a line, the rest of a word appears dim: from this file, from the other open files, from the language. → inserts it.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **Opens with** | A new document, Last session | A new document |
| **Width** | 1 to 16 spaces for a tab | 4 |
| **Tab types spaces** | on, off | on |
| **Show spaces and tabs** | on, off | off |
| **Trim line ends on save** | not in Markdown files | on |
| **Wrap long lines** | on, off | on |
| **Suggestions as you type** | on, off | off |


## Files on the disk

| File |  |
| --- | --- |
| `~/.config/slynx/edit` | settings |
| `~/.local/state/slynx/edit` | the last session |
