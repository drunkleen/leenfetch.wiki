## Pretty (default)

Human-readable terminal output with a logo, color blocks, and aligned key-value pairs.

When using `--ssh`, the remote machine's effective config controls the rendered layout, logo, and colors.

```
       _,met$$$$$gg.          ╭─────────────────────System─────────────────────╮
    ,g$$$$$$$$$$$$$$$P.       │ ╭: anakin@100.108.204.22
  ,g$$P"        """Y$$.".     │ ├: Debian GNU/Linux
 ,$$P'              `$$$.     │ ├: 6.12.87+rpt-rpi-2712
',$$P       ,ggs.     `$$b:   │ ├󰏖: 1221 (dpkg, rpm)
`d$$'     ,$P"'   .    $$$    │ ├: zsh 5.9
 $$P      d$'     ,    $$P    │ ╰: ●●●●●●●●
 $$:      $$.   -    ,d$$'    ╰────────────────────────────────────────────────╯
 $$;      Y$b._   _,d$P'      ╭────────────────────Hardware────────────────────╮
 Y$$.    `.`"Y$$$$P"'         │ ╭: Raspberry Pi 5 Model B Rev 1.1
 `$$b      "-.__              │ ├: Raspberry Pi 5 Model B Rev 1.1 (4) [37.0°C]
  `Y$$                        │ ├: vc4-drm
   `Y$$.                      │ ├: v3d [Integrated]
     `$$b.                    │ ├󰋊: 110.4G / 233.2G
       `Y$$b.                 │ ╰: 2435.7MiB / 16219.0MiB (15%)
          `"Y$b._             ╰────────────────────────────────────────────────╯
              `""             ╭───────────────────Age/Uptime───────────────────╮
                              │ ╭󱦟 OS Age 365 days
                              │ ╰󱫐 Uptime 1d 23h 11m
                              ╰────────────────────────────────────────────────╯
                              
                              
                              
                              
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
