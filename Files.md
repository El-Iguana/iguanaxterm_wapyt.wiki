SSH, SFTP and FTP sessions have a file browser: the **Files** tab of their
pane, or **Files** in the toolbar for the selected session. SFTP and FTP
sessions open straight on it. It works the same over SFTP and FTP/FTPS.

## Browsing

- The path above the list is clickable, with a button to go up one folder.
- **Double-click** a folder to open it, or a file to download it.
- **Filter files** narrows the list; columns sort by clicking their header.
- Select several with **Ctrl+click** (Cmd on a Mac) or **Shift+click**.
- **Right-click** for **Download**, **Rename** and **Delete**. Delete asks
  first and cannot be undone.
- The toolbar has **Upload files…**, **Upload folder…**, **Download**,
  **New folder** and **Refresh**.

## Uploading

- **Upload files…** picks one or more files.
- **Upload folder…** picks a folder; its structure is recreated on the
  server.
- Or **drag and drop** files onto the list.

Uploads stream straight to the remote host. The largest single upload is
64 GiB by default (`GANXTERM_MAX_UPLOAD_BYTES`). A failed or cancelled upload
removes its partial file.

## Downloading

In **Chrome and Edge** (on `127.0.0.1` or over HTTPS) you choose where a
download goes: a save dialog for a file, a folder picker for folders.

- **Nothing is overwritten.** A file or folder that already exists in the
  destination is kept, and the new one saved as `readme (2).txt` or
  `Amber (2)`. Nothing is merged into an existing folder.
- **Windows- and Mac-safe names.** A Linux server allows names Windows cannot
  store (`a:b.txt`, `CON.log`, `trail.`); those are saved cleaned
  (`a_b.txt`, `CON_.log`). On a case-insensitive disk, `report.txt` and
  `Report.txt` would collide, so one is numbered. The summary says how many
  names changed. On Linux every name is kept as it is.

In other browsers (Firefox; Brave, which switches the picker off by default;
any browser on plain HTTP other than `127.0.0.1`), files go to the browser's
downloads folder, and folders are [saved on the server](#folders-saved-on-the-server).
The file browser says so up front, and why.

## The transfer queue

Every transfer gets a row with its progress and a cancel button. **Clear
finished** tidies the list.

**Downloads survive a dropped connection.** A download that breaks asks the
server for the rest and picks up where it stopped, up to four times on its
own. After that the row pauses with a **Resume** button, keeping what it has;
the partial data stays in the browser's temporary file, never under the real
name. If the file changed on the server in the meantime, the download starts
over rather than mixing old and new.

## Folders saved on the server

Where the browser cannot pick a destination, a downloaded folder is copied to
the **server** instead, into a folder of your own. The copy runs on the
server, so closing the tab does not stop it.

**Saved files** in the toolbar lists what is there: open folders, go **up**,
**Download** files to the browser, and **Delete** them.

Where that is:

| Installed as | Folder |
|---|---|
| Container | The data volume (`downloads/<you>/`), reached through Saved files |
| Container with `compose.downloads.yaml` (Docker), or the `podman run` command (Podman on Linux) | A folder on the host, by default `~/Downloads/IguanaXterm/<you>/`; `GANXTERM_DOWNLOAD_HOST_DIR` chooses another. Use a dedicated folder, not `~/Downloads` itself |
| Linux desktop app | Your own `~/Downloads/IguanaXterm` |
| Windows installer | Your own **Downloads\IguanaXterm** |

Details: [INSTALL.md §6](https://github.com/El-Iguana/iguanaxterm_wapyt/blob/main/INSTALL.md#6-folder-downloads).
