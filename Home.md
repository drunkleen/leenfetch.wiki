[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TEST](https://github.com/drunkleen/leenfetch/actions/workflows/ci.yml/badge.svg)](https://github.com/drunkleen/leenfetch/actions/workflows/ci.yml)
[![Build](https://github.com/drunkleen/leenfetch/actions/workflows/build-check.yml/badge.svg)](https://github.com/drunkleen/leenfetch/actions/workflows/build-check.yml)
[![Release](https://github.com/drunkleen/leenfetch/actions/workflows/release.yml/badge.svg)](https://github.com/drunkleen/leenfetch/actions/workflows/release.yml)
[![Crates.io](https://img.shields.io/crates/v/leenfetch)](https://crates.io/crates/leenfetch)
[![GitHub all releases](https://img.shields.io/github/downloads/drunkleen/leenfetch/total?logo=github)](https://github.com/drunkleen/leenfetch/releases)
[![Crates.io Downloads](https://img.shields.io/crates/d/leenfetch?logo=rust)](https://crates.io/crates/leenfetch)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/drunkleen/leenfetch)

A fast, minimal, and customizable system information tool for the terminal — written in Rust. Your alternative to Neofetch.

---

## Quick Install

**Linux:**
```bash
curl -sSfL https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.sh | sudo sh
```

**Windows (PowerShell):**
```powershell
iex (iwr https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.ps1).Content; Install-Leenfetch
```

> See the [[Installation]] page for manual install methods on Arch/Debian/RPM/Windows, building from source, and cross-compilation.

## Update

**Linux:**
```bash
curl -sSfL https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.sh | sudo sh -s -- --update
```

**Windows (PowerShell):**
```powershell
iex (iwr https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.ps1).Content; Install-Leenfetch -Update
```

---

## Key Features

- **Blazing fast** — written in Rust, parallel module collection via rayon
- **Customizable** — single JSONC config file with inline comments
- **Modular** — enable, disable, or reorder output modules freely
- **Custom logos** — point `custom_logo_path` at text or image files; image logos support `logo_scale` and a terminal-friendly size cap
- **SSH Remote Fetching** — query remote machines and render with the remote config/layout
- **JSON Output** — machine-readable output for scripting and dashboards
- **Piped ASCII Art** — use any text as the logo; piped input overrides configured logos
- **Hardware labels** — choose CPU core/thread detail and full, short, or hidden AMD/NVIDIA GPU vendor labels
- **Cross-Platform** — Linux (x86_64, ARM64) and Windows (x86_64)

---

## Documentation

| Page | Description |
|------|-------------|
| [[Installation]] | All install methods: AUR, Debian, RPM, Windows, crates.io, source, cross-compilation |
| [[Quick-Start]] | First run, `--init`, `--reinit`, basic usage |
| [[Configuration]] | Config file location, flags reference, modules section, logo override |
| [[CLI-Options]] | Complete list of command-line flags |
| [[Output-Formats]] | Pretty and JSON output formats |
| [[SSH-Remote]] | Fetching system info over SSH with remote config/layout |
| [[Piped-Input]] | Using piped text as ASCII logo |
| [[Module-Reference]] | All built-in modules and what they display |
| [[ASCII-Art-and-Theming]] | Distro art, custom logos, color palettes |
| [[Troubleshooting]] | Common issues and solutions |
| [[Support]] | Community and financial support |
