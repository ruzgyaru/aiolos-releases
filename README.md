# Aiolos builds

Builds of [Aiolos](https://aiolos.ruz.one), a native Spotify client with word-synced lyrics.
This repository only holds the releases; there is no source code here.

Aiolos is in beta, so expect a few rough edges. macOS is the main target; Windows and Linux are
newer.

## Install

macOS and Linux:

```sh
curl -fsSL https://aiolos.ruz.one/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://aiolos.ruz.one/install.ps1 | iex
```

The installers check every download against `SHA256SUMS`. Later versions install from inside the
app, and running the same line again updates it too.

## Builds

Everything is on the [latest release](https://github.com/ruzgyaru/aiolos-releases/releases/latest).

| File | For |
|---|---|
| `Aiolos-macos.zip` | macOS 13 or later on Apple silicon |
| `Aiolos-Setup.exe` | 64-bit Windows; open it and Aiolos installs itself |
| `Aiolos-windows-x64.zip` | The same Windows app, zipped |
| `Aiolos-linux-x64.tar.gz` | Linux x64 with glibc 2.35 or later, Vulkan, and Wayland or X11 |
| `Aiolos-linux-arm64.tar.gz` | Linux arm64, same requirements |

Intel Macs are not supported, because Spotify has no player for them. Windows on Arm runs the x64
build under emulation.

## The first time you open it

The builds are not notarized by Apple or code-signed for Windows yet, so a file downloaded with a
browser can be stopped the first time:

- **macOS:** open System Settings > Privacy & Security and choose Open Anyway. Installed with the
  terminal line above, it opens normally.
- **Windows:** if SmartScreen shows up, choose More info > Run anyway.

## What you need

- Spotify Premium.
- A Soloist API key from
  [Spotify's developer dashboard](https://developer.spotify.com/dashboard/soloist). Aiolos asks for
  it on first launch and explains the steps.

Aiolos is an unofficial client and is not affiliated with Spotify.
