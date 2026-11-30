IguanaXterm 2 is Python on both sides:
[pytincture](https://github.com/pytincture/pytincture) serves the app, runs
the interface in the browser under Pyodide, and exposes server classes to it
as **BFF** (backend-for-frontend) calls; the widgets come from
[wapyt](https://github.com/WAwesome-AI/wa_pytincture_widgetset). The
repository's `CLAUDE.md` is the detailed design record, including every trap
found along the way.

## Layout

```
service.py              ASGI entry point: configuration, hooks, routes, static mounts
manage.py               the admin CLI
appcode/                pytincture's modules path
  iguanaxterm.py        the browser UI (Pyodide)
  services/
    session_service.py, user_service.py, sftp_service.py, layout_service.py,
    downloads.py, about_service.py
                        BFF classes: what the browser calls
    pool.py, download_jobs.py, release_check.py
                        state that must persist (plain modules, not BFF)
    about.py            the version and project links, both sides
    terminal_ws.py      WebSocket relay for SSH and Telnet
    vnc_ws.py, rfb.py   WebSocket relay for VNC, with the VNC login done here
    rdp_ws.py, guacd.py, guac.py, rdp_cert.py, drive.py
                        RDP through guacd: relay, certificate pin, shared drives
    transfer.py         plain routes for bytes: upload, download (with ranges)
    ssh.py, telnet.py, ftp.py
                        key loading and host-key pinning; Telnet IAC; FTP/FTPS
    db.py, auth.py      SQLite, Fernet, bcrypt; the authenticator and BFF policy
    paths.py            shared by server and browser, incl. the session types
  vendor/               xterm.js, GridStack, noVNC, served same-origin
tests/                  unit tests; smoke/ drives the real UI in a browser
desktop/                the Linux desktop app (Electron) and its installer
tools/windows/          the native Windows installer
```

## Running from source

Needs Python 3.13, [uv](https://docs.astral.sh/uv/) and wapyt checked out
next to this repository:

```sh
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode   # after any wapyt asset change
uv run python service.py                                  # http://127.0.0.1:8765/iguanaxterm
```

To work against a local pytincture checkout instead of the pinned tag:
`uv add --editable ../pytincture`.

`./scripts/podman-run.sh` builds and runs a local container that identifies
itself as IguanaXterm, on `127.0.0.1:8765`.

## Tests

```sh
uv run --with pytest python -m pytest tests/ -q   # unit tests: no browser, no containers
```

`tests/smoke/` drives the real UI in Chromium against a throwaway SSH
container. It is the only thing that exercises the WebSocket relay, the PTY
resize path and the SFTP pool. Setup and the list of scripts are in
[tests/smoke/README.md](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/tests/smoke/README.md)
and the repository's
[README](https://github.com/El-Iguana/iguanaxterm_wapyt#smoke-tests).

## Things that bite

- **A BFF module is re-executed on every call.** Anything that must persist
  (the connection pools, download jobs, the release check's cache) lives in a
  plain module. `tests/test_bff_state.py` fails on module-level state in a BFF
  module.
- **Imports in `services/` are absolute** (`from services.x import …`).
- **BFF calls from the browser use the `*_async` name**;
  `SessionService().list()` would be a blocking request.
- **Build the UI in `load_ui()`**, never `__init__`, or it renders twice.
- **wapyt is installed non-editable**, or the app starts with no widgets. The
  browser installs the wheel in `appcode/`: rebuild it after changing wapyt.
- **No CDN.** pytincture's CSP blocks it; scripts are vendored and served
  same-origin.
- **Use `127.0.0.1`**, never `localhost`.

## Contributing

Work on a branch and open a pull request against `main`. The `windows`
workflow builds and tests the installer on every pull request, and attaches
`setup.exe` to the release for a `v*` tag.
