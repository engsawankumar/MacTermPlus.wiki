## Folders

Type a **Folder** name in the session editor to group sessions. Use slashes for sub-folders, e.g. `Clients/Acme`. Click a folder header to collapse it.

## OS icons

After you connect once, MacTerm+ remembers the server's operating system and shows its badge on the session in the sidebar (with a small dot in the session's color). Turn it off in Settings → General → Show the server's OS icon.

## Colors & themes

Give each session a **color** (editor, or right-click → **Color**): it tints the sidebar icon and the session's tab. Each session can also have its own **terminal theme** (editor → Terminal theme, or right-click → **Terminal Theme**), for example a red theme for production. Turn tab coloring off in Settings → General.

## Passwords & keys

Secrets are stored only in the **macOS Keychain**, never in MacTerm+'s files. Keys must be in OpenSSH format (Ed25519 or RSA). To create one: `ssh-keygen -t ed25519`. If the session has no saved password, you're asked when connecting.

## Context menu

Right-click a session to **Connect, Edit, Duplicate**, change its **Color**, **Copy SSH Command** (ready to paste into any terminal), **Forget Host Key**, or **Delete** it.

## Host key security

The first time you connect, the server's key is remembered. If it ever changes, MacTerm+ refuses to connect and warns you, because that can mean someone is intercepting the connection. If you know the server was reinstalled, right-click → **Forget Host Key** and connect again.
