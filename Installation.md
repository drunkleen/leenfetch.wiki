# Installation

## Quick Install

**Linux:**
```bash
curl -sSfL https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.sh | sudo sh
```

**Windows (PowerShell):**
```powershell
iex (iwr https://raw.githubusercontent.com/drunkleen/leenfetch/master/install.ps1).Content; Install-Leenfetch -Update
```

The quick install scripts detect your distro, architecture, and glibc version automatically. For systems with glibc < 2.39, the script falls back to the fully static musl binary.

---

## Arch Linux (via AUR)

```bash
yay -S leenfetch
```

or manually:

```bash
git clone https://aur.archlinux.org/leenfetch.git
cd leenfetch
makepkg -si
```

## Debian / Ubuntu (via .deb)

```bash
VER=$(curl -s https://api.github.com/repos/drunkleen/leenfetch/releases/latest | grep tag_name | cut -d '"' -f 4)
ARCH=$(dpkg --print-architecture)
wget "https://github.com/drunkleen/leenfetch/releases/download/$VER/leenfetch-${VER#v}-debian-$ARCH.deb"
sudo dpkg -i leenfetch-*.deb
```

## Fedora / RHEL (via .rpm)

```bash
VER=$(curl -s https://api.github.com/repos/drunkleen/leenfetch/releases/latest | grep tag_name | cut -d '"' -f 4)
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && RPM_ARCH="x86_64" || RPM_ARCH="aarch64"
wget "https://github.com/drunkleen/leenfetch/releases/download/$VER/leenfetch-${VER#v}-rhel-$RPM_ARCH.rpm"
sudo rpm -i leenfetch-*.rpm
```

## Windows (via .zip)

```powershell
$VER = (Invoke-RestMethod https://api.github.com/repos/drunkleen/leenfetch/releases/latest).tag_name
$FILE = "leenfetch-$($VER.Substring(1))-windows-x86_64.zip"
Invoke-WebRequest -Uri "https://github.com/drunkleen/leenfetch/releases/download/$VER/$FILE" -OutFile $FILE
Expand-Archive $FILE -DestinationPath .
.\leenfetch.exe
```

## Linux (musl, static binary)

For systems with older glibc (< 2.39), download the fully static musl binary:

```bash
VER=$(curl -s https://api.github.com/repos/drunkleen/leenfetch/releases/latest | grep tag_name | cut -d '"' -f 4)
ARCH=$(uname -m)
[ "$ARCH" = "aarch64" ] && ARCH="aarch64" || ARCH="x86_64"
wget "https://github.com/drunkleen/leenfetch/releases/download/$VER/leenfetch-${VER#v}-linux-$ARCH-musl.tar.gz"
tar -xzf leenfetch-*.tar.gz
sudo install leenfetch /usr/local/bin/
```

The quick install script detects glibc version automatically and downloads the musl binary when needed.

## crates.io

```bash
cargo install leenfetch
```

## Build from Source

```bash
git clone https://github.com/drunkleen/leenfetch.git
cd leenfetch
cargo build --release
cp target/release/leenfetch ~/.local/bin/
```

## Cross-Compilation for ARM64

Build for ARM64 Linux from an x86_64 machine:

```bash
cargo install cross --locked
cross build --release --target aarch64-unknown-linux-gnu
```
