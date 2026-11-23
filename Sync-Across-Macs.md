## Encryption

Turn on **Encrypt everything** (in the setup assistant, or Settings → Sync → Passphrase & encryption) and the cloud drive only holds an unreadable file (`sync-encrypted.mtpsync`, AES-256 with a key made from your sync passphrase): no server names, addresses, usernames, notes or settings can be read there. Use the same passphrase on every Mac; it stays in each Mac's Keychain and is never uploaded. A Mac without the passphrase, or with a wrong one, can't read the file and says so. Turning encryption on or off on one Mac applies to all your Macs. Older MacTerm+ versions can't read the encrypted file; if one writes an unencrypted file into the folder, the next up-to-date Mac merges it, encrypts it, deletes the readable copy and tells you to update.

## Set up

Click **Sync** in the toolbar → **Set Up Sync…** (or Settings → Sync → Set Up Sync…). The assistant has three steps: **1. Where**: choose iCloud Drive or Google Drive (or another cloud folder). **2. What**: Sessions, Passwords, Settings, Macros & Quick Commands and Tunnels are all ticked; untick anything that should stay on this Mac only. Passwords need a sync passphrase, the same on every Mac. **3. Allow**: macOS asks whether MacTerm+ may use that drive; click Allow. MacTerm+ then syncs once and shows which Macs are connected. Run it on each Mac and pick the same drive. The first Mac shares its settings; Macs that join take the shared settings. You can change any choice later in Settings → Sync → What to sync.

## How it works

MacTerm+ keeps a small file (`MacTermPlus/sync.json`) in a cloud folder you choose. Each Mac reads it, merges it with its own sessions, macros and tunnels, and writes the result back. Changes from different Macs combine; for the same session the newest edit wins, and deletions sync too.

## iCloud Drive

Turn on iCloud Drive in System Settings → Apple Account → iCloud. Then in MacTerm+: **Settings → Sync** → iCloud Drive → **Use**. Do the same on your other Macs.

## Google Drive

Install **Google Drive for desktop** and sign in. Your Drive then appears in **Settings → Sync**; click **Use**. Dropbox, OneDrive and Box are detected the same way, or click **Choose Folder…** for any folder that your cloud app syncs.

## Passwords

Passwords are **not** synced unless you turn on **Also sync saved passwords** and set a **sync passphrase**. They are then encrypted with AES-256 using a key derived from your passphrase before they reach the cloud folder. Use the same passphrase on every Mac; it is kept in each Mac's Keychain and never uploaded.

## Devices

**Settings → Sync** lists every Mac that has synced, with when it last synced. The **Sync** toolbar button shows the status and has **Sync Now**. Sync also runs automatically a moment after every change, and checks for changes from other Macs every 30 seconds.
