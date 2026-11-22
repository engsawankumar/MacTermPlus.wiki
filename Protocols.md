## Session types

In the session editor pick the **Protocol**:
• **SSH**: terminal + file browser over one secure connection.
• **SFTP**: files only, over SSH (no terminal).
• **FTP**: classic FTP. Not encrypted, so passwords travel in clear text. Use it only on trusted networks.
• **FTPS**: FTP over TLS (encrypted). Port 21 uses explicit TLS; port 990 uses implicit TLS.

## Self-signed certificates

If an FTPS server uses a self-signed certificate, tick **Accept invalid / self-signed certificates** in the session. Only do this for servers you trust.

## Anonymous FTP

Leave the username empty to log in anonymously.

## What works over FTP

Browsing, upload/download (including whole folders), drag & drop, rename, new folder, delete, Open With and edit-and-save-back all work over FTP and FTPS, just as with SFTP. Terminal, tunnels and the server info bar need SSH.
