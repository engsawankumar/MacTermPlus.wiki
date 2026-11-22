## Toolbar

The big buttons along the top: **Session** (new), **Sessions**, **Files**, **Terminal** (local shell), **View** (hide or show the sidebar), **Split**, **MultiExec**, **Tunneling**, **Commands** (Quick Commands), **Keychain**, **Macros**, **Tools**, **Sync**, **Settings**, **Help** and **Exit**. Settings → General → Icon style changes how the icons look.

## Sidebar

The vertical tabs on the left switch the sidebar between **Sessions**, **Files** (the server's files for the current tab), **Macros**, **Tools** and **Tunnels**. When you connect, the sidebar switches to Files automatically (you can turn this off per session).

## Quick connect

Type into the field at the top of the sidebar and press Return: `root@192.168.1.10`, `admin@host:2222`, `sftp://user@host`, `ftp://user@ftp.example.com` or `ftps://…`. If a saved session matches, its password or key is used.

## Home tab & tabs

The house button returns to the Home screen with your recent sessions. Tabs are numbered; SFTP/FTP tabs show a small protocol badge.

## Follow terminal folder

With **Follow terminal folder** ticked (bottom of the Files panel), the file browser moves along when you `cd` in the terminal (bash and zsh). MacTerm+ installs a tiny prompt hook in the shell session for this. Nothing is changed on the server permanently.

## Remote monitoring

The bar under SSH tabs shows CPU, memory, network, disk and more. Toggle it with **Remote monitoring** in the Files panel or in Settings → Status Bar.
