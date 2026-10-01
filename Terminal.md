SSH and Telnet sessions open a terminal in their pane: xterm.js, served by
IguanaXterm itself. What you type goes straight to the remote; the terminal
follows the size of its pane or tile.

## Search

**Ctrl+F** opens a search bar over the scrollback instead of the browser's
own find. **Enter** finds the next match, **Shift+Enter** the previous one,
and **Escape** closes the bar. The bar also has next, previous and close
buttons.

## Copy and paste

The bindings are Windows Terminal's (Cmd instead of Ctrl on a Mac):

| Key | Does |
|---|---|
| `Ctrl+C` | Copies the selection; **without a selection it interrupts**, as always |
| `Ctrl+Shift+C` | Always copies |
| `Ctrl+V`, `Ctrl+Shift+V` | Paste |
| Right-click | **Copy**, **Paste**, **Select all** |

A short message confirms each copy, so a copy and an interrupt are easy to
tell apart.

Because `Ctrl+V` pastes, it is no longer sent to the remote. In vim, start a
visual block with `Ctrl+Q` instead.

The right-click **Paste** needs the browser's permission to read the
clipboard; if it is refused, the message points you to `Ctrl+V`, which needs
none.

## When the connection drops

The terminal reconnects on its own, with growing pauses between attempts, up
to 5 times; the terminal shows how far it got. A connection reset or refused
while connecting is also retried up to 3 times before you see an error.

A terminal restored with your layout waits for **Reconnect**; see
[Workspace](Workspace#your-layout-comes-back).

## Escape

Escape always goes to the remote while the focus is in a terminal. To restore
a maximized tile from there, use its button.
