<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxcal: your calendar

slynxcal (in the menu, or the button under the clock's months) shows a whole year: your lists on
the left, the twelve months in the middle, the day you picked on the right.

- **Lists**: as many as you like (Birthdays, Friends, Work …), each in a colour. A click shows or
  hides one; a right click: Open… (the list's window: every date in it, a search, Add…, Edit…,
  Delete), Rename…, Colour… (Use or Enter takes it), Export… (an .ics file), Delete… (into the Trash).
  Holidays on top, when they're switched on (see the clock above). **New list…**, **Import .ics…**:
  a calendar file (from Thunderbird, a phone, a website) becomes a list of its own; opening an
  .ics file with slynxcal offers the same.
- **The months**: today in the accent, days with dates in their list's colour (a dot for each
  further list), holidays with a dot. ‹ › , the wheel or Page Up/Down: a year; the arrows: a day or
  a week; Home: today. The mouse on a day shows what's on it.
- **A date**: Add… (or Enter, or a double click on a day): a title, its list, the day, all day or
  from–to, a last day (a trip over several days: or drag across the days in the year, or click
  the first and Shift+click the last, and both are filled in), how it repeats (every day, week, month or year),
  "count the years" for birthdays and anniversaries ("Anna (36)"), a note. Edit… or a double click
  changes it; Delete asks, for a repeating date, whether this day only or all of it. Ctrl+Enter
  saves.

Each list is a standard .ics file in ~/.local/share/slynx/calendar/, so other calendar programs
read it too; dates imported keep what slynxcal doesn't use (alarms, their time zones). Repeats
from a file that slynxcal can't show fully (such as "the last weekday of the month") show once
and stay as they were. slynxcal never goes online and doesn't remind you of anything: nothing
of it runs while it's closed.

**Birthdays (contacts)** is the birthdays and anniversaries from slynxmail's contact book, a list
slynxcal only shows ("Anna (36)"): Open…, Colour… and Export… work, and you change them in
slynxmail → Contacts. It's there when the contact book's key is in the keyring.

All programs: [Programs](Programs)
