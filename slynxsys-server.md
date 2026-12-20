<!-- made by tools/handbook from handbook/slynxsys-server.txt in the slynx repository: change it there -->

# slynxsys, Tools & Server: tools, web servers, WireGuard, remote machines

## Tools

Own services & scripts with start, stop, log. New tool… creates one, Edit changes it. Categories are tabs.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Start, Stop** | shell commands; Try runs them. Without Stop slynx keeps the process running itself |  |
| **Folder** | where the commands run | home |
| **Address** | opened by Open, also used to see if it runs | none |
| **Stop first** | tools stopped before this one starts | none |
| **Action 1 to 5** | commands with a button, run in a terminal | none |


## Web

*Server, Web* shows Apache, nginx & wwwdev, if installed: state, version, sites,
configuration files. Start, Stop, Reload, Restart, On at boot need the root password. wwwdev runs local
copies of PHP sites without root.

## WireGuard

*Server, WireGuard* switches tunnels Up & Down, Details shows wg show. Find tunnels reads
the names from /etc/wireguard, which only root can read. Create new generates the keys, writes the
configuration, shows the public key for the other side.

## Remote machines

*Server, Remote machines* lists the hosts in \~/.ssh/config, whether they answer a ping, with
a button for SSH in a terminal. Some servers don't answer pings, SSH can still work. Create new adds a host.

## Files

| File |  |
| --- | --- |
| `~/.config/slynx/tools/` | the tools, one .txt each |
| `~/.cache/slynx/tools/` | their logs |
| `~/.config/slynx/wireguard` | names of the tunnels |
| `~/.ssh/config` | the hosts |
