<p align="center">
  <img src="assets/vesper.svg" width="100%" alt="Vesper — Pick up where you left off.">
</p>

<p align="center">
  <strong>Movies and shows on your projector or Mac.</strong><br>
  Find a title with a few taps, turn on the big screen and come back to the exact episode you left.
</p>

<p align="center">
  <a href="https://github.com/guangshinhaha/vesper/releases/latest/download/Vesper.apk"><img src="assets/tv.svg" width="352" alt="Download Vesper.apk for Android TV or projector, 4.4 MB"></a>
  &nbsp;
  <a href="https://github.com/guangshinhaha/vesper/releases/latest/download/Vesper-Mac.zip"><img src="assets/mac.svg" width="352" alt="Download Vesper-Mac.zip for Apple silicon, 9.7 MB"></a>
</p>

<p align="center">
  <a href="https://github.com/guangshinhaha/vesper/releases/latest"><strong>Release notes</strong></a> &nbsp; · &nbsp;
  <a href="#install-vesper">Installation</a> &nbsp; · &nbsp;
  <a href="#remote-controls">Controls</a> &nbsp; · &nbsp;
  <a href="https://github.com/guangshinhaha/vesper/releases/latest/download/SHA256SUMS.txt">Checksums</a>
</p>

<img src="assets/home.png" width="100%" alt="Vesper Home showing Resume at 0:36 for Billions, season 1 episode 2, with a row of recommendations">

## Your next watch

**Scroll to explore.** Home mixes new arrivals with deeper catalog pages and 34 genre rows. Your ratings, saves and viewing history shape the order. Use **See all** for more pages, or open **Movies** and **TV Shows** to browse the latest listings directly.

**More like…** rows use LookMovie’s public “You may also like” lists. Vesper requests the selected title page, so the site can see which title was requested. Vesper ranks suggestions on your device. Nearby rows refresh in three-hour windows. Vesper keeps cached listings for slow connections, releases distant posters and cancels requests for rows you scroll past.

**Start with a few favorites.** Open **For You → Pick favorites** and choose a few titles you love. Vesper uses your ratings, saves and viewing history to suggest what to watch next. Filter by mood or let **Pick for me** choose one.

**Skip the typing.** Try `BCS` for *Better Call Saul* or `GOT` for *Game of Thrones*. Vesper searches 121 featured titles on your device while the online catalog loads.

<p align="center">
  <img src="assets/similar.png" width="49%" alt="More like Billions, with five suggestions and a reason for each">
  <img src="assets/title.png" width="49%" alt="Better Call Saul with a season selector and episode list">
</p>

**Follow a recommendation.** On any title, choose **More like this**. Open a suggestion to see its episodes. Press Back to return to the same poster. Exploring similar titles leaves your ratings alone.

## C-Drama

Choose **C-Drama** for Kubb series. Browse mainland China, Hong Kong or Taiwan, or filter by **Mandarin** and **Cantonese**. Use **Search → C-Drama** to search Kubb directly. The catalog opens on demand and keeps recent listings on your device.

Open an episode, save a show to **My List** or resume from **Continue Watching**. Your remote works the same way across sources.

| To check | Where to look |
| --- | --- |
| Simplified or Traditional Chinese subtitles | Press **Down** for captions. English remains the default when available. |
| Spoken language or dub | Choose **Up → Audio**. Available languages depend on the title. |
| Video quality | Select the resolution on the bottom bar. The number shows decoded video height. Some choices require provider access. |
| Whether each catalog responds | Open **Profile → Sources**. Select **Check again** for a fresh result from your network. Individual videos can still be unavailable. |

### Pin Vesper on Android

Open **Profile → Home Screen**. Vesper checks your current launcher. If **Pin Vesper** appears, select it and approve the launcher prompt. Use **Check again** to check the result. The launcher controls placement. If it does not accept shortcuts, open Vesper from **Apps**.

### Continue Watching on Android TV

**Profile → Home Screen** also checks the status of the TV channel. Android can register a row even when the launcher has no place to display it.

On a compatible launcher, choose **Profile → Watch history → Add Continue Watching to TV Home**. If needed, enable Vesper under **Customize your Home screen** on the TV. Anyone using the TV can see the titles. Return to Watch history to remove the row.

## Install Vesper

### Android TV &amp; projectors

