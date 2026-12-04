<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynx-mount: network places as folders

Type an address in millerSX's address field and slynx-mount makes it a folder that every program
can open, as if it were on your disk:

- `sftp://user@host/path`: through sshfs, so your ssh keys, agent and `~/.ssh/config` work as they
  are. No root needed. A new server's fingerprint is shown to you, never accepted silently.
- `smb://server/share`: Windows and NAS shares, mounted through slynx's root helper (polkit asks).
- `rsh://user@host/path`: the same as sftp, unencrypted, for machines in your own network.

A password can be kept in the keyring, never in a file and never on a command line; one that
turned out wrong is forgotten again.

All programs: [Programs](Programs)
