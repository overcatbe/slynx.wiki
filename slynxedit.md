<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxedit: the editor

For code and text. On the left: the folder you work in, which you choose in the field above it
(it's remembered). Files open as tabs; a • on a tab means it isn't saved. Reload, at the right
of the tabs, is there for a file changed on the disk while yours isn't saved. The edge between the folder and the files is a grip: drag it to make the folder wider or
narrower; dragged nearly shut, the folder hides. A double click on it, or Ctrl+B, hides or shows it.

On top: **File** (New, Open a folder or a file, Reopen last time, Recent files, Save, Save as, Close) and **Text**
(comment on or off, count lines and words, column view, and the file's Colours, Encoding and Line
endings). A file keeps how it was: UTF-8 or Latin-1, Linux (LF) or Windows (CRLF) line endings;
Text → Encoding or Line endings (or a right click on its tab) changes it for the next Save.
The line at the bottom counts the words, the selection's while there is one: 2 seconds after you
stop typing, at once for a selection or another file. In column view it splits too: each file's
line under it.

One window: a file opened while slynxedit is open goes in there as a tab. A tab's right click puts
it in its **own window** or into **column view**; or drag it: along the tabs to another place, onto
the editor's left or right half (column view), onto another slynxedit window, or onto the
desktop (a window of its own). What isn't saved goes along. File → New window opens a second one.
In column view, each column has its own tabs; a tab dragged into the other row goes into that
column. **Compare** (at the right of the tabs, only then) marks the lines that differ: in the file
you're in as new, in the other one (what it's compared against) as old, as they are in the editor,
saved or not; the line at the bottom says against which. While the marks are on, the two scroll
together, the lines both have level (where one side has lines the other hasn't, the other waits).
Compare again, or one column again, and the marks go. File → Quit (Ctrl+Q) closes the window, as
its × does. A window whose last tab was moved away closes.

- Colours by language: C, shell, Python, PHP, JavaScript, CSS, HTML, Lua, Markdown, JSON,
  config files, Diff, Perl, YAML, SQL, Rust, Go and BBCode (forum posts: tags, the quotes quiet). The
  colours come from your theme. A right click on a file's tab → Colours chooses them by hand (BBCode
  in a .txt …), while it's open.
- A file another program changes on the disk (an AI, a script, git) is reloaded by itself. If you
  changed it too and haven't saved, slynxedit doesn't overwrite your work: it tells you, and
  Reload takes the disk's version.
- **Suggestions as you type** (off at first; slynxsys → Programs → slynxedit), as in slynxterm:
  typing at a line's end, from two letters on, the rest of a word shows quiet after the cursor,
  from this file (the nearest one first), your other open files, then the language's own words
  (`uns` → unsigned in C). → takes it; any other key and it's gone.
- It never closes an unsaved file without asking.

`slynxedit folder` opens that folder, `slynxedit file …` opens files.

All programs: [Programs](Programs)
