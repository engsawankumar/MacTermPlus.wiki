# Questions

## macOS asks for my Keychain password after an update

Choose **Always Allow**. Since 1.0.6 all passwords live in **one** Keychain item, so you're asked **once per
update** (not once per password), and not at all between updates. macOS re-confirms after each update because
MacTerm+ isn't signed with a paid Apple developer ID. For no macOS prompts at all, switch to the
**MacTerm+ encrypted vault** in Settings → Passwords (you type one master password when MacTerm+ opens).

## “keyExchangeNegotiationFailure” or “no encryption method in common”

Some older routers and devices only offer older SSH algorithms. Make sure
**Settings → Terminal → Connections → Allow older SSH algorithms** is on (it is by default) and update
to the latest MacTerm+.

## Can I use an SSH key instead of a password?

Yes. In the session, choose **Private key** and pick your key (Ed25519 or RSA, OpenSSH format).
**Tools → Generate Key** creates one, and **Install my public key** adds it to a server.

## Does it work on Intel Macs?

Not at the moment. MacTerm+ is built for Apple Silicon.

# Error messages and fixes

### “Authentication failed”

Check the username and password. For keys, make sure the file is an OpenSSH private key (it starts with `-----BEGIN OPENSSH PRIVATE KEY-----`) and that its public key is in the server's `~/.ssh/authorized_keys`.

### “Connection refused” / timeout

Check that the host and port are right, that SSH is running on the server (`sudo systemctl status ssh`), and that no firewall blocks the port.

### “Host key has changed”

If you reinstalled the server, right-click the session → **Forget Host Key**. If you didn't, don't connect: something may be intercepting your traffic.

### Unsupported key

Keys in the older `.ppk` format must first be converted to OpenSSH format (most key tools have an “Export OpenSSH key” option).

### Server info bar is empty

It needs a Linux server for most items. Also check **Settings → Status Bar** is turned on.

### Command-line self test

Run `MacTermPlus --selftest HOST PORT USER ~/.ssh/id_ed25519` from the app bundle's `Contents/MacOS` folder to test login, shell and file transfer without the UI.
