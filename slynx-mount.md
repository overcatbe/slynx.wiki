<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynx-mount: network places as folders

Type `sftp://user@host/path` in millerSX's address field: slynx-mount makes it a folder that
every program can open, as if it were on your disk. Underneath it's sshfs, so your ssh keys, agent
and `~/.ssh/config` work as they are. A new server's fingerprint is shown to you, never accepted
silently; a password can be kept in the keyring, never in a file. Nothing needs root.

All programs: [Programs](Programs)
