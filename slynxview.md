<!-- made by tools/handbook from handbook/slynxview.txt in the slynx repository: change it there -->

# slynxview: pictures

Picture viewer, also for PDF pages. A picture is fitted to the window, never enlarged beyond its own
size.

## Start

| Command |  |
| --- | --- |
| `slynxview picture` | open it; the other pictures of the folder are one key away |
| `slynxview folder` | open its first picture |
| `slynxview file.pdf` | open its first page |


## Keys

| Key |  |
| --- | --- |
| **→, Space, PgDn** | next picture or PDF page |
| **←, Backspace, PgUp** | previous picture or PDF page |
| **Home, End** | first, last |
| **+, -** | zoom |
| **1** | original size |
| **0** | fit to the window |
| **R, L** | turn right, left; only on screen, the file stays as it is |
| **F, F11** | full screen, Esc leaves it |
| **Ctrl+W, Ctrl+Q** | close |


## Mouse

| Key |  |
| --- | --- |
| **Wheel** | zoom at the pointer |
| **Drag** | move an enlarged picture |
| **‹ › at the sides** | previous, next |
| **Right click** | Open with, Turn right, Turn left, Full screen, Show in millerSX |


## Formats

Built in: PNG, JPEG, WebP, SVG. With ffmpeg: AVIF, HEIC, TIFF, GIF (first frame), BMP, ICO, JPEG XL,
TGA, PCX, PPM, PGM, PBM, DDS, EXR, HDR, QOI. With pdftoppm (poppler): PDF.

Pictures larger than 8192 pixels are read at 8192. PDF pages are drawn by pdftoppm in a separate
process, scripts in a PDF never run. An enlarged page is drawn again at the higher resolution.
