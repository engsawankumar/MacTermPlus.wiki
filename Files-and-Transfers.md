## File panel

Sidebar → **Files** shows the current tab's server files (SSH, SFTP or FTP). The toolbar's **Files** button opens it too. Double-click a folder to open it, or **..** to go back to the parent folder. Type a path in the path field and press Return to jump there.

## Two-pane Files view

Switch the tab to **Files** for a two-pane view: your Mac on the left, the server on the right. Select files and click → to upload or ← to download. Progress shows in **Transfers** at the bottom.

## Drag & drop

Drag files or folders from Finder onto the server pane to upload them. Folders are copied with everything inside.

## Edit remote files

Double-click a remote file to open it in your default Mac app (TextEdit or any code editor). Each time you save, MacTerm+ uploads the change automatically while the tab stays open.

## Open With

Right-click any file → **Open With** to choose the app: the default app is listed first, then other apps for that file type, installed code editors and **Other…**. For server files, MacTerm+ downloads a copy, opens it in that app, and uploads every save back.

## File toolbar

Above every file list: **Up**, **Home**, **Refresh**, **Download**, **Upload**, **New Folder**, **New File**, **Rename**, **Delete**, **Info**, **Permissions**, **Edit**, **Show hidden files**, **Filter** (type to narrow the list) and **Copy path**. The clock button next to the path lists recently visited folders.

## Permissions (chmod)

Select files or folders → **Permissions** (toolbar or right-click). Tick Read/Write/Execute for Owner, Group and Others, or type the octal value (e.g. 755), or pick a **preset** (644 files, 755 folders/scripts, 600 private keys…). For folders, **Apply to everything inside** changes the whole tree. Works over SFTP, FTP (via SITE CHMOD, if the server allows it) and on this Mac.

## Compress and extract (zip, unzip, tar, untar)

Right-click files or folders → **Compress** and pick **.zip**, **.tar.gz** or **.tar**: one item is named after it (site → site.zip), several become Archive.zip. Right-click an archive (.zip, .tar, .tar.gz/.tgz, .tar.bz2, .tar.xz, or a single .gz file) → **Extract Here** or **Extract to “name/”**. On SSH and SFTP tabs it runs on the server with zip, unzip, tar and gzip, so nothing is downloaded, and it works in root mode too. It also works on this Mac. Extracting never overwrites files that already exist. If the server is missing a tool, MacTerm+ says which one to install. Not available on FTP (FTP can't run commands).

## Permission denied? Browse as root

If the server says **Permission denied**, the user you logged in as can't open or change that folder. If you have **sudo** rights, click **Open as root (sudo)…** in the message, or turn on **Browse as root (sudo)** at the bottom of the Files panel. A red **ROOT** badge shows while it's on. MacTerm+ asks for your sudo password if needed (usually your login password), keeps it only in memory for that tab, and sends it over the encrypted connection, never on the command line. Turn the switch off to go back to your normal user. Be careful: as root you can change system files.

## File info

**Info** shows the full path, size, modified date, permissions (with the octal value), owner and group.

## Other actions

Right-click files for **Rename, Download, Compress, Extract, Copy Path, Delete**. The eye button shows hidden (dot) files. Server deletes ask first; you can change this in **Settings → Files**.

## File types

**Settings → Files → Open file types with**: choose the app for an extension (for example `.xml` → your code editor, `.log` → Console). Double-clicking a file then always uses that app. You can also right-click a file → **Open With → Always Open .xml Files With…**.

See also: Settings → Files, and [[Server Info Bar|Server-Info-Bar]].
