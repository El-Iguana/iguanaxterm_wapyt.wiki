A **VNC** session opens a remote desktop in a pane. It tiles, maximizes and
restores like any other connection, scaled to fit its tile; resizing the tile
resizes the picture, not the remote screen.

## Direct, or through SSH

The session's **Connect** field chooses how to reach the desktop:

| Connect | For |
|---|---|
| **Directly** | `host:port` straight from the IguanaXterm server. VNC is unencrypted, so only on a network you trust |
| **Through SSH session "…"** | A desktop that listens only on its own machine's `localhost`, or any VNC you want encrypted. IguanaXterm logs in with that saved SSH session (its key, its pinned host key) and reaches **Host** as seen from there, usually `localhost` |

If the SSH session a desktop tunnels through is deleted, the desktop says so
instead of connecting directly.

## Logins

- **No password**, and **VNC password** (what x11vnc, wayvnc, KDE's krfb and
  most NAS consoles use). Only the first 8 characters of a VNC password count.
- **Not supported:** TigerVNC's default VeNCrypt/TLS. Set
  `SecurityTypes=VncAuth` on it, and reach it through an SSH session for
  encryption.

The VNC password **never reaches the browser**: the server does the VNC login
and hands the page an already signed-in desktop. A refused login shows the
server's own reason.

## A minimal server on Linux

Reachable only through SSH:

```bash
x11vnc -display :0 -localhost -rfbport 5900 -usepw -forever -shared
```

Then add a **VNC** session with Host `localhost`, Port `5900`, the password
you set with `x11vnc -storepasswd`, and **Connect** set to that machine's SSH
session.

## In the pane

| Button | Does |
|---|---|
| **Paste to desktop** | Sends this computer's clipboard to the remote desktop's clipboard; paste there as usual. Firefox needs it |
| **Copy from desktop** | Appears when the desktop copied something the browser would not let IguanaXterm take unasked; click it to take it |
| **Ctrl+Alt+Del** | Sends Ctrl+Alt+Del, which the browser cannot pass through itself |

**Clipboard, both ways.** What you copy on the remote desktop lands in your
clipboard. **Ctrl+V** (Cmd+V on a Mac) inside the desktop first sends your
clipboard across, then pastes, so the remote app pastes what you copied here.
The browser may ask once for permission to read the clipboard.

Classic VNC clipboard text is Latin-1: x11vnc turns characters beyond it into
`?`.

**Escape** goes to the remote desktop, as it does in a terminal.

## When it disconnects

A dropped or refused desktop goes back to a **Reconnect** button, with the
reason in a message, and counts in **Reconnect all**. See
[Workspace](Workspace#your-layout-comes-back).
