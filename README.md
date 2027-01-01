# Linux laptop migration kit

Moves your work from an old Ubuntu laptop to a new one: files, apps, tools, settings, saved Wi-Fi networks,
printers and scheduled jobs. You start it on the old laptop and it works through to the end.
It never deletes anything on either laptop, and it can be run again at any time.

Author: Movva Manoj Kumar <movvamanoj97@gmail.com>

![Diagram: the kit runs on the old laptop and copies files, tools, settings, Wi-Fi networks, printers and scheduled jobs over a network cable to the new laptop, which downloads its apps over Wi-Fi](images/how-it-works.svg)

## See it work

![Animation: preparing the new laptop, connecting the cable, installing the kit on the old laptop, finding the new laptop, answering the questions, copying, and the finished new laptop](images/demo.gif)

The same steps are written out under [Install](#install-old-laptop) and [Use](#use), ready to copy.

## What you need

- Two laptops with the **same Ubuntu version** and the **same username**
- A network cable between them, or a shared network
- The passwords of both laptops

## Install (old laptop)

Run these three lines once. They add the author's signed package source and install the program.

```bash
sudo wget -P /etc/apt/sources.list.d https://movvamanoj.github.io/linux-laptop-migration-kit/linux-laptop-migration-kit.sources
sudo apt update
sudo apt install linux-laptop-migration-kit
```

Ubuntu checks the author's signature by itself, and new versions arrive with your normal Ubuntu updates.
Works on Ubuntu 22.04 and newer.

Version 1.1 is an early release: it passed its full automated test, but has not yet been used for a move
between two real laptops. Keep the old laptop unchanged until you have checked the new one.

### Download the file instead

To install without adding the repository, get these files from the **Releases** page and keep them in one folder:
`linux-laptop-migration-kit_1.1_all.deb`, `SHA256SUMS`, `SHA256SUMS.asc` and `author-key.asc`.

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
sudo apt install ./linux-laptop-migration-kit_1.1_all.deb
```

## Use

1. **New laptop:** run the line below, then log out of the desktop and leave the laptop on.
   ```bash
   sudo apt update && sudo apt install -y openssh-server rsync curl
   ```
2. **Old laptop:** connect the cable and find the new laptop's address.
   ```bash
   laptop-migrate --setup-cable
   ```
3. **Old laptop:** see what would move. This changes nothing. Use the address from step 2.
   ```bash
   laptop-migrate --ip 10.42.0.194 --check
   ```
4. **Old laptop:** close your apps and run the move.
   ```bash
   laptop-migrate --ip 10.42.0.194
   ```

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
