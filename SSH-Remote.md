# Remote Fetching over SSH

Fetch system info from remote machines and render it locally:

```bash
leenfetch --ssh user@server.example.com
leenfetch --ssh user@server:port
leenfetch --ssh user@server1 --ssh user@server2
```

## How It Works

1. **leenfetch** connects via your system SSH client
2. Runs `leenfetch --format json` on the remote host
3. Parses the JSON output
4. Renders locally with the remote host's ASCII art and colors

## Requirements

- The remote host must have `leenfetch` installed and available in `PATH`
- Your SSH config/agent is used for authentication
- A short connect timeout is applied

## JSON Mode with SSH

Combine `--ssh` with `--format json` for script-friendly multi-host output. Each host produces one JSON object:

```bash
leenfetch --ssh user@server1 --ssh user@server2 --format json
```

The remote host's ASCII art and colors reflect the remote distro, while the layout comes from your local config.
