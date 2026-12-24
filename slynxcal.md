<!-- made by tools/handbook from handbook/slynxcal.txt in the slynx repository: change it there -->

# slynxcal: the calendar

Calendar with any number of lists, each a standard .ics file. Two views: the year, the month beside the clock of slynxbar. slynxcal never connects to the internet. There are no reminders, nothing runs while it is closed.

## Start

| Command |  |
| --- | --- |
| `slynxcal` | the year |
| `slynxcal file.ics` | import the file as a new list |


A click on slynxbar's clock opens the month; its button opens the year.

## Year

Lists on the left, twelve months in the middle, the selected day on the right. A click on a list shows or hides it. A right click: Open…, Rename…, Colour…, Export…, Delete… (to the trash). Open… shows all its entries with a search.

| Key |  |
| --- | --- |
| **←, →** | previous, next day |
| **↑, ↓** | previous, next week |
| **PgUp, PgDn, wheel** | previous, next year |
| **Home** | today |
| **Enter, Insert, double click** | new entry |
| **Drag, Shift+click** | entry over several days |
| **Delete** | delete the selected entry |
| **Esc** | close |


## Month

| Key |  |
| --- | --- |
| **←, →, PgUp, PgDn, wheel** | previous, next month |
| **Home** | today |
| **Esc** | close |


## Entries

Title, list, day, time or All day, last day, Repeats (day, week, month, year), Show age for birthdays, a note. Ctrl+Enter saves. Deleting a repeating entry asks: this day or all of it. Closing a changed entry, also with Esc, or the main window asks: Cancel, Close without saving, Save.

A series deleted or moved to another list takes its changed dates along.

## Import, export

Details slynxcal doesn't use, such as alarms or time zones, are kept in the file. Repeat rules it can't show, such as the last weekday of the month, are shown once, the rule is kept.

If another program, such as a sync program, changed a list while slynxcal is open, nothing is written over: slynxcal says so, reads the list anew, the change has to be made again.

Birthdays (contacts) shows the birthdays & anniversaries from slynxmail's contacts. They are edited there. The list appears only when the key of the contacts is in the keyring.

## Holidays

Off by default. Fetch now downloads the public holidays of last year, this year, next year from Nager.Date (date.nager.at), free for non-commercial use. Only country & year are sent. Nothing is downloaded without this click.

## Settings

In slynxbar's Clock widget.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Shows** | Time, Date and time; the date as the locale for dates writes it | Date and time |
| **Seconds** | on, off | off |
| **12 hours** | on, off | off |
| **The week begins on** | From the locale, Monday, Sunday | From the locale |
| **Months** | One, Two, Three | One |
| **Button opens** | slynxcal's year, The default for calendars, None | slynxcal's year |
| **Show public holidays** | on, off | off |
| **Country** | two letters, e.g. GR | from the locale |


## Files

| File |  |
| --- | --- |
| `~/.local/share/slynx/calendar/` | the lists, one .ics each |
| `~/.config/slynx/cal` | settings |
| `~/.cache/slynx/holidays/` | the holidays |
