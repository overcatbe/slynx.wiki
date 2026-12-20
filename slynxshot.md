<!-- made by tools/handbook from handbook/slynxshot.txt in the slynx repository: change it there -->

# slynxshot: screenshots

Screenshot of the screen, the active window or a region, with simple editing before it is saved.

## Start

| Command |  |
| --- | --- |
| `slynxshot` | a window asks for area, pointer, delay |
| `slynxshot --screen, --window, --region` | this area at once, for own keys |
| `slynxshot --snip, --print` | what is set for the snip key, the Print key |


| Key |  |
| --- | --- |
| **Super+Shift+S** | snip key, on many laptops Fn+F6; a region by default |
| **Print** | the entire screen by default |


A region with a delay is selected first. The delay comes after it, time to open a menu inside the region.

## Select a region

| Key |  |
| --- | --- |
| **Drag** | the region |
| **Click on a window** | this window |
| **Enter, Space** | the entire screen |
| **Esc** | cancel |


## Edit

Tools: Crop, Pen, Marker (transparent frame), Blur, Box (solid frame). Six colours. Ctrl+Z undoes up to 30
steps. For personal data Box is the safe choice, blurred text can sometimes be reconstructed.

Then: Save, Save as…, Copy to the clipboard or Open with. An existing file isn't overwritten, the new
one gets a number. Only Save as… can replace one, after a question.

## Formats

PNG, lossless WebP, JPG. The last one used is kept. The clipboard always gets PNG.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **Snip key** | Entire screen, Active window, Select a region | Select a region |
| **Print key** | the same | Entire screen |
| **After a key** | Show it, Save + copy, Save, Copy | Show it |
| **Area** | preselected in the window | Entire screen |
| **Include pointer** | also applies to the keys | off |
| **Delay** | 0 to 60 seconds, not for the keys | 0 |
| **Folder** | where screenshots are saved | Pictures |
| **JPG quality** | 50 to 100 | 90 |


## Files

| File |  |
| --- | --- |
| `~/.config/slynx/shot` | settings |
