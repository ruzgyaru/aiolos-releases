# Aiolos builds

Builds of [Aiolos](https://aiolos.ruz.one), a native Spotify client with word-synced lyrics.
This repository only holds the releases; there is no source code here.

Aiolos is in a closed beta. Expect rough edges.

## Install

macOS and Linux:

```sh
curl -fsSL https://aiolos.ruz.one/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://aiolos.ruz.one/install.ps1 | iex
```

Run the same line again to update. The installers check every download against `SHA256SUMS`.

## Builds

| File | For |
|---|---|
| `Aiolos-macos.zip` | macOS 13 or later, Apple Silicon and Intel |
| `Aiolos-windows-x64.zip` | Windows 10 and 11 (x64; Windows on Arm runs it under emulation) |
| `Aiolos-linux-x64.tar.gz` | Linux x64, glibc 2.35 or later, Vulkan, Wayland or X11 |
| `Aiolos-linux-arm64.tar.gz` | Linux arm64, same requirements |

The macOS build is not notarized yet. Installed from the terminal line above it opens normally;
downloaded with a browser, macOS blocks the first launch: open it once from
System Settings > Privacy & Security > Open Anyway.

## What you need

- Spotify Premium.
- A Soloist API key from [Spotify's developer dashboard](https://developer.spotify.com/dashboard).
  Aiolos asks for it on first launch and explains the steps.

Aiolos is not affiliated with Spotify.
