<!-- made by tools/handbook from handbook/slynxclip.txt in the slynx repository: change it there -->

# slynxclip: the clipboard

Background service, started with the session. Under X11 the clipboard content belongs to the program it
was copied from, it is lost when that program closes. slynxclip keeps a copy: text, PNG pictures, file
lists.

Content marked as a password by a password manager (x-kde-passwordManagerHint, set by KeePassXC or
slynxvault) is never kept.

## History

Off by default. When on, the last copied texts are shown in slynxcontrol; a click copies one again. Texts
over 256 KB are left out. The history is in memory only, unless Persistent is on. Switched off, the
history & its file are deleted at once.

## Settings

In slynxbar's Clipboard widget.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Remember copied texts** | the history | off |
| **Keep** | 5 to 100 texts | 20 |
| **Persistent** | keep the history after a restart | off |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/clip` | settings |
| `~/.local/state/slynx/clip-history` | the persistent history, readable only by the user |
