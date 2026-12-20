<!-- made by tools/handbook from handbook/slynxlock.txt in the slynx repository: change it there -->

# slynxlock: the lock screen

Locks the screen until the user's password is entered. The desktop picture stays visible. A fingerprint
works too, if PAM is set up for it (fprintd).

## Lock

| Key |  |
| --- | --- |
| **Super+L, Ctrl+Alt+L** | lock the screen |


Also in slynxnav & the session dialog. [slynx-power](slynx-power) locks when idle, when the lid is
closed, before sleep, as set under *Power*.

## On the lock screen

- the eye shows the typed password, Esc clears it
- the keyboard button opens an on-screen keyboard, in the active layout
- the layout menu applies until unlocking, the settings stay as they are
- Caps Lock is shown
- if PAM asks for more after the password, such as a phone code, the question is shown

Below: a fortune (bsd-games, fortune-mod), /etc/motd or nothing.

## Security

Nothing can be pasted into the password line, copied or marked out of it.

Without the password nothing is possible by default. Sleep, Restart, Shut down can be allowed on the lock
screen. Restart & Shut down ask first; unsaved work is lost. Log out isn't offered: if slynx was started on
the console, it would lead to a logged-in console.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **A text under the line** | on, off | on |
| **From** | A fortune, The MOTD | A fortune |
| **Only with the words** | fortunes with these words, comma separated | none |
| **Sleep from the locked screen** | on, off | off |
| **Restart and shut down from the locked screen** | on, off | off |


The fortune collections are listed on the page. None selected: those fortune uses by default.

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/lock` | settings |
