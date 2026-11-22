## Keychain window

Click **Keychain** in the toolbar (or press **⌥⌘K**). One window holds **Keys**, **Identities**, **Known Hosts** and **Passwords**.

## SSH keys

**Keys** shows the SSH private keys in `~/.ssh` (and any you add from elsewhere), with type, passphrase status, SHA256 fingerprint and how many sessions use each one. **New Key** creates an ED25519 key with `ssh-keygen` (a passphrase is recommended), and can create an identity for it at the same time. Copy the public key into a server's `~/.ssh/authorized_keys` to log in with it. A key that other users on this Mac can read is shown in red, and **Fix** corrects it. MacTerm+ never copies, uploads or syncs private keys; it only remembers where they are.

## Identities

An **identity** is a reusable login: a username plus a password or a key. In a session, choose it under **Authentication → Login**. Change the identity's password once and every session that uses it gets the new one. **Save as a Reusable Identity** in a session turns its login into an identity. Deleting an identity doesn't break anything: each session that used it gets its own copy of the login. Identities sync with your sessions; their passwords sync only if you sync passwords, encrypted with your passphrase.

## Seeing saved passwords

**Seeing a saved password:** click the 👁 next to the password in a session, or open **Settings → Passwords → Saved passwords**. macOS asks for **Touch ID or your Mac password** first. After that, passwords can be shown for one minute; they hide again when the minute ends or when you switch to another app. **Copy** puts a password on the clipboard and clears it after a minute. Passwords are never written to logs and never synced in plain text.

## Known hosts

**Settings → Known Hosts** lists every server key MacTerm+ trusts, with its type (ED25519, RSA, ECDSA), its SHA256 fingerprint (the same one `ssh-keygen -l` shows) and the sessions that use it. **Import** adds the hosts from `~/.ssh/known_hosts` or another file (hashed lines can’t be read and are skipped); **Export** writes an OpenSSH known_hosts file. If a server was reinstalled and its key changed, MacTerm+ refuses to connect; remove the old key here and connect again.
