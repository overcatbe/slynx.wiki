<!-- made by tools/wiki-sync from docs/README.md in the slynx repository: change it there -->

# slynx

slynx is a desktop for X11, and only X11 (perhaps XLibre later, let's see), written from scratch in C on Xlib and Xft: its own
toolkit (libslynx), its own compositor and window manager (slynx-wm), its own programs. No GTK, no
GLib, no GNOME, no KDE, no Wayland. Born on Slackware (**S**lackware in front, **X** at the end, a lynx in the middle),
with packages for Slackware, Debian and Arch. Want it on your distribution? Contributors welcome.

## Why slynx

GTK is walking away from X11, Plasma dropped its X11 session, and everybody is being pushed onto
Wayland whether they want it or not. slynx is the other way: a whole desktop that stays on X11,
sleek, fast, simple and logical, and does what you need without anything underneath that could
walk away. It started as a desktop for one person, and grew.

GTK and Qt programs (Firefox, GIMP, Steam …) run as always, and wear slynx's theme.

## Principles

1. **X11, and only X11.** No Wayland, on purpose (perhaps XLibre later, let's see).
2. **Written from scratch, independent.** Its own toolkit, compositor and window manager, in C on
   Xlib and Xft. No GTK, GLib, Qt, GNOME or KDE: `meson test` checks every program on every build.
   More in [Design](https://github.com/overcatbe/slynx/blob/main/docs/design.md).
3. **Security built in from the start.** Root only through one small helper and polkit, nothing
   setuid. A firewall, and a traffic guard that shows which program talks to where. Its own keyring
   and polkit agent. SSH with keys only, or a password plus a code from your phone. More in
   [Security](Security).
4. **Private AI built in.** Your models run on your own machine, with AIcoveSX: chat, pictures,
   voice. Nothing goes to a cloud.
5. **Nothing behind your back.** Nothing starts by itself, nothing goes online by itself: only
   what you press, and then anonymously.
6. **Says where it writes.** Every file outside its own folders is listed in
   [Where slynx writes](Where-slynx-writes), and slynx-clean takes them out again.
7. **One place for settings: slynxsys.** Set things once, properly, then just use the system.
   Programs stay simple: that's why slynxterm has no menu. More in [One place](https://github.com/overcatbe/slynx/blob/main/docs/philosophy.md).
8. **Plain text underneath.** Every setting is a file in `~/.config/slynx` you could just as well
   edit by hand.
9. **Light and fast by default.** Whatever costs speed (shadows, fades, effects) is something you
   switch on yourself.
10. **Programs that do one thing well.** For more, use the specialists (tmux, other terminals,
    other editors): slynx runs them all.

## Programs

- **[slynxsys](slynxsys)**: the heart of slynx, the control center for everything: appearance, programs,
  network, sound, screens, keyboard, mouse and touchpad, power, startup and services, security,
  AI, updates, in one window with a search. Also a hardware page (CPU, RAM, GPU and who holds the
  VRAM, disks, every sensor), a system monitor, open ports, browser extensions and a web server
  page. No settings scattered over a dozen programs and menus: you set it once, there, and then
  just use your desktop.
- **[slynx-wm](slynx-wm)**: window manager and compositor in one: no tearing, shadows and fades if you want
  them, games straight through. Up to 8 workspaces, each free or with a tiling template; the pin
  keeps any window on top; Alt+Tab shows every window with a live preview and its title.
- **[slynxbar](slynxbar)**: up to four bars at any edge, with launchers, open windows, tray, network and sound.
- **[slynxcal](slynxcal)**: a click on the bar's clock shows the month, public holidays if you want them.
- **[slynxnav](slynxnav)**: the classic right-click menu (as in Blackbox or Xfce), arranged by you, with a
  "show all" switch.
- **[slynxcontrol](slynxcontrol)**: the Super key: programs, windows and the system in one view.
- **[millerSX](millerSX)**: the file manager, in Miller columns.
- **[slynxterm](slynxterm)**: a quick and quiet terminal, one window, one shell.
- **[slynxedit](slynxedit)**: an editor for code and text, with a folder beside it and tabs.
- **[slynxview](slynxview)**: pictures, fitted to the window, the next one with an arrow key.
- **[slynxshot](slynxshot)**: screenshots of a region, a window or the whole screen, then crop, pen, marker,
  blur or a solid box over what nobody should see.
- **[slynxclip](slynxclip)**: what you copied stays, even when its program is closed; a history if you want
  one (20 by default), which never keeps passwords.
- **[slynxlock](slynxlock)**: the locked screen, on your desktop's picture.
- **[slynxnote](slynxnote)**: notifications and the tray, old XEmbed tray icons too.
- **[slynxtraffic](slynxtraffic)**: shows which program talks to where, and blocks places you never want reached.
- **[slynx-keyring](slynx-keyring)**: keeps your programs' passwords, opened by your login; imports your old
  keyring; with its own polkit agent.
- **[slynx-power](slynx-power)**: battery, screen brightness, the lid, a charge limit, suspend and hibernate.
- **[slynx-mount](slynx-mount)**: your servers as folders every program can open: sftp, smb, rsh.
- **[slynxhandle](slynxhandle)**: on a touch screen, one round handle for the menu and the bar.
- **[AIcoveSX](AIcoveSX)**: AI on your own machine, nothing goes to a cloud.

## Built in

- **The network**: every saved connection (cable, Wi-Fi, VPN) with Connect, its own settings window
  and Forget; OpenVPN's settings in plain sections; passwords from slynx's keyring; the bar shows
  the connection and switches VPNs with a right click; Bluetooth and WireGuard too. NetworkManager
  underneath, no nm-applet.
- **Your machines**: your PCs and servers from `~/.ssh/config`, a terminal on each with one click,
  and their AI models usable from here.
- **The firewall**: decides what may come in from the network.
- **Root jobs**: one small helper through polkit, nothing setuid.
- **SSH**: keys only, or a password plus a code from your phone.
- **On demand**: programs that others may wake through D-Bus, a new one blocked until you allow it.
- **Themes**: you make your own, and GTK and Qt programs follow them; its own icon set (SVG, in
  the theme's colours).
- **HiDPI and touch screens**: scaled sharp, and fingers work too.
- **Laptop keys**: volume, brightness and the rest, read from the kernel.
- **Languages**: English, German, Greek, and a few funny Englishes.

## Extras

- **slynxcap**: an Xorg module that makes programs draw fewer frames.
- **slynx-clean**: takes away again what slynx wrote outside its package.

## The road ahead

When GTK 5 and Qt go Wayland-only, we won't give in: the plan is to run those programs anyway,
inside our X11, with slynx's own portal answering the sandbox's questions the X11 way.

## Wanted: contributors and packagers

slynx is made on Slackware, with packages for Slackware, Debian and Arch. Want it on your
distribution, in your language, or something fixed or added? Packagers, translators and
programmers are very welcome: see [CONTRIBUTING.md](https://github.com/overcatbe/slynx/blob/main/CONTRIBUTING.md).

slynx isn't finished, and it may lack things a big desktop has. Test it to the bones, report what
breaks, and bring your own ideas: there's just one wallpaper so far and no desktop icons, because the
person who started it doesn't use them.

## Using slynx

- [Getting started](Getting-started)
- [Programs](Programs)
- [Keys](Keys)
- [slynxsys](slynxsys)
- [Themes](Themes)

## Topics

- [Tiling](Tiling)
- [Language & locale](Language-and-locale)
- [Security](Security)
- [Where slynx writes](Where-slynx-writes)
- [FAQ](FAQ)
- [Changes](Changes)

## Under the hood

- [Design](https://github.com/overcatbe/slynx/blob/main/docs/design.md): what slynx is, how it's built, the decisions, the road
- [The theme file](https://github.com/overcatbe/slynx/blob/main/docs/theme.md): all its variables
- [Icons](https://github.com/overcatbe/slynx/blob/main/docs/icons.md): slynx's icons

## Get it

Releases with packages for Slackware -current, Debian 13 and Arch:
<https://github.com/overcatbe/slynx/releases>. Building from source: the
[README](https://github.com/overcatbe/slynx#readme).

---

Written by overcatbe, with Claude as co-author. Anthropic, the Sith company, provided the dark side. 😈
