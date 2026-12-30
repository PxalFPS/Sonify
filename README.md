<p align="center">
  <img src="images/banner.png" alt="Sonify. Your music. At native speed.">
</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Sonify/releases/latest/download/Sonify-Setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-8245E6?style=for-the-badge" height="42" alt="Download Sonify for Windows"></a>
</p>

<p align="center">Windows 10 and 11, 64-bit · about 43 MB · no administrator rights needed</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Sonify/releases/download/v0.1.1/Sonify-launch-4K60.mp4"><img src="images/launch.webp" width="960" alt="Sonify's launch video: the logo, the app window, the command palette, colour themes, picking a speaker and the mini player"></a>
</p>

<p align="center"><a href="https://github.com/PxalFPS/Sonify/releases/download/v0.1.1/Sonify-launch-4K60.mp4">Download the launch video in 4K, with sound</a> (30 seconds, 115 MB)</p>

![A playlist in Sonify, with the page taking its colours from the cover](images/playlist.png)

Sonify is a desktop player for your Spotify account, written in Rust. Its window is drawn straight by your graphics card, so there's no web page pretending to be an app. Playing music needs Spotify Premium.

## What it does

- **Your whole library.** Playlists, folders, Liked Songs, albums, artists and podcasts, with search, sorting, filters and drag and drop.
- **Your own songs.** Add MP3 and FLAC files, or drop them on the window, and they play, queue and show their covers and lyrics like the rest. Put them in your playlists beside Spotify songs.
- **Four looks.** Glass that bends the cover behind it, Mist panels that float over the music's colours, Solid, or Capsule. Add nineteen colour themes, or make your own.
- **Yours to change.** Accents, corners, spacing, sizes, fonts and layouts, with one button to put it all back.
- **Command palette.** Press `Ctrl+K` and type a few letters to reach any song, playlist, device, setting or command. `volume 40` works too.
- **Lyrics, queue and equalizer.** Lyrics follow the song, in the side panel or across the whole window. Drag songs in the queue to change what plays next.
- **Mini player.** Press `Ctrl+M` for a small strip or a large cover that stays on top. Winamp and Windows Media Player skins work as well.
- **Plays where you want.** On this PC, or on your phone, speakers and TV through Spotify Connect.
- **Gaming mode.** Sonify does less in the background, and can switch it on by itself when a game fills the screen.
- **Keyboard shortcuts.** Change any of them, and use them while Sonify is in the background.
- **Your sign-in stays yours.** You sign in on Spotify's own page. Sonify never sees your password, and the sign-in is kept in Windows Credential Manager.
- **Automatic updates.** Sonify looks for a new version when it starts and every hour, and shows an **Update** button at the top.

<table>
  <tr>
    <td><img src="images/home.png" alt="Sonify's Home page"></td>
    <td><img src="images/lyrics.png" alt="Lyrics following the song"></td>
  </tr>
  <tr>
    <td><img src="images/capsule.png" alt="The Capsule look"></td>
    <td><img src="images/settings.png" alt="The Appearance settings, with colour themes"></td>
  </tr>
</table>

## Install

1. [Download Sonify-Setup.exe](https://github.com/PxalFPS/Sonify/releases/latest/download/Sonify-Setup.exe) and open it.
2. Sonify isn't code signed yet, so Windows may say **Windows protected your PC**. Select **More info**, then **Run anyway**.
3. Pick what you want and press **Install**. Sonify is then on your desktop, in the Start menu and in the Windows search bar.
4. Open it and press **Connect Spotify**. The first time, Spotify has you add Sonify to your own account as an app. It costs nothing extra, takes a minute or two, and Sonify shows what to put in each box.

To remove Sonify, use **Settings → Apps** in Windows. You choose whether your sign-in and settings go too.

<p align="center">
  <img src="images/installer.png" width="720" alt="The Sonify installer, with switches for a desktop icon and starting with Windows, and a choice of look">
</p>

Would you rather not install anything? The [latest release](https://github.com/PxalFPS/Sonify/releases/latest) also has a portable zip that keeps its settings in its own folder.

<details>
<summary>Check your download</summary>

Run this in PowerShell from the folder with the file:

```powershell
Get-FileHash .\Sonify-Setup.exe
```

Version 0.1.5 should show:

```
ba0027ffa6ba24c4a870f6bb4ad359366fc8979246ecdf7a0aa409a9c1722206
```

</details>

## Good to know

- This is an early version, tested on Windows 11. It's built for Windows 10 too, but hasn't been tried on one yet.
- To play on this PC, Sonify uses Soloist, Spotify's own player for other apps, or a built-in open-source player. Spotify can refuse songs to the built-in one, so Soloist is the better choice. The built-in one always plays your own files, and the equalizer works only with it.
- Spotify limits what new apps may read, so some of its own playlists and recommendations may be missing.
- You need Spotify Premium, both to play and because Spotify asks for it when you add an app to your account.

Found a problem? [Open an issue](https://github.com/PxalFPS/Sonify/issues) and say which version of Windows you use.

## Credits and licence

Sonify is built on [Spotifast](https://github.com/crmne/spotifast) by Carmine Paolino, with interface ideas and twelve colour themes from [Rustify](https://github.com/Davidonchik/rustify). Both are MIT licensed, and so is Sonify. The Glass look's shader comes from [rust-glass](https://github.com/MasterKPG/rust-glass) by Mohammad Amara, MIT or Apache-2.0. See [LICENSE](LICENSE) and the [third-party notices](THIRD_PARTY_NOTICES.md).

The songs and covers in the pictures and the launch video are sample data.

Sonify is an independent project. It isn't made by, linked to or endorsed by Spotify AB. Spotify is a trademark of Spotify AB.
