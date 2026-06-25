# Piped Input

**leenfetch** can use piped text as the ASCII logo:

```bash
echo "Rustacean" | leenfetch
```

More creative examples:

```bash
fortune | cowsay | leenfetch
```

When piped input is detected, it replaces both the auto-detected and configured ASCII art. The system information continues to display normally below the custom art.
