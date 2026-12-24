<!-- made by tools/handbook from handbook/theme-file.txt in the slynx repository: change it there -->

# The theme file: format & variables of a theme

Plain text, one variable per line: name = value. \~/.config/slynx/theme is the theme in use. Without it slynx starts with mars.

- variables that aren't set keep their default
- $name is the value of another variable, the order doesn't matter: focus = $accent
- own names are possible, for use with $
- # at the start of a line or after a space begins a comment
- unknown names are ignored

Saved themes are in \~/.config/slynx/themes, exported ones end in .slynxtheme. slynxsys writes themes without comments & without unused own names. Colours are #rrggbb, #rgb or X11 names. Gaps are in pt, lines & corners in px.

## Colours

| Setting | What it can be | Default |
| --- | --- | --- |
| **background** | windows | #1d1f24 |
| **surface** | fields, buttons, cards | #26282e |
| **background-dark** | sidebars, editor | #16181c |
| **foreground** | text | #e4e4e7 |
| **dim** | quieter text | #8b8d96 |
| **disabled** | not available | #55575e |
| **accent** | selection, main button | #5c9cf5 |
| **accent-text** | text on the accent, auto: dark or light | auto |
| **border** | lines | #34363d |
| **focus** | ring of the keyboard focus | $accent |
| **selection** | selected text | $accent |
| **danger** | delete, shut down | #e5534b |
| **ok** | success | #57ab5a |


## Calculated themes

| Setting | What it can be | Default |
| --- | --- | --- |
| **theme-mode** | auto: calculated from the following; custom: as set | custom |
| **theme-tone** | dark, light | dark |
| **theme-base** | the one colour | #5c9cf5 |
| **theme-harmony** | monochromatic, analogous, complementary, split-complementary, triadic, tetradic | complementary |
| **theme-tint** | none, 1, 2, 3: hint of this colour in the greys | none |
| **theme-depth** | 0 to 100, depth of the desktop gradient | 70 |
| **theme-own** | colours set by hand, they aren't recalculated | empty |


## Desktop

| Setting | What it can be | Default |
| --- | --- | --- |
| **desktop** | colour | $background |
| **desktop-mode** | color, gradient | color |
| **desktop-to** | second colour | $background-dark |
| **desktop-direction** | degrees (0 up, 90 right), vertical, horizontal | vertical |
| **desktop-mirror** | on: there & back | off |
| **desktop-picture** | path to a PNG, JPEG, WebP, SVG | empty |
| **desktop-picture-strength** | 0 to 100 | 100 |
| **desktop-picture-tint** | on: in the colours of the theme | off |


## Shape

| Setting | What it can be | Default |
| --- | --- | --- |
| **radius** | corners | 3 |
| **border-width** | lines | 1 |
| **padding** | space side by side, in pt for a normal font of 11 pt, it follows the font; a number alone is px | 6pt |
| **spacing** | space one under the other, in pt | 4.5pt |
| **bevel** | 3D look, 0 to 40 % | 0 |
| **hover** | change under the pointer, in % | 8 |
| **pressed** | change when pressed, in % | 16 |
| **shadows** | soft shadows | off |
| **fades** | fading windows | off |


## Icons, GTK

| Setting | What it can be | Default |
| --- | --- | --- |
| **icon-theme** | auto: slynx's icons, or the name of a theme | auto |
| **icon-backup** | theme for missing icons, gtk: that of the GTK theme | empty |
| **icons-ours-only** | only slynx's icons, else a letter | off |
| **icon-colors** | theme, own | theme |
| **icon-color, icon-color-to** | own colours | empty |
| **window-icons** | icons in title bars | on |
| **gtk-theme** | shapes of GTK programs, empty: Adwaita | empty |


## About the theme

| Setting | What it can be | Default |
| --- | --- | --- |
| **theme-name** | its name | empty |
| **theme-author** | up to 40 characters | empty |
| **theme-about** | one line, up to 80 characters | empty |


## Fonts

Fonts belong to the user, not to the theme. They are in \~/.config/slynx/fonts, with the same syntax; font lines in a theme are ignored. Values are fontconfig names: size= in points, pixelsize= in pixels at scale 1; both grow with the scale. The small font of labels is the normal one at 85 %.

| Setting | What it can be | Default |
| --- | --- | --- |
| **font** | everything | sans-serif:size=11 |
| **font-heading** | headings | sans-serif:size=14:weight=bold |
| **font-mono** | terminal | monospace:size=11 |
| **font-fallback** | missing characters | DejaVu Sans Mono |
| **font-px-exact** | on: pixelsize= without the scale, for bitmap fonts | off |
| **font-antialias** | on, off | on |
| **font-hinting** | none, slight, medium, full | slight |
| **font-subpixel** | none, rgb, bgr, vrgb, vbgr | none |
| **title-size** | normal, bigger, biggest | normal |
