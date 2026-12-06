# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Consistent movie and episode filenames for an organized Plex library.**

FilmRenamer started as a way to reclaim disk space by removing redundant audio tracks while preserving video quality. It grew into a Windows tool for organizing movies and TV series for Plex. Version **13.35** adds saved audio selection rules, HLG signaling for eligible SDR files, and AI voice-over in eight languages.

[Download FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Quick Start

1. Download `FilmRenamer_v13.35_EN.zip` from **Assets** and extract the entire archive to a writable folder.
2. Run **Create shortcut with icon.cmd**. It creates **FilmRenamer** shortcuts in the app folder and on the Desktop, then removes the setup script. Open the app using **FilmRenamer**.
3. In the **TMDB API key** dialog, paste an **API Key** or **API Read Access Token** and choose **Verify and save**. The field masks the credential. [TMDB API settings](https://www.themoviedb.org/settings/api) · [Official TMDB guide](https://developer.themoviedb.org/docs/getting-started)
4. Select separate **Movies** and **TV series** folders. After selecting a folder, choose **No** to add another one in that category. Either list may be empty. Choose **Save**.
5. The full workflow starts automatically after **60 seconds**. Press **Enter** to start sooner, **Esc** to cancel the countdown, or open **Settings** to review your preferences.

> The full workflow can rename, move, or replace media. The HLG and AI Voice-over modes can also replace source files after verification. Use copies of a few files for your first run.

## Desktop Window

![FilmRenamer desktop window in the dark theme in v13.05](docs/screenshots/main-en.png)

*The screenshot shows v13.05. The table below describes the controls in v13.35.*

The status line beneath the app name shows the countdown or current stage. The blue bar tracks the overall run. The log shows the current file, processing decisions, warnings, and results. During longer operations, a progress row updates in place and can show data processed, throughput, speed, elapsed time, and ETA. Wrapped lines keep their indentation, and the beginning of a long log remains available in the window. HLG shows queue positions such as `FILE [3/12] | HLG`.

| Button or key | Action |
| --- | --- |
| **Settings** | Opens the Video, Audio, and AI Voice-over tabs. Edits are saved when you close the panel. |
| **Scan folders** | Opens the Movies and TV series lists. Add or remove folders, or move them between the two categories. |
| **History** | Opens the folder with console logs, reports, and change records. |
| **Full run [Enter]** | Processes the configured library. AI Voice-over and HLG can be included through Settings. |
| **SDR → HDR/HLG** | Select eligible SDR files for HLG signaling, or retry the previous selection. HLG is the available output format in this release. |
| **AI Voice-over** | Runs the voice-over queue independently with the selected language and production-country settings. |
| **Esc** | Cancels the countdown or requests a safe stop during processing. After the worker stops, the window stays open and the controls become available again. |
| **Close window** | Closes the app, allowing an active worker to stop and handle recoverable files first. |

The window summarizes the video preferences, audio formats, audio-track languages, and whether AI Voice-over is included in the full run. Settings and History are available during a standalone HLG or AI Voice-over run. Settings edits made during those runs are saved for later runs. The full run locks the processing controls while it is active.

Standalone HLG and AI Voice-over leave the window open when they finish. A successful full run normally closes it after a short countdown. An interrupted or unsuccessful run remains available for review or retry.

### TMDB API Key

![FilmRenamer TMDB setup dialog with a masked credential field and help links](docs/screenshots/tmdb-en.png)

The app opens this dialog when a credential is needed. **Verify and save** checks the credential before storing it locally. FilmRenamer reuses an existing credential when you upgrade.

## Movie and TV Filenames

### Movies

```text
Sample Movie (2021) [4K HDR10 DD+ Atmos 5.1 EN].mkv
Sample Collection (2019) 2 [1080p DD+ 5.1 EN].mkv
Example Movie (2020) [1080p HLG AAC 2.0 EN].mp4
```

The name contains the matched title, the release year when available, and an optional part or collection number. The square brackets contain technical details and one filename language code. The extension indicates the container.

FilmRenamer can place distinct versions of the same confirmed movie alongside the first or already established copy. Both versions are kept. The move depends on available space, a safe destination, and the absence of filename conflicts.

### TV Series

```text
Example Show/
└── Example Show S02/
    ├── S2E3 – The Return (2021) [1080p DD+ 5.1 EN].mkv
    └── S2E4E5 – Two Chapters (2021) [1080p DD+ 5.1 EN].mkv
```

`S2E3` means season 2, episode 3. `S2E4E5` identifies two episodes in one file. The episode title follows the `–` separator, and the year is included when available. Season folders use two digits, such as `S02`. A show with only season `S01` may keep its episodes directly in the series folder.

### Reading the Square Brackets

| Position | Examples | Meaning |
| --- | --- | --- |
| Resolution | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | Resolution classes use width or height, so cropped widescreen video can retain its class. |
| HDR, when identified | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ`, `HDR` | `DV` means Dolby Vision. HDR10 uses static metadata, HDR10+ adds dynamic metadata, and HLG means Hybrid Log-Gamma. `HDR PQ` identifies the PQ transfer function. |
| Audio format | `TrueHD`, `DD+`, `DD`, `DTS`, `DTS-HD MA`, `DTS-HD HR`, `AAC`, `FLAC`, `PCM`, `Opus`, `MP3` | `DD+` is Dolby Digital Plus (E-AC-3), `DD` is Dolby Digital (AC-3), and `MA` means Master Audio. The filename may use `Audio` if a specific format is unavailable. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos`, `Atmos` | TrueHD and DD+ can each carry Atmos. The filename can emphasize the identified Atmos track. |
| Channel layout | `1.0`, `2.0`, `5.1`, `7.1`, `6ch` | The notation describes the layout or, when the layout is unknown, the channel count. |
| Filename language | `PL`, `EN`, `CZ`, `IT`, `JA`, `KO`, or another code | The final code is the language selected for naming. The player shows the complete track list. |

Resolution classes are evaluated from highest to lowest. The width or height thresholds are `7000 or 4000` for `4320p`, `3500 or 2000` for `4K`, `2500 or 1400` for `2K`, `1800 or 1000` for `1080p`, and `1200 or 700` for `720p`. Below those thresholds, the measured height is followed by `p`.

[Dolby documentation on Atmos and TrueHD](https://professional.dolby.com/tv/dolby-truehd/)

### Title Language and Audio Tracks

Polish audio normally takes precedence when a newly named file has clear language metadata. A file can therefore have a Polish title and a `PL` label while offering Polish, English, or other tracks. English audio usually leads to an English title and `EN` when no Polish track is identified. Existing filename tags and incomplete metadata can affect title selection. A confirmed conflict can be reported for review.

## Settings

### Video

The Video tab saves preferences for **HDR10**, **Dolby Vision**, and **HDR10+** and lets you include **HLG** in the full workflow. In v13.35 the HDR checkboxes are saved and displayed in the window, while the full workflow uses its existing verified rule for Dolby Vision removal. It can remove Dolby Vision from supported files when it verifies a compatible HDR10 base layer. If verification detects a change to protected HDR data, it can retry while retaining Dolby Vision.

The **HDR10** output option in the SDR conversion interface is reserved for future implementation. Select **HLG** if you want to include SDR processing in the full run.

### Audio

| Selection mode | Behavior |
| --- | --- |
| **All tracks in the file** | Default mode. All source audio tracks are kept. The format, language, and channel filters are inactive. |
| **All tracks selected below** | Keeps existing tracks that match the selected languages, formats, and maximum channel layout. |
| **One best track per language** | Keeps the highest-ranked eligible track in each selected language. Ranking considers main audio, format, multichannel audio, Atmos, and the available quality and stream metadata. |
| **TrueHD + DD+ Atmos** | For each selected language, keeps one eligible TrueHD track, preferring TrueHD Atmos, and one eligible DD+ Atmos track when available. If neither format qualifies, the best eligible alternative is kept. |

Format choices include **DD**, **DD+**, **DD+ Atmos**, **TrueHD**, **TrueHD Atmos**, **DTS**, **DTS-HD MA**, and **DTS:X**. With **DD (minimum)** selected, FilmRenamer can keep one existing **AAC**, **Opus**, or **MP3** track as a fallback in a selected language when no configured Dolby or DTS track qualifies. If the format list is cleared, DD is selected as the minimum.

The selected audio languages can be Polish, English, Spanish, Portuguese, German, French, or Italian. Set a maximum of **2.0**, **5.1**, or **7.1** channels, subject to the selected formats. With only DD and/or DTS selected, the highest available setting is **5.1**. The limit filters existing tracks. The track selector copies eligible audio in its existing codec and layout. If a file has audio but no track matches the profile, audio processing records **No changes**, and the workflow continues. Genuine read or verification failures are still reported.

### AI Voice-over

Voice-over output languages are **Polish, English, Spanish, Portuguese, German, French, Italian, and Russian**. The production-country filter offers Poland, the United Kingdom, the United States, Spain, Portugal, Brazil, Germany, France, Italy, and South Korea. A film qualifies if one of its confirmed production countries matches the selection. FilmRenamer checks TMDB or Filmweb when a country filter is active.

With no country selected, the Polish preset retains the established queue for eligible Czech, Italian, Japanese, and Korean films. Other narrator languages can scan eligible MKV films more broadly. Films that already contain audio in the selected narrator language are skipped. To run narration automatically, enable **Include voice-over in the full run**.

## Run Modes

### Enter · Full Workflow

1. Scans the configured library, handles recovery from interrupted work, and identifies movies and TV series. Confident matches can be routed to the configured library category. When a series cannot fit in its destination, eligible episodes can still be processed in place. Supported Blu-ray folders can be imported.
2. Runs optional AI Voice-over and HLG before the standard per-file workflow. The per-file workflow can handle audio selection, supported Dolby Vision cleanup, TS-to-MKV conversion, MP4 title metadata, filenames, and Plex artwork. Confirmed versions and collection moves are handled during processing. Shared placement that needs more information is resolved before the cleanup stage.
3. Cleans up folders, orphaned artwork, and applicable application caches. The stage is labeled **Folders and Collections**. Recovery data needed to finish interrupted operations is retained.
4. Shows the summary and writes reports to **History**. The log includes per-file results and running net space savings when available.

The audio profile and specialized workflows have separate roles. The profile selects existing tracks. TS import and AI Voice-over can create audio as part of their own processing rules.

### SDR → HDR/HLG · HLG

Choose **HLG**, select one or more eligible SDR **MKV** or **MP4** files containing **H.264** or **HEVC** video, and choose **Apply HLG**. The full workflow can also apply HLG to eligible SDR movies when enabled in Video settings.

FilmRenamer sets the HLG transfer signal without encoding the video again. The operation changes signaling. It does not create new highlight detail or perform HDR grading. Existing HDR files are skipped. Before replacement, FilmRenamer checks the expected video parameters, compressed packet hashes and timing, stream properties, chapters, and attachments. Embedded MKV covers are preserved as covers and checked by SHA-256. A successful conversion adds `HLG` to the filename and can rename associated artwork alongside it.

Interrupted publication can resume from a saved copy. During recovery of older MKV copies, the app can restore embedded-cover handling or subtitle default flags before rechecking the file. The log distinguishes the size of an extracted cover from the size of a rewritten MKV.

### AI Voice-over

The mode finds usable subtitles, synchronizes and translates them when needed, or uses speech recognition when suitable subtitles are unavailable. It mixes a synthesized narrator with the original sound and adds a **DD+ 2.0** or **DD+ 5.1** voice-over track. It copies the video and existing tracks into a verified MKV output.

The original may be removed after the output is verified. Saved work can be reused on retry, including generated lines where available. Edge TTS voice synthesis requires internet access. Registered voice-over outputs can also have their filenames checked against the verified narrator track.

## Configuration, History, and Requirements

- Both editions use `%LOCALAPPDATA%\FilmRenamer` for settings and `historia` for console logs, reports, and change records. Check the Movies and TV series folder assignments after upgrading from an older single-list setup.
- Processing scratch files use the per-user work area beside `historia`, named `work` in English and `robocze` in Polish. If the working drive runs short of space, supported operations can ask for another working drive for the current run. Destination space is checked separately.
- For HLG, publication to another volume uses a temporary copy in `FilmRenamer\robocze` at the root of that volume, outside the usual movie folder. On the same volume, HLG uses the primary workspace for publication. Older registered HLG staging folders can be recovered or moved during a later run.
- The full run can remove older audio working copies after matching them to a published movie and verifying SHA-256. Technical logs have a 30-day and 128 MiB retention limit. Reports, undo journals, and recovery copies are excluded from that limit. The TMDB and Filmweb response caches are capped at 32 MiB per service.
- Requirements include **Windows**, **Windows PowerShell**, **Python 3.10+ with tkinter**, **FFmpeg with ffprobe**, and **MediaInfo CLI**. The launcher can attempt to install missing tools through `winget`. Internet access is needed for downloads, catalog lookups, and voice synthesis.
- The selected edition controls the app interface and new user-facing logs and reports. Older logs and media filenames retain their original text.

## Roadmap

The Video settings include saved HDR format preferences. Applying that full format profile during processing and implementing SDR-to-HDR10 conversion are future work.

## Feedback

Include the FilmRenamer version, the mode used, an example filename, and the relevant log or report excerpt. [Open a GitHub issue](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
