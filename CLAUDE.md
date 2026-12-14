# MorphPlayer

Windows media player in C#/WPF on LibVLC 3 (`VideoLAN.LibVLC.Windows` 3.0.24, `LibVLCSharp.WPF` 3.10.2), .NET 10
(`net10.0-windows`). One project, `src/MorphPlayer`; most logic lives in `MainWindow.xaml.cs`. Website links play
through yt-dlp, which the app downloads itself at the user's request.

## Build

- .NET 10 SDK. `dotnet run --project src\MorphPlayer`. LibVLC comes from NuGet; no VLC install is needed.
- A plain build is ~300 MB (x86, x64 and ARM64 LibVLC) and its first start takes 20 s or more: it has no
  `plugins.dat`. Only a `win-x64` publish drops the other architectures (`MorphPlayer.csproj`).
- `.\publish.ps1` (or `-SkipInstaller`) writes `artifacts\`: the portable zip, the Inno Setup 6 installer
  (`winget install --id JRSoftware.InnoSetup -e`) and `SHA256SUMS.txt`. It downloads the official VLC zip of the
  same version from download.videolan.org, checks VideoLAN's SHA-256, and runs its `vlc-cache-gen.exe` to write
  `plugins.dat`, which cuts start-up from ~17 s to ~0.2 s.
- The version lives only in `<Version>` in the csproj: the updater, installer and file names all read it. Tags are
  `vX.Y.Z`; commits read "MorphPlayer X.Y.Z: ...".

## Decisions to keep

- **MIT licence: no GPL dependencies.** LibVLC and LibVLCSharp are LGPL, used unmodified and dynamically linked;
  `publish.ps1` ships `LICENSE.txt` and `THIRD-PARTY-NOTICES.md` (with the full LGPL text) with the binaries because
  the LGPL asks for it, and every release attaches `THIRD-PARTY-NOTICES.md` too.
  yt-dlp (Unlicense) and Deno (MIT) are fetched at runtime into `%LOCALAPPDATA%\MorphPlayer\tools`, never shipped.
- LibVLC stays out of the single-file exe (`KeepLibVlcOutOfSingleFile`): it loads ~320 plugins from
  `libvlc\<arch>\` on disk, and `App.InitializeLibVlc` points LibVLCSharp there because the assembly path is empty
  in a single-file build.
- `plugins.dat` is only trusted while plugin timestamps match it. The zip, Inno and the portable updater (robocopy)
  all keep timestamps; any new packaging step must too. Old plugins are removed on upgrade (`[InstallDelete]`,
  robocopy `/MIR`).
- Release asset names are an interface: `MorphPlayer-Setup-<version>.exe`, `MorphPlayer-<version>-portable.zip`,
  `SHA256SUMS.txt` (LF endings). `Updater` reads the latest release of this repo, finds assets by those patterns,
  and refuses any download whose hash isn't in `SHA256SUMS.txt`. MorphPlayerSite finds them by regex too.
  Releases aren't code-signed, so the checksums are the only check.
- `Updater` tells an install from a portable copy by `unins000.exe`, or `LICENSE.txt` plus `libvlc\`. Never change
  the installer's `AppId`. Keep `MediaExts` in `MorphPlayer.iss` in step with `MediaExtensions`.
- **Shared with github.com/DaanishSuhood/MorphPlayerTV and MorphPlayerMobile**, which port this app: resume rules
  (`ResumeMinLengthMs` 3 min, `ResumeMarginMs` 30 s), shuffle rounds (`_shuffleRound`, `NextItem`), "previous"
  restarts after 3 s (`PlayPrevious`), `Speeds`, `StereoModes`, `SubtitleFinder`, and `Themes.cs` (ids, colours,
  accents, the 3:1 `Readable` rule). Port a change here to them.
- LibVLC raises events on its own threads; every handler hops to the UI thread with `Dispatcher.InvokeAsync`,
  since calling LibVLC from its callbacks can deadlock. Audio settings are re-applied in `OnPlaying` because the
  audio output is rebuilt per media.
- The overlay is LibVLCSharp's separate window (WPF can't draw over the native video). Its background is 1/255
  alpha, not transparent: fully transparent pixels get no mouse input. It always uses `Themes.OverVideo`, light on
  dark. Stereo modes 0, 6 and 7 are cast past LibVLCSharp's enum; LibVLC accepts them.
- `--no-sub-autodetect-file`: `SubtitleFinder` replaces LibVLC's own matching. `FrameGrabber` (a hidden second
  player) stands in for thumbnails, which LibVLC 3 lacks.
- yt-dlp: nightly builds, as in SnagDL. `YtDlp.Format` prefers plain http streams (YouTube's HLS format 616 sits
  at 0:00 when given a start time) and avoids AV1 (CPU-decoded in LibVLC 3). For VP9 the AAC audio leads
  (`AudioLeads`): LibVLC 3 loses a WebM slave's place on seek. `StreamRelay` fetches 10 MB ranges because YouTube
  throttles whole-file requests, and serves only registered ids so it is never an open proxy. Rate limits get a
  message, never automatic retries (they prolong the limit); a playback error re-asks yt-dlp once per play.
- `AppState` writes `state.json` then renames it, and keeps 300 resume points. `Themes.Apply` turns an unknown
  theme (one a newer version saved) into the default.

## Style

Comments and user-facing text are plain, British ("colour") and explain why; .NET names keep `Color`. Strings
are inline (one language). Keep the README's tables in step with behaviour.
