## What a tunnel does

A tunnel opens a port on this Mac and forwards it through an SSH server to a host and port the server can reach. It's like `ssh -L`. Example: forward local port **5433** to **127.0.0.1:5432** through your database server, then point your database app at `localhost:5433`.

## Create one

Sidebar → **Tunnels** → **New Tunnel**: pick the SSH session, the local port, and the destination host and port. Press ▶ to start and ■ to stop. Tick **Start automatically** to open it when MacTerm+ starts.

## Requirements

The session must use a private key, or have its password saved in the Keychain, because tunnels run in the background without asking. If the local port is already used by another app, pick another one.
