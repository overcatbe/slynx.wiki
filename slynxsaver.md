<!-- made by tools/handbook from handbook/slynxsaver.txt in the slynx repository: change it there -->

# slynxsaver: the screensaver

Off by default. The time is set with Screensaver after under *Power*. A key, a click or
the mouse ends it, the input goes to no other program. If the screen is locked meanwhile, it continues
over the lock screen.

## Kinds

- The slynx clock: two cards that flip every minute
- An analog clock
- The slynx logo, drifting on black
- Pictures from a folder, in random order
- Fortunes, a new one every minute, with the settings of [slynxlock](slynxlock)
- A command: it gets the window in XSCREENSAVER_WINDOW, like the XScreenSaver programs

## Start

| Command |  |
| --- | --- |
| `slynxsaver` | start it now, like Test now on the settings page |


## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **Shows** | the kind | The slynx clock |
| **Folder** | for Pictures | Pictures |
| **A new one every** | 10 s, 30 s, 1 min, 5 min | 30 s |
| **Command** | for A command, e.g. gluqlo | none |
| **Background** | of the clocks: the theme's background, the desktop | The theme's background |
| **Cards** | Surface, Colour 1 to 3 | Surface |
| **Digits** | Automatic, Text, Background, Colour 1 to 3 | Automatic |


Automatic uses the theme colour with the best contrast.

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/saver` | settings |
