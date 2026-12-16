<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# millerSX: the file manager

Your files in Miller columns: every folder from `/` down to where you are sits in its own column,
and what you pick is shown on the right: a picture fitted to the pane, page 1 of a PDF, a frame
of a video, a music file's cover, the start of a text file, what's in an archive, and the details
(size, date, permissions, owner); a double click on a picture opens it. A folder shows its
pictures as a gallery, or, if you like, as a list with size, type, date, permissions and owner:
the bar on top of a folder's preview switches all folders between Gallery and Details (so does
slynxsys → Programs → millerSX → Folders show); a click on a header sorts the folder. Right click →
Sort "…" gives a folder its own order. A text file's start and an archive's list can be read and
copied: drag over the lines, then Ctrl+C (or a middle click in another program); nothing can be
typed there.

Along the top: Up, Home, `/` (Computer: your disks, USB sticks and shares, with mount and safe
remove), Bookmarks, the location (type a path, Enter goes there; what's on disk shows under it as you type, Tab fills in as a shell does), Search and the menu (new window,
settings, search, open as root, hidden files).

- Bookmarks are the same ones millerX, Thunar and the file dialogs show. The menu bookmarks the
  folder you're in (Ctrl+D) or removes it, and opens the trash.
- The trash opens in a window of its own (close it and you are where you were), with everything in
  the trash from every disk, by name, deleted, original place or size: Put back (Enter) returns it
  where it was, Delete for good (Delete) and Empty trash ask first.
- The trash also has a button of its own in the toolbar: a click opens it, a right click empties it.
  Its icon is a cat, asleep while the trash is empty and being sick when it's full. slynxsys →
  Programs → millerSX → Trash takes the button or the bookmark line away, or shows a bin instead.
- Drag a column's right edge to make it wider or narrower; a double click on the edge puts it back.

- Arrows move through the columns, Enter opens (a file with its program), typing jumps to a name.
- Nothing runs without asking: a program says it is one (whatever its name), a launcher shows the
  command it would run, a script asks whether to run it or read it.
- Copy and paste work with other file managers too (Thunar, millerX, file dialogs). A picked
  folder receives what you paste; Ctrl+Shift+V (Paste as link) puts links there instead. Drag and drop too: Ctrl copies, Shift moves, both link, Alt or
  dragging with the right button asks.
- Delete puts things in the trash (the same trash other file managers use), Shift+Delete deletes
  for good after asking. When something is already there, you choose: Skip, Keep both, Replace or
  Merge. Copying and moving run in the background.
- The right-click menu: Open with (your programs for it, Other application…, Check file type),
  Set default, archives (Extract here, Extract to…, Compress…), Compare two (the older one first;
  in our own window Swap sides and Save as .diff…), Checksums, Copy path, Open terminal here,
  Properties (Alt+Enter, permissions too) and Open as root.
- Compress… opens a window: the name and kind (zip, tar.gz, tar.xz, tar.zst, 7z), where it is
  saved (Choose… picks another folder), how hard it packs (None, Fast, Normal, Best) and, for zip,
  a password (at least 12 characters, typed twice; AES-256 or ZipCrypto). No password: a normal zip.
- Extracting an encrypted zip asks for its password first; a wrong one asks again. Encrypted 7z or
  rar archives open in 7-Zip or another archive program (Open with…).
- Properties shows the permissions as a number (755) you can type: Enter or closing the window
  applies it, to several items at once too. The ticks follow it.
- Properties of a folder: Everything inside… sets one number for all the files in it and one for
  all the folders, as deep as it goes. Links are not followed, other disks mounted inside are left
  alone, and what couldn't be changed is listed at the end.
- Columns follow changes on the disk by themselves.
- Search (Ctrl+F) finds names containing what you type, in the folder you're in and every folder
  below it. Pick a find to see it on the right, Enter opens it in the columns, Escape goes back.
- More columns than fit: the older ones move off to the left. The bar under the columns,
  Shift+wheel or tilting the wheel scroll them smoothly; picking something shows the newest again.
- As root (Open as root) no pictures, videos, PDFs or archives are read for the preview: only
  their details.

Its settings: slynxsys → Programs → millerSX (also Ctrl+,).
`millersx folder` opens there.

All programs: [Programs](Programs)
