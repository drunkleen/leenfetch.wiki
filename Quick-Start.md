# Quick Start

Run **leenfetch** with no arguments:

```bash
leenfetch
```

This displays your system information with the auto-detected distribution ASCII art and colors.

## First Run

On first run, **leenfetch** creates a default configuration file:

| OS | Config Path |
|----|-------------|
| Linux | `~/.config/leenfetch/config.jsonc` |
| Windows | `C:\Users\<username>\AppData\Roaming\leenfetch\config.jsonc` |

You can force config file creation without running the display:

```bash
leenfetch --init
```

## Restore Defaults

To delete the current config and regenerate it with defaults:

```bash
leenfetch --reinit
```

## Command-Line Help

```bash
leenfetch --help          # Show all CLI options
leenfetch --list-options  # Show all config keys and values
leenfetch --version       # Show installed version
```
