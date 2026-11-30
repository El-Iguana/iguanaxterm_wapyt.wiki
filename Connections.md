A saved connection is called a **session**. Sessions belong to your account;
nobody else can see or use them unless you share them in a
[site list](Administration#site-lists).

## The session library

The sidebar lists your sessions in **folders**, with a **Filter sessions** box
on top. Hover a session for its user, host, port and description.

- **Double-click** a session to connect, or select it and press **Connect**
  in the toolbar.
- **Files** in the toolbar opens its file browser (see [Files](Files)).
- **Right-click** a session for **Connect**, **Browse files**, **Edit**,
  **Forget host key** and **Delete**.
- **New**, **Edit** and **Delete** in the toolbar act on the selected session.

### Sites shared with you

From 2.3.0, sites someone has shared with you appear below your own folders,
one group per list, such as **Shared · Lab servers**. Hover one to see who
shared it. You can **Connect**, and **Browse files** when the list allows
files; you can't edit or delete them, or forget their host key.

A **User** (see [Administration](Administration#roles)) has no sites of their
own, so their sidebar holds only shared groups, or "No sites have been shared
with you yet" until someone assigns a list. **New**, **Edit** and **Delete**
are not shown to them.

Each connection opens in its own **pane**; connecting twice gives two panes.
See [Workspace](Workspace).

## Session types

| Type | Default port | Terminal | Files | Notes |
|---|---|---|---|---|
| **SSH** | 22 | yes | SFTP | Password or private key |
| **Telnet** | 23 | yes | — | No user name, password or key fields |
| **SFTP (files only)** | 22 | — | SFTP | For hosts with no shell to offer |
| **FTP (files only)** | 21 | — | FTP/FTPS | User and password; upgrades to TLS when the server supports it |
| **VNC (remote desktop)** | 5900 | — | — | A desktop in the pane; see [Remote Desktops](Remote-Desktops) |
| **RDP (Windows desktop)** | 3389 | — | — | From 2.4.0, on the container install and (from 2.7.0) the Linux desktop app. A Windows desktop in the pane; see [Remote Desktops](Remote-Desktops#rdp-desktops) |

Changing the type sets its default port and enables only the fields that type
uses.

## The fields

| Field | Meaning |
|---|---|
| **Name** | What the sidebar and the pane show |
| **Folder** | The sidebar folder; empty means *Ungrouped* |
| **Type** | See above |
| **Host**, **Port** | Where to connect, as seen from the IguanaXterm server |
| **Username** | SSH, SFTP and FTP |
| **Password** | SSH, SFTP, FTP and VNC |
| **Private key (PEM)** | SSH and SFTP: RSA, Ed25519 or ECDSA. Used instead of the password when present. DSA keys are not supported |
| **Key passphrase** | Only for an encrypted key (from 2.1.1). Stored encrypted and never shown; left blank, the stored one is kept. A new key drops the old passphrase unless you give one with it |
| **Connect** | VNC only: **Directly**, or **Through SSH session "…"** to tunnel |
| **Description** | Shown in the tooltip |

Stored passwords and keys are never sent back to the browser. When editing,
the fields stay empty with a note that a value is stored; **leave them blank
to keep it**.

## Host keys

The first time IguanaXterm connects to an SSH or SFTP host it pins the host
key (trust on first use). If the key ever changes, the connection is
**refused**. Once you know why it changed (a reinstalled server, say),
right-click the session and choose **Forget host key**; the next connection
pins the new one.

FTP servers that speak TLS are pinned the same way, by certificate. A pinned
server that stops offering TLS is refused too.

## Retries and reconnects

- A connection reset or refused while connecting is retried up to 3 times
  before you see an error. Wrong passwords and changed host keys are never
  retried.
- A terminal that drops reconnects on its own, with growing pauses, up to 5
  attempts.

## Servers on the same computer

IguanaXterm in a container connects **from inside the container**:

| Where the server is | Host |
|---|---|
| Another machine, a VPS, a NAS | its name or IP address |
| This computer, Docker Desktop (Windows, macOS) | `host.docker.internal` |
| This computer, Podman (Windows, macOS) | `host.containers.internal` (`host.docker.internal` works too) |
| This computer, Linux | `host.docker.internal` for servers listening on all addresses; for ones on `127.0.0.1` only, start with `compose.host-network.yaml` and use `127.0.0.1` |
| Another container | its container name, after `docker network connect iguanaxterm_default <container>` |

To check whether the container can reach a host and port:

```sh
docker compose exec iguanaxterm python manage.py probe host.docker.internal 22
```

The Windows installer and the Linux desktop app run directly on your computer, so `127.0.0.1` is
simply this computer.

Details: [INSTALL.md §5](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#5-connect-to-your-servers).
