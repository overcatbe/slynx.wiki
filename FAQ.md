<!-- made by tools/handbook from handbook/faq.txt in the slynx repository: change it there -->

# FAQ: frequent questions

## Is slynx a theme for another desktop?
No, a complete desktop with its own toolkit, window manager, settings & programs.

## Does it support Wayland?
No, X11 only. X.Org & XLibre both work.

## Which distributions?
Packages exist for Slackware -current, Debian 13, Arch & the current Fedora. Everywhere else it is built from source, as
the [README](https://github.com/overcatbe/slynx#install-from-source-on-slackware) describes.

## Can single programs be used without the slynx session?
Yes, on any X11 desktop, without changes to its settings. See [Getting started](Getting-started).

## Does it change other desktops?
No. The settings for GTK & Qt are restored at logout, see [Files](Files).

## How is it removed?
With slynx-clean, then the package. See [Files](Files).

## What does the AI need?
A graphics card with 8 GB or a laptop with 16 GB of memory for small models. Without starting a model nothing of it runs.

## Does slynx go online?
Never by itself. See [Security](Security).

## Are there tabs in the terminal?
No. tmux has them, a [tiling template](slynx-wm) gives every program tabs.

## What does it cost?
Nothing. slynx is free software, GPL-3.0-or-later.

## Where are bugs reported?
On [GitHub](https://github.com/overcatbe/slynx/issues) or in the LinuxQuestions thread. The log helps:
\~/.local/state/slynx/session.log.
