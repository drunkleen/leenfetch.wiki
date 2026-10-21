| Module | Displays | Notes |
|--------|----------|-------|
| `title` | `user@hostname` | System hostname and current user |
| `distro` | OS name, version, architecture | Reads from `/etc/os-release` or registry |
| `kernel` | Kernel version | Linux: `/proc/sys/kernel/...`, Windows: registry |
| `os_age` | Time since OS installation | |
| `uptime` | System uptime | |
| `cpu` | Model, physical cores, logical threads, frequency, speed, temperature | `cpu_cores` controls core/thread output |
| `memory` | Total, used, percentage | Supports kiB/miB/GiB units |
| `gpu` | Graphics card model and driver | `gpu_brand` formats AMD/NVIDIA vendor labels; Linux: sysfs, Windows: setupapi |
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
