<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/readme-header-dark.png">
  <img alt="Trawler" src="images/readme-header-light.png" width="640">
</picture>

**Save YouTube videos in full quality, or just their sound.**

Trawler is a free add-on for [Tugboat](https://github.com/bliksem-apps/tugboat) on Windows: paste a link to a video
or a whole playlist, and it saves each one in the best quality on offer, up to 4K at 60 fps, as one file with
picture and sound. Or save only the sound, as MP3 or M4A.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/tugboat-youtube-dark.png">
  <img alt="Tugboat's YouTube videos page with Trawler installed" src="images/tugboat-youtube-light.png" width="800">
</picture>

## Download

**[Download the newest Trawler setup](https://github.com/bliksem-apps/trawler/releases/latest)**
(`trawler-setup-<version>.exe`, about 7 MB). More at [trawler.bliksem.dev](https://trawler.bliksem.dev).

You need:
- Windows 11
- [Tugboat](https://github.com/bliksem-apps/tugboat), the free download manager. Trawler adds YouTube to it.

## Install

1. Run `trawler-setup-<version>.exe` and choose **Yes**. It installs for your account only, so no admin rights are
   needed.
2. Windows may show "Windows protected your PC", because Trawler isn't code-signed yet. Choose **More info**, then
   **Run anyway**. To check your download first, compare its SHA-256 with the `.sha256` file on the release page
   (in PowerShell: `Get-FileHash trawler-setup-<version>.exe`).
3. Open Tugboat. A **YouTube** item now appears in the left pane, with **Videos** and **Sound** under it.

To remove Trawler: Settings > Apps > Installed apps > Trawler > Uninstall.

## Using it

Paste a YouTube link into Tugboat (on **Videos**, or anywhere else, for the video; on **Sound** for just the sound):
- A video link saves that video. A playlist link saves the whole list, one video at a time, into a folder named
  after the playlist.
- Trawler picks the best quality on offer by itself. Want smaller files? Set **Highest quality** to 1440p, 1080p or
  720p.
- Videos are saved as `.mkv` (plays in the Windows 11 Media Player and VLC), in your Videos folder unless you choose
  another one.
- On **Sound**, Trawler saves only the sound: as **MP3** (plays everywhere; converted, about 190 kbps) or **M4A**
  (YouTube's own AAC sound, unchanged). Choose under **Save as**.
- Pause and resume whenever you like; a video carries on where it stopped.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/tugboat-sound-dark.png">
  <img alt="Tugboat's YouTube sound page, saving MP3s" src="images/tugboat-sound-light.png" width="800">
</picture>

Trawler can't save private, members-only or age-restricted videos, or a live stream while it's still live.

## Updates

YouTube changes things now and then. To keep working, Trawler checks for a newer version once a day, when you
start saving something, and installs it quietly (only after checking the download's SHA-256 checksum and its signature). To switch
this off, run `trawler.exe --auto-update off` from its folder (`%LOCALAPPDATA%\Programs\Trawler`).

## Privacy

Trawler has no account, no tracking and no crash reports. It only connects to:
- YouTube, to fetch the videos you ask for;
- GitHub, once a day, to see if there is a newer version;
- trawler.bliksem.dev, at most every few hours, for a small settings file that helps it keep up with YouTube.

None of these requests carry any information about you or what you save. As with any website, those servers see
your IP address.

## Problems

Something not working? [Open an issue](https://github.com/bliksem-apps/trawler/issues) with the link you tried and
the message you saw.

## Licence

Trawler is freeware: free to use, not open source. See [LICENSE.txt](LICENSE.txt). It includes open-source libraries
under their own licences: see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

For videos you have the right to save. YouTube is a trademark of Google LLC. Trawler is not affiliated with or
endorsed by YouTube or Google.
