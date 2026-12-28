<p align="center">
  <img src="docs/brand/lira-app-icon.png" width="128" alt="Lira logo">
</p>

<h1 align="center">Lira</h1>

<p align="center"><strong>Your music, alive.</strong></p>

<p align="center">
  A free music player for your own music server, made so that your library
  is as good to watch as it is to hear.
</p>

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.webp" width="100%" alt="Home">
</p>

<p align="center">
  <img src="docs/screenshots/new-releases.webp" width="100%" alt="New releases">
</p>

<p align="center">
  <img src="docs/screenshots/player-lyrics.webp" width="100%" alt="The player with lyrics">
</p>

<p align="center">
  <img src="docs/screenshots/player-queue.webp" width="100%" alt="The player with the queue">
</p>

<p align="center"><sub>The artists, covers and lyrics shown are made up.</sub></p>

## Download

| System | Download |
| --- | --- |
| **Android** (8 or later) | [APK](https://github.com/noe-av/Lira/releases/latest/download/Lira-android.apk) |
| **Windows** | [Intel and AMD](https://github.com/noe-av/Lira/releases/latest/download/Lira-windows-x86_64-setup.exe) · [ARM](https://github.com/noe-av/Lira/releases/latest/download/Lira-windows-arm64-setup.exe) |
| **Debian, Ubuntu and relatives** | [.deb](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-amd64.deb) |
| **Fedora and relatives** | [.rpm](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-x86_64.rpm) |
| **Arch Linux and CachyOS** | [With pacman](#arch-linux-and-cachyos) |
| **Any Linux** | [Flatpak](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-x86_64.flatpak) · [AppImage](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-x86_64.AppImage) |
| **macOS** | Coming soon |
| **iPhone** | Coming soon |

### Debian, Ubuntu and relatives

From the folder with the download (Debian 13, Ubuntu 24.04 or later):

```bash
sudo apt install ./Lira-linux-amd64.deb
```

### Fedora and relatives

```bash
sudo dnf install ./Lira-linux-x86_64.rpm
```

### Arch Linux and CachyOS

pacman only looks in the repositories it knows about, so add Lira's once:

```bash
printf '\n[lira]\nSigLevel = Optional TrustAll\nServer = https://github.com/noe-av/Lira/releases/latest/download\n' | sudo tee -a /etc/pacman.conf
```

Then install it:

```bash
sudo pacman -Syu lira
```

## Keyboard shortcuts

On Linux. Hover over a button to see its key.

| Key | Does |
| --- | --- |
| Space | Play or pause |
| ← and → | Previous and next song |
| ↑ and ↓ | Volume up and down |
| M | Mute |
| Enter or / | Search |
| Esc | Close the full player |

## Updates

Lira updates the way programs do on your system.

| Installed with | New versions arrive |
| --- | --- |
| pacman | With `sudo pacman -Syu`, or your update tool such as `cachy-update` |
| apt | With `sudo apt update` and `sudo apt upgrade`, or your software center |
| dnf | With `sudo dnf upgrade`, or your software center |
| Flatpak | With `flatpak update`, or your software center |
| AppImage | With AppImageUpdate, or download the new one |
| Windows | On their own |
| Android | When you press **Update**, at the top of Settings |

Your data and downloads stay.

## Why Lira

- **Every song looks different.** The screen takes on the colors of the cover and moves with the drums, the bass, the voice and the instruments. The bar at the bottom carries the same drifting colors and softens with the music.
- **Lyrics that sing along.** They follow the song as it plays, word by word when the lyrics allow it.
- **Offline, with nothing missing.** Download your music and take its lyrics, covers and visuals with you.
- **Always something to play.** Stations that change every day and new releases picked from your taste.
- **Move between your devices.** Send the music from one to another and control it from any of them, on your own network, no internet required. Songs only one of them has travel too.
- **Open any song.** A download or a voice note plays in Lira straight away, without adding it to your library.
- **Sound your way.** An equalizer and even volume from one song to the next.
- **All your music together.** Your server's library and the folders on your computer, or just a folder with no server at all.
- **Light on your computer.** On Linux, Lira is a native app that keeps its memory and processor use low, even with a large library.

No ads. No subscriptions. Available in English and Spanish.

## License

Lira is free to use. It may not be sold, modified or redistributed without permission.
See the [license](LICENSE).

© 2026 Noe AV. All rights reserved.