1. Open this page in the projector browser and download [Vesper.apk](https://github.com/guangshinhaha/vesper/releases/latest/download/Vesper.apk).
2. Open **Downloads**, select the APK and confirm the Android installation. Install over your existing copy to keep your history.
3. Open Vesper and press **OK** on a title. English captions come on automatically when the source provides them.

You’ll need Android 6 or later, a working Android System WebView and permission to install APKs. The LUMOS FLOAT needs an Android-capable model.

### Mac

Download [Vesper-Mac.zip](https://github.com/guangshinhaha/vesper/releases/latest/download/Vesper-Mac.zip), unzip it and move **Vesper** to Applications. The app requires an Apple silicon Mac running macOS 13 or later. macOS may block the locally signed build because it has not been notarized by Apple.

## Remote controls

Start with the controls hidden. Press **Up** to reveal the bottom bar or **Down** to open captions.

| Action | Projector remote | Mac |
| --- | --- | --- |
| Play or pause | OK | Space |
| Move through controls | ← → then OK | ← → then Return |
| Jump through the video | Hold ← or → and release | Hold ← or → and release |
| Open the timeline | ↑ twice | ↑ twice |
| Next episode, when available | ↑ three times, then OK | Click Next episode |
| Captions and text size | ↓ then Text style | C then Text style |
| Cancel a jump or go back | Back | Esc |

Choose **Edit** on the bottom bar to change skip intervals, hide buttons or adjust how long the controls stay visible.

### Adjust the picture

Press **Up → Color** on the bottom bar. Select **Vivid** for richer colors or **Bright** to lift a dark scene. Use **↑ ↓** to choose brightness, contrast or saturation and **← →** to adjust it. Choose **Original** to clear adjustments. The changes last until you leave the video.

**Continue Watching** keeps your latest unfinished title first. Press **Down** from the featured movie to reach it. Home rotates the feature daily using the local catalog and recent movie listings.

### If audio continues but the picture freezes

On Android, Vesper tries to refresh a stalled picture when the clock advances and video is buffered. To refresh it yourself, press **Up → Edit → Refresh picture**. The player seeks to the current position without reloading the page. The movie can briefly pause while the decoder catches up.

## If a movie keeps loading

**Cloudflare DNS is optional on Android.** To enable it, choose **Profile → Playback → Cloudflare DNS → Use Cloudflare** and approve Android’s connection request. If the system dialog won’t respond to the arrows, use the remote’s mouse mode if available.

Vesper uses Android’s VPN slot to select Cloudflare DNS for this app while it’s open. It remembers your choice. The video connects directly to the source. Vesper sets no default VPN route and runs no video proxy. Other apps retain their DNS settings. Turn the option off in Playback to restore the Android default. Firmware and network restrictions can affect availability.

**Vesper keeps the movie loading while it checks the connection.** If the page hasn’t responded after 12 seconds, the FLOAT starts this check automatically. To start it yourself after eight seconds, press **Right → OK** for **Check & retry**.

Android has more time to connect and can retry a dropped connection once. If a source countdown begins, let it finish. The screen shows where the connection stopped if the site remains unreachable.

You can also choose **Profile → Playback → Test video**. Android plays a muted 0.8 MB test pattern from Apple. A successful test means the projector can stream this sample. Individual movies still depend on the site’s player and your connection to its video server.

Both options work with the Mac off.

## Watching on two devices

Vesper saves your place, My List and ratings locally. Pairing is optional. Your recommendations run on the device.

<details>
<summary><strong>Sync watch history over home Wi-Fi</strong></summary>

Open **Profile → Watch history → Enable projector sync** on your Mac. On the projector, open **Profile → Watch history**, enter the Mac IP address and private pairing key shown in Vesper, then choose **Pair and sync**. Keep both apps open on the same Wi-Fi while syncing. On Android, leave the player to sync your latest position. If one device is off, changes catch up next time both are connected.

</details>

<details>
<summary><strong>Update with just the remote</strong></summary>

From 1.5.4, the projector allows five minutes per installer download and up to one minute without data. Older versions retain the shorter timeout until you install the update. If the download keeps starting over, choose **Profile → Updates → Send to FLOAT over Wi-Fi** on the updated Mac and open the temporary address in the FLOAT browser. Install over the existing app.

Open **Profile → Updates** on the Mac and switch on **Wi-Fi updates**. On the projector, open **Profile → Updates → Check for updates** and confirm the installation. If discovery fails, use the Mac IP shown in the Updates panel.

The built-in updater uses home Wi-Fi. You can also download a [release](https://github.com/guangshinhaha/vesper/releases/latest) directly from GitHub while the Mac is off.

</details>

<details>
<summary><strong>Get smoother playback on a low-memory projector</strong></summary>

Keep **Profile → Playback → Preload** on **Smart**. When memory and Wi-Fi allow, Vesper prepares a video while you read the title page. Look for **Ready to play**. If the projector is short on memory, choose **Off**.

If audio plays over a gray screen, choose **Picture → Compatibility**. Version 1.4.1 selects this automatically for older WebViews on low-memory devices. Testing used a 1 GB Android 9 emulator. Some titles, including *Inception* on that emulator, may still fail.

</details>

---

Vesper is an independent app that uses LookMovie and Kubb catalog pages and embedded playback. Browsing and playback contact third-party services. Video requires internet access. Availability, startup time, buffering and captions depend on the source and device. Use content you’re authorized to access.

This repository distributes installers, documentation and release notes. It hosts no video streams.
