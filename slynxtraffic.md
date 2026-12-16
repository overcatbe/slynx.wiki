<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxtraffic: who talks to where

Every outgoing connection, by program: which program connected, to which name and address. Root
sees everyone's; anyone else sees their own and the system's.

- **Live**: the newest connections first.
- **By program**: every program, how often, to how many places; choose one to see where.
- **Never**: places nobody on this machine may reach. **Never** on a connection adds it; a name
  like `*.example.com` covers everything below it. **Allow again** takes it off.

It needs slynx's watcher running (Start, with the root password; Stop ends it). The
watcher only writes down and lets everything through, except your Never list. It's off at boot
unless you switch it on: slynxsys → Security → Traffic, which shows
slynxtraffic inside the tab too.

All programs: [Programs](Programs)
