# Sleepy Vault

Locked backups of your computer, on your own drive and in the cloud you choose. For Windows, Linux and Mac, and as a preview
for Android phones and tablets.

![The dashboard of Sleepy Vault](pictures/dashboard.png)

- **Backs up your files by itself:** every day, week, month or year, in any mix. If the computer was off, it catches up.
- **Locked with your password:** nobody can read your backups without it. If you forget it, nobody can help you either, us
  included. Write it down and keep it somewhere safe.
- **Puts them where you want:** Proton Drive, your own server (SFTP), Google Drive, OneDrive, Dropbox, MEGA, or any other
  cloud that [rclone](https://rclone.org) knows. Or only on a drive of your own.
- **Gives them back:** a single file or everything, in a new folder or where it was. Pictures can be looked at first,
  straight out of the locked backup.
- **Tells you when there's a new version:** once a day, one notification. Nothing installs itself.
- **Keeps folders in sync** with the cloud, if you like.

Free to use. Made by The Sleepy Labs.

| | |
| --- | --- |
| ![Connecting your own server: the app shows who it is before you log in](pictures/your-own-server.png) | ![The schedule: backups happen by themselves](pictures/schedule.png) |
| ![The clouds you can add](pictures/clouds.png) | ![Dark mode](pictures/dark.png) |

## Download

Click the file for your computer. These links always give the newest version; what's new is on the
[release page](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest).

| Your computer | Take this file | What to do |
| --- | --- | --- |
| **Windows 10 or 11** | [`Sleepy-Vault-Windows-Setup.exe`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Windows-Setup.exe) | Open it. [Steps](#windows) |
| **Mac with an Apple chip** (M1 or newer) | [`Sleepy-Vault-Mac.dmg`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Mac.dmg) | Open it, drag the app to Applications. [Steps](#mac) |
| **Mac with an Intel chip** | [`Sleepy-Vault-Mac.dmg`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Mac.dmg) (the same file) | The same. [Steps](#mac) |
| **Linux**, most systems, nothing to install | [`Sleepy-Vault-Linux.AppImage`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Linux.AppImage) | Allow it to run, open it. [Steps](#linux-the-appimage) |
| **Ubuntu, Debian 12, Mint, Pop!_OS** | [`Sleepy-Vault-Linux.deb`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Linux.deb) | Install it. [Steps](#linux-install-it) |
| **Fedora, Nobara, openSUSE Tumbleweed** | [`Sleepy-Vault-Linux.rpm`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Linux.rpm) | Install it. [Steps](#linux-install-it) |
| **Android 8 or newer** (phones and tablets), preview | [`Sleepy-Vault-Android.apk`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Android.apk) | Open it on the phone. [Steps](#android-preview) |

Two more, for those who want them: [`Sleepy-Vault-Windows-Portable.exe`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Windows-Portable.exe) is the Windows app without an installer, and
[`Sleepy-Vault-Linux.tar.gz`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Linux.tar.gz) installs on Linux without admin rights (unpack it, run `./install.sh`).

A Mac needs macOS 11 or newer. Linux needs a 64-bit Intel or AMD processor and a system from 2022 or later (glibc 2.35).
Android needs version 8 or newer.

**Your computer will warn you.** Microsoft and Apple show a warning for every app whose maker hasn't bought a certificate
from or through them, and we haven't. The steps below say what you'll see. Only go on if you got the file from this page;
you can also [check the file](#is-it-the-real-file) first.

## Windows

1. Download `Sleepy-Vault-Windows-Setup.exe` and open it. If your browser says the file isn't often downloaded, choose to keep it.
2. Windows may say **"Windows protected your PC"** (SmartScreen). Click **More info**: it shows an unknown publisher. Then click
   **Run anyway**.
3. Follow the installer. It installs only for you and doesn't ask for admin rights.
4. Sleepy Vault opens and helps you set everything up. Later you find it in the Start menu.

If Windows blocks it without a "Run anyway" button, **Smart App Control** is on. It can't make an exception for one app, only be
switched off for all of them
([Microsoft explains it](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)).
We don't recommend that just for Sleepy Vault.

**Without an installer:** put `Sleepy-Vault-Windows-Portable.exe` in a folder where it can stay, then open it there.
The schedule starts exactly that file. If you move it, open it once from its new place, and the schedule follows.

## Mac

1. Download `Sleepy-Vault-Mac.dmg`, open it, and drag Sleepy Vault to **Applications**.
2. Open it from Applications (not from the disk image). macOS says it can't check the app. Click **Done**, not "Move to Trash".
3. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the message about Sleepy Vault.
   The button is there for about an hour after you tried to open the app.
4. Confirm with **Open Anyway** or **Open**, and your Mac's password. From then on it opens normally.
5. To back up your whole home folder, switch on Sleepy Vault in **System Settings > Privacy & Security > Full Disk Access** and
   open it again. Without that, macOS hides some folders (Mail, Messages and others) from every app.

Apple explains steps 2 to 4 [here](https://support.apple.com/en-au/102445).

## Linux: the AppImage

One file that runs on most systems, without installing.

1. Download `Sleepy-Vault-Linux.AppImage` and put it in a folder where it can stay.
2. Right-click it > **Properties** > **Permissions**, and allow it to run as a program. (In a terminal: `chmod +x` and the file's name.)
3. Double-click it.

The schedule starts exactly that file. If you move it, open it once from its new place, and the schedule follows.

If it says something about **FUSE**, install the package `fuse3`, or start it from a terminal with
`./Sleepy-Vault-Linux.AppImage --appimage-extract-and-run`.

## Linux: install it

Open a terminal in the folder with the download:

```
sudo apt install ./Sleepy-Vault-Linux.deb # Ubuntu, Debian, Mint, Pop!_OS
sudo dnf install ./Sleepy-Vault-Linux.rpm # Fedora, Nobara
sudo zypper install --allow-unsigned-rpm ./Sleepy-Vault-Linux.rpm # openSUSE
```

Sleepy Vault is then in your app menu. The packages aren't signed, so your software centre may warn about that.

## Android (preview)

One file for all phones and tablets with **Android 8 or newer**: [`Sleepy-Vault-Android.apk`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/Sleepy-Vault-Android.apk).

**Preview: not tested on real phones yet.** It has only been tried on test phones (Android's emulator on a computer), on
Android 8 and Android 16. Those test phones use a computer's chip; on the ARM chip real phones use, only the backup
engine and the cloud tool were checked, not the whole app. Real cloud accounts are untested too (only a test server of our own). Small phones (about 3 GB of
memory or less) may need several tries: Android can end the app in the middle of a big backup to free memory, and Sleepy Vault
then tries again by itself. Try a small backup and a restore first, and tell us how it went.

1. Open this page on your phone and tap the file. If the browser warns about this kind of file, choose **Download anyway**.
2. Open the downloaded file. Android first asks whether your browser may install apps ("install unknown apps"): tap **Settings**,
   switch on **Allow from this source**, go back and tap **Install**.
3. **Google Play Protect** may warn you, because the app isn't from the Play Store. Tap **More details**, then **Install anyway**
   (on some phones: **Install without scanning**).
4. Open Sleepy Vault, let it see your files (**Allow access to manage all files**) and pick a password. Write it down: nobody
   can open your backups without it, us included.

Backups made on the phone open on a computer with Sleepy Vault, and the other way round, with the same password.

**Is it really ours?** Every Sleepy Vault for Android is signed with the same certificate. Its SHA-256 fingerprint is:

```
BF:AE:D2:45:25:9B:52:6B:A4:FD:E2:88:CE:C8:3D:0C:26:3C:25:EA:13:81:E1:05:3F:34:A2:B5:83:AE:16:58
```

With Android's build tools on a computer, `apksigner verify --print-certs Sleepy-Vault-Android.apk` shows it. If it ever shows a
different one, don't install that file.

**Update:** download the new file and install it over the old one. Your settings and backups stay.
**Uninstall:** Settings > Apps > Sleepy Vault > Uninstall. Backups you saved on the phone's storage or in a cloud stay.

## Is it the real file?

Every release has a file [`SHA256SUMS.txt`](https://github.com/TheSleepyLabs/sleepy-vault-downloads/releases/latest/download/SHA256SUMS.txt) with a fingerprint of each download. Work out the fingerprint of your file and
compare the two:

| | Type this in the folder with the download |
| --- | --- |
| Windows (PowerShell) | `Get-FileHash .\Sleepy-Vault-Windows-Setup.exe` |
| Mac (Terminal) | `shasum -a 256 Sleepy-Vault-Mac.dmg` |
| Linux (terminal) | `sha256sum -c SHA256SUMS.txt --ignore-missing` (compares by itself and says OK) |
| Android | Check the file on a computer, the same way, or check its certificate ([see above](#android-preview)) |

If they're different, delete the file and download it again.

## Update

Sleepy Vault tells you when a new version is out (from 1.1.1 on; switch it off in Settings). Download the new version and do
the same as the first time. Your settings, password and backups stay.

- **AppImage and the Windows .exe without installer:** put the new file in the place of the old one, with the **same
  name** (browsers like to add "(1)" to it), and open it once.
- **Mac:** choose **Replace** when you drag it to Applications. You may have to switch Full Disk Access off and on again.
- **Android:** open the new `Sleepy-Vault-Android.apk` and tap **Update**.
- **Several computers sharing one settings file:** update all of them. An older version drops the newer choices when it saves.

## Uninstall

Your backups, settings and password key always stay. Delete them yourself if you don't want them any more.

- **Windows:** Settings > Apps > Sleepy Vault > Uninstall.
- **Mac:** first open Sleepy Vault and switch the background timer off (page **Schedule**), then move the app to the Trash.
- **AppImage, or the Windows .exe without installer:** switch the background timer off the same way, then delete the file.
- **Linux package:** `sudo apt remove sleepy-vault`, `sudo dnf remove sleepy-vault` or `sudo zypper remove sleepy-vault`.
- **Linux .tar.gz:** run `./uninstall.sh` from the unpacked folder.

## Privacy

Nothing passes through us. The app sends your backups straight to the places you choose, and has no account, ads or tracking.
To reach a cloud it uses rclone. If your computer doesn't have that, the app fetches it from rclone's own page on GitHub when you
connect a cloud.
To see whether a new version is out, the app asks GitHub once a day for this page's newest release; nothing about you or your
files is sent. Switch it off in Settings.

## Good to know

- **Google Drive, OneDrive, Dropbox and MEGA haven't been tested with real accounts yet**, only with stand-ins. Try a small backup and
  a restore first, and tell us how it went.
- **Google Drive** works with a sign-in that everybody who uses rclone shares. It's being phased out: rclone's makers expect it to work
  very badly from April 2027. From then on you need a free "client ID" of your own ([how to make one](https://rclone.org/drive/#making-your-own-client-id)).
  Fill it in under **Use your own Google app ID** when you connect Google Drive.
- Dropbox has 2 GB in its free plan: too little for most full backups.
- A backup in the same house doesn't help after a fire or theft. Keep one copy somewhere else.
- Try a restore now and then. A backup you've never opened is only a hope.
- Every backup has a `RESTORE.txt` that says how to open it without Sleepy Vault, with free tools.
- Your own server: [the guide](docs/your-own-server.md) goes through it step by step.

## Help

Write to **support@thesleepylabs.com**. Say which system you have, which version of Sleepy Vault, and what it said. Never send
your password.

## Licence

Free to use, at home and at work. You may share it unchanged and for free; you may not sell it or pass it off as your own. The
full text is in [LICENSE](LICENSE). Parts made by others keep their own licences:
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt), and for the Android app
[THIRD-PARTY-LICENSES-ANDROID.txt](THIRD-PARTY-LICENSES-ANDROID.txt).

Not affiliated with Proton AG, Google, Microsoft, Dropbox, MEGA, Apple or rclone.

Made by The Sleepy Labs.
