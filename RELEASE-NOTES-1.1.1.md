# Sleepy Vault 1.1.1

Look at your photos before you restore them, hear about new versions, and a friendlier first start. On computers and phones.

**New**

- **Look before you restore:** pictures in a backup (JPEG, PNG, GIF, WebP, BMP) get an eye button. Tap it and the picture opens
  straight out of the locked backup: arrows or a swipe for the next one, then "Restore this file" for just that one. The picture
  is unlocked in memory only and never written to the disk unlocked. On Android the list shows small pictures too, and the app
  keeps them out of the recent-apps screen.
- **Update alerts:** once a day the app asks GitHub whether a newer version is out. If there is, you get one notification and a
  banner with "What's new" and "Download". Nothing is downloaded or installed by itself. Switch it off in Settings (or
  `sleepy-vault update off` in a terminal).
- **A friendlier first start:** the setup shows what Sleepy Vault does with small pretend examples you can tap, before you choose
  anything. On Android, first-time setup is now a guided walk through files, password, cloud, schedule and notifications.
  People who already use the app don't see it again (it's under Settings if you want it).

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

**Updating**

- Your backups and settings stay as they are. Backups made by 1.1.1 open in 1.1.0 and the other way round.
- If several computers share one settings file, update all of them: after 1.1.1 has saved the settings, an older version would
  drop the new choices (each cloud's own number of backups to keep, and the update alert switch).
- Android: install over the old app. It's signed with the same certificate SHA-256
  `BF:AE:D2:45:25:9B:52:6B:A4:FD:E2:88:CE:C8:3D:0C:26:3C:25:EA:13:81:E1:05:3F:34:A2:B5:83:AE:16:58`.

**Also fixed**

- Each cloud can keep its own number of backups (for example 1 on this computer and 2 in the cloud), set in a terminal with
  `sleepy-vault destination keep`.

**Good to know**

- Sleepy Vault for Android is still a **preview**: tested on Android's test phones (Android 8 and 16) and its engine on the ARM
  chip real phones use, not yet on a real phone.
- Google Drive, OneDrive, Dropbox and MEGA haven't been tested with real accounts yet, only with stand-ins. Try a small backup and
  a restore first, and tell us how it went: support@thesleepylabs.com.
- **Google Drive** works with a sign-in that everybody who uses rclone shares. rclone's makers expect it to work very badly from
  April 2027. From then on fill in a free "client ID" of your own under **Use your own Google app ID**
  ([how to make one](https://rclone.org/drive/#making-your-own-client-id)).

Free to use. Made by The Sleepy Labs. Not affiliated with Proton AG, Google, Microsoft, Dropbox, MEGA, Apple or rclone.
