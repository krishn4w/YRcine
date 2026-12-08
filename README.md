<div align="center">

<img src="docs/banner.svg" width="100%" alt="YRcine — Your cinema. Your universe. Original in-app mark."/>

**An Android cinema and series discovery experience, with manga and a personal media library.**

`Version 1.0.0` · `Android 8.0+` · `Native Android`

<a href="https://github.com/krishn4w/YRcine/raw/main/downloads/YRcine-1.0.0-Caveat-release-signed.apk"><img src="docs/download.svg" width="360" alt="Download YRcine 1.0.0 APK"/></a>

[APK file and checksum](#install) · [Full HD gallery](docs/GALLERY.md)

[Features](#experience) · [Screenshots](#on-device) · [Install](#install) · [Changelog](CHANGELOG.md)

</div>

## Experience

YRcine is an independent app focused on movies and television series, separate from YURO OTAKU. Cinematic artwork, an AMOLED-style black interface and handwritten Caveat headings give it a distinct identity.

<img src="docs/experience.svg" width="100%" alt="Discover movies, explore series, read manga and organize a personal library"/>

| Area | What you can do |
| :--- | :--- |
| **Movies** | Discover trending titles, search, sort, filter by genre, view cast and trailers, check expected release dates. |
| **Series** | Browse shows, select a season, jump to an episode, mark episodes watched and move to the next episode. |
| **Manga & manhwa** | Explore titles, load supported chapters and save eligible chapters for offline reading. |
| **Personal library** | Watchlist, recent history, supported resume points, search and organize offline files into Videos, Movies, Series or Manga. |
| **Local video** | Import local videos or authorized direct files. Offline playback, resume, speed and repeat controls. |
| **TV casting** | Cast supported saved or direct files to compatible DLNA receivers on the same Wi-Fi network. |
| **Appearance** | Black and White themes, customizable Home backdrop, larger text, Caveat headings and Inter body typography. |

## On device

[Open the full-size screenshot gallery](docs/GALLERY.md)

<table>
<tr>
<td width="50%" align="center" valign="top"><strong>Home</strong><br/><a href="docs/screenshots/01-home.jpg"><img src="docs/screenshots/01-home.jpg" width="300" alt="Home — actual YRcine interface"/></a><br/><sub>Cinematic spotlight, trending shelves and upcoming titles.</sub></td>
<td width="50%" align="center" valign="top"><strong>Movies</strong><br/><a href="docs/screenshots/02-movies.jpg"><img src="docs/screenshots/02-movies.jpg" width="300" alt="Movies — actual YRcine interface"/></a><br/><sub>Search, sorting and genre filters with vertical poster artwork.</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><strong>Series</strong><br/><a href="docs/screenshots/03-series.jpg"><img src="docs/screenshots/03-series.jpg" width="300" alt="Series — actual YRcine interface"/></a><br/><sub>Browse television series and explore available titles.</sub></td>
<td width="50%" align="center" valign="top"><strong>Title details</strong><br/><a href="docs/screenshots/04-title-details.jpg"><img src="docs/screenshots/04-title-details.jpg" width="300" alt="Title details — actual YRcine interface"/></a><br/><sub>Synopsis, trailers, watchlist and episode entry points.</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><strong>Episodes</strong><br/><a href="docs/screenshots/05-episodes.jpg"><img src="docs/screenshots/05-episodes.jpg" width="300" alt="Episodes — actual YRcine interface"/></a><br/><sub>Season selection, episode navigation and watched markers.</sub></td>
<td width="50%" align="center" valign="top"><strong>Manga &amp; manhwa</strong><br/><a href="docs/screenshots/06-manga.jpg"><img src="docs/screenshots/06-manga.jpg" width="300" alt="Manga &amp; manhwa — actual YRcine interface"/></a><br/><sub>Dedicated discovery and search.</sub></td>
</tr>
<tr>
<td colspan="2" align="center" valign="top"><strong>Your library</strong><br/><a href="docs/screenshots/07-library.jpg"><img src="docs/screenshots/07-library.jpg" width="300" alt="Your library — actual YRcine interface"/></a><br/><sub>Watchlists, history and offline files.</sub></td>
</tr>
</table>

<sub>Seven genuine device screenshots, each 899 × 2048 pixels as stored in the repository. Select any image to open its full-size source. No simulated app screens.</sub>

## Install

1. Open the [signed Android APK](downloads/YRcine-1.0.0-Caveat-release-signed.apk) and select **Download raw file**.
2. Open the downloaded file on Android 8.0 or newer. Allow installation from the trusted download source if prompted.
3. Launch YRcine. The Caveat preview is a separate installation and its data is not automatically migrated.

| Specification | Details |
| :--- | :--- |
| Version | 1.0.0 · code 35 |
| Package | `dev.krishn4w.yrcine` |
| Minimum Android | 8.0 (API 26) |
| APK | 1,564,317 bytes (1.56 MB) |
| Distribution | Signed APK stored in this repository |

<details>
<summary><strong>Download integrity and release information</strong></summary>

The maintainer's release record reports that the APK signature and checksum were verified before upload. Compare the downloaded file with the supplied [SHA-256 checksum](downloads/SHA256SUMS.txt):

```text
b57de5f20ef53f8cdfbc86583cf6e6114a6ffbc706e1a8200b3d0b8b17dc3f02
```

The installer is present in the repository's downloads folder. A separate GitHub Releases entry has not been published. The repository is public and the APK is downloadable directly. No unsigned preview build is offered here.

[Release record](docs/RELEASE.md) · [Changelog](CHANGELOG.md)

</details>

## Playback & offline access

The app interface is native; third-party streaming embeds use a WebView. Availability depends on title, source, region and network. Embedded players may not provide resume progress. YRcine does not host third-party streams or download from streaming embeds.

Offline videos require an imported file or an authorized direct download. Try the openly licensed *Big Buck Bunny* under Open Films. DLNA casting works with compatible receivers on the same Wi-Fi network, not Chromecast-only receivers or embedded streams. Dailymotion is not included in this release.

Only save or share files you have permission to use.

## Architecture & design

| Layer | Implementation documented in this project |
| :--- | :--- |
| Interface | Native Android screens, edge-to-edge artwork, pill-shaped navigation |
| Playback | WebView for embedded providers; local player for supported video files |
| Reading | Manga and manhwa browsing; supported chapters can be saved |
| Network | Content discovery and compatible DLNA casting on local Wi-Fi |
| Typography | Caveat headings and Inter body text |
| Distribution | APK and checksum; complete buildable source is not yet in this repository |

**[Frequently asked questions](docs/FAQ.md)** · [Release record](docs/RELEASE.md)

## Credits & support

Created by [KRISHN4W](https://github.com/krishn4w). [Report an issue](https://github.com/krishn4w/YRcine/issues) with your version, device and reproduction steps.

Caveat and Inter are bundled under the SIL Open Font License. *Big Buck Bunny* is credited to the Blender Foundation under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Third-party artwork and media remain the property of their respective rights holders.

---

<div align="center">

**YRcine / Your cinema. Your universe.**

</div>
