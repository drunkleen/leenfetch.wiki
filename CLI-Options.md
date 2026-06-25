# CLI Options

All configuration flags can also be set via the command line for temporary overrides.

## Display & Formatting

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

## Boolean Flags

Boolean options use a single flag with an explicit value:

```bash
leenfetch --cpu-speed true
leenfetch --shell-path false
leenfetch --memory-percent true
```

## Remote & Filters

| Flag | Description |
|------|-------------|
| `--ssh <HOST>...` | Fetch info from remote host(s) via SSH |
| `--only <LIST>` | Show only these modules (comma-separated) |
| `--hide <LIST>` | Hide these modules (comma-separated) |
