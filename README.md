<div align="center">

# Tare Surf Desktop

**Your browser profiles and AI agents, running on your own computer.**

[Download](https://surf.tareai.com/download) · [Latest release](https://github.com/TareAILabs/tare-surf-desktop/releases/latest) · [Tare Surf](https://surf.tareai.com)

</div>

Tare Surf Desktop runs your browser profiles — and your TareAI workflows' browser steps — on your own computer: free,
on your own connection, and you can watch them work.

## Download

Get the installer for your computer at **[surf.tareai.com/download](https://surf.tareai.com/download)**, or from the
[latest release](https://github.com/TareAILabs/tare-surf-desktop/releases/latest):

| Your computer                         | Installer                                              |
| ------------------------------------- | ------------------------------------------------------ |
| Windows (64-bit)                      | `Tare.Surf_…_x64-setup.exe`                            |
| Mac with Apple silicon (M1 and later) | `Tare.Surf_…_aarch64.dmg`                              |
| Mac with Intel chip                   | `Tare.Surf_…_x64.dmg`                                  |
| Linux (64-bit)                        | `Tare.Surf_…_amd64.AppImage` or `…_amd64.deb` / `.rpm` |

Requires Windows 10 or later, or macOS 11 or later. Not sure which Mac you have? Apple menu → **About This Mac**:
"Chip: Apple M…" is Apple silicon.

## Get started

1. Install Tare Surf, then open it:
   - **Windows:** run the `-setup.exe` installer.
   - **Mac:** open the `.dmg` and drag **Tare Surf** to Applications.
   - **Linux:** install the `.deb` (`sudo apt install ./Tare.Surf_…_amd64.deb`) or `.rpm`, or make the `.AppImage`
     executable (`chmod +x Tare.Surf_…_amd64.AppImage`) and run it.
2. Choose **Sign in** and confirm with your TareAI account in your browser.
3. That's it: your computer appears in TareAI's workflow editor and in Tare Surf, under Devices. Keep Tare Surf running
   (it waits in the menu bar or system tray) for runs to use it.

Without signing in it still keeps local profiles on this computer only, encrypted — no account needed.

## Updates

Tare Surf updates itself. Every update is signed, and the app installs only updates whose signature it verifies.

## Verify your download

Each release lists every file's SHA-256 in `SHA256SUMS.txt`. In the folder you downloaded to:

```powershell
# Windows
(Get-FileHash .\Tare.Surf_…_x64-setup.exe -Algorithm SHA256).Hash
```

On Windows, compare the printed hash with the file's line in `SHA256SUMS.txt`.

```bash
# Mac
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Security

Found a vulnerability? Please report it privately — see [SECURITY.md](SECURITY.md).

---

This repository publishes Tare Surf Desktop's releases; it holds no source code.
© TareAI. All rights reserved.
