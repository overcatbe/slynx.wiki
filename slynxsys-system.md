<!-- made by tools/handbook from handbook/slynxsys-system.txt in the slynx repository: change it there -->

# slynxsys, System: the machine

Keys are described under [slynx-wm](slynx-wm), Power under [slynx-power](slynx-power).

## Input

Changes take effect at once, Apply keeps them. Up to four active layouts; own layouts start as a copy of an existing one.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Repeat after** | delay of a held key, in ms | the one X uses |
| **Repeat speed** | repeats per second | the one X uses |
| **Num Lock at login** | Default, On, Off | Default |
| **Caps Lock at login** | Default, On, Off | Default |
| **Speed** | mouse & touchpad, -100 to 100 | 0 |
| **On** | the touchpad | on |
| **Tap to click** | on, off | on |
| **Natural scrolling** | the content follows the fingers | off |


A password field says "Caps Lock" at its right end while Caps Lock is on.

## Keys

Every action can have several keys, separated by commas, or none. Set… records a key. A key in use is reassigned only after a question. Your own takes up to 16 keys with commands.

## Sound

Output, input, volume, balance, every program playing or recording with its own volume. Used as sets the profile of a sound card: stereo, surround, HDMI, duplex, off. Works with PipeWire or PulseAudio. Changes take effect at once.

## Network

Connections: Wi-Fi, cable, VPN. Saved connections can be connected, edited, forgotten. Hidden network… connects to a network by name, Import OpenVPN reads an .ovpn file.

Bluetooth: search, pair, connect, forget devices.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Visible to others** | for 3 minutes | off |
| **Show on the bar** | on, off | on for new bars |
| **Off at login** | switches Bluetooth off at every login | off |


Network service sets the program that runs the network: NetworkManager or [slynx-net](slynx-net), the network manager of slynx (experimental). VPN settings, DNS & limitations are described there.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Run by** | NetworkManager, slynx-net | NetworkManager |
| **Also at boot** | start slynx-net at boot | off |


## Hardware, Sensors

Hardware lists system, processor, memory, graphics cards with the programs using their memory, disks. Sensors shows temperatures & fans with the limits of the chip.

## Printers

Lists CUPS printers with their state & default mark, sets the default printer, sends a test page, and cancels print jobs. Adding drivers or network printers opens CUPS in the browser (http://localhost:631).

## Disks

The content of a disk as a pie chart: by kind or, with Folders, by folder. A click opens a part, the middle goes back. The list shows sizes & the last access. Nothing is deleted here.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Warn when a disk is** | 80, 90, 95 % full, never | 90 % full |


## Frame rate limit

Switches slynxcap on, the Xorg module for Limit frame rate. It is experimental & has to be built for the installed Xorg server; the page shows how. The change takes effect at the next login.

## Monitor, Task manager

Monitor shows the last minute of CPU, memory, network, temperature, graphics cards, with all processes. The Task manager finds processes by name, command or PID.

- ■ End asks the process to stop, it can still save
- ⊘ Kill stops it at once, after a question
- × ends all processes of this program, in the Task manager

Processes of the system or of other users need the root password. 100 % CPU is one core.

## Startup

- At login: commands started with the session, in this order. A command that isn't ticked is kept, but not started. Autostart folders of other desktops are ignored
- On demand: which D-Bus services programs may start. Off by default; when on, new services are blocked until they are ticked
- Services at boot: start, stop, restart, switch on at boot. Supports Slackware's rc.d, SysV, OpenRC, runit, s6, the BSDs, systemd

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/input` | keyboard, mouse, touchpad |
| `~/.config/slynx/keys` | changed keys |
| `~/.config/slynx/autostart` | commands at login |
| `/etc/X11/xorg.conf.d/50-slynxcap.conf` | the frame rate limit |
