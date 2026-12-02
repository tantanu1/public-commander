<p align="center"><img src="docs/hero.svg" width="100%" alt="Commander: the classic two-panel file manager, rebuilt for today"></p>

<p align="center">
<a href="https://github.com/tantanu1/public-commander/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/tantanu1/public-commander?style=for-the-badge&color=2563C8"></a>
<a href="https://github.com/tantanu1/public-commander/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/tantanu1/public-commander/total?style=for-the-badge&color=F2B650"></a>
<img alt="Windows | Linux | macOS" src="https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-native-57AB5A?style=for-the-badge">
<img alt="Written in Rust" src="https://img.shields.io/badge/written%20in-Rust-CE422B?style=for-the-badge&logo=rust">
<img alt="Plugins and SDK: MIT" src="https://img.shields.io/badge/plugins%20%2B%20SDK-MIT-8FA6D6?style=for-the-badge">
</p>

<h3 align="center">
<a href="https://github.com/tantanu1/public-commander/releases/latest">⬇ Download</a>
&nbsp;·&nbsp; <a href="#why-commander">Why switch</a>
&nbsp;·&nbsp; <a href="#features">Features</a>
&nbsp;·&nbsp; <a href="#plugins">Plugins</a>
&nbsp;·&nbsp; <a href="docs/PLUGIN-DEV.md">Write a plugin</a>
</h3>

**Same two panels. Same F-keys. Same `cm_` commands. Your fingers already know it.**
Commander is a modern two-panel file manager written in Rust. It opens in **31 ms**, runs natively on
**Windows, Linux and macOS**, and browses **S3, SFTP, FTP, SMB, WSL, Docker, Android and VMware VMs**
like local folders. Copies run in a parallel background queue, F3 and Ctrl+Q preview almost
anything (even video, with a plugin), and when you hit F6 by mistake? **Ctrl+Z.**

<p align="center"><img src="docs/screens/main.png" width="100%" alt="Commander main window: two panels, drive bar, breadcrumbs, marked files, command line and F-key bar"></p>

## Why Commander?

Two-panel file managers have been the power user's tool for decades. Commander keeps the keys and
the workflow you know, and brings them to every OS with a modern core.

<table>
<tr>
<td width="50%" valign="top">

### 🦀 Written in Rust
Memory-safe from the ground up. No buffer overflows, no mystery crashes. If something ever goes
wrong you get a `crash.log`, not a dead window.

</td>
<td width="50%" valign="top">

### ⚡ Fast and small
**31 ms** from launch to a ready window, even on a 100,000-file folder: listings load and sort on
a worker thread, so the UI never freezes. One ~24 MB program, no runtime to install.

</td>
</tr>
<tr>
<td valign="top">

### 🐧 Windows, Linux and macOS
Real native builds for all three (x64 and ARM64 on Windows and macOS, x64 on Linux), with
`setup.exe`, `.msi`, `.deb`, `.rpm`, `.AppImage` and `.dmg` installers, or a portable exe.

</td>
<td valign="top">

### ✨ Modern
GPU-rendered UI, dark and light themes with **your own accent colour**, thumbnails, Markdown and
video in the viewer, Ctrl+Z undo, Explorer-style right-click menus, drag and drop with Explorer
and Finder.

</td>
</tr>
<tr>
<td valign="top">

### 🧩 Plugins in any language
One small, versioned C ABI that works the same on every OS: **C, C++, Rust, Zig, Go**, or
**Python** (or anything else) over stdio ([examples](sdk/examples)). Classic lister, packer and
content plugin DLLs work too (Windows x64). [Plugin guide →](docs/PLUGIN-DEV.md)

</td>
<td valign="top">

