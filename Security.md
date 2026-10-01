IguanaXterm holds the credentials of your servers, so it is built to keep
them in.

## Credentials

- Every account's sessions are its own; there is no way to read another
  account's.
- Saved passwords and private keys are encrypted at rest (Fernet, key in
  `secret.key`) and **never sent back to the browser**; the editor only
  knows that one is stored.
- A **VNC password never reaches the browser** either: the server does the
  VNC login itself.
- Only the credentials saved on a session are used. The server's own SSH
  agent and `~/.ssh` keys are never tried.
- Account passwords are hashed with bcrypt. Sign-ins are rate-limited (20
  attempts per 60 seconds, per address and per account).

## Host keys

- SSH host keys are pinned on first connect. A changed key is **refused**,
  not silently accepted; clear the pin with **Forget host key** once you know
  why it changed.
- FTP over TLS pins the server's certificate the same way, before the
  password is sent. A pinned server that stops offering TLS is refused as a
  downgrade.
- A VNC session tunnelled through SSH uses that session's pinned host key.

## Network

- Sign-ins are served over plain HTTP only on a literal loopback address
  (`127.0.0.1`). Anything else needs HTTPS in front; see
  [Administration](Administration#reaching-it-from-other-machines).
- The container publishes its port on `127.0.0.1` only, and runs as an
  unprivileged user. The Windows installer listens on `127.0.0.1` only.
- Requests are checked against the configured origin and host names.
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
