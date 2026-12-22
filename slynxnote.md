<!-- made by tools/handbook from handbook/slynxnote.txt in the slynx repository: change it there -->

# slynxnote: notifications

Background service, started with the session: the freedesktop.org notification service (org.freedesktop.Notifications). Also keeps the tray.

## Notifications

Shown top right, newest on top, six at most; a seventh replaces the oldest. They disappear after 6 seconds or the time set by the program. Critical ones stay until closed.

| Key |  |
| --- | --- |
| **Click** | close, with the program's default action if it has one |
| **×, right click, middle click** | close without an action |


The last 50 are kept, slynxcontrol shows the recent ones. Switching the keyboard layout shows the new layout as a notification.

## Tray

StatusNotifierItem is supported, as well as the old XEmbed icons (Wine, Proton, older X11 programs). The icons appear in slynxcontrol and in slynxbar's tray.

## Files

| File |  |
| --- | --- |
| `~/.cache/slynx/notifications` | the last 50 notifications |
