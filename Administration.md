## Accounts

The first account is created on the first start: `GANXTERM_ADMIN_USER`
(default `admin`) with `GANXTERM_ADMIN_PASS`, or `change_me` when that is
unset. IguanaXterm asks for a new password on every load until it is changed.

Administrators manage accounts from **Users** in the toolbar: add them (as
administrators or not), and right-click one to **Toggle admin**, **Reset
password** or **Delete user**. A password someone did not choose themselves
(a new account, or one an administrator reset) is flagged the same way until
its owner changes it. Everyone changes their own password from **Password**.
Passwords need at least 8 characters.

- You cannot delete your own account or remove your own admin rights, and
  the last administrator cannot be deleted or demoted.
- Each account's sessions are its own. Deleting an account deletes its saved
  sessions.

## manage.py

The command-line admin tool. In the container, prefix
`docker compose exec iguanaxterm` (add `-it` for the prompts):

| Command | Does |
|---|---|
| `python manage.py health` | Exits 0 when the app answers |
| `python manage.py probe HOST PORT` | Whether this machine (or container) can reach a host and port |
| `python manage.py users` | Lists accounts |
| `python manage.py reset-password NAME` | Sets a password (prompts twice); `--create` makes a new administrator, `--password-stdin` reads it from standard input |

A password set this way is not flagged for change. On Windows, **Reset
IguanaXterm password** in the Start menu resets a password.

## Settings

Set in `.env` for the container, or the environment:

| Variable | Default | Meaning |
|---|---|---|
| `GANXTERM_ADMIN_USER` / `GANXTERM_ADMIN_PASS` | `admin` / `change_me` | The first account, created when there are none |
| `GANXTERM_PORT` | `8765` | Port on the host (compose) |
| `GANXTERM_CANONICAL_ORIGIN` | `http://127.0.0.1:<port>` | The one address the app is reached at. An `https://` value switches on production mode |
| `GANXTERM_ALLOWED_HOSTS` | `127.0.0.1` | Host names accepted, comma-separated, no ports; the canonical origin's host is always added |
| `GANXTERM_SECRET_KEY` | generated | Fernet key for stored passwords and keys; back it up |
| `GANXTERM_SESSION_SECRET` | generated | Cookie signing secret |
| `GANXTERM_MAX_UPLOAD_BYTES` | 64 GiB | Largest single upload; every other request is capped at 2 MiB |
| `GANXTERM_DOWNLOAD_DIR` | `<data dir>/downloads` | Where folders are [saved on the server](Files#folders-saved-on-the-server), one subfolder per user |
| `GANXTERM_DOWNLOAD_HOST_DIR` | `~/Downloads/IguanaXterm` | The host folder the downloads options mount; also what messages show |
| `GANXTERM_UPDATE_CHECK` | `on` | `off` stops the server asking GitHub whether a newer release is out (toolbar badge, About). From 2.1.0 |
| `GANXTERM_BIND` | `0.0.0.0` | Listen address (`127.0.0.1` with host networking) |
| `PORT` | `8765` | The service's own listen port |
| `AUTH_LOGIN_RATE_LIMIT_ATTEMPTS` / `AUTH_LOGIN_RATE_LIMIT_WINDOW_SECONDS` | `20` / `60` | Sign-in throttling (pytincture's) |
| `GANXTERM_DATA_DIR` | container `/data` | Database and keys. **Do not set it in `.env`** for the container: it would move the data out of the volume |

## Backups

Everything is in the data volume (`iguanaxterm-data`), or
`%LOCALAPPDATA%\IguanaXterm` on Windows:

- `iguanaxterm.db`: accounts, saved sessions, pinned host keys and layouts;
- **`secret.key`**, which encrypts the stored passwords and private keys.
  **Without it those cannot be read**, so always keep it with the database;
- `session.key`: losing it only signs everyone out;
- `downloads/`: folders saved on the server, unless a host folder is used.

Commands for Podman (`podman volume export`) and Docker (a throwaway `tar`
container) are in
[INSTALL.md §7](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#7-everyday-tasks).
On Windows, quit IguanaXterm from the tray and copy the folder.

## Reaching it from other machines

IguanaXterm refuses to serve sign-ins over plain HTTP anywhere but
`127.0.0.1`, because it holds your SSH credentials. Put an HTTPS reverse proxy
in front and tell IguanaXterm its public address:

```sh
# .env
GANXTERM_CANONICAL_ORIGIN=https://terminal.example.com
GANXTERM_ALLOWED_HOSTS=terminal.example.com
```

```
# Caddyfile
terminal.example.com {
    reverse_proxy 127.0.0.1:8765
}
```

Keep the published port on `127.0.0.1` so only the proxy reaches IguanaXterm.
Any proxy works if it passes three things; Caddy does by default, nginx needs
them spelled out:

- **WebSockets**, for terminals and remote desktops;
- **`X-Forwarded-Proto: https`**;
- **large request bodies**, for uploads (nginx refuses anything over 1 MB by
  default).

The nginx lines are in
[INSTALL.md §9](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#9-reaching-iguanaxterm-from-other-machines).
HTTPS also gives browsers on other machines the folder picker for downloads.

## Updating

See [Installing → Updating](Installing#updating) for every kind of install. In
short: `git pull && docker compose up -d --build` for the container, or the new
`setup.exe` over the old one on Windows. Data survives either way.

## About and release notices

**About** (toolbar) shows the version, the MIT license, and links to this
wiki, the source, the releases and the issue tracker.

From 2.1.0 the server asks GitHub's latest-release API whether a newer version
is out: one request every 6 hours shared by all users (30 minutes after a
failure), sending nothing but the request and an `IguanaXterm/<version>`
User-Agent. When there is one, everyone sees an **Update x.y.z** badge in the
toolbar, and About links to that release. Set `GANXTERM_UPDATE_CHECK=off`
(or `0`, `false`, `no`) on a server that must not call out. About then says
checks are off and links to the releases page.

Earlier versions have no notice: watch the
[releases](https://github.com/El-Iguana/iguanaxterm_wapyt/releases) on GitHub
(**Watch → Custom → Releases**).
