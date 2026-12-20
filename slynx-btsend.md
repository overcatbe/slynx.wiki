<!-- made by tools/handbook from handbook/slynx-btsend.txt in the slynx repository: change it there -->

# slynx-btsend: files over Bluetooth

Sends files to a paired device through OBEX Object Push. Requires obexd, part of BlueZ.

## Start

- millerSX: right click on the files, Send to a device…
- slynxbar: Bluetooth, Send a file …

| Command |  |
| --- | --- |
| slynx-btsend \[file …\] | up to 64 files; without a file, Choose… opens millerSX |


## Sending

Only paired devices are listed, connected ones first. Pairing is done under
*Bluetooth*. The device has to accept the transfer. Cancel stops it.
When everything is sent, the window closes with a notification. After an error it stays open with the
reason.

If obexd is blocked under Startup, On demand… opens that page: allow org.bluez.obex there.
