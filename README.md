# Hollywood (Balanced Grid Edition)

A drop-in replacement for Dustin Kirkland's launcher script (`bin/hollywood`). Designed for Raspberry Pi and modern Linux terminals, it keeps the original `/lib/hollywood` widget directory and CLI flags while fixing tiny pane errors, runaway CPU load, and orphaned background processes.

## What's Improved Over the Original
* **Balanced Screen Geometry:** Replaces random recursive splits with a structured 2x2 grid and randomized quadrant subdivisions (`2`, `4`, `6`, or `8` panes), eliminating unreadable slivers and *"needs more lines"* widget errors.
* **Smart CPU Scaling:** Automatically sets pane count to `2 × CPU cores` (capped at `8` panes max) to prevent screen crowding and high thermal load.
* **Automatic CPU & I/O Throttling:** Runs widgets with `nice -n 19` and `ionice -c 3`, and automatically caps each widget's process tree to `15%` CPU if `cpulimit` is installed.
* **Clean Process Tree Teardown:** Isolates every widget in its own process group (`setsid`) and terminates the entire process tree on every redraw and exit—preventing child programs (`cc1`, `openssl`, `apg`, `cmatrix`, etc.) from pegging your CPU in the background after quitting.
* **Zero-Prefix Hotkeys:** Press `r` to re-randomize the grid immediately or `q` to quit cleanly without needing `tmux`/`byobu` prefix keys.
* **Modern `tmux` Compatibility:** Uses `-l 50%` split sizing and explicit session dimensions for full compatibility with `tmux 3.4+` (Ubuntu 24.04) as well as Raspberry Pi OS.

## Prerequisites
Each script inside `lib/hollywood/` is a small wrapper that invokes standard Linux CLI programs.
If a specific utility isn't installed on your Raspberry Pi, that widget will simply fail silently or show a brief "command not found" message until the next rotation.

**Common Widget Dependencies to Install on Raspberry Pi OS**
To make sure all remaining widgets in lib/hollywood/ render properly, ensure these packages are installed:
```bash
sudo apt install apg atop bmon cmatrix ccze hollywood-wallpapers htop iotop speedometer tree
```
* `tmux` (or `byobu`) installed:
  ```bash
  sudo apt install tmux
  ```
* *(Optional, Recommended)* `cpulimit` to enforce per-widget CPU caps:
  ```bash
  sudo apt install cpulimit
  ```
* The standard `lib/hollywood/` widget directory located one level above `bin/hollywood` (matching the upstream repository layout).

## Installation

### Option 1: Drop into a Cloned `hollywood` Repository
Replace `bin/hollywood` in your local copy of the repository and make it executable:
```bash
chmod +x bin/hollywood
./bin/hollywood
```

### Option 2: Replace a System-Wide Installation
If you already have the `hollywood` package installed via `apt`:
```bash
sudo cp bin/hollywood /usr/bin/hollywood
sudo chmod +x /usr/bin/hollywood
hollywood
```

## Usage & Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `-d`, `--delay <sec>` | Seconds between automatic layout and widget rotations | `10` |
| `-s`, `--splits <2\|4\|6\|8>` | Number of balanced panes (`2`, `4`, `6`, or `8`) | `2 × CPU cores` (max `8`) |
| `-c`, `--cpu-limit <pct>` | Max CPU % per widget if `cpulimit` is installed (`0` to disable) | `15` |
| `-b`, `--byobu` | Launch via `byobu-tmux` instead of standard `tmux` | `false` |
| `-h`, `--help` | Display help message | — |

### Examples
* **Default run (auto-scales panes to CPU cores, 15% CPU cap per widget):**
  ```bash
  ./bin/hollywood
  ```
* **7-inch Raspberry Pi screen (6 panes, 10% CPU cap per widget, 15s rotation):**
  ```bash
  ./bin/hollywood -s 6 -c 10 -d 15
  ```
* **Launch using Byobu:**
  ```bash
  ./bin/hollywood -b
  ```

## Controls (While Running)
* **`r`** — Immediately re-randomize the pane layout and active widgets.
* **`q`** — Quit immediately, terminate all widget process groups, and close the session.

## Customization
By default, `mplayer`, `jp2a`, and `figlet` are excluded from rotation (personal preference). To adjust which widgets are skipped, edit the `EXCLUDE_WIDGETS` array at the top of `bin/hollywood`:
```bash
EXCLUDE_WIDGETS=("mplayer" "jp2a" "figlet")
```

## License
Compatible with the upstream [Apache License 2.0](https://apache.org) used by `hollywood`.
