All configuration flags can also be set via the command line for temporary overrides.

## Display & Formatting

| Flag | Description |
|------|-------------|
| `-v`, `--version` | Print version and exit |
| `-h`, `--help` | Show help and exit |
| `-l`, `--list-options` | List all config keys and values |
| `-i`, `--init` | Open the config chooser for a new config |
| `-r`, `--reinit` | Delete and regenerate config file |
| `--config <PATH>` | Use a custom config file |
| `--no-config` | Ignore config files, use built-in defaults |
| `--format <pretty\|json>` | Output format |
| `--print_config` | Print default config to stdout and exit |
| `--ascii_distro <NAME>` | Override ASCII art distro |
| `--ascii_colors <LIST>` | Override color palette |
| `--custom_logo_path <PATH>` | Custom ASCII art or image file |
| `--logo_scale <FLOAT>` | Scale image logos (1.0 = original size, capped to a terminal-friendly max) |
| `--color_blocks <GLYPH>` | Color swatch character |
| `--battery_display <MODE>` | Battery display mode |
| `--disk_display <MODE>` | Comma-separated `info`, `percentage`, `bar` parts |
| `--disk_subtitle <MODE>` | Disk label style |
| `--disk_percent <true\|false>` | Show disk percentage |
| `--disk_show <PATH>` | Which disks to display (comma-separated) |
| `--memory_unit <UNIT>` | Memory unit |
| `--package_managers <MODE>` | Package counter mode |
| `--uptime_shorthand <MODE>` | Uptime shorthand |
| `--os_age_shorthand <MODE>` | OS install age shorthand |
| `--distro_shorthand <MODE>` | OS detail level |
| `--cpu_temp <UNIT>` | CPU temperature unit (C, F, off) |
| `--cpu_cores <MODE>` | CPU count display: `full`, `core`, `thread`, or `off` |
| `--gpu_type <TYPE>` | Which GPU to show (all, dedicated, integrated) |
| `--kernel_shorthand <true\|false>` | Shorten kernel output |
| `--speed_shorthand <true\|false>` | Show CPU speed without decimals |

## Boolean Flags

Boolean options use a single flag with an explicit value:

```bash
leenfetch --cpu_speed true
leenfetch --shell_path false
leenfetch --memory_percent true
```

## Remote & Filters

| Flag | Description |
|------|-------------|
| `--ssh <HOST>...` | Fetch info from remote host(s) via SSH using the remote layout/config |
| `--only <LIST>` | Show only these modules (comma-separated) |
| `--hide <LIST>` | Hide these modules (comma-separated) |
| `--disable <LIST>` | Alias for `--hide` |
