# ASCII Art & Theming

## Built-in Distro Art

**leenfetch** ships with ASCII art for many distributions. The correct art is auto-detected from your OS release information.

Over SSH, the remote machine's effective config decides which art and palette are used.

To manually select a distro art:

```bash
leenfetch --ascii_distro arch
leenfetch --ascii_distro debian
leenfetch --ascii_distro ubuntu
```

## Custom ASCII Art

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

## Color Palettes

Colors can be set to match the distro or custom indices:

```bash
leenfetch --ascii_colors distro
leenfetch --ascii_colors "1,2,3,4,5,6,7"
```

## Disabling ASCII Art

Set `custom_ascii_path` to `""` or pipe an empty string to suppress the art:

```bash
echo "" | leenfetch
```

For SSH sessions, the remote config's `ascii_distro` and `ascii_colors` settings still apply, falling back to the remote built-in defaults if the config file is missing or invalid.
