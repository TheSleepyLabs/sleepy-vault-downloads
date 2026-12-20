# Back up to your own server

Sleepy Vault can store your backups on a computer that belongs to you (or that you rent), instead of at a cloud
company. Your backups are locked with your password **before** they leave your computer, so the server only ever sees
locked files.

The app talks to the server over **SFTP**: a way to copy files through a locked connection. Almost every NAS, every Linux
computer and many storage companies can do it. You don't need to install anything of ours on the server.

**Contents:** [Is it for you?](#is-it-for-you) · [Way 1: a NAS](#way-1-a-nas-at-home) ·
[Way 2: a small Linux computer](#way-2-a-small-linux-computer-or-a-raspberry-pi) · [Way 3: rented storage](#way-3-rented-storage) ·
[Is this really your server?](#is-this-really-your-server) · [Connect in the app](#connect-in-the-app) ·
[Test a restore](#test-a-restore) · [Keep it safe](#keep-it-safe) · [What can go wrong](#what-can-go-wrong)

## Is it for you?

**A good idea when**

- you already have a NAS or a computer that's always on, with enough free space;
- you want your backups on a machine you control, without a monthly bill;
- you have a lot of data and a fast network at home.

**Not such a good idea when**

- nobody will look after it. A server needs updates, and somebody has to notice when its disk breaks;
- it would be your only backup **and** it stands in the same house as your computer. A fire, a flood or a burglar takes both.
  Add a second place in the app, such as Proton Drive, or put the server at a friend's or relative's house;
- the "server" is the same computer you're backing up. If its disk breaks, the backup is gone too.

**How much space?** Roughly the size of one backup times the number you keep, plus one more: the old one is only removed after the
new one is there. The **Schedule** page says how many you keep at most, and about how big they are together.

## Way 1: a NAS at home

You switch on SFTP in the NAS's settings, and make a user just for the backups. Menu names can differ a little between
versions.

### Synology (DSM 7)

1. **Control Panel > File Services > FTP**: tick **Enable SFTP service** and click **Apply**. The usual port is 22.
   ([Synology: SFTP](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_ftp_sftp?version=7))
2. **Control Panel > Shared Folder**: make a shared folder for the backups, for example `vault-backups`.
3. **Control Panel > User & Group**: make a new user, for example `vaultbackup`, with a long password. Don't add it to the
   administrators.
4. Edit that user. On the **Permissions** tab give it read/write for the new folder, and nothing for your other folders. On the
   **Applications** tab, **FTP** must be allowed.
   ([Synology: access files via FTP](https://kb.synology.com/en-global/DSM/tutorial/How_to_access_files_on_Synology_NAS_via_FTP))
5. In the app, the folder has to start with a slash and the name of the shared folder: `/vault-backups/Sleepy Vault`.
   (rclone, the part of the app that does the copying, notes that
   [Synology needs that slash](https://rclone.org/sftp/).)

### QNAP (QTS 5)

1. **Control Panel > Network & File Services > Telnet/SSH**: select **Allow SSH connection**, then **Enable SFTP**, and click
   **Apply**. ([QNAP: SSH connections](https://docs.qnap.com/operating-system/qts/5.2.x/en-us/configuring-ssh-connections-928DF42B.html))
2. **Edit Access Permission** on the same page chooses who may log in.

Know this first: QNAP's manual says that
[only administrator accounts can log in this way](https://docs.qnap.com/operating-system/qts/5.2.x/en-us/editing-ssh-access-permissions-9E9CFBD6.html).
So you can't make a small, separate user for the backups, and whoever gets that password has the whole NAS. Use a very long
password, and never make the NAS reachable from the internet for this.

### TrueNAS

1. **Credentials > Users**: make a user for the backups. It needs a home folder of its own on your storage, and shell access. To
   log in with a password, select **SSH password login enabled** for that user.
2. **System > Services**: click edit next to **SSH**. Select **Allow Password Authentication** if you use a password, and save.
   Then switch the service on, with **Start Automatically**.
   ([TrueNAS 25.10: SSH](https://www.truenas.com/docs/scale/25.10/scaletutorials/systemsettings/services/sshservicescale/))

The same page warns that SFTP on TrueNAS doesn't lock a user into its own folder: it can look around in the system. Don't use
the root account.

## Way 2: a small Linux computer or a Raspberry Pi

Any computer that stays on will do, with a disk that's big enough. Below we make a user that's only there to
store backups, and that can't run any commands.

Type these commands **on the server**, one block at a time. They ask for your own password (that's `sudo`). You can undo everything:
see [Undo](#undo).

### Step 1: switch on the SSH server

On Fedora:

```bash
sudo dnf install openssh-server
sudo systemctl enable --now sshd
```

If Fedora's firewall doesn't let SSH through yet:

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

On a Raspberry Pi with its desktop: **Preferences > Control Centre > Interfaces**, switch on **SSH**
([Raspberry Pi: remote access](https://www.raspberrypi.com/documentation/computers/remote-access.html)). For the rest, follow the
Debian commands.

### Step 2: a user and a folder only for backups

On Debian, Ubuntu or a Raspberry Pi:

```bash
sudo useradd --no-create-home --home-dir /srv/vaultbackup --shell /usr/sbin/nologin vaultbackup
sudo mkdir -p /srv/vaultbackup/backups
sudo chown root:root /srv/vaultbackup
sudo chmod 755 /srv/vaultbackup
sudo chown vaultbackup: /srv/vaultbackup/backups
sudo chmod 700 /srv/vaultbackup/backups
```

Why two folders? The user gets locked into `/srv/vaultbackup`. SSH only allows that when this folder, and every folder above it,
belongs to `root` and nobody else can write to it ([the manual, under ChrootDirectory](https://man.openbsd.org/sshd_config#ChrootDirectory)).
So the backups go into the folder `backups` inside it, which does belong to the user.

Backups on another disk? Use a folder on that disk instead of `/srv/vaultbackup`, everywhere on this page. The same rule counts for it.

On Fedora:

```bash
sudo useradd --create-home --shell /usr/sbin/nologin vaultbackup
sudo install -d -o vaultbackup -g vaultbackup -m 700 /home/vaultbackup/backups
```

Fedora has an extra guard, SELinux, which doesn't let a locked-in user save anything. So there the backups go into the user's own
home folder, without the lock. The user still can't run commands and can't change anything of yours, but it can see the names of
some files of the system.

Backups on another disk, on Fedora? Make a folder there that belongs to the user, such as `/mnt/big/vaultbackup`, use it in step 4
instead of `/home/vaultbackup/backups`, and tell SELinux that it's meant for this:

```text
sudo dnf install policycoreutils-python-utils
sudo install -d -o vaultbackup -g vaultbackup -m 700 /mnt/big/vaultbackup
sudo semanage fcontext -a -t user_home_t '/mnt/big/vaultbackup(/.*)?'
sudo restorecon -R /mnt/big/vaultbackup
```

### Step 3: how it logs in

**With a password** (easiest). Pick a long one that you use nowhere else:

```bash
sudo passwd vaultbackup
```

**With a key** (safer: nobody can guess it). A key is a pair of files. The secret one stays on your computer, the one ending in
`.pub` goes to the server. Make the pair on **the computer you back up**. This works on Linux, on a Mac and in Windows' PowerShell:

```text
ssh-keygen -t ed25519 -f sleepy-vault-key
```

It may ask for a passphrase: an extra password on the key file itself. You can type that in the app later.
You now have `sleepy-vault-key` (secret, never send it to anyone) and `sleepy-vault-key.pub`. Open the second one in a text editor:
it's one line. On **the server**, put that line between the quotes:

```bash
echo 'ssh-ed25519 AAAA...the rest of your line...' | sudo tee /etc/ssh/vaultbackup.keys
```

### Step 4: allow that user to store files, not to run commands

This makes one small settings file. Copy it as a whole. On Debian, Ubuntu or a Raspberry Pi:

```bash
sudo tee /etc/ssh/sshd_config.d/60-vaultbackup.conf <<'END'
Match User vaultbackup
    ChrootDirectory /srv/vaultbackup
    ForceCommand internal-sftp -d /backups
    AuthorizedKeysFile /etc/ssh/vaultbackup.keys
    PasswordAuthentication yes
    DisableForwarding yes
    PermitTTY no
END
```

On Fedora:

```bash
sudo tee /etc/ssh/sshd_config.d/60-vaultbackup.conf <<'END'
Match User vaultbackup
    ForceCommand internal-sftp -d /home/vaultbackup/backups
    AuthorizedKeysFile /etc/ssh/vaultbackup.keys
    PasswordAuthentication yes
    DisableForwarding yes
    PermitTTY no
END
```

If you use a key, change `PasswordAuthentication yes` to `no`. Then only the key opens the door.

Check the settings first. **No output means everything is fine.** If it complains, go to [Undo](#undo) and start step 4 again:

```bash
sudo sshd -t
```

Only then, let the server read them. On Fedora:

```bash
sudo systemctl try-reload-or-restart sshd
```

On Debian or Ubuntu:

```bash
sudo systemctl try-reload-or-restart ssh
```

Do you reach this server only over SSH yourself? Keep that window open, and check in a second one that you can still log in, before
you close the first.

### Step 5: find its address

```bash
hostname -I
```

The first number, such as `192.168.1.20`, is its address at home. Tell your router to always give it the same one (often called
"DHCP reservation" or "static lease"), or the app won't find it one day.

### Undo

This takes away the settings and the user. **Your backups stay** in `/srv/vaultbackup` (on Fedora in `/home/vaultbackup/backups`):

```bash
sudo rm -f /etc/ssh/sshd_config.d/60-vaultbackup.conf /etc/ssh/vaultbackup.keys
sudo sshd -t
sudo systemctl try-reload-or-restart sshd || sudo systemctl try-reload-or-restart ssh
sudo userdel vaultbackup
```

If the last line says that the user "is currently used", wait half a minute and type that line again.

## Way 3: rented storage

Some companies rent out storage that you reach over SFTP. The server then stands somewhere else, which is good against fire and
theft, and they look after the disks. You pay every month, and you depend on that company.

What to look for: "SFTP" or "SSH" in the description, and a page with the server's **fingerprints**, so that you can check them.
An example is [Hetzner Storage Box](https://docs.hetzner.com/storage/storage-box/general/) (we have nothing to do with them):

- SFTP is on [port 23](https://docs.hetzner.com/storage/storage-box/access/access-ssh-rsync-borg/), not 22. From home you need to switch
  on **SSH support** and **External Reachability**.
- It allows 10 connections at once. The app uses fewer.
- Its fingerprints are on the first page linked above.
- You can make a sub-account that only sees its own folder. Use that for the backups.

## Is this really your server?

The first time you connect, the app asks **"Is this your server?"** and shows the server's **fingerprint**. That's a short code that belongs to exactly one server, like
`SHA256:` with 43 letters, digits and signs behind it. Nothing has been sent to the server yet at that point: no name, no password.

Compare it with the real one. On your Linux server or Raspberry Pi, this shows its fingerprints:

```bash
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
```

You'll see a few lines, one for each kind of key (ED25519, ECDSA, RSA). The app says which kind it shows. **That line has to be exactly the same.**

- **Rented storage:** compare with the fingerprints on the company's website.
- **A NAS that doesn't show it anywhere:** connect for the first time at home, with both plugged into your own router. Then there's
  nobody in between who could pretend to be your NAS.

Say yes only when it matches. From then on the app remembers it, and refuses to connect if another machine ever answers in its place.

## Connect in the app

1. Open **Cloud**, go to **Add a cloud**, and choose **Your own server**.
2. **Address** and **Port:** the number or name of the server, such as `192.168.1.20`, and 22, unless you know it's another port.
3. **"Is this your server?"** Compare the fingerprint, as above.
4. **Login:** the user name (`vaultbackup` in this guide) and its password, or the key file. That's the one **without** `.pub`.
5. **Folder:** where the backups go. A name without a slash in front, such as `Sleepy Vault`, starts in the place where the user lands:
   with Way 2 that's the folder `backups` you made. With a slash in front it counts from the top; a Synology needs that.
6. Click **Connect**. The app logs in, saves a small test file there, reads it back and removes it again. Only when that works is the
   server connected.

After every upload the app checks whether the copy on the server is the same as the one on your computer. A server that only does SFTP, like
the one from Way 2, can't work out checksums itself. The app then reads the whole backup back to compare it. That's just as
sure, but it takes about twice as long and twice the traffic.

## Test a restore

A backup you've never restored is only a hope. Do this once now, and again a few times a year:

1. Make a backup, and wait until it has been uploaded.
2. Open **Restore**, pick one folder you know well, and restore it to a **new folder** (not "back where it was").
3. Open a few of the files. Do they look right?
4. The best test is on another computer: install Sleepy Vault there, connect to the same server with the same folder, use the same
   computer name in the settings, then download and restore. (Don't remember the name? `sleepy-vault list --cloud` in a terminal shows which
   computers have a folder there.) That's what you'd do after your computer is stolen. You need your **backup
   password** for it. Nobody can make you a new one, so write it down and keep it somewhere safe outside the house.

## Keep it safe

- **Updates.** Install them on the server too. Fedora: `sudo dnf upgrade`. Debian and Ubuntu: `sudo apt update && sudo apt upgrade`. A NAS: its own
  update page.
- **Use a key instead of a password** where you can (step 3).
- **Don't open port 22 to the whole internet** just like that. Machines all over the world try passwords on it, day and night. If the server is at
  home and so is your computer, you don't have to open anything in your router.
- **Backing up from outside the house?** Use a VPN: a private tunnel to your own network.
  [Tailscale](https://tailscale.com/docs/use-cases/personal-or-at-home-use/access-nas-media-file-servers) reaches your server without opening
  ports; [WireGuard](https://www.wireguard.com/) is one you set up yourself. In the app, use the address that the VPN gives to the server.
- **Keep one copy outside the house.** Add a second place in the app, or put the server with somebody you trust.
- **What the server's owner can do:** whoever runs the server can't read your backups without your password, but can delete them. And so
  can anybody who gets into your own computer, because the app has to be able to remove old backups. That's another reason for a second place.

## What can go wrong

**"This server's identity changed."**
Another machine answered, or your server got new keys. Did you just reinstall the server, or replace the NAS? Then that's why: compare the new
fingerprint ([how](#is-this-really-your-server)) and connect again. Did you change nothing? Then don't connect. Find out first what is
answering at that address. The app has not sent your backup there.

**The server can't be reached.**
Is it on? Is your computer on the same network, or the VPN switched on? Did the router give it a new address (step 5)? Backups are still made on your
computer in the meantime, and the upload is tried again later.

**The login is refused.**
Check the user name first, then the password. With a key: pick the file without `.pub`. After several wrong tries some servers stop answering for a while:
wait ten minutes. On your own Linux server, `sudo journalctl -u sshd -n 20` (Debian and Ubuntu: `-u ssh`) tells why.
"Bad ownership or modes for chroot directory" means that step 2 isn't right yet.
The app doesn't keep trying a login that was refused, because that can get you locked out. By itself it tries again only every 6 hours. When you've
fixed it, press **Back up now** and it tries at once.

**The login works, but saving is refused ("permission denied").**
The folder belongs to somebody else, or the user may only read it. On Fedora, check that you used the Fedora commands in steps 2 and 4.

**The disk is full.**
The upload stops, and backups that are already there stay. Keep fewer backups in the app's settings, or make room on the server. Delete backups
with the app, not by hand, so that it knows what's left.

**The backups are in the wrong folder.**
Look at the folder in the app. `Sleepy Vault` and `/Sleepy Vault` are two different places: the first starts where the user lands, the second
at the top. If you change the folder, the app uploads your backups again to the new place and leaves the old ones alone. Remove those
yourself once the new ones are there.

**The server's disk is broken.**
Your backups on your computer are still there. Repair the server, connect again, and the app uploads them once more. This is why one copy isn't enough.
