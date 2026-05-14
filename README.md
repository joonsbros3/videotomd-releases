# VideoToMD

macOS native app that converts YouTube videos to Markdown (or SRT subtitles) using on-device Whisper + YouTube captions.

**This repository hosts release binaries only.** Source code lives in a separate private repository.

## Download

Grab the latest `.dmg` from the [Releases](https://github.com/joonsbros3/videotomd-releases/releases) page.

## System Requirements

- macOS 15.0 or later
- Apple Silicon (M1 / M2 / M3 / M4)
- ~250MB free disk space (bundled Whisper model + binaries)

## Install

1. Open the downloaded `.dmg`
2. Drag **VideoToMD.app** into the **Applications** folder
3. Launch from Applications

The app is signed with a Developer ID certificate and notarized by Apple, so no Gatekeeper warning should appear.

## Features

- Paste a YouTube URL → Markdown / SRT file on disk
- YouTube captions when available, on-device Whisper fallback otherwise
- All binaries (yt-dlp, ffmpeg, Whisper, Deno JS runtime) bundled — no extra installation
- Korean / English / Japanese / Spanish UI

## License & Disclaimer

This is a personal/internal distribution. Downloading copyrighted content without permission may violate YouTube's Terms of Service and applicable copyright laws. Use only with content you own or have rights to.
