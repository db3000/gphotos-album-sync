# gphotos-album-sync

Pick videos in Google Photos and have them show up on Plex, Jellyfin or any other media server that reads a folder.

You don't need a Google login, an API key or any OAuth setup, only the album's share link. There's no new app to learn either. You keep choosing videos in Google Photos the way you already do.

1. **Share an album.** Create a share link for an album in Google Photos.
2. **Set up the sync job.** Install the script and the sample systemd timer, which checks the album every hour.
3. **Add videos.** Add a video to the album from your phone or the web, and it's copied into your media folder on the next run.

What you get:

- **Only what's new:** each run downloads only the videos added since the last run, and skips photos.
- **Readable names:** each video is named after its Google Photos caption, or after the time it was recorded if it has no caption.
- **Plugins:** a plugin can process each new video. The included `gphotos-mp4` plugin turns each video into an MP4 that starts playing quickly.
- **Nothing to install:** the sync and the plugin are each a single Python script with no packages.

## Setup

### 1. Share an album

This tool needs a shared album to sync from. Create or open the album on [photos.google.com](https://photos.google.com), click Share, then Create link, and copy the link. No Google login is required to download from it.

Anyone who has the link can see the album, so keep the link private. Someone who has the link can also add to the album unless you turn off Collaborate under More > Options.

### 2. Set up a sync job

The sample units in `systemd/` run a sync every hour. Copy them and the scripts into place:

```sh
sudo install -m 755 gphotos-album-sync gphotos-mp4 /usr/local/bin/
sudo install -m 644 systemd/gphotos-album-sync.* /etc/systemd/system/
```
These scripts require Python 3.8 or later, so ensure the interpreter is installed.

The link goes in a file that only root can read, because anyone who can read the unit file or the process list could otherwise see it:

```sh
sudo install -m 600 /dev/null /etc/gphotos-album-sync.env
sudoedit /etc/gphotos-album-sync.env
```

Put one line in it, `GPHOTOS_ALBUM_LINK=https://photos.app.goo.gl/...`, with your link.

Edit `/etc/systemd/system/gphotos-album-sync.service`. Set `User` to the account that owns the video folder, and put your folder in `ExecStart`. To have new videos converted to MP4 files that start playing sooner, add `--postprocess gphotos-mp4` before the folder; see [Converting to MP4](#converting-to-mp4). Other options from [Command line](#command-line), such as `--delete-removed`, go in the same line, before the folder.

Then turn on the timer and start the first sync:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now gphotos-album-sync.timer
sudo systemctl start --no-block gphotos-album-sync.service
```

You can follow the sync with `journalctl -fu gphotos-album-sync`.

### 3. Add videos

Open the album on [photos.google.com](https://photos.google.com), click Add to album at the top right, select the videos you want, then click Done. They're copied to your folder on the next sync, which the sample timer runs every hour.

Photos in the album are skipped, so you can keep them in the same album. If you remove a video from the album, your downloaded copy stays unless you add `--delete-removed`.

## Command line

You can also run a sync by hand:

```sh
gphotos-album-sync "https://photos.app.goo.gl/..." ~/Videos/Family
```

The link can also be left out and given in the `GPHOTOS_ALBUM_LINK` environment variable instead, which keeps it out of the process list.

The script keeps a list of what it has downloaded in `.gphotos-album-sync.json` in the video folder. You can rename or delete the videos in the folder, and they won't be downloaded again.

| Option | Effect |
| --- | --- |
| `--delete-removed` | Deletes downloaded videos that have since been removed from the album. |
| `--update-changed` | Renames downloaded videos whose caption has since changed. This looks up every video's caption on each run, one request per video, which can be slow for a large album. |
| `--postprocess CMD` | Runs a plugin on each new video before it is put in the folder. Repeat the option to run several in turn. |
| `--postprocess-timeout SECONDS` | Stops a plugin that runs for longer than this. The video is tried again in the next run. |
| `--reprocess` | Also runs the plugins on videos that were downloaded earlier. |

## Converting to MP4

With `--postprocess gphotos-mp4` on the command line, new videos are repackaged as MP4 files with the index at the front, which lets players start them sooner. The video and audio are copied without loss of quality, and are re-encoded only if they use a codec that MP4 players often can't play. Videos that are already in this form are left alone.

The `gphotos-mp4` plugin requires the `ffprobe` and `ffmpeg` tools to be installed and available on the command line. Use your system package manager to install these if it is used.

To convert the videos you already have, add `--reprocess` once. The converted files replace the old ones:

```sh
gphotos-album-sync --postprocess gphotos-mp4 --reprocess "https://photos.app.goo.gl/..." ~/Videos/Family
```

## Writing a plugin

A plugin is a command that reads a JSON record about a video on stdin and prints it back on stdout. It can replace the video, rename it or put it in a subfolder. Run `gphotos-album-sync --help` for the format.

## Limitations

The script uses Google Photos' undocumented web endpoints, so it may stop working if Google changes them.

The lock that keeps two syncs out of the same folder at once may not work on a network drive (NFS or SMB), so only run the sync from one machine into a shared folder.

## License

MIT License

Copyright (c) 2026 Danny Beer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