### 🛒 Plugin hub
**Options › Plugins › Browse registry** lists the signed plugin index; install or update with one
click, or **drag a plugin zip onto a panel**. No restart. All official plugins are open source:
[commander-plugins](https://github.com/tantanu1/commander-plugins).

</td>
</tr>
</table>

### Side by side

| | Built-in file manager (Explorer / Finder) | **Commander** |
|---|:---:|:---:|
| Two panels, F-key workflow | ❌ | ✅ |
| Price | Free | **Free download** |
| Same app on Windows / Linux / macOS | ❌ | ✅ |
| S3, SFTP, FTP, SMB, WSL, Docker, Android, VMware VMs as folders | ❌ | ✅ |
| Parallel copy queue with speed limit and verify | ❌ | ✅ |
| Undo last file operation | Partial | ✅ Ctrl+Z |
| Built-in viewer: text, hex, images, Markdown, PDF (video with a plugin) | ❌ | ✅ F3 |
| Find duplicates, sync folders, multi-rename | ❌ | ✅ |
| Plugins in any language | ❌ | ✅ |

> Coming from a classic two-panel file manager? The familiar `cm_` command names and F-keys work
> out of the box, `.BAR` button bars import directly, and every hotkey can be rebound
> (Ctrl+Shift+K).

**Try it in 30 seconds:** grab the [latest release](https://github.com/tantanu1/public-commander/releases/latest),
run it, press F5. That's the whole tutorial.

## Download

Everything is on the [latest release page](https://github.com/tantanu1/public-commander/releases/latest).

| System | Recommended | Also available |
|---|---|---|
| Windows x64 / ARM64 | `commander-<version>-<target>-setup.exe`: per-user, no admin rights (option to install for everyone; silent: `/S`) | `*-portable.exe` (no install), `.msi` (managed deployment) |
| Linux x64 | `.deb` (Debian, Ubuntu) or `.rpm` (Fedora, openSUSE) | `.AppImage`, plain binary `commander-x86_64-unknown-linux-gnu` |
| macOS Apple Silicon / Intel | `.dmg` (`aarch64-apple-darwin` / `x86_64-apple-darwin`) | plain binary |

The installers contain **only the app**. Plugins are a one-click install from
**Options › Plugins › Browse registry**, or a zip from
[commander-plugins releases](https://github.com/tantanu1/commander-plugins/releases)
([how](docs/INSTALL-PLUGINS.md)).

macOS: the `.dmg` is ad-hoc signed, not notarized. The first time, right-click `Commander.app` and
choose **Open**.

**Updates:** Help › Check for updates asks GitHub for the newest release, only when you run it (or
opt in to a check on start), and links to the release page. A one-click "Update now" (signed
packages for setup.exe, portable and AppImage installs) is built in and is switched on once
signed updates are published; until then, install the new version over the old one.

## Features

### Two panels, the classic way

Full, brief, thumbnail, comments and custom-column views, folder tabs (with lock levels; each tab
keeps its own sort and view), drive buttons, breadcrumbs, a command line, a button bar
(horizontal or vertical) and the full classic menu, with the classic keys: Ins / Space / Num+ /
Num- to select, Ctrl+F1 / F2 views, Alt+F1 / F2 drive menus, Ctrl+D hotlist, and the rest.

- **Quick search:** just start typing; the cursor jumps to the first match (`.` finds hidden
  files). **Ctrl+S** turns it into a filter that hides the rest.
- **Branch view (Ctrl+B):** every file below the current folder in one flat list.
- **Path bar** with folder autosuggest; `%VAR%`, `~` and `$VAR` expand in typed paths; paste a
  file path to jump to it.
- **Separate tree** beside either panel (Ctrl+Shift+F8) and a separate quick view window
  (Ctrl+Shift+Q).

| Thumbnails | Branch view (Ctrl+B) |
|---|---|
| ![Thumbnail view of a photo folder](docs/screens/thumbnails.png) | ![Branch view: all files below the folder in one list](docs/screens/branch-view.png) |

![Quick search jumping to a file as you type](docs/demos/quick-search.gif)

### Copy and move: a real queue

F5 / F6 run in the background. The **queue runs several jobs at once** (default 4) and, if you
like, **several files at once inside one job** (Options › Copy/Delete; great for network and S3
targets). Jobs that touch the same files wait their turn, overwrite questions come one at a time,
and one shared **speed limit** paces everything, plugin transfers included.

- **Verify** re-reads and compares every copied file; **resume** and append for broken copies
  (checked first, so nothing is appended to the wrong file).
- **Details** on any job: current file, progress, the full error, Retry / Skip file; a job with no
  progress for a minute is marked "Stalled".
- F8 sends to the Recycle Bin / Trash; **Ctrl+Z undoes the last file operation**.

![F5 copy dialog with verify and queue options](docs/screens/copy-dialog.png)

### Lister (F3) and quick view (Ctrl+Q)

F3 opens the Lister in its own window (with a taskbar entry; the main window stays usable). Text
files of any size open instantly; switch between text, binary, hex, image and **rendered
Markdown** with the keys 1 to 5. Lister and quick view also preview **PDF, Office and media
files**. Ctrl+Q turns the other panel into a live preview of the file under the cursor; its text
can be selected and copied.

**Video and audio:** with the **Video preview (libVLC)** plugin (Windows), F3 and Ctrl+Q play
videos and audio in place, with play/pause, seek and volume. libVLC comes with the plugin: no VLC
install needed.

| Markdown | Images |
|---|---|
| ![Lister rendering Markdown](docs/screens/lister-markdown.png) | ![Lister showing a photo](docs/screens/lister-image.png) |

![Quick view panel showing a photo](docs/screens/quick-view.png)

### Find files (Alt+F7) and instant search

Search by name (masks or regex), by text inside files (any encoding, or hex), by size, date and
attributes, inside archives, and find duplicate files (hard links are not counted as copies). F3 /
F4 on a hit opens it without closing the search; save searches and feed the results to a panel.
**Instant Search** (opt-in, Options › Misc) keeps an index of every file name on your drives and
answers as you type (on Windows NTFS with admin rights it reads the MFT and stays live).

![Find files dialog with results](docs/screens/search.png)

### Multi-rename, compare and sync

**Multi-rename (Ctrl+M)** with a live preview, fast even on 10,000 files. **Compare folders**
(Shift+F2) and files by content, and **synchronize folders** (Alt+Shift+S).

### Archives are just folders

Enter a zip, 7z, tar or tar.gz/bz2/xz (and multi-part zips) with Enter or Ctrl+PgDn and use it
like a folder: view, copy out, copy in, delete, and **edit a file in place with F4** (zip and tar
are repacked when you save). Alt+F5 packs (zip, 7z, tar, tar.gz, tar.bz2, tar.xz), Alt+F9 unpacks,
with an archive-bomb guard. With the 7-Zip plugin and 7-Zip installed, RAR, ISO, CAB, WIM,
multi-volume and password-protected archives work too.

![Browsing inside a zip file](docs/screens/archive.png)

### Mouse, menus and drag and drop

- **Right-click** works like Explorer by default: the context menu for the clicked file or the
  selection (on Windows, the system's own menu). Prefer the classic style? Options › Operation:
  the right button selects, hold it for the menu.
- **Right-drag** asks Copy here / Move here / Link here when you drop.
- Drag and drop between panels, tabs, drives and Explorer / Finder. A drag **survives Alt+Tab** to
  another window.

### Network and remote

Ctrl+F opens the connect dialog with your FTP, SFTP and SMB bookmarks (add, edit, delete). Remote
folders work with the same keys as local ones, and F4 on a remote file edits it and uploads every
save (never over a change made on the server meanwhile). Folder sizes and a Properties dialog work
in plugin panels too (for S3: object metadata). On Windows the Recycle Bin opens as a folder,
`\\server` lists its shares, network drives map from the Net menu, and long paths work everywhere.

![FTP / SFTP / SMB connect dialog](docs/screens/connect.png)

### Disk View and open files

**Files › Disk View** shows where the space went: folders and files by size or date, in its own
window, filled live while it scans. **Files › Processes Using Selected Files** shows which programs
hold a file open (with a confirmed End process).

![Disk View: folders and files by size](docs/screens/disk-view.png)

### Make it yours

- **Themes and accent colour:** dark or light, and any accent colour you like (Options › Colors).
  Text contrast is checked per theme, and the window icon follows the accent (on Windows the
  taskbar and Alt+Tab icon too).
- **Custom commands** (Options › Misc): run a program with parameters on the selected files from
  your own hotkey (`%1` = file under the cursor, `%*` = all selected files).
- Redefinable hotkeys (Ctrl+Shift+K), a configurable button bar with `.BAR` import, a Start menu
  for your own commands, your own open / view / edit commands per file type, fonts, column sets.

| Accent colour | Light theme |
|---|---|
| ![Green accent colour](docs/screens/accent-colour.png) | ![Light theme](docs/screens/light-theme.png) |

![Options dialog](docs/screens/options.png)

### Also included

Checksums (CRC32, MD5, SHA1, SHA256, BLAKE3) that can run in the background, split and combine
files, encode / decode (MIME, UUE, XXE), printing, file attributes, symlinks, hard links and
junctions, `descript.ion` comments, folder sizes, directory hotlist and history, copy and paste of
files through the OS clipboard, auto-refresh on changes, and panels that leave a drive when it is
unplugged.

- **Windows:** NTFS permissions and owner, Run as other user, Open With and Share use the system
  dialogs (Commander never sees your password); dark title bar.
- **Linux:** plug in a USB disk and a popup offers Mount / Mount at...; Commands › Disks mounts,
  unmounts and ejects (through udisks, no password).
- **Help:** F1 opens a searchable keyboard reference built from your own keys; the command browser
  lists every `cm_` command and runs it with Enter.
- **Privacy:** the update check is opt-in. Passwords never land in paths, tabs or history; FTP,
  SFTP and SMB passwords live only in their bookmark files or in memory.

## Keyboard

The defaults follow the classic two-panel layout. Every key can be changed with Ctrl+Shift+K.

| Key | Action | Key | Action |
|---|---|---|---|
| Tab | Switch panel | F3 | View (Lister) |
| Ins / Space | Select file (Space also sizes a folder) | F4 | Edit |
| Num+ / Num- | Select / unselect group | F5 | Copy |
| letters | Quick search | F6 | Move / rename |
| Enter / Ctrl+PgDn | Open folder or archive | F7 | New folder |
| Backspace | Parent folder | F8 / Del | Delete to Recycle Bin / Trash |
| Ctrl+Z | Undo last operation | Shift+F8 | Delete permanently |
| Ctrl+Q | Quick view | Alt+F7 | Find files |
| Ctrl+F1 / Ctrl+F2 | Brief / full view | Ctrl+Shift+F1 | Thumbnails |
| Ctrl+T / Ctrl+W | New / close tab | Ctrl+D | Directory hotlist |
| Alt+F1 / Alt+F2 | Drive list left / right | Ctrl+U | Swap panels |
| Alt+F5 / Alt+F9 | Pack / unpack | Ctrl+M | Multi-rename |
| Ctrl+F | FTP / SFTP / SMB connect | Alt+Shift+S | Synchronize folders |
| Ctrl+S | Quick filter | Ctrl+B | Branch view |
| Shift+F2 | Compare folders | Ctrl+Shift+L | Size of selected folders |
| F1 | Keyboard reference | F9 | Menu |

## Plugins

Plugins add new places to browse and new viewers. Remote places show up as `scheme://` paths and
drive buttons, and work with the usual keys (F3, F4, F5, F6, F7, F8).

**Install:** Options › Plugins › **Browse registry** (one click, signed index), or download a zip
(one per plugin, or `commander-plugins-<version>-<target>.zip` with all) from
[commander-plugins releases](https://github.com/tantanu1/commander-plugins/releases) and **drag
it onto a Commander panel**. No restart. Options › Plugins lists what is installed with its
version and update status, **Update all**, an on/off switch, a **Settings** page per plugin and
its documentation (F1).

| Plugin | How to open it | What you get |
|---|---|---|
| **Amazon S3** (and R2, MinIO, SeaweedFS) | the `s3` drive or `s3://bucket/path` | AWS profiles, then buckets; SSO login built in. Parallel ranged downloads and multipart uploads, tuned in Settings like a desktop S3 client (parallel parts, part size, timeouts, retries, page size). |
| **FTP / FTPS** | Ctrl+F, `ftp://` / `ftps://` | Bookmarks, resume, download lists, explicit TLS. |
| **SFTP** | Ctrl+F, `sftp://host/path` | Keys, ssh-agent and `~/.ssh/config` aliases, strict `known_hosts`. Windows OpenSSH servers show their drives (C:, D:). |
| **SMB** | `smb://host` | Windows shares, Samba and NAS, on Linux and macOS too (pure Rust). |
| **7-Zip** | open a `.rar` / `.iso` / encrypted archive | RAR, ISO, CAB, WIM, encrypted and multi-volume archives through your installed 7-Zip. |
| **VMware VMs** | the `vm` drive or `vmware://` | Files inside running VMware VMs (Workstation, Player, Fusion), encrypted VMs included. |
| **WSL** (Windows) | the `wsl` drive or `wsl://` | Your WSL distros, read and write. |
| **Docker** | the `docker` drive or `docker://` | Files inside running containers. |
| **Android (ADB)** | the `adb` drive or `adb://` | Connected Android devices. |
| **System** | the `sys` drive or `sys://` | Processes (with command line), services (start / stop) and installed programs; F8 ends a process or uninstalls a program (services and programs: Windows). |
| **Windows Registry** (Windows) | the `reg` drive or `reg://` | Hives and keys as folders, values as text files. |
| **Video preview (libVLC)** (Windows, Commander v0.0.49+) | F3 or Ctrl+Q on a video / audio file | Plays it in place: play/pause, seek, volume. |

![Options > Plugins: installed plugins with version, scheme and on/off switch](docs/screens/plugins-options.png)

The plugins are open source (MIT): [github.com/tantanu1/commander-plugins](https://github.com/tantanu1/commander-plugins).
The Video preview plugin bundles **libVLC** from the [VideoLAN](https://www.videolan.org/vlc/libvlc.html)
project, unmodified, under the GNU LGPL 2.1 or later; its `NOTICE.txt` lists the libraries, and
their source is attached to the same plugin release. VLC is a trademark of VideoLAN; this plugin
is not affiliated with or endorsed by VideoLAN.

- **Use and configure them:** [docs/INSTALL-PLUGINS.md](docs/INSTALL-PLUGINS.md)
- **Write your own** in C, C++, Rust, Zig, Go, Python or anything else:
  [docs/PLUGIN-DEV.md](docs/PLUGIN-DEV.md), the C header in [sdk/include](sdk/include) and
  examples in [sdk/examples](sdk/examples).
- **List it in the registry:** open a pull request at
  [commander-plugin-registry](https://github.com/tantanu1/commander-plugin-registry)
  ([index](https://tantanu1.github.io/commander-plugin-registry/index.toml)).

## Documentation

| | |
|---|---|
| [docs/INSTALL-PLUGINS.md](docs/INSTALL-PLUGINS.md) | Installing and setting up plugins |
| [docs/PLUGIN-DEV.md](docs/PLUGIN-DEV.md) | Plugin developer guide: ABI, manifest, settings, building, testing, packaging, registry |
| [sdk/](sdk) | C header and example plugins (C, Rust, Python) |

<details>
<summary><b>How releases are built</b> (maintainers)</summary>


This repository is the public home of Commander and its release pipeline; the application source
is built from a private repository. The workflow in `.github/workflows/release.yml` checks out a
tag of the source repo, builds Windows / Linux / macOS binaries and installers, and publishes them
under [Releases](../../releases). Plugins are built and released by
[commander-plugins](https://github.com/tantanu1/commander-plugins).

- **Automatic:** every 30 minutes a scheduled run builds the newest `v*` source tag that has no
  release here yet. If there is none, it exits quietly.
- **Manual:** Actions > `release` > Run workflow, enter a tag (e.g. `v0.0.7`). Re-running an
  existing tag re-uploads its assets. `dry_run` builds a branch without publishing.
- No `pull_request` triggers exist, so fork PRs never see the secret. No Actions cache is used, and
  uploaded artifacts expire after 1 day. Build logs are public.
- GitHub disables scheduled workflows after 60 days without commits to this repo; re-enable it in
  the Actions tab or run it manually.

**One-time setup, the `SOURCE_TOKEN` secret** (maintainer only): create a fine-grained token
(GitHub > Settings > Developer settings > Fine-grained tokens) with access to only the source
repository, **Contents: Read-only** and an expiry, then run
`gh secret set SOURCE_TOKEN -R tantanu1/public-commander`. Repository secrets are write-only,
masked in logs and not passed to workflows from forks. When the token expires, runs fail with a
clear error: repeat these steps.

</details>

## License

The app's license terms are in `LICENSE.txt`, shipped with every release. The plugins
([commander-plugins](https://github.com/tantanu1/commander-plugins)), the plugin SDK in [sdk/](sdk)
and this repository's build scripts are MIT. Third-party notices ship with every download.

---

<p align="center"><b>Like it? ⭐ Star the repo</b> so other power users can find it.<br>
Found a bug or missing a feature? <a href="https://github.com/tantanu1/public-commander/issues">Open an issue</a>.</p>
