# Season Player

A modern media player for Windows with four seasonal themes. Publisher: **Saqlain Arif**.

Season Player plays local video and audio files with a familiar player layout, real frame
previews on the progress bar, a control panel that hides itself while the progress bar stays,
custom keyboard shortcuts, subtitle and audio track control, and playback memory for every file.

![Season Player icon](src/SeasonPlayer/Assets/app.ico)

---

## Features

**Playback**
- libmpv engine with FFmpeg decoding: MP4, MKV, AVI, MOV, WebM, WMV, FLV, MPEG, TS, M4V and more.
- H.264, H.265/HEVC, AV1, VP9, VP8 and any codec the engine supports.
- MP3, AAC, FLAC, WAV, OGG, Opus, AC3, EAC3 and other audio formats.
- Hardware decoding, accurate seeking, audio/video and subtitle sync, frame stepping, aspect control.
- Multiple audio and subtitle tracks, external subtitle files, subtitle delay and full styling.

**Interface**
- YouTube-style layout: video first, translucent panel, timeline at the bottom.
- Four seasonal themes (Spring, Summer, Autumn, Winter) in light and dark, plus a custom accent color.
- Optional **liquid glass** mode: the window, title bar, panel and mini player become see-through, with
the Windows acrylic blur behind them. Set it in **Settings → Appearance** with a strength slider.
- The control panel hides after mouse inactivity. **The progress bar never hides**: it slides to the
  bottom edge, gets thinner and stays clickable.
- Hover the timeline for a real thumbnail from the video with the exact timestamp.
- The window title bar and window buttons stay visible at all times.

**Customization**
- Every playback button can be shown, hidden, moved left or right and reordered.
- Icon size, spacing, panel opacity, blur, corner radius, animation speed and auto-hide delay.
- Every keyboard shortcut can be changed, disabled or exported as a profile. Conflicts are reported.

**Library**
- Playlist sidebar with reorder, shuffle, repeat, add/remove.
- Recently played, continue watching, favourites, file details.
- Resume position, volume, speed, tracks, aspect and subtitle delay per file.

**Extras**
- Mini player window that keeps playback running (same engine, no reload).
- Fullscreen, drag and drop, folder opening, screenshots, audio-only visualizer.

---

## Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit.
- The .NET 8 Desktop Runtime (x64), unless you use the self-contained build.
- `libmpv-2.dll` (64-bit). The `publish` folder and the installer already include it; see below to replace it.

## Install

**Portable (ready now).** The `publish` folder in this repository is a self-contained Windows x64
build, and `publish\libmpv\libmpv-2.dll` is included. Copy the folder anywhere, then run
`SeasonPlayer.exe`. No .NET installation is needed.

**Installer (ready now).** `dist\SeasonPlayer-Setup.exe` is built and ready. It installs the
app and libmpv for all users, adds Start Menu and desktop shortcuts, and adds an uninstaller. Windows shows a
warning because the file is unsigned: choose **More info → Run anyway**.

To rebuild the installer, use the NSIS script (works on Windows and Linux):

```powershell
makensis installer\SeasonPlayer.nsi
```

There is also an Inno Setup 6 script at `installer\SeasonPlayer.iss`.

## Make Season Player the default player

The installer adds Season Player to the Windows **Open with** list for 29 file types: MP4, M4V, MKV,
AVI, MOV, WEBM, WMV, FLV, MPG, MPEG, TS, M2TS, 3GP, OGV, VOB, DIVX, MP3, M4A, AAC, FLAC, WAV, OGG,
OGA, OPUS, WMA, AC3, EAC3, MKA and AIFF.

Windows does not let any installer set a default by force. You confirm it once:

1. Open **Settings → General → Windows integration** and click **Make default player**. Windows
   opens **Default apps**.
2. Under **Video player** or **Audio player**, click Season Player, or search for a file type such
   as `.mp4` and set Season Player for it.

You can also right-click a file, choose **Open with → Choose another app**, select Season Player
and tick **Always use this app**. Season Player takes a file path on the command line, so this works.

Reinstalling or uninstalling the app changes this list. The uninstaller removes the registration.

