<!-- made by tools/handbook from handbook/slynxkbd.txt in the slynx repository: change it there -->

# slynxkbd: the on-screen keyboard

Keyboard at the bottom of the main monitor, above a bar there. Off by default. It never takes the focus: keys go to the active window through XTest, in the active keyboard layout. The keys show what they type.

## Show, hide

- slynxbar's keyboard button, added under *Widgets*
- a swipe up from [slynxhandle](slynxhandle)
- the ⌄ key hides it
- slynxkbd as a command, shows or hides it

## Keys

Shift, Ctrl, Alt, AltGr, ◆ (Super) are sticky: one tap holds the key for the next one, a second tap locks it, a third releases it. A key held down repeats.

No word suggestions, no swipe typing. The [lock screen](slynxlock) has its own keyboard.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **On-screen keyboard** | on, off | off |
| **Size** | Small, Medium, Large | Medium |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/osk` | settings |
