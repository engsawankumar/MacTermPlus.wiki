## What MacTerm+ sends

- Passwords stay on your Mac: in the **macOS Keychain**, or in an optional **MacTerm+ encrypted vault** unlocked with one master password (Settings → Passwords).
- Updates and Welcome news are **download-only**: MacTerm+ never sends your sessions, server names or passwords anywhere.
- Server identities are remembered on first connect; if a server's key ever changes, MacTerm+ warns you and doesn't connect.
- Sync only writes to **your own** iCloud Drive or Google Drive folder. Passwords sync only if you turn it on, encrypted with a passphrase that never leaves your Macs.
- No accounts, no tracking. The app contacts GitHub only to check for updates and, if you leave it on, Welcome window news.

## Where passwords live

Choose in **Settings → Passwords**:
• **macOS Keychain** (default): all passwords are kept in **one** Keychain item. After each MacTerm+ update, macOS asks **once** whether the new version may use it; choose **Always Allow**. (Apps without an Apple-issued developer Team ID are re-approved by macOS after every update.)
• **MacTerm+ encrypted vault**: passwords are kept in an encrypted file (AES-256) that only MacTerm+ reads. You type a **master password** once each time MacTerm+ opens, and there are no Keychain prompts. Switching moves your saved passwords across automatically.
If you forget the master password, the vault's passwords can't be recovered; **Forgot Master Password** erases them so you can start again (your sessions stay).

## Privacy

MacTerm+ only downloads from GitHub: the update check and, if enabled, Welcome-window news (Settings → General → Privacy). It never sends your sessions, server names, user names or passwords anywhere.

## Passwords app = iCloud Keychain

To get your servers into iCloud Keychain: **Settings → Keychain → Export for Passwords App…**, then in the **Passwords** app choose **File → Import Passwords…** and pick the file. Your servers (with passwords) then sync to all your Apple devices. Delete the exported CSV afterwards; it contains passwords in plain text.

## Import from iCloud Keychain

On another Mac: in **Passwords**, **File → Export All Passwords…**; then in MacTerm+ **Import → Import from a File → Passwords app**. Only entries whose website starts with `ssh://`, `sftp://`, `ftp://` or `ftps://` become sessions, and their passwords go straight into the Keychain.

## Servers saved by other apps

Import also lists SSH/SFTP/FTP logins that Finder and other apps saved in your keychain (including iCloud Keychain items). With **Copy their passwords** ticked, macOS asks you to allow each one.

## Direct iCloud Keychain storage

Apple only lets apps signed with a paid **Apple Developer ID** (with the Keychain Sharing capability) save items into iCloud Keychain themselves. Builds made with `build-app.sh` are signed for your Mac only, so this option is shown as unavailable. If you sign with a Developer ID (see the README), **Store session passwords in iCloud Keychain** and **Save Session List to iCloud Keychain** switch on automatically.