## Playback engine

`libmpv-2.dll` ships in `libmpv\` next to the app, so playback works after install. To use a
newer engine, replace that file with a new 64-bit build. Other methods:

**A. Script (recommended)**
```powershell
powershell -ExecutionPolicy Bypass -File scripts\fetch-libmpv.ps1
```
The script downloads a 64-bit libmpv package and copies `libmpv-2.dll` into
`src\SeasonPlayer\libmpv`, which the build copies next to the executable.

**B. Manual**
1. Download a **64-bit** `mpv-dev-x86_64-*.7z` from
   <https://sourceforge.net/projects/mpv-player-windows/files/libmpv/>.
2. Extract `libmpv-2.dll`.
3. Put it in either:
   - `<app folder>\libmpv\libmpv-2.dll`, or
   - `<app folder>\libmpv-2.dll`.

The player checks both paths. If the library is missing, the home screen shows a clear
message instead of failing silently. The app uses the render API from version 2.1 and newer.

## Build from source

```powershell
# 1. .NET 8 SDK is required
powershell -ExecutionPolicy Bypass -File scripts\fetch-libmpv.ps1
powershell -ExecutionPolicy Bypass -File scripts\publish.ps1

# 2. Installer (Inno Setup 6)
ISCC.exe installer\SeasonPlayer.iss
```

Details and options: [docs/BUILD.md](docs/BUILD.md).

## Keyboard shortcuts

Default keys are listed in [docs/SHORTCUTS.md](docs/SHORTCUTS.md). Change them in
**Settings → Keyboard shortcuts**.

## Themes

Four seasons, each with light and dark variants, custom accent and one-click restore to default
colors. See [docs/THEMES.md](docs/THEMES.md).

## Where data is stored

| What | Where |
|---|---|
| Settings | `%LOCALAPPDATA%\SeasonPlayer\settings.json` |
| History, resume points, favourites, playlist | `%LOCALAPPDATA%\SeasonPlayer\library.json` |
| Thumbnail cache | `%LOCALAPPDATA%\SeasonPlayer\thumbnails\` |
| Log | `%LOCALAPPDATA%\SeasonPlayer\seasonplayer.log` |
| Screenshots | `%USERPROFILE%\Pictures\Season Player\` |

The installer and uninstaller do not delete these files. Use **Settings → History** and
**Performance → Clear thumbnail cache** to remove cached data.

## Verification status

This build was compiled with the .NET 8 SDK for `win-x64`. The compile passes with no errors and
no warnings. The author could not run the program on Windows in this environment, so playback,
audio output, thumbnails, installer and shortcut handling were **not executed here**. Test them
on Windows with the checklist in [docs/TESTING.md](docs/TESTING.md).

## Known limitations

1. **Frame delivery.** libmpv renders through its software render API into a WPF bitmap so that
   overlays (controls, progress bar, preview) can draw above the video without airspace problems.
   Decoding is CPU-side by default (`hwdec=no`), because hardware frames gave a black picture on
   some drivers. The frame is rendered into a plain memory buffer and copied into the bitmap.
   Smooth 1080p playback is expected on typical hardware; 4K at high frame rates may need a
   lower scaling filter. If the picture works with hardware decoding, choose `auto-copy-safe`
   under **Settings → Video**.
2. **Audio device list.** The audio page selects an mpv audio driver (automatic, WASAPI,
   DirectSound, none). A specific Windows endpoint can be set in `settings.json` under
   `Audio.Device` using an mpv device name such as `wasapi/{device-id}`.
3. **Thumbnails.** Frames come from libmpv (FFmpeg-based) and are cached as JPEG files. No
   external `ffmpeg.exe` is needed. Seek-heavy formats take longer to index.
4. **Playback quality menu.** Local files play at native quality; no re-encoding is done, so no
   fake quality levels are shown.

## Credits

- Playback and decoding: [mpv / libmpv](https://mpv.io/), built on FFmpeg.
- Interface: .NET 8 and WPF.
- Application, themes and artwork: Saqlain Arif.

Season Player is not affiliated with, endorsed by, or copied from any video platform.
