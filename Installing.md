There are two kinds of install. Pick by who will use it:

| | **Server** | **Local** |
|---|---|---|
| For | several people, each with their own account | you, on this computer only |
| Reached from | this computer, and others through HTTPS | this computer only |
| Install | [Container](#container) | [Linux desktop app](#linux-desktop-app) or [Windows installer](#windows-installer) |
| RDP desktops | Yes | Linux: yes, with Podman. Windows: no |
| Stays signed in | 8 hours without activity | 30 days |

The two keep separate data and can be on one computer together. A local install
on macOS is planned; use the container there.

The step-by-step instructions are in
[INSTALL.md](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md);
this page helps you choose and covers the essentials.

| Way | For | Needs |
|---|---|---|
| **Container** (server) | Several people, any OS | Docker or Podman |
| **Linux desktop app** (local) | One Linux computer. From 2.7.0 | git, uv and npm; Podman for RDP |
| **Windows installer** (local) | One Windows computer, no Docker | Windows 10/11, 64-bit |
| **From source** | Working on IguanaXterm | Python 3.13, uv, the wapyt checkout |

## Container

```sh
git clone https://github.com/El-Iguana/iguanaxterm_wapyt.git
cd iguanaxterm_wapyt
cp .env.example .env              # set GANXTERM_ADMIN_PASS
docker compose up -d --build      # or: podman compose up -d --build
```

Open **<http://127.0.0.1:8765/iguanaxterm>** and sign in as `admin`.

From 2.4.0 compose starts two containers: `iguanaxterm`, and
`iguanaxterm-guacd`, which does the work for
[RDP desktops](Remote-Desktops#rdp-desktops). guacd has no login of its own,
so it is **never published**: only IguanaXterm can reach it.

- **Use `127.0.0.1`, not `localhost`.** IguanaXterm only serves sign-ins over
  plain HTTP on a literal loopback address; `localhost` answers
  *Invalid host header*.
- The first build takes 3–10 minutes and about 1.5 GB of disk. The first page
  load takes 30–60 seconds while the browser sets up Python; it is cached
  afterwards.
- Without Git: **Code → Download ZIP** on GitHub, unzip it, and run the same
  commands in that folder.
- IguanaXterm connects from inside its container. For servers on the same
  computer, see [Connections](Connections#servers-on-the-same-computer).

Your accounts, saved sessions and layouts live in the `iguanaxterm-data`
volume and survive updates: see [Updating](#updating).

### Optional compose files

| File | Use it when |
|---|---|
| `compose.host-network.yaml` | Linux only: the servers you connect to listen on this computer's `127.0.0.1` only. Use it *instead of* `compose.yaml`, with `-f` on every later command |
| `compose.downloads.yaml` | Docker: folder downloads should land in a folder on this computer rather than in the data volume. Add it *with* `compose.yaml` |

Podman on Linux uses a `podman run` command instead of
`compose.downloads.yaml`; see [Files](Files#folders-saved-on-the-server) and
[INSTALL.md §6](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#6-folder-downloads).

## Linux desktop app

From 2.7.0: IguanaXterm in a window of its own, for you alone, with nothing
left running after you close it.

```sh
git clone https://github.com/El-Iguana/iguanaxterm_wapyt.git
cd iguanaxterm_wapyt
desktop/install.sh
```

**IguanaXterm** is then in the application menu. The first sign-in is `admin` /
`change_me`, and IguanaXterm asks you to change it.

- Needs `git`, [uv](https://docs.astral.sh/uv/) and `npm`. **RDP desktops need
  Podman**: the app runs its own guacd on `127.0.0.1` while it's open. Docker
  isn't used here.
- It installs a copy to `~/.local/lib/iguanaxterm`, about 400 MB. The cloned
  folder can be deleted afterwards.
- Your data is in `~/.local/share/iguanaxterm`. Folders saved on the "server" go
  to `~/Downloads/IguanaXterm`.
- **Start with a server's accounts and sites:** stop the server, then
  `desktop/install.sh --import iguanaxterm-data` (a Podman volume) or
  `--import backup.tgz` (a [backup](Administration#backups), from Docker or
  Podman). It only works while the local install has no data of its own, and it
  leaves out saved folders and RDP shared drives.
- **Open a server in the window instead:** put
  `{"url": "https://terminal.example.com/iguanaxterm"}` in
  `~/.config/IguanaXterm/config.json`. The app then starts nothing here.
- **Changed from 2.6.0:** the app no longer opens a server it finds on port
  8765 by itself. Name it as above.
- Uninstall with `desktop/install.sh --uninstall`; your data is kept.

Tested on Bazzite (Fedora). Details:
[INSTALL.md §13](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#13-local-install-on-linux-desktop-app).

## Windows installer

`IguanaXterm-<version>-setup.exe` from the
[releases](https://github.com/El-Iguana/iguanaxterm_wapyt/releases): no
administrator rights, no container engine, no certificate. It runs IguanaXterm
in the background on `127.0.0.3` for you alone, with a tray icon, and opens
your browser. The first sign-in is `admin` / `change_me`, and IguanaXterm asks
you to change it.

- The installer is not code-signed yet: SmartScreen needs **More info → Run
  anyway**.
- It uses port 8765, or the next free one.
- Data (accounts, saved sessions, host keys, logs) is in
  `%LOCALAPPDATA%\IguanaXterm`. Folder downloads the browser cannot save
  itself go to your own **Downloads\IguanaXterm**.
- The Start menu gets **IguanaXterm**, **Reset IguanaXterm password** and
  **Uninstall IguanaXterm**. Uninstalling asks whether to delete your data;
  the default keeps it.
- To update, run the new installer over the old one: see [Updating](#updating).
- **No RDP desktops.** They need guacd, which runs on Linux only; use the
  container or the Linux desktop app for RDP.

Details: [INSTALL.md §12](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#12-windows-without-docker-native-installer).

## From source

Needs the wapyt checkout next to this one, at `../wa_pytincture_widgetset`:

```sh
cp .env.example .env
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode   # the wheel the browser installs
uv run python service.py                                  # http://127.0.0.1:8765/iguanaxterm
```

More in [Development](Development).

## Updating

From **2.1.0**, IguanaXterm tells you when a newer release is out: an
**Update x.y.z** badge in the toolbar, and a link in **About**. The server
checks GitHub every 6 hours; `GANXTERM_UPDATE_CHECK=off` turns that off. On
earlier versions, watch the
[releases](https://github.com/El-Iguana/iguanaxterm_wapyt/releases) on GitHub
(**Watch → Custom → Releases**).

Every update keeps your accounts, saved sessions, pinned host keys, layouts
and the key for stored passwords. A [backup](Administration#backups) first
lets you go back.

| Installed as | To update |
|---|---|
| Container, cloned with Git | `git pull`, then `docker compose up -d --build`, with the same compose files (`-f …`) you started with. Updating to 2.4.0 this way also starts the new guacd container |
| Container, from a ZIP | Unzip the new version into a new folder, copy your `.env` into it, and run `docker compose up -d --build` there, with the same compose files. The project, container and volume have fixed names, so it takes over the same data. |
| Container, with the `podman run` command | Remove the old container (`podman rm -f iguanaxterm`), then run the `podman build` and `podman run` commands from [INSTALL.md §6](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#saving-folders-to-this-computer) again. The data volume stays. |
| Windows installer | Run the new `setup.exe`. **Don't uninstall first.** It installs into the same folder and stops a running IguanaXterm before replacing files; your data lives outside that folder. |
| Linux desktop app | Quit IguanaXterm, `git pull`, then `desktop/install.sh` again |
| From source | `git pull`, `uv sync`, rebuild the wapyt wheel if wapyt changed, restart |

The database is updated on the first start and only ever gains columns or
tables. Going back to an older version means restoring the backup.
**About** shows which version you're running.

Details: [INSTALL.md §7](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#7-everyday-tasks).

## Other machines

To reach IguanaXterm from anywhere but the computer it runs on, put an HTTPS
reverse proxy in front: see [Administration](Administration#reaching-it-from-other-machines).
