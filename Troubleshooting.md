**The page says `Invalid host header`.** You opened `localhost` or another
name. Use `http://127.0.0.1:8765/iguanaxterm` exactly, or set up a proxy
([Administration](Administration#reaching-it-from-other-machines)).

**`port is already allocated` / `address already in use`.** Something else
uses 8765. Set `GANXTERM_PORT` to a free port in `.env` and run
`docker compose up -d` again. On Windows the installer picks the next free
port by itself.

**The first load is slow.** The first page load takes 30–60 seconds while the
browser sets up Python; it is cached afterwards.

**A session times out or is refused.** Run
`docker compose exec iguanaxterm python manage.py probe HOST PORT`. *Refused*
on Linux usually means the server listens on `127.0.0.1` only; start
IguanaXterm with `compose.host-network.yaml` and use host `127.0.0.1`, or, for
VNC, tunnel through an SSH session
([Connections](Connections#servers-on-the-same-computer)).

**The connection is refused because the host key changed.** Find out why
first. If the change is expected, right-click the session → **Forget host
key**, and connect again.

**"This private key is encrypted and needs its passphrase."** Enter it in the
session's **Key passphrase** field (Edit). Before 2.1.1 there was no such
field, so encrypted keys could not be used.

**"The passphrase for this private key is wrong."** Retype it in **Key
passphrase**. It is stored encrypted and never shown, so a typo cannot be seen.

**A terminal opens and closes at once behind a proxy.** The proxy is not
passing WebSockets; see
[INSTALL.md §9](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#9-reaching-iguanaxterm-from-other-machines).

**Large uploads fail behind nginx.** nginx refuses bodies over 1 MB by
default: `client_max_body_size 0;` and `proxy_request_buffering off;`.

**Folder downloads go to the server, not where I wanted.** The browser has no
folder picker here: Firefox, Brave with it switched off
(`brave://flags/#file-system-access-api`), or plain HTTP other than
`127.0.0.1`. The file browser says which. Use Chrome or Edge, or
**Saved files**; see [Files](Files#downloading).

**Ctrl+V pastes instead of reaching vim.** That is by design; use `Ctrl+Q`
for a visual block ([Terminal](Terminal#copy-and-paste)).

**Paste into a remote desktop does nothing.** Allow clipboard access for the
site, or use **Paste to desktop** (Firefox needs it). Characters outside
Latin-1 become `?` on x11vnc.

**A VNC login is refused.** TigerVNC's default VeNCrypt/TLS is not supported;
set `SecurityTypes=VncAuth` ([Remote Desktops](Remote-Desktops#logins)).

**`attempt to write a readonly database` (Podman).** You switched between the
`podman run` command and compose. Re-own the volume as shown at the end of
[INSTALL.md §6](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#6-folder-downloads).

**`docker compose ps` shows `unhealthy`.** `docker compose logs iguanaxterm`;
the last lines usually name the problem.

**Stored passwords stopped working after moving IguanaXterm.** The data
volume's `secret.key` encrypts them; restoring the database without it loses
them. Move the whole volume, or re-enter the passwords.

**Forgot the admin password.**
`docker compose exec -it iguanaxterm python manage.py reset-password admin`, or
**Reset IguanaXterm password** in the Windows Start menu.

**Windows: IguanaXterm does not start.** The reason is in
`%LOCALAPPDATA%\IguanaXterm\logs\server.log` (tray → Show log folder).

**About says it could not check for a newer release.** The server could not
reach GitHub; it tries again 30 minutes later. Nothing else depends on it.

**The build fails downloading something.** The build needs github.com,
pypi.org and deb.debian.org; behind a proxy, configure it for your container
engine.

Still stuck? More in
[INSTALL.md §10](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#10-troubleshooting),
or open an [issue](https://github.com/El-Iguana/iguanaxterm_wapyt/issues).

## Signing in

**It asks for the password in the middle of work.** Your login expired. Open
connections are still running: sign in and carry on. Administrators can change
[how long a login lasts](Administration#how-long-a-login-lasts).

**"Your last action gave up waiting; please repeat it."** Signing in took longer
than 35 seconds, so that one action was dropped. Nothing else is affected.

**The desktop app says "No IguanaXterm answers at …".** It was told to open that
server, which isn't answering. Start the server, or remove the address from
`~/.config/IguanaXterm/config.json` to use the app locally.

## RDP desktops

**RDP isn't offered as a session type.** RDP needs guacd: the container
install starts it, and so does the Linux desktop app if Podman is installed;
the Windows installer can't (guacd is Linux-only).
**About** says whether RDP is ready; `manage.py health --rdp` says it too.

**"The RDP service (guacd) isn't reachable."** The `iguanaxterm-guacd`
container isn't running: `docker compose up -d` starts it,
`docker compose logs guacd` says why it stopped. In the Linux desktop app, wait a
moment after opening it, or close and reopen it; the first start may still be
downloading guacd.

**An RDP desktop drops in the middle of a session.** guacd 1.6.0 can crash
([#87](https://github.com/El-Iguana/iguanaxterm_wapyt/issues/87)). Reconnect; the
Windows session is usually still there.

**"The login was refused … Check … the Security setting."** Usually a
mismatch in the session's **Security**: Windows wants **NLA**, an older or
non-Windows server wants **TLS** (xrdp has no NLA). Also check the username
form (`DOMAIN\user`) and that the account may sign in over Remote Desktop.

**"Could not reach the RDP server" / "couldn't reach host:3389".** The server
isn't listening, or a firewall is in the way. With **Through SSH session**, the
host and port are as seen from that SSH machine.

**"The host key for … has changed" on an RDP session.** The server's
certificate changed. Find out why (Windows renews its self-signed RDP
certificate now and then, and a reinstall makes a new one), then right-click
the session → **Forget host key**.

**Keys don't reach Windows.** Click inside the desktop first: the keyboard
only goes there while it has focus. Ctrl+W, Ctrl+T and the Windows key are
kept by the browser or this computer; see
[Remote Desktops](Remote-Desktops#in-the-pane-1).
