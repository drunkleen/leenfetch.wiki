**leenfetch** can use piped text as the ASCII logo:

```bash
echo "Rustacean" | leenfetch
```

More creative examples:

```bash
fortune | cowsay | leenfetch
```

When piped input is detected, it replaces both the auto-detected and configured logo, including any `custom_logo_path` set in config or via CLI. Pipe input has the highest priority: pipe -> flags -> config. The system information continues to display normally below the custom logo.

