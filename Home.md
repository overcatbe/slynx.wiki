<!-- made by tools/wiki-sync from docs/README.md in the slynx repository: change it there -->

# slynx

## What

A whole Linux desktop for X11 (X.Org and XLibre), written from scratch in C on
Xlib: its own toolkit, window manager, compositor, settings center and some programs. No GTK, no
GLib, no GNOME, no KDE, no Wayland. Sleek, beautiful, fast, simple and logical.

It runs GTK programs normally and styles them the slynx way: one desktop to rule them all. Later, once GTK 5 drops X11
sessions, the goal is a control layer that keeps them running on X11.

Born on Slackware. Contributors welcome.

## Why

GTK is walking away from X11, Plasma dropped its X11 session, and everybody is being pushed onto
Wayland. slynx stays on X11, modern, fancy, usable, with tight security, its own keyring and
private AI built in. Every setting in one place.

## How

- Packages for Slackware, Debian 13, Arch and Fedora: [releases](https://github.com/overcatbe/slynx/releases)
- From source: the [README](https://github.com/overcatbe/slynx#readme)
- Then type `slynx`, or pick it in your login manager: [Getting started](Getting-started)

## Principles

1. **X11, and only X11.** No Wayland, on purpose. Runs on X.Org and XLibre.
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

[slynxsys](slynxsys) ·
[slynx-wm](slynx-wm) ·
[slynxbar](slynxbar) ·
[slynxnav](slynxnav) ·
[slynxcontrol](slynxcontrol) ·
[millerSX](millerSX) ·
[slynxterm](slynxterm) ·
[slynxedit](slynxedit) ·
[slynxmail](slynxmail) ·
[slynxcal](slynxcal) ·
[slynxview](slynxview) ·
[slynxsvg](slynxsvg) ·
[slynxshot](slynxshot) ·
[slynxmedia](slynxmedia) ·
[slynxdisk](slynxdisk) ·
[slynxclip](slynxclip) ·
[slynxlock](slynxlock) ·
[slynxsaver](slynxsaver) ·
[slynxnote](slynxnote) ·
[slynxtraffic](slynxtraffic) ·
[slynx-keyring](slynx-keyring) ·
[slynxvault](slynxvault) ·
[slynx-power](slynx-power) ·
[slynx-mount](slynx-mount) ·
[slynx-btsend](slynx-btsend) ·
[slynxhandle](slynxhandle) ·
[slynxkbd](slynxkbd) ·
[slynxvoice](slynxvoice) ·
[AIcoveSX](AIcoveSX)

## Guides

[Getting started](Getting-started) · [AI: getting started](AIcoveSX-guide) · [Voices](Voices) · [Tiling](Tiling) · [Keys](Keys) ·
[Themes](Themes) · [Language & locale](Language-and-locale) · [Security](Security) ·
[Where slynx writes](Where-slynx-writes) · [FAQ](FAQ) · [Changes](Changes)

Contributors and packagers welcome: [CONTRIBUTING.md](https://github.com/overcatbe/slynx/blob/main/CONTRIBUTING.md)

---

Written by overcatbe, with Claude as co-author. Anthropic, the Sith company, provided the dark side. 😈
