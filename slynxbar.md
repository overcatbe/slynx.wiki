<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxbar: a bar, if you want one

slynx doesn't need a panel, but bar 1 is there as it comes, hidden until the mouse reaches its edge: slynxsys → Programs → slynxbar sets it up, adds more or switches it off.
Up to four bars, all alike: each at the edge you pick (bottom, top, left or right; left and right
stand up, icons only unless the bar is wide), as thick as you like, and with what you tick for it.
Everything is set there, nothing on the bar itself. One edge, one bar: put one where another is and they swap; the row on top says where each is (Bar 1 · Bottom, Bar 3 · off). "Windows of all workspaces" (one switch for all bars, off by default) adds the other workspaces' windows after this one's, dimmed, with W2 · before the title; a click goes there. Bar 1 as it comes, left to right: the menu, your pinned programs and the open windows of this workspace
(a click brings one to the front, a click on the one in front minimises it, × closes it, dragged along the bar it moves). On the
right: the tray, the workspaces' numbers (when there is more than one: a click or the wheel
changes), the network, the sound, the clipboard and the date and time.

- Workspaces: with "Windows on workspace hover" switched on
  (off as it comes), resting the mouse on a number shows that workspace small: each window a frame
  where it is, with its icon and title, the one in front marked. A click on a window goes to it, a
  click beside them to the workspace. Only where they are, no pictures: slynx-wm hides the windows
  of other workspaces.
- Network: cable or Wi-Fi with its strength, a small lock while a VPN is up. A click opens
  Network, a right click lists your VPNs to switch on or off.
- Bluetooth (only where there is an adapter): the Bluetooth sign, faint while it's off, with a dot
  either side while something is connected; its words name what's connected and its battery. A
  click opens a small window: Bluetooth on or off, every paired device with its switch (connected
  or not), Send a file … and Bluetooth settings …. A right click has the same as one menu, with
  Search for devices … (the Bluetooth tab, searching) and Remove
  from the bar. Pairing stays on that tab. New bars have it; on yours, tick "Show on the bar" there,
  or add "Bluetooth" in slynxsys → slynxbar.
- Sound: a click opens a small window with a volume slider, mute and the way to Sound;
  under them every program playing with its own volume, and the microphone: who records from it,
  and its Mute. The wheel makes it louder or quieter, a middle click mutes.
- Clipboard: shown while slynxclip runs; a click shows what you copied before (when its history is on).
- Keyboard (add it in slynxsys → slynxbar): the layout in use, by its name (my_keyboard, de). A click
  lists the active layouts from Input, the one in use ticked; a click on
  another switches. It follows Win + Space and every other switch at once.
- Battery (only where there is one): how full, a bolt while it charges, a plug while it rests
  plugged in (full, or held at its charge limit), all in the danger colour when it's low; its
  words say how long (to the charge limit, or until it's empty). A click opens
  Power. New bars have it; on yours, add "Battery" in slynxsys → slynxbar.
- Music: what plays, from every player that speaks MPRIS (Strawberry, VLC, Spotify, the browsers)
  and from MPD, if its address is set. A click: play, stop, next, the players; "Always prefer this
  one" keeps it on yours whenever it's open. A right click: its settings (buttons on the bar, the title's width, scrolling, MPD,
  a playlist editor).
  The player you pick or prefer is the only one it minds: while it's away the widget waits for it, and
  "The last one playing" lets it follow whatever plays again. The media keys then reach what plays.
- Clock: the time, as slynxsys → slynxbar → Widgets → Clock has it (24 or 12 hours, the date,
  seconds). A click opens the calendar beside the bar: one, two or three months under each other,
  today and the weekends in the theme's colours, the wheel or ‹ › for the months before and after,
  a click on a month's name back to today; Escape or a click outside closes it. Your own dates
  show in their list's colour (the mouse on a day: what's on it); the button under the months
  opens slynxcal's year (below). A right click on the clock opens its settings: the
  week's first day, how many months, what the button opens (slynxcal's year, the default calendar
  program, or nothing),
  and public holidays if you want them (off unless switched on): a country and Fetch now, which
  gets last year's, this year's and next year's from Nager.Date (nagerholidays.com); only the
  country and the year are sent. They show tinted with a dot, their names under each month. The
  calendar itself never goes online.

When a bar gets full, the right side (the tray, the status, the clock) keeps its place. The pinned
programs that don't fit go behind a **»**, a click lists them (a drawer as a submenu). The windows
get narrower, down to their icon; then the programs with the most windows are grouped, one button
each (a click lists its windows, minimised ones quiet), until they fit, and ungrouped again once there is room; past that
the rest go behind their own **»**.

It can hide until the mouse touches the bottom edge. What it shows, and the clock (time, date and
time, with seconds): its own page. It reads nothing over and over: the network, the sound and the
clipboard tell it when they change.

All programs: [Programs](Programs)
