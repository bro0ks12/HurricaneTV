<div align="center">

<img src="assets/brand-full.png" alt="HurricaneTV" width="360">

### A fast, good-looking IPTV player for Windows

Live TV, movies and series from your own provider, with a TV-style interface you can drive with just the keyboard or a remote.

<br>

<a href="https://github.com/bro0ks12/HurricaneTV/releases/latest">
  <img src="https://img.shields.io/badge/Download%20for%20Windows-0ea5e9?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" height="44">
</a>

<br><br>

<a href="https://github.com/bro0ks12/HurricaneTV/releases/latest"><img src="https://img.shields.io/github/v/release/bro0ks12/HurricaneTV?style=flat-square&label=latest&color=6366f1" alt="Latest version"></a>
<a href="https://github.com/bro0ks12/HurricaneTV/releases"><img src="https://img.shields.io/github/downloads/bro0ks12/HurricaneTV/total?style=flat-square&color=0ea5e9" alt="Downloads"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-334155?style=flat-square" alt="Windows 10 and 11">

<br><br>

<img src="assets/screenshots/home.png" alt="HurricaneTV home screen" width="900">

</div>

<br>

## Features

- **Bring your own provider.** Works with Xtream Codes accounts, M3U/M3U8 playlists (with XMLTV EPG) and Stalker/MAC portals.
- **Live TV with a TV guide.** Channel list with live preview, a full schedule for every channel and quick zapping by channel number.
- **Movies and series.** Posters, IMDb ratings, genres and descriptions, sorted by recent, A–Z, rating or year.
- **Continue watching.** Pick up any movie or episode where you left off.
- **Syncs with [Movexa](https://movexa.matechcorp.net/).** What you watch is marked as watched in your Movexa history automatically ([how it works](#movexa)).
- **Plays almost anything.** Audio formats Windows can't decode on its own (AC3, E-AC3, DTS, TrueHD) and HEVC video are converted on the fly, so everything plays with sound.
- **Subtitles** for movies and episodes.
- **Made for the couch.** Arrow keys, Enter and Back are all you need; it works with a keyboard or a TV remote.
- **Six languages:** English, Português, Español, Français, Deutsch and Italiano.
- **Automatic updates.** The app checks for new versions on its own and updates with one click.

> HurricaneTV is a player only. It does not include any channels, movies or series: you need a subscription from your own IPTV provider.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/live-tv.png" alt="Live TV with channel preview and schedule"></td>
    <td width="50%"><img src="assets/screenshots/movies.png" alt="Movies library"></td>
  </tr>
  <tr>
    <td align="center"><b>Live TV</b> with preview and schedule</td>
    <td align="center"><b>Movies</b> with ratings and filters</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/series.png" alt="Series library"></td>
    <td width="50%"><img src="assets/screenshots/home.png" alt="Home screen"></td>
  </tr>
  <tr>
    <td align="center"><b>Series</b> by category</td>
    <td align="center"><b>Home</b> with featured titles</td>
  </tr>
</table>

## Install

1. Go to the [latest release](https://github.com/bro0ks12/HurricaneTV/releases/latest).
2. Download **`HurricaneTV_x.y.z_x64-setup.exe`** (under *Assets*).
3. Run it. If Windows SmartScreen shows a warning, click **More info → Run anyway**.
4. Open HurricaneTV and add your provider's details.

Requires Windows 10 or 11 (64-bit).

## Updates

You only need to install once. When a new version is out, HurricaneTV shows a notice when it opens: click **Update and restart** and you're done. What changed in each version is listed under [Releases](https://github.com/bro0ks12/HurricaneTV/releases).

## Movexa

[Movexa](https://movexa.matechcorp.net/) is a free app for tracking the series and movies you watch. Connect HurricaneTV to your Movexa account and every movie and episode you watch is added to your Movexa history on its own, so it stays in step with your other apps.

**Connect**

1. In HurricaneTV, open **Settings → Movexa** and click **Connect**.
2. Scan the QR code with your phone, or open **movexa.matechcorp.net/link** and enter the code shown.
3. Confirm on Movexa. HurricaneTV shows **Connected to Movexa as *your name***.

**How it works**

- A movie or episode counts as watched once you've seen 90% of it.
- Each HurricaneTV profile connects to its own Movexa account, so everyone at home keeps their own history.
- No internet? Watched titles are queued and sent the next time the app opens, or straight away with **Sync now**.
- Only your watched titles are sent to Movexa, not your provider's login details or channel list. The Movexa connection is not included in exported backups.

**Disconnect** in HurricaneTV (**Settings → Movexa → Disconnect**) or on the Movexa website (**Settings → Devices**). Deleting a profile also disconnects it.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Arrow keys | Move around |
| Enter | Open / select |
| Esc or Backspace | Go back |
| Space | Play / pause |
| F | Full screen |
| M | Mute |
| ↑ / ↓ (in the player) | Previous / next channel |
| 0–9 | Jump to a channel number |

## Questions and problems

Found a bug or have an idea? [Open an issue](https://github.com/bro0ks12/HurricaneTV/issues) and describe what happened, which version you're using and, if you can, add a screenshot.

## Third-party software

HurricaneTV ships with [FFmpeg](https://ffmpeg.org) (the "essentials" build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) as a separate program, used to convert audio and video formats during playback. FFmpeg is licensed under the GPLv3; its licence text is installed alongside the app in `licenses/FFMPEG-LICENSE.txt`, and its source code is available at <https://ffmpeg.org/download.html> and <https://www.gyan.dev/ffmpeg/builds/>.

<div align="center">
<br>
<img src="assets/brand-mark.png" alt="" width="56">
<br>
<sub>© 2026 HurricaneTV. All rights reserved.</sub>
</div>
