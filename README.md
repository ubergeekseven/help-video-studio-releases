# Help Video Studio: downloads

Help Video Studio is a Windows program for making step-by-step help videos of programs. It films them from a step script, from you clicking through, or with Claude, then adds themed captions, highlights, narration and cuts.

This repository only holds the downloads. Get them from **[Releases](../../releases)**.

## Which file

- **`Help-Video-Studio-<version>-setup.exe`**: the installer, for Windows 10 and 11.
  - It installs for you only, with no administrator rights needed.
  - It adds a Start menu entry and an uninstaller.
- **`Help-Video-Studio-<version>-portable.zip`**: one folder that keeps its settings, recordings, scripts, themes and videos inside itself. Unzip it anywhere and run `Help Video Studio.exe`.
- **`SHA256SUMS.txt`**: each file's checksum.

**The installer isn't code-signed yet,** so Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.

## Updates

An installed copy looks for a newer version once a day and asks before installing it.

Settings → Updates picks the channel:
- **Stable:** versions that have settled.
- **Beta:** new versions sooner, marked *Pre-release* here. Beta also gets every stable version.

The release named **channels** holds the small files the program reads to find its newest version; there's nothing to download there.

A portable copy doesn't update itself. Download the new zip and copy its files over the old folder, all but `settings.toml`, which holds that copy's settings.

## Included software

The program comes with **FFmpeg** (a build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), with libx264), which it runs as a separate program to film and make videos.
- FFmpeg is free software under the GPL. Its licence comes with it.
- Its source code is at <https://ffmpeg.org/download.html> and on the build's release page, which `ffmpeg-source.txt` names.
