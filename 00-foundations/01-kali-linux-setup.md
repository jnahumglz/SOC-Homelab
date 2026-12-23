# Installing Kali Linux on a laptop

**Date:** December 22, 2026
**Machine:** HP EliteBook 845 G8 (16 GB RAM, 1 TB storage)
**Result:** Kali Linux is installed, online, and ready to be the attack machine in my home lab.

## Goal

My lab needs a machine that can safely play the attacker, so I can later practice detecting what it does. Kali is a Linux distribution that comes with security testing tools. This was my first time installing Linux.

## What I did

1. Wrote the Kali installer to a USB stick with Rufus on a Windows PC.
2. Turned off Secure Boot so the laptop would start from the stick.
3. Ran the graphical installer and connected to my home guest Wi-Fi.
4. Reset the login password, because I hadn't saved it.
5. Ran a few basic commands to check the system and its network connection.
6. Updated the system and restarted.

## Problems and fixes

### Secure Boot blocked the USB stick

**What I saw:** `Selected boot image did not authenticate.`

**Cause:** Secure Boot only starts software signed with a key the laptop trusts. The Kali installer isn't signed with one.

**Fix:** I turned off Secure Boot in the BIOS settings (F10 at startup on this HP).

**Trade-off:** Secure Boot helps stop malware from loading before the operating system. Turning it off is acceptable on a lab machine, but I wouldn't do it on a work laptop.

### I was locked out of my new install

**Cause:** I generated a password during setup and didn't save it.

**Fix:** I reset it from the boot menu, without reinstalling:

1. At the GRUB boot menu, highlight Kali and press `e` to edit the entry.
2. On the line starting with `linux`, change `ro` to `rw` and add `init=/bin/bash` at the end. This starts a root shell instead of the normal login, with the disk writable.
3. Press Ctrl+X to boot, then run:

   ```bash
   passwd <username>
   sync
   reboot -f
   ```

   `passwd` sets the new password, `sync` saves it to disk, and `reboot -f` restarts the laptop. The boot menu edit only lasts for that one start.

**Security lesson:** I got in without knowing the old password, and so could anyone else with physical access to a computer like this. Full-disk encryption is the main defense, because the disk can't be read without its passphrase. I also learned to save a password before I use it.

### The laptop went to sleep during the update

**Fix:** I blocked sleep:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Running the same command with `unmask` turns sleep back on.

## Checking that it works

![Terminal output of whoami, hostname, ip a, uname and ping, with the hardware addresses blacked out](images/kali-first-commands.jpg)

| Command | What it tells me | My result |
|---|---|---|
| `whoami` | Which user I'm logged in as | `nahum` |
| `hostname` | The computer's name | `Kali-Attack` |
| `ip a` | Network connections and addresses | `wlan0` is up with `192.168.2.4/24` |
| `uname -a` | Linux kernel version | `7.1.5+kali-amd64` |
| `ping -c 4 kali.org` | Whether I can reach the internet | 4 sent, 4 received, 0% loss |

What I learned from the output:

- **`lo` (127.0.0.1)** is the laptop talking to itself. **`wlan0`** is the Wi-Fi card.
- **`192.168.2.4`** is a private address, used only inside my local network. The `/24` means the first three numbers identify the network, so devices from 192.168.2.1 to 192.168.2.254 are on it.
- **`dynamic`** means the router assigned the address automatically, using DHCP. It can change, so an IP address alone doesn't always identify a device.
- **The ping** used a name instead of an IP address, so it also showed that DNS (name lookup) works.

I blacked out two values in the photo. One is the Wi-Fi card's MAC address, its hardware ID. The other is the IPv6 address starting with `fe80`, because here it was built from the MAC address and would have revealed it.

## Why this matters for SOC work

- **IP and MAC addresses** help an analyst work out which device caused an alert.
- **`sudo`** runs a single command as root, the administrator account. Linux logs each use, so those logs can show someone trying to gain admin rights.
- **Physical access and boot settings** are part of security too, as the password reset showed me.
