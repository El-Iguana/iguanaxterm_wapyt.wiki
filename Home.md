**IguanaXterm** is a self-hosted terminal and remote desktop manager: SSH and
Telnet terminals, **Windows remote desktops over RDP**, VNC, and SFTP and FTP
file browsing, all from one page. Run it as a **server** people open in a
browser, with nothing to install on their computers, or as a **local** app for
yourself: see [Installing](Installing).

![IguanaXterm: sessions in folders, and four tiled panes: SSH terminals on three servers and a file browser in a backups folder](https://raw.githubusercontent.com/El-Iguana/iguanaxterm_wapyt/main/docs/images/iguanaxterm.png)

Version 2 is a rewrite onto
[pytincture](https://github.com/pytincture/pytincture) and the
[wapyt](https://github.com/WAwesome-AI/wa_pytincture_widgetset) widgetset: the
interface is Python running in your browser (Pyodide), and the server is a
pytincture backend-for-frontend.

## Start here

| I want to… | Read |
|---|---|
| Install it, or update it | [Installing](Installing) |
| Save and organise my servers | [Connections](Connections) |
| Arrange connections in tabs or tiles | [Workspace](Workspace) |
| Use the terminal: search, copy and paste | [Terminal](Terminal) |
| Browse, upload and download files | [Files](Files) |
| Open a Windows desktop over RDP | [RDP desktops](Remote-Desktops#rdp-desktops) |
| Open a VNC desktop | [Remote Desktops](Remote-Desktops) |
| Learn the keys | [Keyboard Shortcuts](Keyboard-Shortcuts) |
| Run it for other people, back it up, reset a password | [Administration](Administration) |
| Know what it protects and how | [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Work on IguanaXterm itself | [Development](Development) |

## At a glance

- **RDP desktops** in a pane: the screen follows the pane, clipboard both ways,
  sound, a shared drive, printing to PDF, and SSH tunnels or a Remote Desktop
  Gateway to reach them. The password stays on the server and the certificate is
  pinned. [RDP desktops](Remote-Desktops#rdp-desktops)
- **Connections** per user: SSH, Telnet, SFTP, FTP(S), VNC and RDP, saved in
  folders with a filter, credentials encrypted at rest and never sent back to
  the browser.
- **Roles and site lists**: Admins, Power Users and Users. Share sites with
  people through site lists; they connect with stored logins they never see.
- **Panes**: every connection gets its own terminal *and* its own file
  browser. Connect to the same host twice and you get two independent shells.
- **Tabs or tiles**: one pane at a time, or a drag-and-resize grid; any tile
  can be maximized. The layout comes back when you do.
- **Terminal** search (Ctrl+F), Windows Terminal-style copy and paste, and
  automatic reconnect.
- **Files** over SFTP or FTP/FTPS: upload files or whole folders, download
  where you choose, and downloads that resume after a dropped connection.
- **VNC desktops**, directly or through a saved SSH session, with
  the clipboard both ways.
- **Host keys pinned** on first use; a changed key is refused, not accepted.
- **Accounts**: several users, each with their own connections.
- **About** (from 2.1.0) shows the version and links, and a toolbar badge
  says when a newer release is out (see [Updating](Installing#updating)).

IguanaXterm is MIT-licensed. The repository's
[README](https://github.com/El-Iguana/iguanaxterm_wapyt#readme) and
[INSTALL.md](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md)
are the reference for installation details; this wiki is the guide to using it.
