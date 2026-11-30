## Accounts

The first account is created on the first start: `GANXTERM_ADMIN_USER`
(default `admin`) with `GANXTERM_ADMIN_PASS`, or `change_me` when that is
unset. IguanaXterm asks for a new password on every load until it is changed.

Everyone changes their own password from **Password**. Passwords need at least
8 characters. A password someone did not choose themselves (a new account, or
one reset by someone else) is flagged until its owner changes it.

## Roles

From 2.3.0 every account has one of three roles:

| Role | Can |
|---|---|
| **Admin** | Everything: accounts of every role, every site list, any role change |
| **Power User** | Save, edit and delete their own sites; create **Users**, build site lists, and assign them to the Users they created |
| **User** | Connect to the sites in the lists assigned to them. Can't create or edit sites |

- A **Power User** sees and manages only the Users they created, and can only
  create Users. They can't see other Power Users, their Users, or Admins.
- Only an **Admin** changes roles: right-click an account in **Users** and
  choose **Make Admin**, **Make Power User** or **Make User**. A change takes
  effect on the next thing that person does, not at their next sign-in.
- You cannot delete your own account or remove your own admin rights, so
  there is always an Admin.
- Deleting an account deletes its own saved sites. The Users and site lists
  it created move to whoever deletes it; the confirmation says how many.

**Upgrading to 2.3.0:** administrators stay Admins and **every other account
becomes a Power User**, so nobody loses their saved sites. Demote anyone who
should only use shared sites. People already signed in keep their old
permissions (or fewer) until they sign in again.

## Site lists

A **site list** is a named set of saved sites that you hand to people. They
connect with the logins stored on those sites **without ever seeing them**.
The list points at the sites rather than copying them, so changing a site's
password or host changes it for everyone at once.

Open **Site lists** in the toolbar (Admins and Power Users):

1. Name a list and press **New list**.
2. Tick the **Sites** to put in it: your own sites (any site, for an Admin).
3. Tick who it is **Assigned to**: your Users (any account, for an Admin;
   a Power User given a list sees its sites next to their own).
4. Leave **Allow file browser** off to give people the terminal or desktop
   only; switch it on to let them browse, upload and download too.

### Setting up a User in one step

In **Users**, type the name and password, tick their lists under **Assign
site lists**, and press **Add user**. Right-click a User later and choose
**Assign site lists…** to change them. The **Site lists** column shows what
each person has.

### Taking access away

Removing a site from a list, removing a person, deleting a list, switching
its files off, deleting a site or deleting an account all take effect **at
once**: anything that person has open on the site closes, with "Access to
this site was removed", and the site leaves their sidebar.

## manage.py

The command-line admin tool. In the container, prefix
`docker compose exec iguanaxterm` (add `-it` for the prompts):

| Command | Does |
|---|---|
| `python manage.py health` | Exits 0 when the app answers. `--rdp` also says whether guacd answers (never changes the exit code) |
| `python manage.py probe HOST PORT` | Whether this machine (or container) can reach a host and port |
| `python manage.py users` | Lists accounts and their roles |
| `python manage.py set-role NAME ROLE` | Makes an account `admin`, `power` or `user` (from 2.3.0). Refuses to demote the last Admin |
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
| `GANXTERM_GUACD` | `guacd:4822` (compose) | Where guacd answers, for [RDP desktops](Remote-Desktops#rdp-desktops). Unset: RDP is off and not offered. From 2.4.0 |
| `GANXTERM_UPDATE_CHECK` | `on` | `off` stops the server asking GitHub whether a newer release is out (toolbar badge, About). From 2.1.0 |
| `GANXTERM_BIND` | `0.0.0.0` | Listen address (`127.0.0.1` with host networking) |
| `PORT` | `8765` | The service's own listen port |
| `GANXTERM_LOGIN_IDLE_HOURS` / `GANXTERM_LOGIN_MAX_HOURS` | `8` / `24` (local installs: 30 days) | [How long a login lasts](#how-long-a-login-lasts). From 2.7.0 |
| `AUTH_LOGIN_RATE_LIMIT_ATTEMPTS` / `AUTH_LOGIN_RATE_LIMIT_WINDOW_SECONDS` | `20` / `60` | Sign-in throttling (pytincture's) |
| `GANXTERM_DATA_DIR` | container `/data` | Database and keys. **Do not set it in `.env`** for the container: it would move the data out of the volume |

## How long a login lasts

A login ends after **8 hours without activity**, and 24 hours after signing in
whatever happens. From 2.7.0 both can be set, in hours:
`GANXTERM_LOGIN_IDLE_HOURS` and `GANXTERM_LOGIN_MAX_HOURS`. The second defaults to
24, or to the idle time if that is longer. Local installs keep you signed in for
30 days.

- **Activity** is opening, browsing, reloading and the like. Typing in a terminal
  or a desktop is not.
- **From 2.7.0 an expired login doesn't close anything.** Terminals and desktops
  keep running, and the next action asks for the password over the page. The
  page behind it is blurred and can't be used until then.
- **Changing a password doesn't end logins that already exist.** Deleting the
  account, or taking a site list or role away, stops what it allowed at once.
- A shorter idle time suits shared computers; a long one means anyone at an
  unlocked computer reaches the saved sites.

## RDP and guacd

From 2.4.0, RDP desktops go through **guacd**, Apache Guacamole's proxy, in a
second container (`iguanaxterm-guacd`) that compose starts with IguanaXterm. The
Linux desktop app runs one of its own while it's open.

- **guacd has no authentication.** Anyone who can reach its port (4822) can
  make it connect anywhere. compose never publishes it; with
  `compose.host-network.yaml` it is started bound to `127.0.0.1`. **Never
  publish it or bind it to another address.**
- guacd being down disables RDP and nothing else; the healthcheck keeps
  checking the app only. **About** says whether RDP is ready, and
  `manage.py health --rdp` too.
- Its image is pinned by version and digest, and matches the browser library
  IguanaXterm ships. Update both together, by updating IguanaXterm.

## Backups

Everything is in the data volume (`iguanaxterm-data`), or
`%LOCALAPPDATA%\IguanaXterm` on Windows:

- `iguanaxterm.db`: accounts, saved sessions, site lists, pinned host keys
  and layouts;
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
