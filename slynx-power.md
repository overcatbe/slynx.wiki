<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynx-power: battery, screen and sleep

Works in the background, without a window; the session starts it. It does what
slynxsys → System → Power says, plugged in and on battery each its own:

- Left alone: the screensaver (slynxsaver), dims the screen, turns it off, locks, then sleeps. Not while a game runs full screen
  or a program asks to keep the screen on (a video playing).
- The charger: a note when it's plugged in or out, a warning when the battery runs low, and sleep
  at the very end.
- The lid and the power key: as you set them; the power key can also ask.
- At login: the screen's brightness, if you set one (Screen → At login), and Bluetooth off, if you ticked
  that (System → Network → Bluetooth → Off at login).
- Before every sleep the screen locks first (Lock the screen before every sleep, on as it comes).

Suspend, Hibernate, Restart and Shut down go through logind (elogind on Slackware, systemd-logind
elsewhere): no root password for the person in front of the screen.

All programs: [Programs](Programs)
