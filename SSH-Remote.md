# Remote Fetching over SSH

Fetch system info from remote machines and render it locally:

```bash
leenfetch --ssh user@server.example.com
leenfetch --ssh user@server:port
leenfetch --ssh user@server1 --ssh user@server2
```

## How It Works

1. **leenfetch** connects via your system SSH client
2. Runs `leenfetch` on the remote host
3. The remote host returns its effective config plus system info
4. Parses the remote payload
5. Renders locally with the remote host's logo, colors, and layout

## Requirements

- The remote host must have `leenfetch` installed and available in `PATH`
- Your SSH config/agent is used for authentication
- A short connect timeout is applied
- If the remote config file is missing or invalid, the remote built-in defaults are used
- Image logos are local-only; when the remote config points at an image, leenfetch falls back to the normal ASCII/logo renderer locally

## JSON Mode with SSH

Combine `--ssh` with `--format json` for script-friendly multi-host output. Each host produces one JSON object:

```bash
leenfetch --ssh user@server1 --ssh user@server2 --format json
```

The remote host's logo, colors, and layout come from the remote machine's effective config.
