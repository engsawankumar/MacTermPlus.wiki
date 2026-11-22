## Import (automatic)

**File → Import Sessions…** (⇧⌘I) scans this Mac for saved sessions and lists what it finds, with the number of sessions in each: SSH/SFTP/FTP apps on the Mac, Windows apps running in compatibility bottles, server logins in the Keychain, and `~/.ssh/config`. Tick what you want, click **Continue**, review the sessions (ones you already have are unticked) and click **Import**. Passwords are never copied; you'll be asked once when connecting.

## Import from a file (Advanced)

If your sessions are somewhere else, for example a file copied from a Windows PC, click **Import from a File… (Advanced)**, pick the format (or Auto-detect) and choose the file or folder.

## Supported formats

• **Session bookmarks** (`.mxtsessions` or the matching `.ini`): SSH, SFTP and FTP entries; usernames stored as saved credentials are resolved (passwords are not).
• **Registry sessions** (`.reg` export, or a bottle's `user.reg`): saved SSH and SFTP sessions.
• **Session list** (`.ini`): SFTP, SCP, FTP and FTPS sites, with folders kept.
• **Site manager** (`sitemanager.xml`): SFTP, FTP and FTPS sites.
• **Router address book** (`Addresses.cdb`): imported as SSH sessions on port 22, best effort.
• **Spreadsheet (CSV)** with a header row such as `Label,Group,Hostname,Port,Username`.
• **Passwords app** export (CSV) and **MacTerm+** JSON exports.

## Apps with encrypted storage

Some apps keep their hosts in an encrypted vault that other apps can't read. MacTerm+ shows that the app was found; export your hosts from it as CSV or SSH config, then use **Import from a File**.

## OpenSSH config

Choose **OpenSSH config → Use ~/.ssh/config**. Each `Host` entry becomes a session; `IdentityFile` sets key login.

## Export

**File → Export Sessions…** (⇧⌘E) saves **MacTerm+ JSON** (complete, for backup or moving to another Mac), an **OpenSSH config**, or **CSV**. Passwords are never exported.
