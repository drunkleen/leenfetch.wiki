# Output Formats

## Pretty (default)

Human-readable terminal output with ASCII art, color blocks, and aligned key-value pairs.

When using `--ssh`, the remote machine's effective config controls the rendered layout, ASCII art, and colors.

```
       █████       DrunkLeen@myserver
      ███████      -----------------
     ███   ███     OS: Ubuntu 24.04
    ███████████    Kernel: 6.8.0-31-generic
   ████████████    Uptime: 2 days, 14 hours
  ███       ███    Packages: 1857 (dpkg)
 ███         ███   Shell: zsh 5.9
█████       █████  Resolution: 1920x1080
                    CPU: Intel i7-8550U (8)
                    GPU: Intel UHD Graphics 620
                    Memory: 7.4 GiB / 15.5 GiB
                    Disk (/): 45G / 234G (19%)
                    ● ● ● ● ● ● ● ● ● ● ● ● ● ● ● ●
```

## JSON

Machine-readable output for scripting, dashboards, or saving to files:

With `--ssh`, JSON mode still prints the remote system data, while pretty rendering uses the remote machine's config/layout.

```bash
leenfetch --format json
```

Output is a JSON object with all system data. Use with `jq` for filtering:

```bash
leenfetch --format json | jq '.cpu'
```
