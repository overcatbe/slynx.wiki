<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxvault: your passwords

Your own logins (websites, servers, mail) in one file that only your master password opens:
Argon2id and AES-256-GCM, the names sealed too, so without the password the file says nothing,
not even which accounts there are. It's a page of slynxsys: Programs →
slynxvault (the menu's slynxvault opens it there). The first
time it makes the vault: a master password of at least 12 characters, typed twice (Generate offers
one; write it down: nobody can get it back, slynx neither).

Open, it shows every password in a list, found as you type. Each row's icons: show (a window by
the row; the password under dots until you switch Hide off), copy the password (gone from the
clipboard again after 45 seconds), copy the user, edit, delete. New… makes one with a strong
password ready. Import… brings passwords in, right on the page: from pass (~/.password-store; GnuPG
asks for its passphrase once, the store stays as it is), from the keyring (a copy; programs keep
theirs, and their binary keys stay out), from Chromium, from a CSV export (Chromium, Firefox,
Bitwarden) or from a slynxvault export; you tick what comes in, what the vault has already isn't
ticked. In the Settings fold: when it locks itself (5 minutes without use as it comes; it also
locks when you leave the page), how long a copied password stays, Export… (every password into a
file under its own password: Import reads it back, here or on another machine) and Change master
password…. Programs' own secrets (Chromium's key, Wi-Fi) stay in the keyring; the vault is yours.

All programs: [Programs](Programs)
