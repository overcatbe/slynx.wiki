<!-- made by tools/handbook from handbook/security.txt in the slynx repository: change it there -->

# Security: what slynx does as root, at login, online

## Off by default

Firewall, traffic guard, slynx-net, D-Bus guard (On demand), frame rate limit & keyring are off until the user switches them on.

## Root

slynx runs as the user. What needs root goes through slynx-roothelper, started by polkit for one action from a fixed list, after the root password. Two daemons run as root while enabled: the traffic guard (slynx-guardd) & [slynx-net](slynx-net). Nothing in slynx is setuid. The actions are in /usr/share/polkit-1/actions/org.slynx.\*.policy, a copy in /etc/polkit-1/actions/ can change each one.

## Protection

- [Firewall](slynxsys-security): blocks incoming connections
- [slynxtraffic](slynxtraffic): shows outgoing connections, can block hosts
- [On demand](slynxsys-system): blocks new D-Bus services until they are allowed
- [slynxlock](slynxlock): the lock screen
- [slynx-keyring](slynx-keyring), [slynxvault](slynxvault): encrypted passwords
- [millerSX](millerSX): asks before it runs a program

## Online

No telemetry. Outgoing connections are made only by these functions:

- slynxmail: the mail servers, while it is open; pictures in mails only with HTML full
- AIcoveSX: web search through the user's SearXNG, pages opened in a chat
- Find models…, Download of the voice model: huggingface.co
- Fetch now for holidays: date.nager.at, only country & year
- More languages…: one file from GitHub
- Updates: the updater of the system
- AIchatSX: SSH to the machines under AI → Machines, while the window is open
- [slynx-net](slynx-net), while enabled: DHCP, saved Wi-Fi networks
- Music on slynxbar: MPD on this machine or at the given address, its password isn't encrypted

## Report a problem

On GitHub: [issues](https://github.com/overcatbe/slynx/issues).
