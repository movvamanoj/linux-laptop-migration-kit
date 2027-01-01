# Linux laptop migration kit

Moves your work from an old Ubuntu laptop to a new one: files, apps, tools, settings, saved Wi-Fi networks,
printers and scheduled jobs. You start it on the old laptop and it works through to the end.
It deletes none of your files on either laptop, and it can be run again at any time.

Author: Movva Manoj Kumar <movvamanoj97@gmail.com>

![Diagram: the kit runs on the old laptop and copies files, tools, settings, Wi-Fi networks, printers and scheduled jobs over a network cable, Wi-Fi or both to the new laptop, which downloads its apps over Wi-Fi](images/how-it-works.svg)

## See it work

![Animation: preparing the new laptop, connecting the cable, installing the kit on the old laptop, one command that finds the new laptop, asks its questions and shows the copy in a live view with the time left, and the finished new laptop](images/demo.gif)

The same steps are written out under [Install](#install-old-laptop) and [Use](#use), ready to copy.

## Highlights

- **One command.** Choose cable, Wi-Fi or both; it finds the new laptop by itself.
- **Cable and Wi-Fi at the same time.** The new laptop joins your Wi-Fi by itself, without typing the password, and the files take both ways when that is faster.
- **A live view** with speed graph, file names and a countdown that is worked out from the real speed.
- **Fast.** Several connections at once, and text and code are packed on the way: in tests over a 1 Gbit/s connection, in memory on one computer, they arrived 1.6 to 3 times as fast. Photos and videos travel at the full speed of the cable, and faster when Wi-Fi or a second cable between the laptops can carry a share. The speed of both disks and of the cable is tested and shown before the start.
- **Thunderbolt or USB4.** When both laptops have it, the program offers to send the files over such a cable while the first connection stays as the safety line. Tested with simulated ports so far, not yet on two real laptops.
- **No file is deleted** on either laptop, and a stopped move continues where it was.
- **Files, apps, settings, Wi-Fi, printers, jobs** and, if you agree, the login password.

## What you need

- Two laptops with the **same Ubuntu version** and the **same username**
- A network cable between them, or the same Wi-Fi network, or both. A Thunderbolt or USB4 cable as well, if you have one and both laptops support it
- The passwords of both laptops. A laptop without a password works too: the program tells you what to do

## Install (old laptop)

Run these three lines once. They add the author's signed package source and install the program.

```bash
sudo wget -O /etc/apt/sources.list.d/linux-laptop-migration-kit.sources https://movvamanoj.github.io/linux-laptop-migration-kit/linux-laptop-migration-kit.sources
sudo apt update
sudo apt install linux-laptop-migration-kit
```

Ubuntu checks the author's signature by itself, and new versions arrive with your normal Ubuntu updates.
Works on Ubuntu 22.04 and newer.

Version 1.0.1 is an early release: it passed its full automated test, in which the Wi-Fi radio is simulated,
but has not yet been used for a move between two real laptops, over cable or over Wi-Fi. Keep the old laptop unchanged until you have checked the new one.

### Download the file instead

To install without adding the repository, get these files from the **Releases** page and keep them in one folder:
`linux-laptop-migration-kit_1.0.1_all.deb`, `SHA256SUMS`, `SHA256SUMS.asc` and `author-key.asc`.

```bash
gpg --import author-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

The second command must say `Good signature`, and the last one must say `OK`. A warning that the key is not
certified is normal: it means you have not marked the key as trusted yourself. Compare the fingerprint it shows with this one:

```
A8EC 4A34 296A 1503 93F8  5097 8164 61F4 9C3B 5606
```

If anything differs, do not install the file.

Then install it:

```bash
sudo apt install ./linux-laptop-migration-kit_1.0.1_all.deb
```

## Use

1. **New laptop:** run the line below, then log out of the desktop and leave the laptop on.
   ```bash
   sudo apt update && sudo apt install -y openssh-server
   ```
2. **Connect a network cable** between the two laptops (or choose the same Wi-Fi on both), and close your apps on the old one.
3. **Old laptop:** run one command.
   ```bash
   laptop-migrate
   ```

It sets up the cable, finds the new laptop and shows its name, lists what would move, and asks before it starts.
Then it runs to the end, with a live view of the speed, the files and the time left. If several computers answer, you choose the new laptop from a list.
To see what would move without changing anything, run `laptop-migrate --check`.

If you agree, the new laptop also gets the login password of the old one, so one password works on both.

If it stops for any reason, run the same command again. It continues where it stopped.
Keep the old laptop unchanged for at least a week after the move.

More help: `laptop-migrate --help` and `man laptop-migrate`. The full guide is installed at
`/usr/share/doc/linux-laptop-migration-kit/README.md`.

## Remove

```bash
sudo apt remove linux-laptop-migration-kit
sudo rm /etc/apt/sources.list.d/linux-laptop-migration-kit.sources
```

## Terms of use

Copyright (C) 2026 Movva Manoj Kumar. All rights reserved. Free to install, use and pass on unchanged.
Changing it, or removing the author's name, is not permitted without the author's written permission.
It comes without warranty. See `LICENSE`.
