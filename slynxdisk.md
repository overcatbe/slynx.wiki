<!-- made by tools/handbook from handbook/slynxdisk.txt in the slynx repository: change it there -->

# slynxdisk: write an image to a USB stick

Writes an ISO or .img to a USB stick or SD card byte for byte, then reads it back & compares it.

## Start

- millerSX: right click on the image, Write to USB stick…

| Command |  |
| --- | --- |
| `slynxdisk image` | the image is filled in |


## Writing

Only USB sticks & SD cards are listed, never a disk with the system or swap on it. Everything on the stick is erased, after a question. Writing needs the root password.

Cancel stops it; the stick is half written then.
