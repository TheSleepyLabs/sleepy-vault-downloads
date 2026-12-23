# Sleepy Vault 1.1.0

Locked backups of your computer, on your own drive and in the cloud you choose. Now with more places to keep them.

**New**

- **Your own server:** keep your backups on a NAS, a small Linux computer or rented storage (SFTP). The app shows you who the
  server says it is before you log in, and refuses to connect if another machine ever answers in its place.
- **OneDrive, Dropbox and MEGA** have their own buttons, next to Proton Drive and Google Drive.
- **Daily, weekly, monthly and yearly backups** each have their own switch, and you choose how many of each to keep.

**Which file?**

| Your computer | File |
| --- | --- |
| Windows 10 or 11 | `Sleepy-Vault-Windows-Setup.exe` |
| Mac, Apple chip or Intel (macOS 11 or newer) | `Sleepy-Vault-Mac.dmg` |
| Linux, just run it | `Sleepy-Vault-Linux.AppImage` |
| Ubuntu, Debian 12, Mint, Pop!_OS | `Sleepy-Vault-Linux.deb` |
| Fedora, Nobara, openSUSE Tumbleweed | `Sleepy-Vault-Linux.rpm` |
| Windows without an installer | `Sleepy-Vault-Windows-Portable.exe` |
| Linux without admin rights | `Sleepy-Vault-Linux.tar.gz` |
| Android 8 or newer, phones and tablets (preview) | `Sleepy-Vault-Android.apk` |

Windows and Mac warn about an unknown maker, because the app isn't signed with a bought certificate. The README says what you'll
see and what to click. `SHA256SUMS.txt` has the fingerprints of the files.

**New: Sleepy Vault for Android (preview)**

- The same locked backups on a phone or tablet: back up, check, restore, schedule, and the same clouds. Backups open on a
  computer and the other way round, with the same password.
- **Preview: not tested on real phones yet**, only on test phones (Android's emulator on a computer), Android 8 and 16.
  On the ARM chip real phones use, only the backup engine and the cloud tool were checked, not the whole app.
  Real cloud accounts are untested. Small phones (about 3 GB of memory or less) may need several tries for a big backup.
- Not from the Play Store, so Android asks you to allow installs from your browser, and Play Protect may warn. The README says
  what to tap.
- Signed with certificate SHA-256 `BF:AE:D2:45:25:9B:52:6B:A4:FD:E2:88:CE:C8:3D:0C:26:3C:25:EA:13:81:E1:05:3F:34:A2:B5:83:AE:16:58`. Every update will carry the same one.

**Good to know**

- Google Drive, OneDrive, Dropbox and MEGA haven't been tested with real accounts yet, only with stand-ins. Try a small backup and
  a restore first, and tell us how it went: support@thesleepylabs.com.
- **Google Drive** works with a sign-in that everybody who uses rclone shares. It's being phased out: rclone's makers expect it to work
  very badly from April 2027. From then on you need a free "client ID" of your own ([how to make one](https://rclone.org/drive/#making-your-own-client-id)).
  Fill it in under **Use your own Google app ID** when you connect Google Drive.
- MEGA and some servers can't tell the app whether a file arrived undamaged. The app then reads every upload back, which takes
  longer and uses more data.

Free to use. Made by The Sleepy Labs. Not affiliated with Proton AG, Google, Microsoft, Dropbox, MEGA, Apple or rclone.
