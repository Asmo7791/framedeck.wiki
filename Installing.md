Download the latest version from the **[Releases page](https://github.com/Asmo7791/framedeck/releases/latest)**.

| System | File to download |
|---|---|
| Mac with Apple silicon (M1 and newer) | `FrameDeck-<version>-mac-arm64.dmg` |
| Mac with Intel | `FrameDeck-<version>-mac-x64.dmg` |
| Windows 10/11 (most PCs) | `FrameDeck-<version>-windows-x64-setup.exe` |
| Windows on ARM (Surface Pro X, Snapdragon laptops) | `FrameDeck-<version>-windows-arm64-setup.exe` |
| Linux (most PCs) | `FrameDeck-<version>-linux-x64.AppImage`, or the `.deb` for Ubuntu/Debian |
| Raspberry Pi, 64-bit OS (Pi 4/5) | the `linux-arm64` `.deb` or `.AppImage` |
| Raspberry Pi, 32-bit OS | the `linux-armv7l` `.deb` |
| iPhone, iPad, Android | No download: see [[Tablets and Phones]] |

Portable `.zip` / `.tar.gz` versions are on the Releases page too.

## Mac

Needs macOS 12 Monterey or newer.

1. Open the `.dmg` and drag **FrameDeck** into **Applications**.
2. Open it. FrameDeck isn't notarized by Apple yet, so the first time macOS says it can't check it for malware. Click **Done**.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Or skip steps 2–3 by running this once in Terminal:

```
xattr -cr /Applications/FrameDeck.app
```

The first time you turn on network sharing, macOS asks whether FrameDeck may accept incoming connections. Click **Allow**. The **Now playing** widget asks for permission to see what Spotify or Music is playing.

## Windows

Run the `-setup.exe`. FrameDeck isn't signed yet, so if Windows says it protected your PC, click **More info → Run anyway**. When you turn on network sharing, allow FrameDeck through the Windows firewall if asked.

## Linux and Raspberry Pi

- `.deb` (Ubuntu, Debian, Raspberry Pi OS): `sudo apt install ./FrameDeck-….deb`
- `.AppImage`: `chmod +x FrameDeck-….AppImage`, then run it.

Use the `arm64` download on 64-bit Raspberry Pi OS (Pi 4 or 5 recommended) and the `armv7l` one on 32-bit Raspberry Pi OS. A Pi can also simply show a screen from another computer in a browser: see [[Raspberry Pi and Kiosks]].

## Where your layouts are stored

In FrameDeck's data folder: **Help → Open Data Folder**. Use **Export layout** to back up a screen to a file.
