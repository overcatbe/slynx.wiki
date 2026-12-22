<!-- made by tools/handbook from handbook/slynxsys-appearance.txt in the slynx repository: change it there -->

# slynxsys, Appearance: themes, fonts, screens, language

Themes, colours, icons are described under [Themes](Themes), Workspaces under [slynx-wm](slynx-wm), Touch under [slynxhandle](slynxhandle).

## Fonts

Fonts for slynx's programs, in every desktop. In a slynx session GTK & Qt programs get them too, through fontconfig, Xft, their own settings. They belong to the user, not to the theme. pt sizes grow with the scale, px sizes don't.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Normal** | any installed font | sans-serif, 11 pt |
| **Headings** | any installed font | sans-serif, 14 pt, bold |
| **Size** | of title bars: Normal, Bigger, Biggest | Normal |
| **Smooth edges (antialiasing)** | on, off | on |
| **Hinting** | None, Slight, Medium, Full | Slight |
| **Subpixel order** | None, RGB, BGR, Vertical RGB, Vertical BGR | None |


## Screen

The screens as a picture: click selects one, dragging changes its position. After Apply the change has to be confirmed with Keep these settings, otherwise it is undone after 15 seconds. Until then Apply waits; leaving the page undoes it at once. It is restored at every login.

A monitor plugged in later is set as it was kept here; an unknown one gets its own size, right of the others. One kept off stays off. A monitor pulled out is switched off, except the last one. An open Screen page shows the change once it is opened again.

| Setting | What it can be | Default |
| --- | --- | --- |
| **On** | each screen | on |
| **Main screen** | shows slynxbar | the one X reports |
| **Mode** | resolution & refresh rate | the current one |
| **Rotation** | Normal, Left, Upside down, Right | Normal |
| **Scale** | Auto (from Xft.dpi, 96 is 1×), 1×, 1.25×, √2×, 1.5×, 1.75×, 2×; the screen's, not part of the theme | Auto |
| **Colour temperature** | 2500 K (warm) to 6500 K (neutral), for all screens, by hand; also a widget of [slynxbar](slynxbar) | 6500 K |


Edge snapping, full screen, the frame rate limit: see [slynx-wm](slynx-wm).

## Touch

| Setting | What it can be | Default |
| --- | --- | --- |
| **Touch mode** | bigger rows & buttons, with slynxhandle | off |
| **Long-press** | 200 to 2000 ms | 500 ms |
| **Handle** | Bottom right, Bottom left | Bottom right |
| **Two-finger tap = middle click** | on, off | on |


Tap: click. Swipe: scroll. Hold: context menu. Hold & move: drag.

## Language & locale

The locale sets the format of dates, numbers, paper, units, currency in all programs. The language of slynx can differ from it. Changes take effect at the next login.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Locale** | any installed locale | the system's |
| **slynx speaks** | As the locale, or a language of slynx | As the locale, else English |
| **Dates** | In the locale's language, In slynx's language; only if they differ | In the locale's language |


slynx comes in English, German, Greek, Spanish. More languages… downloads the fun languages from GitHub: Pirate, Pirate salty, Wizard, Wienerisch, LOLCAT, USS Enterprise. Import… takes a .po or .mo file. Both are checked with msgfmt before they are used.

Time zone: the zone of the whole computer, such as Europe/Athens. The time there is shown below the field. Apply needs the root password. Open slynx programs change at once, others after a restart.

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/theme` | the theme in use |
| `~/.config/slynx/screen` | the screens |
| `~/.config/slynx/display` | the scale |
| `~/.config/slynx/temperature` | the colour temperature |
| `~/.config/slynx/touch` | touch |
| `~/.config/slynx/language` | language & locale |
| `~/.local/share/slynx/locale/` | added languages |
