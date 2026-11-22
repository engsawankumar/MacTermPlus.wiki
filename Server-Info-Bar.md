## What it shows

Under every SSH tab: host name, **OS with a distro badge** (Ubuntu, Debian, Raspberry Pi OS, Fedora, CentOS, RHEL, Rocky, Alma, Arch, Alpine, openSUSE, Mint, Kali, Proxmox and more), **CPU %** with a live graph, **memory**, **network** download/upload speed, **user** (red when root), **disk usage** of / (red above 90%), **total disk** and **free disk** (red below 10% free), **uptime** and **load average**.

## How it works

MacTerm+ runs one small read-only command over your existing connection every few seconds (it reads `/proc` on Linux). Nothing is installed on the server.

## Customize

**Settings → Status Bar** lets you turn the bar off, choose which items appear, and set the refresh interval (2–30 s).

## Non-Linux servers

On macOS, BSD or routers, fewer items are available. Items that can't be read are hidden automatically.
