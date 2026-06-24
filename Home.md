# LeenFetch Wiki

A fast, minimal, and customizable system information tool for the terminal — written in Rust.

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Installation](#2-installation)
- [3. Quick Start](#3-quick-start)
- [4. Configuration](#4-configuration)
- [5. CLI Options](#5-cli-options)
- [6. Output Formats](#6-output-formats)
- [7. Remote Fetching over SSH](#7-remote-fetching-over-ssh)
- [8. Piped Input](#8-piped-input)
- [9. Module Reference](#9-module-reference)
- [10. ASCII Art & Theming](#10-ascii-art--theming)
- [11. Troubleshooting](#11-troubleshooting)
- [12. Support & Community](#12-support--community)

---

## 1. Introduction

LeenFetch is a system information tool that displays details about your machine — OS, kernel, CPU, GPU, memory, disk, shell, desktop environment, window manager, packages, and more — alongside a distribution logo or custom ASCII art.

### Key Features

- **Fast** — written in Rust, parallel module collection via rayon
- **Customizable** — single JSONC config file with inline comments for every option
- **Modular** — enable, disable, or reorder output modules freely
- **SSH Remote Fetching** — query remote machines and render locally
- **JSON Output** — machine-readable output for scripting and dashboards
- **Piped ASCII Art** — use any text as the logo (`echo "hello" | leenfetch`)
- **Cross-Platform** — Linux (x86_64, ARM64) and Windows (x86_64)

---

## 2. Installation

### Quick Install (Linux)

```bash
curl -sSfL https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.sh | sh
```

### Quick Install (Windows)

```powershell
iwr https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.ps1 | iex
```

### Update

```bash
# Linux
curl -sSfL https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.sh | sh -s -- --update

# Windows (PowerShell)
iwr https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.ps1 | iex; Install-LeenFetch -Update
```

---

### Arch Linux (via AUR)

```bash
yay -S leenfetch
```

or manually:

```bash
git clone https://aur.archlinux.org/leenfetch.git
cd leenfetch
makepkg -si
```

### Debian / Ubuntu (via .deb)

```bash
VER=$(curl -s https://api.github.com/repos/drunkleen/leenfetch/releases/latest | grep tag_name | cut -d '"' -f 4)
ARCH=$(dpkg --print-architecture)
wget "https://github.com/drunkleen/leenfetch/releases/download/$VER/leenfetch-${VER#v}-debian-$ARCH.deb"
sudo dpkg -i leenfetch-*.deb
```

### Fedora / RHEL (via .rpm)

```bash
VER=$(curl -s https://api.github.com/repos/drunkleen/leenfetch/releases/latest | grep tag_name | cut -d '"' -f 4)
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && RPM_ARCH="x86_64" || RPM_ARCH="aarch64"
wget "https://github.com/drunkleen/leenfetch/releases/download/$VER/leenfetch-${VER#v}-rhel-$RPM_ARCH.rpm"
sudo rpm -i leenfetch-*.rpm
```

### Windows (via .zip)

```powershell
$VER = (Invoke-RestMethod https://api.github.com/repos/drunkleen/leenfetch/releases/latest).tag_name
$FILE = "leenfetch-$($VER.Substring(1))-windows-x86_64.zip"
Invoke-WebRequest -Uri "https://github.com/drunkleen/leenfetch/releases/download/$VER/$FILE" -OutFile $FILE
Expand-Archive $FILE -DestinationPath .
.\leenfetch.exe
```

### crates.io

```bash
cargo install leenfetch
```

### Build from Source

```bash
git clone https://github.com/drunkleen/leenfetch.git
cd leenfetch
cargo build --release
cp target/release/leenfetch ~/.local/bin/
```

### Cross-Compilation

Build for ARM64 Linux from an x86_64 machine:

```bash
cargo install cross --locked
cross build --release --target aarch64-unknown-linux-gnu
```

---

## 3. Quick Start

Run LeenFetch with no arguments to display system info with auto-detected ASCII art:

```bash
leenfetch
```

On first run it creates a default config file at `~/.config/leenfetch/config.jsonc`. You can force this with:

```bash
leenfetch --init
```

To restore defaults:

```bash
leenfetch --reinit
```

---

## 4. Configuration

The configuration file lives at:

| OS | Path |
|----|------|
| Linux | `~/.config/leenfetch/config.jsonc` |
| Windows | `C:\Users\<username>\AppData\Roaming\leenfetch\config.jsonc` |

The file uses **JSON with comments** (JSONC), so every option is documented inline. It has three top-level sections.

### flags section

Controls display and formatting behavior.

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `ascii_distro` | `"auto"` or distro name | `"auto"` | ASCII art selection |
| `ascii_colors` | `"distro"` or comma-separated color indices | `"distro"` | Palette for ASCII art and color swatches |
| `custom_ascii_path` | `""` or file path | `""` | Custom ASCII art file |
| `battery_display` | `"off"`, `"bar"`, `"infobar"`, `"barinfo"` | `"off"` | Battery meter style |
| `color_blocks` | any string | `"●"` | Character for the color preview |
| `cpu_brand` | `true`, `false` | `true` | Prefix CPU model with vendor name |
| `cpu_cores` | `true`, `false` | `true` | Show core/thread counts |
| `cpu_frequency` | `true`, `false` | `true` | Include advertised CPU frequency |
| `cpu_speed` | `true`, `false` | `true` | Include current CPU speed |
| `cpu_temp` | `"C"`, `"F"` | `"C"` | Temperature unit |
| `cpu_show_temp` | `true`, `false` | `false` | Toggle CPU temperature display |
| `de_version` | `true`, `false` | `true` | Append desktop environment version |
| `distro_display` | `"name"`, `"name_version"`, `"name_arch"`, `"name_model"`, `"name_model_version"`, `"name_model_arch"`, `"name_model_version_arch"` | `"name"` | OS detail level |
| `disk_display` | `"info"`, `"percentage"`, `"infobar"`, `"barinfo"`, `"bar"` | `"info"` | Disk usage presentation |
| `disk_subtitle` | `"name"`, `"dir"`, `"none"`, `"mount"` | `"dir"` | Disk label style |
| `memory_percent` | `true`, `false` | `true` | Show memory percentage |
| `memory_unit` | `"kib"`, `"mib"`, `"gib"` | `"mib"` | Memory unit preference |
| `package_managers` | `"off"`, `"on"`, `"tiny"` | `"tiny"` | Package counter verbosity |
| `shell_path` | `true`, `false` | `false` | Show full shell path |
| `shell_version` | `true`, `false` | `true` | Append shell version |
| `uptime_shorthand` | `"full"`, `"tiny"`, `"seconds"` | `"tiny"` | Uptime formatting |
| `os_age_shorthand` | `"full"`, `"tiny"`, `"seconds"` | `"tiny"` | OS install age formatting |

### modules section

The `modules` array (also accepted as `layout`) controls the order and content of the output. Entries are rendered top to bottom.

A module entry can be:

- A **string** — shortcut for a built-in module or `"break"` for a blank line

```jsonc
{ "modules": ["break", "title", "distro", "cpu", "memory", "colors"] }
```

- An **object** — allows customizing the label and format

```jsonc
{ "modules": [
    "break",
    { "type": "title", "key": "User" },
    { "type": "distro", "key": "OS" },
    { "type": "custom", "format": "== System ==" }
] }
```

Available module types: `title`, `distro`, `kernel`, `os_age`, `uptime`, `cpu`, `memory`, `gpu`, `disk`, `battery`, `shell`, `packages`, `de`, `wm`, `theme`, `song`, `colors`, `separator`, `custom`, `break`.

### logo section

Override the ASCII art source or padding:

```jsonc
{
  "logo": {
    "type": "file",
    "source": "~/.config/leenfetch/branding/logo.txt",
    "padding": { "top": 2, "right": 6, "left": 0 }
  }
}
```

If omitted, the auto-detected distro art is used.

---

## 5. CLI Options

All configuration flags can also be set via the command line for temporary overrides.

### Display & Formatting

| Flag | Description |
|------|-------------|
| `-v`, `--version` | Print version and exit |
| `-h`, `--help` | Show help and exit |
| `-l`, `--list-options` | List all config keys and values |
| `-i`, `--init` | Create default config file |
| `-r`, `--reinit` | Delete and regenerate config file |
| `--config <PATH>` | Use a custom config file |
| `--no-config` | Ignore config files, use built-in defaults |
| `--format <pretty\|json>` | Output format |
| `--ascii_distro <NAME>` | Override ASCII art distro |
| `--ascii_colors <LIST>` | Override color palette |
| `--custom_ascii_path <PATH>` | Custom ASCII art file |
| `--color-blocks <GLYPH>` | Color swatch character |
| `--battery-display <MODE>` | Battery display mode |
| `--disk-display <MODE>` | Disk display mode |
| `--disk-subtitle <MODE>` | Disk label style |
| `--memory-unit <UNIT>` | Memory unit |
| `--packages <MODE>` | Package counter mode |
| `--uptime <MODE>` | Uptime shorthand |
| `--os-age <MODE>` | OS install age shorthand |
| `--distro-display <MODE>` | OS detail level |
| `--cpu-temp-unit <UNIT>` | CPU temperature unit |

### Boolean Flags

Boolean options use a single flag with an explicit value:

```bash
leenfetch --cpu-speed true
leenfetch --shell-path false
leenfetch --memory-percent true
```

### Remote & Filters

| Flag | Description |
|------|-------------|
| `--ssh <HOST>...` | Fetch info from remote host(s) via SSH |
| `--only <LIST>` | Show only these modules (comma-separated) |
| `--hide <LIST>` | Hide these modules (comma-separated) |

---

## 6. Output Formats

### Pretty (default)

Human-readable terminal output with ASCII art, color blocks, and aligned key-value pairs.

### JSON

Machine-readable output for scripting, dashboards, or saving to files:

```bash
leenfetch --format json
```

Output is a JSON object with all system data. Use with `jq` for filtering:

```bash
leenfetch --format json | jq '.cpu'
```

---

## 7. Remote Fetching over SSH

Fetch system info from remote machines and render it locally:

```bash
leenfetch --ssh user@server.example.com
leenfetch --ssh user@server:port
leenfetch --ssh user@server1 --ssh user@server2
```

### How it works

1. LeenFetch connects via your system SSH client
2. Runs `leenfetch --format json` on the remote host
3. Parses the JSON output
4. Renders locally with the remote host's ASCII art and colors

### Requirements

- The remote host must have `leenfetch` installed and in `PATH`
- Your SSH config/agent is used for authentication
- A short connect timeout is applied

### JSON Mode with SSH

Combine `--ssh` with `--format json` for script-friendly multi-host output. Each host produces one JSON object:

```bash
leenfetch --ssh user@server1 --ssh user@server2 --format json
```

The remote host ASCII art and colors reflect the remote distro, while the layout comes from your local config.

---

## 8. Piped Input

LeenFetch can use piped text as the ASCII logo:

```bash
echo "Rustacean" | leenfetch
```

More creative examples:

```bash
fortune | cowsay | leenfetch
```

When piped input is detected, it replaces both the auto-detected and configured ASCII art. The system information continues to display normally below the custom art.

---

## 9. Module Reference

| Module | Displays | Notes |
|--------|----------|-------|
| `title` | `user@hostname` | System hostname and current user |
| `distro` | OS name, version, architecture | Reads from `/etc/os-release` or registry |
| `kernel` | Kernel version | Linux: `/proc/sys/kernel/...`, Windows: registry |
| `os_age` | Time since OS installation | |
| `uptime` | System uptime | |
| `cpu` | Model, cores, frequency, speed, temperature | Sanitizes model names, detects integrated GPU |
| `memory` | Total, used, percentage | Supports kiB/miB/GiB units |
| `gpu` | Graphics card model and driver | Linux: sysfs, Windows: setupapi |
| `disk` | Mount points, usage, percentage | Multi-mount support |
| `battery` | Charge level and status | Bar/infobar styles |
| `shell` | Shell name, path, version | |
| `packages` | Package count per manager | dpkg, pacman, rpm, flatpak, snap |
| `de` | Desktop environment and version | |
| `wm` | Window manager | |
| `theme` | GTK/Qt theme, icons, fonts | |
| `song` | Currently playing track | |
| `colors` | 16-color terminal swatch | |
| `custom` | User-defined text line | |
| `break` | Empty spacer line | |
| `separator` | Line separator | |

---

## 10. ASCII Art & Theming

### Built-in Distro Art

LeenFetch ships with ASCII art for many distributions. The correct art is auto-detected from your OS release information.

To manually select a distro art:

```bash
leenfetch --ascii_distro arch
leenfetch --ascii_distro debian
leenfetch --ascii_distro ubuntu
```

### Custom ASCII Art

To use your own art:

1. Save your ASCII art to a text file
2. Reference it in config or via CLI

```bash
leenfetch --custom_ascii_path ~/my-art.txt
```

Or in config:

```jsonc
{
  "flags": {
    "custom_ascii_path": "~/my-art.txt"
  }
}
```

### Color Palettes

Colors can be set to match the distro or custom indices:

```bash
leenfetch --ascii_colors distro
leenfetch --ascii_colors "1,2,3,4,5,6,7"
```

### Disabling ASCII Art

Set `custom_ascii_path` to `""` or pipe an empty string to suppress the art:

```bash
echo "" | leenfetch
```

---

## 11. Troubleshooting

### Missing or Incorrect Data

- **CPU model shows "Unknown"** — the system might not have a standard `/proc/cpuinfo`. ARM devices may report from device-tree instead, which is normal.
- **GPU not detected** — ensure the appropriate drivers are installed. For Linux, `lspci` should show the hardware. For Windows, DirectX must be available.
- **Package count is empty** — LeenFetch reads from system package databases. Ensure you have dpkg, pacman, or rpm installed as appropriate.
- **Battery not showing** — only shown when a battery is detected. Desktop systems without batteries will not display this module.
- **Shell not detected** — LeenFetch checks `$SHELL` environment variable and `/etc/passwd`. On Windows it checks the registry and process listing.

### Config Parse Errors

If your `config.jsonc` has a syntax error, LeenFetch falls back to built-in defaults and prints an error message. Check the file for:

- Missing commas between key-value pairs
- Trailing commas after the last entry
- Unmatched braces or brackets
- Missing quotes around string keys

### SSH Connection Issues

- Ensure `leenfetch` is installed on the remote host
- Verify SSH authentication works independently (`ssh user@host`)
- The remote `leenfetch` must be in `PATH` for the SSH user
- Check that port forwarding or firewalls are not blocking the connection

### Windows-Specific Issues

- **Antivirus false positives** — LeenFetch is a read-only tool. If your AV flags it, add an exclusion for the binary.
- **Terminal encoding** — Ensure your terminal supports UTF-8 for proper color block rendering.
- **PowerShell execution policy** — If running the `.exe` from a script, you may need `Unrestricted` or `RemoteSigned` policy.

### Permission Issues

LeenFetch reads system files like `/proc/cpuinfo`, `/sys/class/dmi/id/`, and `/var/lib/dpkg/status`. These are typically world-readable. If any module shows missing data, check:

```bash
cat /proc/cpuinfo          # should show CPU info
ls /sys/class/dmi/id/     # should list DMI data
```

If files are missing, your system may not expose them (containers, WSL, etc.).

---

## 12. Support & Community

- **GitHub Issues** — Report bugs and request features at [github.com/drunkleen/leenfetch/issues](https://github.com/drunkleen/leenfetch/issues)
- **GitHub Discussions** — Ask questions, share configs, and discuss ideas at [github.com/drunkleen/leenfetch/discussions](https://github.com/drunkleen/leenfetch/discussions)
- **Patreon** — Support development at [patreon.com/drunkleen](https://patreon.com/drunkleen)
- **Buy Me a Coffee** — Support at [buymeacoffee.com/drunkleen](https://buymeacoffee.com/drunkleen)
