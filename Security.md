IguanaXterm holds the credentials of your servers, so it is built to keep
them in.

## Credentials

- Every account's sessions are its own. Another account reaches one only
  through a **site list** its owner (or an Admin) assigned them; Admins get
  no automatic access to other people's sites.
- Saved passwords and private keys are encrypted at rest (Fernet, key in
  `secret.key`) and **never sent back to the browser**; the editor only
  knows that one is stored.
- A **VNC password never reaches the browser** either: the server does the
  VNC login itself.
- Only the credentials saved on a session are used. The server's own SSH
  agent and `~/.ssh` keys are never tried.
- Account passwords are hashed with bcrypt. Sign-ins are rate-limited (20
  attempts per 60 seconds, per address and per account).
- A login that has expired is asked for again over the page (from 2.7.0). Until
  then the open terminals and desktops behind it are blurred and can't be typed into;
  they do stay connected. See
  [how long a login lasts](Administration#how-long-a-login-lasts).

## Shared sites

From 2.3.0 Admins and Power Users can share sites through site lists (see
[Administration](Administration#site-lists)).

- People using a shared site connect with the stored login and **never see
  it**: no password, key or passphrase reaches their browser.
- **They do get a shell on that host, as that login.** Anything that login
  can do, they can do. A site list is a permission, not a bookmark: share a
  site with a login made for the purpose, not your own.
- What a shell allows still applies: a remote program can put text on their
  clipboard (OSC 52), and so on.
- With **Allow file browser** off, the file browser, uploads and downloads
  are refused on the server, not only hidden.
- Users can't create, change or delete sites, or clear a pinned host key.
- **Taking access away is immediate**: open terminals, desktops and transfers
  on the site close at once.
- One check decides every way in (terminal, desktop, desktop tunnel, file
  browser, uploads, downloads, folders saved on the server), so there is no
  path that skips it.

## Host keys

- SSH host keys are pinned on first connect, by whoever connects first:
  a shared site is protected exactly like a private one. A changed key is **refused**,
  not silently accepted; clear the pin with **Forget host key** once you know
  why it changed. On a shared site a changed key blocks everyone, who are
  told to ask the owner; only the owner or an Admin can clear it.
- FTP over TLS pins the server's certificate the same way, before the
  password is sent. A pinned server that stops offering TLS is refused as a
  downgrade.
- **RDP certificates are pinned** the same way (from 2.4.0): IguanaXterm reads
  the server's TLS certificate before guacd connects and tells guacd to accept
  exactly that one. A changed certificate, or a pinned server that stops
  offering TLS, is refused. RDP security (legacy mode) has no certificate to pin.
- A VNC session tunnelled through SSH uses that session's pinned host key.
  Someone using a shared desktop goes through its owner's tunnel without
  being given the tunnel site.

## Network

- Sign-ins are served over plain HTTP only on a literal loopback address
  (`127.0.0.1`). Anything else needs HTTPS in front; see
  [Administration](Administration#reaching-it-from-other-machines).
- The container publishes its port on `127.0.0.1` only, and runs as an
  unprivileged user. The Windows installer (`127.0.0.3`) and the
  Linux desktop app (`127.0.0.1`) are reachable from that computer only.
- Requests are checked against the configured origin and host names.
- guacd, which does the RDP work, has no login of its own. It is never
  published, and on host networking and in the Linux desktop app it listens on
  `127.0.0.1` only, where other programs on that computer can reach it. The RDP
  password never reaches the browser.
- Plain VNC and plain FTP are unencrypted. FTP upgrades to TLS whenever the
  server offers it; for VNC, tunnel through an SSH session.

## Files

- Folders saved on the server stay inside each user's own folder: neither
  `..` nor a link inside it leads out.
- Downloads never overwrite a file or folder that is already there.

## Recommendations

- Do not expose IguanaXterm without TLS in front.
- Change the first account's password (IguanaXterm insists).
- Back up `secret.key` with the database, and keep both private.
- Use VNC directly only on a network you trust.
