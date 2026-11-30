**VNC** and, from 2.4.0, **RDP** sessions open a remote desktop in a pane. It
tiles, maximizes and restores like any other connection, scaled to fit its
tile. For RDP see [RDP desktops](#rdp-desktops) below; everything up to there
is about VNC, and the clipboard and pane buttons work the same for both.

A VNC desktop's picture is scaled to the tile; resizing the tile resizes the
picture, not the remote screen.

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

## RDP desktops

From 2.4.0, an **RDP (Windows desktop)** session opens Windows, or any RDP
server such as xrdp, in a pane. The RDP work is done by
[Apache Guacamole](https://guacamole.apache.org/)'s `guacd`, which uses
FreeRDP, the same library Remmina uses. It runs as a second, private container
next to IguanaXterm.

At a glance: the screen follows the pane, clipboard both ways, sound, a
[shared drive](#the-shared-drive), [printing to PDF](#printing), performance
presets, [SSH tunnels](#through-ssh) and a Remote Desktop Gateway to reach it,
and a [pinned certificate](#the-certificate-is-pinned).

**Where you get it:** the container install and, from 2.7.0, the
[Linux desktop app](Installing#linux-desktop-app) with Podman. guacd runs on
Linux only, so the Windows installer has no RDP: the type isn't offered.
**About** says whether RDP is ready.

### Settings

| Field | Meaning |
|---|---|
| **Username** | `user`, `DOMAIN\user` or `user@domain` |
| **Domain** | Optional; wins over a domain typed into the username |
| **Security** | **Negotiate** (default) suits most servers. **NLA** is what Windows asks for by default. **TLS** for servers without NLA. **RDP security** is legacy: weak, and there's no certificate to check |
| **When the pane resizes** | **Follow the pane (display update)**: the remote screen takes the pane's size, live. **(reconnect)** for older servers that can only change size by reconnecting. **Fixed size** keeps the first size and scales the picture |
| **Keyboard layout** | The layout the Windows session uses, so keys map to the right characters |
| **Admin console session** | Connect to the server's console session (`mstsc /admin`) |
| **Play the desktop's sound** | On by default. Turn it off to save bandwidth on a slow link: then no sound is sent at all |
| **Performance** | **Balanced** (default): the server's colour depth, with themes and font smoothing. **Best quality** for a fast network: 32-bit colour and every Windows effect (wallpaper, window contents while dragging, Aero, menu animations). **Slow link**: 16-bit colour, no effects. **Custom** lets you pick the colour depth and each effect |
| **Use every pixel on high-DPI screens** | Off by default. On a high-DPI (Retina, 4K) screen the desktop is normally drawn at normal size and stretched, so it looks a little soft. On sends every pixel: sharp, but Windows draws everything smaller (half size on a 2x screen). Raise the display scaling inside Windows to make it bigger again |
| **Connect** | Directly, or through an SSH session, as for VNC |
| **Remote Desktop Gateway** | For a desktop behind a gateway (the usual setup for company Windows machines). Give the gateway's host and port (443); **Host** above is then the desktop as the gateway sees it. A gateway and an SSH tunnel can't be combined |
| **Gateway uses the same login** | On by default. Off shows the gateway's own username, domain and password. The gateway password is stored encrypted, like the site's |
| **Desktop certificate thumbprint** | Optional, for a desktop behind a gateway. See below |
| **Shared drive in Windows** | Off by default. Windows gets a drive named **IguanaXterm**, and the pane gets a **Files** tab showing the same folder. Shown only where the server has drives set up (the container installs and the Linux desktop app do) |
| **Print to PDF** | Off by default. Windows gets a printer called **IguanaXterm PDF**; whatever you print to it downloads in your browser as a PDF |
| **Files can go to Windows / come from Windows** | Both on by default. Turn one off to make the drive one-way: IguanaXterm then can't put files in (or change or delete them), or can't take files out |

The password **never reaches the browser**. IguanaXterm does the login with
guacd itself, and the page only receives the picture.

### The certificate is pinned

Most RDP servers present a self-signed certificate, which a browser-style
check would reject and most clients just ignore. IguanaXterm instead pins it
on the first connect, as it does SSH host keys. It reads the certificate
itself first, then tells guacd to accept exactly that one.

- **A changed certificate is refused**, with the same message as a changed SSH
  host key. Once you know why it changed (a reinstalled server, a renewed
  certificate), right-click the session → **Forget host key** and connect
  again.
- A pinned server that suddenly offers no TLS at all is refused too, as a
  downgrade.
- With **RDP security** there is no certificate, so nothing is pinned. Use it
  only on a network you trust.

**Behind a Remote Desktop Gateway**, the gateway's certificate is pinned the
same way, and guacd is told to accept only that one. **Forget host key**
forgets it too, and changing the gateway's host or port re-pins.

IguanaXterm can't reach the desktop behind the gateway, so it can't read the
desktop's certificate. Paste the desktop's **Thumbprint** into the site to
have it checked as well. On the Windows machine, open its Remote Desktop
certificate (`certlm.msc` → Remote Desktop → Certificates) → Details →
Thumbprint. Without a thumbprint, the desktop's certificate isn't checked, and
the gateway's pin is checked by IguanaXterm just before each connection.

The gateway support hasn't been tried against a real gateway yet
([#75](https://github.com/El-Iguana/iguanaxterm_wapyt/issues/75)). Please
report how it goes.

### In the pane

The VNC buttons (**Paste to desktop**, **Copy from desktop**,
**Ctrl+Alt+Del**), plus:

| Button | Does |
|---|---|
| **Win** | Sends the Windows key, which this computer keeps for itself |
| **Fullscreen** | Fills the screen with the desktop; **Esc** leaves |
| **Sound / Muted** | Mutes this site's sound. It's remembered for the site, in this browser only. Shown only when the site plays sound |

- **The keyboard only reaches Windows while the desktop has focus.** Click it
  first. Typing in another pane never goes there.
- **Sound** plays in the browser. Browsers hold sound back until you click or
  type in the page, so the first click on the desktop starts it.
- **Clipboard, both ways**, as for VNC: what Windows copies lands here, and
  **Ctrl+V** inside the desktop sends your clipboard across and pastes.
- **Keys the browser keeps:** Ctrl+W, Ctrl+T, Ctrl+N and Ctrl+Tab close or
  open browser tabs and never reach Windows; Alt+Tab, the Windows key and
  Ctrl+Alt+Del go to your own computer. Use the pane's buttons for
  Ctrl+Alt+Del and the Windows key, or **Fullscreen**, where the browser
  passes more keys through.
- A restored layout shows RDP panes with **Reconnect**, never connecting by
  itself.

### The shared drive

With **Shared drive in Windows** on, the desktop shows a drive called
**IguanaXterm** (in Explorer, under This PC), and the pane gets a **Files** tab
next to **Desktop** that shows the same folder. Use it as for SSH:

- **Upload files / Upload folder** puts files on the drive, and Windows sees
  them straight away.
- What Windows saves there shows up after **Refresh**. **Download** brings
  it here, with resume, and folders can be saved on the server as usual.

Each person who uses the site gets their own folder, also on a shared site.
The folder is deleted with the site (or the account). It's capped at 2 GiB by
default (`GANXTERM_DRIVE_MAX_BYTES`). The cap stops uploads from IguanaXterm,
but Windows itself can write past it.

Files only travel through the **Files** tab. Guacamole's own drag-and-drop
file transfer is switched off, so the one-way switches and the cap can't be
bypassed.

### Printing

With **Print to PDF** on, print from any Windows program and pick the
**IguanaXterm PDF** printer. The document is turned into a PDF and downloads in
your browser, named after the document, and a message says so. Print jobs over
100 MiB aren't downloaded; you get a message instead.

Not yet tried against a real Windows machine
([#77](https://github.com/El-Iguana/iguanaxterm_wapyt/issues/77)).

### Through SSH

As for VNC, **Connect → Through SSH session "…"** reaches a desktop that only
the SSH machine can see; give **Host** as seen from there. guacd makes its own
connection, so IguanaXterm opens the SSH tunnel and gives guacd a one-time
local port for it. That port accepts one connection, from guacd only.

### Not supported, or not yet

- **Multiple monitors:** guacd, which does the RDP work, can't span a session
  across monitors. **Fullscreen** fills one.
- **Sharp and normal size at once** on a high-DPI screen: guacd doesn't pass a
  display scale to Windows, so it's one or the other (see **Use every
  pixel**).

Microphone and recording are planned
([#63](https://github.com/El-Iguana/iguanaxterm_wapyt/issues/63)).
