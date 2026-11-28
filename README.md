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
| **Linux** (any distribution) | [AppImage](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-x86_64.AppImage) · [Flatpak](https://github.com/noe-av/Lira/releases/latest/download/Lira-linux-x86_64.flatpak) |
| **Arch Linux and CachyOS** | [With pacman](#arch-linux-and-cachyos) |
| **Android** | Coming soon |
| **Windows** | [Intel and AMD](https://github.com/noe-av/Lira/releases/latest/download/Lira-windows-x86_64-setup.exe) · [ARM](https://github.com/noe-av/Lira/releases/latest/download/Lira-windows-arm64-setup.exe) |
| **macOS** | Coming soon |
| **iPhone** | Coming soon |

### Arch Linux and CachyOS

Add Lira's repository once:

```bash
printf '\n[lira]\nSigLevel = Optional TrustAll\nServer = https://github.com/noe-av/Lira/releases/latest/download\n' | sudo tee -a /etc/pacman.conf
```

Then install it. New versions arrive with your system updates.

```bash
sudo pacman -Syu lira
```

## Why Lira

- **Every song looks different.** The screen takes on the colors of the cover and moves with the drums, the bass, the voice and the instruments.
- **Lyrics that sing along.** They follow the song as it plays, word by word when the lyrics allow it.
- **Offline, with nothing missing.** Download your music and take its lyrics, covers and visuals with you.
- **Always something to play.** Stations that change every day and new releases picked from your taste.
- **Move between your devices.** Send the music from one to another and control it from any of them, on your own network, no internet required.
- **Sound your way.** An equalizer and even volume from one song to the next.
- **All your music together.** Your server's library and the folders on your computer.

No ads. No subscriptions. Available in English and Spanish.

## License

Lira is free to use. It may not be sold, modified or redistributed without permission.
See the [license](LICENSE).

© 2026 Noe AV. All rights reserved.
