## Missing or Incorrect Data

- **CPU model shows "Unknown"** — the system might not have a standard `/proc/cpuinfo`. ARM devices may report from device-tree instead, which is normal.
- **GPU not detected** — ensure the appropriate drivers are installed. For Linux, `lspci` should show the hardware. For Windows, DirectX must be available.
- **Package count is empty** — **leenfetch** reads from system package databases. Ensure you have dpkg, pacman, or rpm installed as appropriate.
- **Battery not showing** — only shown when a battery is detected. Desktop systems without batteries will not display this module.
- **Shell not detected** — **leenfetch** checks `$SHELL` environment variable and `/etc/passwd`. On Windows it checks the registry and process listing.

## Config Parse Errors

If your `config.jsonc` has a syntax error, **leenfetch** falls back to built-in defaults and prints an error message. Check the file for:

- Missing commas between key-value pairs
- Trailing commas after the last entry
- Unmatched braces or brackets
- Missing quotes around string keys

For 1.4.3, `cpu_cores` and `gpu_brand` use strings rather than booleans:

```jsonc
"cpu_cores": "full", // "full", "core", "thread", "off"
"gpu_brand": "short" // "full", "short", "off"
```

## Image Logo Issues

- **Image does not render** — `custom_logo_path` image rendering is local-only and requires a kitty-compatible terminal. On unsupported terminals, leenfetch prints a warning and falls back to the normal ASCII/logo renderer.
- **Image looks too small or leaves a gap** — lower `logo_scale` values shrink the image logo and the info column follows the rendered width. Raise `logo_scale` if you want a larger logo, up to the built-in cap.
- **Piped logo not showing** — piped input wins over `custom_logo_path` and `ascii_distro`. If you expected the pipe to appear, make sure stdin is actually being passed through the command pipeline.
- **Wrong file type** — only PNG and JPEG files are treated as images; everything else is read as text.

## SSH Connection Issues

- Ensure `leenfetch` is installed on the remote host
- Verify SSH authentication works independently (`ssh user@host`)
- The remote `leenfetch` must be in `PATH` for the SSH user
- Check that port forwarding or firewalls are not blocking the connection
- SSH rendering uses the remote machine's config and layout; if the remote config is missing or invalid, built-in defaults are used on the remote host

## Windows-Specific Issues

- **Antivirus false positives** — **leenfetch** is a read-only tool. If your AV flags it, add an exclusion for the binary.
- **Terminal encoding** — Ensure your terminal supports UTF-8 for proper color block rendering.
- **PowerShell execution policy** — If running the `.exe` from a script, you may need `Unrestricted` or `RemoteSigned` policy.

## Permission Issues

**leenfetch** reads system files like `/proc/cpuinfo`, `/sys/class/dmi/id/`, and `/var/lib/dpkg/status`. These are typically world-readable. If any module shows missing data, check:

```bash
cat /proc/cpuinfo          # should show CPU info
ls /sys/class/dmi/id/     # should list DMI data
```

If files are missing, your system may not expose them (containers, WSL, etc.).
