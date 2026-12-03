# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Consistent movie and episode filenames for an organized Plex library.**

FilmRenamer started as a way to reclaim disk space. Its original goal was to optimize movie files by removing redundant audio tracks while preserving selected tracks and video quality. Over time, it grew into a tool for organizing movies and TV series in Plex. Polish voice-over came later, with support for eligible MKV files containing Czech, Italian, Japanese, or Korean audio.

[Download FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Quick Start

1. Download `FilmRename_v13.05_EN.zip` from **Assets** and extract the entire archive to a writable folder.
2. Run **Create shortcut with icon.cmd**. After creating the **FilmRenamer** shortcuts in the app folder and on the Desktop, the setup file removes itself. Open the app using the shortcut.
3. In the **TMDB API key** dialog, paste an **API Key** or **API Read Access Token** and choose **Verify and save**. The field masks the credential. [TMDB API settings](https://www.themoviedb.org/settings/api) · [Official TMDB guide](https://developer.themoviedb.org/docs/getting-started)
4. Select separate **Movies** and **TV series** folders. After selecting a folder, choose **No** to add another one in that category. Either list may be empty. Choose **Save**.
5. The full workflow starts automatically after **10 seconds**. Press **Enter** to start immediately, select another mode, or press **Esc** to close the window.

> The full workflow can rename, move, or replace files. Use copies of a few movies and episodes for your first run.

## Desktop Window

![Dark FilmRenamer window with mode buttons, progress bar, and processing log](docs/screenshots/main-en.png)

The status line beneath the app name displays the countdown or current stage. The bar shows progress for the **current operation** when it can be measured. The log shows the current file, processing decisions, warnings, and results. During longer operations, the progress row updates in place. Depending on the operation, it can show percentage, data processed, speed, elapsed time, and estimated time remaining. Wrapped lines keep their indentation.

| Button or key | Action |
| --- | --- |
| **Run all [Enter]** | Processes the configured library, including eligible Polish voice-over. |
| **Polish voice-over [L]** | Runs the Polish voice-over queue for eligible MKV files on its own. |
| **TrueHD → DD+ [A]** | Searches by part of a movie title and creates a separate MKV playback copy. |
| **Scan folders [D]** | Opens the Movies and TV series lists. Add or remove folders, or move them between the lists. |
| **History** | Opens the directory with logs, reports, and change history. |
| **Esc or close the window** | Closes the app before processing. During processing, it requests cancellation and lets cleanup finish. |

### TMDB API Key

![TMDB setup dialog with a masked credential field, help links, and Verify and save button](docs/screenshots/tmdb-en.png)

The app opens this dialog when no credential has been saved. **TMDB API settings** opens the account page, and **Official TMDB guide** opens the documentation. **Verify and save** stores the credential after a successful check. The screenshots show the app’s window contents and an example run.

## Movie and TV Filenames

### Movies

```text
Sample Movie (2021) [4K HDR10 DD+ Atmos 5.1 EN].mkv
Sample Collection (2019) 2 [1080p DD+ 5.1 EN].mkv
Example Movie (2020) [1080p AAC 2.0 EN].mp4
```

Before the square brackets, the filename contains the matched movie title, the release year in parentheses when available, and an optional part number. In recognized collections, the number after the year identifies the entry in the series. The extension indicates the file container.

### TV Series

```text
Example Show/
└── Example Show S02/
    ├── S2E3 – The Return (2021) [1080p DD+ 5.1 EN].mkv
    └── S2E4E5 – Two Chapters (2021) [1080p DD+ 5.1 EN].mkv
```

In an episode filename, `S2` means season 2 and `E3` means episode 3. `E4E5` identifies two episodes in one file. The episode title follows the `–` separator. A year appears in parentheses when the naming rules determine one. Season directories use two digits, such as `S02`. A show with only season `S01` may keep its episodes directly in the series directory.

### Reading the Square Brackets

| Position | Examples | Meaning |
| --- | --- | --- |
| Resolution | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | `4K` and `2K` are FilmRenamer’s resolution classes, typically 2160p and 1440p. The app considers width **or** height, so cropped widescreen video can retain its class. |
| HDR, when identified | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ`, sometimes `HDR` | `DV` is Dolby Vision. HDR10 uses static metadata, HDR10+ adds dynamic metadata, HLG is Hybrid Log-Gamma, and `HDR PQ` identifies the PQ transfer function. An omitted label means the filename carries no confirmed HDR format. |
| Audio format | `TrueHD`, `DD+`, `DD`, `DTS`, `DTS-HD`, `DTS-HD MA`, `DTS-HD HR`, `AAC`, `FLAC`, `PCM`, `Opus`, `MP3`, `MP2`, `MPEG Audio` | `DD+` is Dolby Digital Plus (E-AC-3), `DD` is Dolby Digital (AC-3), and TrueHD is Dolby’s lossless format. `MA` means Master Audio and `HR` means High Resolution Audio. The generic `Audio` label can appear when a more specific label is unavailable. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos`, `Atmos` | Atmos uses audio object information. TrueHD and DD+ can each carry it. When Atmos is identified, the filename usually highlights it and may omit other Dolby codec labels. |
| Channel layout | `1.0`, `2.0`, `5.1`, `7.1`, for example `6ch` | `2.0` is stereo. `5.1` is five main channels and a low-frequency effects (LFE) channel, while `7.1` is seven main channels and LFE. `6ch` specifies the count when the layout is unknown. |
| Filename language | `PL`, `EN`, sometimes `CZ`, `IT`, `JA`, `KO`, or another code | The last token is the single language selected for naming. Check the player for the full list of available tracks. |

[Dolby documentation on Atmos and TrueHD](https://professional.dolby.com/tv/dolby-truehd/)

Resolution classes are evaluated from highest to lowest. Width or height thresholds are `7000 or 4000` for `4320p`, `3500 or 2000` for `4K`, `2500 or 1400` for `2K`, `1800 or 1000` for `1080p`, and `1200 or 700` for `720p`. Below those thresholds, the app uses the measured height followed by `p`.

### Title Language and Audio Tracks

For newly named files with clear language metadata, **Polish audio takes precedence for naming**. The app looks for the Polish title and uses `PL`. If English audio is also available, the full workflow keeps its highest-ranked version. A movie can therefore have a Polish title and a `PL` label while offering both Polish and English audio in the player. When English audio is present and no Polish track is identified, an English title with `EN` is the usual result.

An existing filename language tag and incomplete audio metadata can influence the title selection. If no tracks are labeled, the app may use clues from the source filename. Use the player or a metadata probe for the exact track inventory.

## Run Modes

### Enter · Full Workflow

1. Scans the selected folders, checks interrupted transactions, and reuses results from earlier runs. Identifies movies and series using catalogs and information in files and directories. Conflicts, locked files, and ambiguous matches go into the report.
2. Before standard audio cleanup, runs Polish voice-over for eligible Czech, Italian, Japanese, and Korean MKV files. If the voice-over fails, it keeps that source intact for a retry and moves on to the rest of the library. Verified voice-over copies retain their original streams.
3. Reads streams with **ffprobe** and **MediaInfo CLI**. Where applicable, it imports the main title from a supported Blu-ray directory, prepares MKV from a TS recording, and optimizes selected audio tracks. It can clear a redundant embedded MP4 title.
4. Uses available clues such as a partial title, year, episode number, or folder name to look up the catalog title of a movie or TV series in TMDB and Filmweb, along with the episode title when available. It cleans up the filename by removing recognized release tags, redundant separators, website addresses, and torrent advertisements. If it cannot reliably confirm the title, it keeps the source name or flags the file for review. It organizes seasons and collections, looks up movie posters, and attempts to sync them with a supported Plex library.
5. Verifies outputs before replacement. Depending on the operation, this includes packet checks, SHA-256, playback timestamps, stream properties, and HDR parameters. The report lists completed operations and files that need review.

**Audio selection.** FilmRenamer ranks Polish and English tracks separately and selects one best track for each language. Main audio ranks first, followed by tracks with at least six channels and then other multichannel tracks. Further criteria are TrueHD with Atmos, other Atmos, lossless encoding, codec, other object-based audio information, channel count, bit depth, and bitrate. It uses the default flag and stream order to break ties.

**Audio optimization.** A verified optimization may drop redundant labeled tracks. The app takes care to keep unlabeled or unrecognized tracks and may keep one usable foreign-language track when neither Polish nor English is available. If the best track cannot be read reliably, it reports the issue and keeps the original. Compatible audio is copied. Eligible DTS and TrueHD without Atmos are encoded as standard DD+ at 48 kHz, up to 5.1, at 768 kbps for multichannel audio, 256 kbps for stereo, or 192 kbps for mono. A selected and verified **TrueHD Atmos** track is copied.

**Dolby Vision and video.** With a verified HDR10 base layer, FilmRenamer can remove Dolby Vision data without re-encoding the video. It checks the video layer and verifies that the required HDR signals were retained. If the HDR10 comparison detects a change, the workflow can retry while keeping Dolby Vision. On the author’s setup, this allows viewing in HDR10 with the TV’s **Dynamic Tone Mapping (DTM)**. The TV applies DTM during playback.

#### Disk Space, Cleanup, and Space Reclaimed

- **Free-space checks.** Before audio optimization, FilmRenamer estimates the size of the new file and checks whether the working drive has enough room for the copy and a safety margin. Before moving a movie or a season to another drive, it checks that the destination has room for the entire group. If space is insufficient, it keeps the source in place and reports the reason.
- **Cleanup after processing.** FilmRenamer removes its temporary working files once verification confirms they are safe to delete. It can also reclaim space from older working copies after verifying the published movie. Recognized junk files, such as torrent advertisements and redundant sidecar files, are archived before removal. Copies needed to recover an interrupted operation are kept.
- **Space reclaimed.** After optimizing a movie, the log compares the sizes of the original and the verified result. It shows the space saved for that movie, the final file size, and the running net savings for the session. If the output is larger, the log reports the increase. Space recovered by removing old working copies is reported separately.

### L · Polish Voice-over

The full workflow includes this step. Press **L** to run it on its own. The app finds eligible MKV files tagged as Czech (`CZ`/`CS`), Italian (`IT`), Japanese (`JA`/`JPN`), or Korean (`KO`/`KOR`). It skips files that already have a Polish audio track. If several source tracks match, it favors the default. For Japanese or Korean, the app checks the audio tags before choosing a source. If none match, it can use an unlabeled track. If all tracks are explicitly labeled as other languages, it skips the file.

The app looks for usable subtitles, synchronizes them, and translates them when needed. When suitable subtitles are unavailable, it uses speech recognition. It mixes a synthetic Polish narrator with the original sound and adds a **Polski – lektor** track in DD+ **2.0** or **5.1**. The mode copies the video and existing tracks. It can remove the source file after verifying the output. Saved lines make it possible to resume incomplete work. Voice synthesis through Edge TTS requires internet access.

### A · TrueHD → DD+ Copy

Enter part of the title and select the movie if several results match. This mode creates a **separate MKV copy** and keeps the original. It converts TrueHD tracks to standard DD+ at 48 kHz, up to 5.1, at 640 kbps for multichannel audio, 256 kbps for stereo, or 160 kbps for mono. Other tracks remain in the copy. This mode’s DD+ conversion does not recreate or transfer Atmos metadata.

At a measured average video bitrate of **40 Mbps** or less, the app copies the video stream. Above that threshold, it re-encodes to HEVC with a 39 Mbps target and a 40 Mbps limit, then validates the output, including supported HDR metadata.

**Why DD+?** In the author’s Plex playback chain, DTS is incompatible. The soundbar can play Atmos carried by DD+, while TrueHD Atmos playback does not work through that chain. A standard DD+ copy makes the audio in selected files playable. Keeping an existing compatible **DD+ Atmos** track preserves Atmos. Support in other Plex setups depends on the client, TV, connection, and audio device.

## Configuration, History, and Requirements

- Both language editions keep settings and history in `%LOCALAPPDATA%\FilmRenamer`. **History** opens the `historia` directory with logs, reports, and change records. When upgrading from an earlier version, check which directories are assigned to Movies and TV series.
- Technical logs have a 30-day and 128 MiB total retention limit, excluding reports, undo journals, and recovery copies.
- Requirements include Windows with Windows PowerShell, Python 3.10+ with tkinter, FFmpeg with ffprobe, and MediaInfo CLI. FilmRenamer attempts to install missing tools through `winget`. Internet access is needed for dependency downloads, catalog lookups, and voice synthesis.

## Roadmap

A **first-run processing profile** is planned, with the option to edit it later. The profile will specify which languages, tracks, audio formats, and HDR formats to keep in output files. Later full runs will apply those same choices across the library.

## Feedback

Include the FilmRenamer version, the mode used, an example filename, and the relevant log or report excerpt. [Open a GitHub issue](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
