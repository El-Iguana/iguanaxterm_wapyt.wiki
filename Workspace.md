The workspace is everything right of the session library. Every connection
you open is a **pane** in it.

## Panes

A pane is one connection, with a small tab strip of its own:

- **Terminal** and **Files** for an SSH session: its shell and its file
  browser, side by side in the same pane, so the files always belong to that
  host.
- **Files** only, for SFTP and FTP sessions.
- **Telnet** sessions have a terminal and no Files.
- **Desktop** for VNC sessions; see [Remote Desktops](Remote-Desktops).

The strip also shows the session's name and `user@host`, a **maximize**
button, and **×** to close the connection. Connecting to the same session
twice opens two panes with two independent shells.

The file browser is only opened the first time you click **Files**, so a pane
used only as a terminal never opens an SFTP connection.

A pane for a [shared site](Connections#sites-shared-with-you) whose list does
not allow files has no **Files** tab. If the site is taken away while the pane
is open, it closes with "Access to this site was removed".

## Tabs or tiles

Two buttons at the right of the toolbar switch the layout:

| Mode | What you get |
|---|---|
| **Tabbed** | One pane at a time, in tabs |
| **Tiled** | Panes in a grid. Drag a pane by its grip (left of its name), resize it from the bottom-right corner. The terminal resizes with the tile |

Switching modes moves panes, it does not rebuild them: scrollback, open
connections and whatever you were typing survive, both ways.

**Maximize** makes a tile fill the workspace. Restore it with the same button,
or **Escape** when the focus is not in a terminal or a remote desktop (there,
Escape belongs to the remote, as in vim). Maximizing is only a view: the other
tiles keep their places, and the saved layout does not change.

In a narrow tile the file browser's toolbar collapses to icons and less
important columns give way, so file names stay readable.

## Your layout comes back

The layout is saved for your account as you work: the mode, each tile's
position and size, which tab each pane was on, and the folder its file
browser showed.

When you come back, panes are restored but **not reconnected**. Each shows a
**Reconnect** button. Dialling every saved session at once on page load is how
a server's `MaxStartups` limit gets tripped, so IguanaXterm leaves it to you.

To reconnect them all, **Reconnect all** appears in the toolbar with the
number of waiting panes. It connects them one after another, each waiting for
the previous one to connect or fail.

A remote desktop that disconnects goes back to a Reconnect button too, and
counts in Reconnect all again.

Sessions deleted in the meantime are dropped from the layout.

## Signing out

**Logout** in the toolbar asks first when connections are open, then closes
them. A login that expires closes nothing: see
[how long a login lasts](Administration#how-long-a-login-lasts).
