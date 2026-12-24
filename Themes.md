<!-- made by tools/handbook from handbook/themes.txt in the slynx repository: change it there -->

# Themes: colours, desktop, icons

A theme sets the colours, the desktop, shapes & icons of all slynx programs. Changes are visible at once. GTK & Qt programs get the colours too, when they start. Fonts aren't part of a theme, they are described under [Appearance](slynxsys-appearance).

## Choose

Included: mars (dark, the default), slynx, TheOriginalSlynx, sunny (light), Cobalt Dawn (light). Use activates a theme, Edit changes it, Export… writes it to a file with its picture, Import… reads one, Delete removes one of the user's own.

| Setting | What it can be | Default |
| --- | --- | --- |
| **slynx's colours in other desktops too** | off: GTK & Qt settings are restored at logout | off |


## Edit

A theme is calculated from one colour. Save keeps the changes, a name under or create new creates a new theme, ↺ restores the saved state.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Tone** | Dark, Light | of the theme |
| **Your colour** | the accent | of the theme |
| **Harmony** | Mono, Analogous, Complementary, Split, Triadic, Tetradic: determines colour 2 & 3 | of the theme |
| **Tint** | None (grey), Colour 1, 2, 3: a hint of colour in the greys | of the theme |


On the colour wheel each colour can be dragged. Colours sets single ones by hand: Background, Dark background, Fields & lines, Text, Quieter text, Danger, Fine, Selected text. They stay when the harmony changes; ↺ calculates them again, as does a change of the tone.

## Desktop

One colour, a gradient (A → B) or there & back (A → B → A) at any angle. A wallpaper can lie over it:

| Setting | What it can be | Default |
| --- | --- | --- |
| **Wallpaper** | None, Picture (PNG, JPEG, WebP, SVG on this machine) or Slideshow (a folder's pictures, at random) | None |
| **Change** | how often the slideshow changes: every 5, 15, 30 minutes, hour, day | every 30 minutes |
| **Strength** | 0 to 100 %, lower values let the colour through | 100 % |
| **In the theme's colours** | the picture as a shape in the colours of the theme | off |
| **Per monitor** | each monitor all of the above its own: Wallpaper, its picture or folder, Change, Strength, In the theme's colours; the settings for all are gone then; not part of the theme | off |


The colour or gradient is always there, the wallpaper only lies over it. slynx.svg, christmas.svg & bethlehem.svg come with slynx. A slideshow without pictures (no folder, an empty one, one on a server) shows none. The slideshow's folder, everything per monitor: this machine's, not the theme's: an exported theme doesn't take them along. Switched on the first time, each monitor starts as the settings for all are; switched off, then on again, each keeps its own.

## Windows, icons

| Setting | What it can be | Default |
| --- | --- | --- |
| **Corners, Borders** | in px | 3, 1 |
| **Padding** | side by side: labels, buttons, page edge, columns; in pt for a normal font of 11 pt, it follows the font | 6 |
| **Spacing** | one under the other: rows, before headings; in pt | 4.5 |
| **3D look** | 0 to 40 % | of the theme |
| **Soft shadows under windows** | on, off | of the theme |
| **Windows fade in and out** | on, off | of the theme |
| **GTK theme** | the shapes of GTK programs | Adwaita |
| **Render slynx icons for GTK** | a coloured copy of the icons, about 4 MB | off |
| **Icons in title bars** | on, off | on |
| **Icons** | slynx only; slynx with backup; Custom | of the theme |


Firefox, Thunderbird, Electron programs only follow light or dark. The file format is described under [The theme file](Theme-file).

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/theme` | the theme in use |
| `~/.config/slynx/themes/` | the user's themes |
