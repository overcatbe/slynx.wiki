<!-- made by tools/handbook from handbook/slynx-keyring.txt in the slynx repository: change it there -->

# slynx-keyring: passwords of programs

Background service that stores passwords & keys of other programs, such as Chromium or Signal, encrypted.
It implements the Secret Service of freedesktop.org. The user's own passwords belong in
[slynxvault](slynxvault).

slynx-keyring also shows the dialog for the root password (polkit agent) & gives NetworkManager the
passwords for Wi-Fi or VPN. The polkit agent runs even when the keyring is off.

## Activate

Off until it is activated. Activate slynx keyring asks for the login password. If gnome-keyring is in use,
the button is Move to the slynx keyring…: its content is copied, its files stay.

The keyring opens with the login password. For this a PAM module is set up, which needs the root password
once. Without it, slynx-keyring asks for the password once per login; Open at login sets it up later.
Changing the login password with passwd updates the keyring.

On Slackware, Arch, Debian & their relatives the button does this. On Fedora authselect would undo it: create a profile with
authselect create-profile slynx -b local, add the lines below to system-auth & password-auth in
/etc/authselect/custom/slynx, then run authselect select custom/slynx. The path depends on the prefix slynx was built with.

| Command |  |
| --- | --- |
| `-auth optional /usr/local/lib64/security/pam_slynx_keyring.so` | right before auth … pam_unix.so |
| `-password optional /usr/local/lib64/security/pam_slynx_keyring.so` | right before password … pam_unix.so |
| `-session optional /usr/local/lib64/security/pam_slynx_keyring.so` | at the end |


## Stored passwords

The list shows every entry: show, copy (45 seconds), delete. A deleted entry is lost for the program it
belongs to. Keys in binary form can't be copied.

Switch it off… keeps the content, locked. Delete it… removes everything at the next login.

## Security

AES-256-GCM, the key is derived from the login password with Argon2id (64 MiB). Names are encrypted too.
While open, every program of the user can read the content, as with every Secret Service.

## Commands

| Command |  |
| --- | --- |
| `slynx-keyring --list` | the entries, names only |
| `slynx-keyring --import` | copy the content of the running keyring |
| `slynx-keyring --enable, --disable` | switch on, off |


## Files

| File |  |
| --- | --- |
| `~/.local/share/slynx/keyring/` | the encrypted keyring |
| `~/.config/slynx/keyring` | on or off |
