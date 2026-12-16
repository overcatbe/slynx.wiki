<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxshot: pictures of the screen

The snip key (Super+Shift+S, on many laptops Fn+F6) and the Print key take a picture at once: a
region, a window or the whole screen, as set in slynxsys → Programs → slynxshot. For a region the
screen stands still: drag a frame, click a window for just it, Enter for all of it, Esc for
nothing. Started on its own (slynxshot from the menu), it asks first: the whole screen, the active
window or a region, the pointer in it or not, and a delay. A region with a delay is chosen first;
the wait comes after it, so a menu or a tooltip you open in it meanwhile is in the picture.

Then a small window with the picture and its tools, to edit it before it goes anywhere:

- **Crop**: drag the part to keep.
- **Pen**: draw on it. **Marker**: a see-through frame over what matters.
- **Blur**: a frame made unreadable. **Box**: a solid one, the surest way to hide personal data
  (blurred text can sometimes be guessed back).
- Six colours, and **Undo** (Ctrl+Z).

Then Save (to your Pictures folder; Save as… picks another place and name with millerSX), Copy, or
Open with another program. In slynxsys the window
can be left out: then it's saved, copied, or both, straight away.

It saves PNG, JPG or WebP: the list beside the name (a name ending in .jpg or .webp says it too),
and the last one used stays. JPG's quality is set in slynxsys (90 as it comes); WebP is lossless.
The clipboard always gets PNG. For one window: the region mode and a click on it, or Active window
with a delay (time to bring the window you want to the front).

All programs: [Programs](Programs)
