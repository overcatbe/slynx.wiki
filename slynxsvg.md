<!-- made by tools/handbook from handbook/slynxsvg.txt in the slynx repository: change it there -->

# slynxsvg: the icon editor

Editor for simple SVG drawings, such as icons or logos: shapes made of points, straight lines & Bézier curves, filled, outlined or both. No text, no layers. Drawn in the colours of the theme.

## Start

| Command |  |
| --- | --- |
| `slynxsvg` | new drawing, 32 × 32 |
| `slynxsvg file.svg` | open the file; an SVG can also be dropped on the window |


## Mouse

| Key |  |
| --- | --- |
| **Click on empty space** | set a point |
| **Click on a line** | insert a point |
| **Click on a point** | select it; Shift adds or removes one |
| **Drag a point** | move it with all selected points |
| **Drag on empty space** | select the points in a frame; Shift adds them |
| **Drag a handle** | bend the curve |


## Keys

| Key |  |
| --- | --- |
| **M** | merge the selected points |
| **B** | curve or straight line |
| **C** | close or open the path |
| **N** | the next click starts a new shape |
| **F, O** | fill, outline |
| **G** | grid: halves, whole units, free |
| **Delete, Backspace** | delete the selected points |
| **Ctrl+A, Esc** | select all, none |
| **Ctrl+Z** | undo |
| **Ctrl+Y, Ctrl+Shift+Z** | redo |
| **Ctrl+N, Ctrl+O** | new, open |
| **Ctrl+S, Ctrl+Shift+S** | save, save as |
| **Ctrl+W, Ctrl+Q** | close |


New, Open, a dropped file & closing ask if there are unsaved changes. The line at the bottom shows (changed).

## SVG support

Read: path, rect, circle, ellipse, line, polyline, polygon, with their transforms. Text, pictures, copies of shapes (use), masks, effects, patterns, animations can't be drawn. Written: one path per shape, in the colours of the theme.

Before the first save over a file that contains such elements or colours of its own, slynxsvg lists what would be lost: Cancel, Save as…, Save anyway. Save as… asks before it replaces an existing file. Compressed files (.svgz) aren't opened.
