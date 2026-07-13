## Built-in Distro Art

**leenfetch** ships with ASCII art for many distributions. The correct art is auto-detected from your OS release information.

Over SSH, the remote machine's effective config decides which art and palette are used.

To manually select a distro art:

```bash
leenfetch --ascii_distro arch
leenfetch --ascii_distro debian
leenfetch --ascii_distro ubuntu
```

## Custom Logo

To use your own text logo or image:

1. Save your text logo to a file or pick an image path
2. Reference it in config or via CLI

```bash
leenfetch --custom_logo_path ~/my-art.txt
```

Or in config:

```jsonc
{
  "flags": {
    "custom_logo_path": "~/my-art.txt"
  }
}
```

If the path points to a PNG or JPEG, leenfetch renders it locally in supported terminals. Otherwise it falls back to the normal ASCII/logo renderer with a warning.

Set `logo_scale` in config to resize image logos. `1.0` keeps the original size. Smaller values shrink the logo and the info column stays aligned to the rendered width. Image logos are capped to a terminal-friendly maximum size.

If you pipe text into leenfetch, the piped logo takes priority over both `custom_logo_path` and `ascii_distro`.

## Color Palettes

Colors can be set to match the distro or custom indices:

```bash
leenfetch --ascii_colors distro
leenfetch --ascii_colors "1,2,3,4,5,6,7"
```

## Disabling ASCII Art

Set `custom_logo_path` to `""` or pipe an empty string to suppress the art:

```bash
echo "" | leenfetch
```

For SSH sessions, the remote config's `ascii_distro` and `ascii_colors` settings still apply, falling back to the remote built-in defaults if the config file is missing or invalid.
