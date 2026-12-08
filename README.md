# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Consistent movie and episode filenames for an organized Plex library.**

FilmRenamer started as a way to reclaim disk space by removing unwanted audio tracks while preserving the video. It grew into a Windows desktop app for organizing movies and TV series for Plex, applying HLG signaling to eligible SDR files, and adding AI voice-over in eight languages.

[Download FilmRenamer v13.56](https://github.com/janekfed/FilmRenamer/releases/tag/v13.56)

## Quick Start

1. Download `FilmRenamer_v13.56_EN.zip` from **Assets** and extract the entire archive to a folder where the app can write files.
2. Run **Create shortcut with icon.cmd**. Open the **FilmRenamer** shortcut created in the app folder or on the Desktop.
3. In the **TMDB API key** dialog, paste an **API Key** or **API Read Access Token** and click **Verify and save**. [TMDB API settings](https://www.themoviedb.org/settings/api) · [Official TMDB guide](https://developer.themoviedb.org/docs/getting-started)
4. Select your **Movies** and **TV series** folders and click **Save**. You can leave either category empty. When upgrading, check the suggested folder assignments and your processing preferences.
5. The full workflow starts after **60 seconds**. Press **Enter** to start sooner, or **Esc** to cancel the countdown and keep the window open.

> The full workflow can rename, move, or replace files. HLG and AI Voice-over can also replace a source after verification. Try your first run on copies of a few files in a test folder.

## Desktop Window

![FilmRenamer desktop window](docs/screenshots/main-en.png)

The screenshot shows the desktop layout. Version 13.56 adds clearer HLG recovery headings and expands the English processing messages.

The status line shows the current operation or countdown. The progress bar tracks the overall run, while the log shows the current file, elapsed time, speed, and ETA where available. A green check mark indicates success. Warnings are yellow and errors are red. The log retains earlier lines while processing continues.

| Button or key | Action |
| --- | --- |
| **Settings** | Opens the Video, Audio, and AI Voice-over tabs. Edits are saved when you close the panel. |
| **Scan folders** | Opens the Movies and TV series lists. Add or remove folders, or move them between categories. |
| **History** | Opens the folder containing console logs, reports, and change records. |
| **Full run [Enter]** | Processes the configured library. HLG and AI Voice-over can be included through Settings. |
| **SDR → HDR/HLG** | Opens the picker for standalone HLG processing. |
| **AI Voice-over** | Runs voice-over using the saved output language and production-country settings. |
| **Esc** | Cancels the countdown or requests a safe stop. The window stays open and the controls become available when the worker stops. |
| **Close window** | Closes the app. During processing, it requests a safe stop first. |

During a standalone HLG or AI Voice-over run, you can open **Settings** and **History**. Preference changes apply to later runs. Standalone modes keep the window open after completion, and HLG can reuse the previous file selection. When a full run prompts you to review issues, enter the numbers shown in the log in the panel inside the main window, or use `*` to acknowledge all listed issues.

### TMDB API Key

![FilmRenamer TMDB API key dialog](docs/screenshots/tmdb-en.png)

FilmRenamer opens this dialog when a credential is needed. **Verify and save** checks the credential before storing it locally. A valid saved credential is reused after an upgrade.

## Movie and TV Filenames

### Movies

```text
Inception (2010) [4K HDR10 DD+ Atmos 5.1 EN].mkv
The Biscuit Eater (1972) [1080p HLG AAC 2.0 EN].mp4
Boss w spódnicy (1964) [720p AAC 2.0 PL].mkv
```

Movie filenames use the matched title and release year, with a part or collection number when applicable. Distinct editions of the same confirmed movie can be grouped together if there is enough space and the filenames do not collide. Confirmed moves are performed during file processing where possible. Any remaining shared-library organization is handled by the workflow.

### TV Series

```text
Example Show/
└── Example Show S01/
    ├── S1E1 – The Arrival (2025) [1080p DD+ 5.1 EN].mkv
    └── S1E2 – The Crossing (2025) [1080p HLG DD+ 5.1 EN].mkv
```

`S1E1` means season 1, episode 1. Episode ranges can use `S1E1E2`. The title follows the episode marker and the year is in parentheses. A series with one season can keep its episodes directly in the series folder while retaining the `SxEy` markers.

### Reading the Square Brackets

| Position | Examples | Meaning |
| --- | --- | --- |
| Resolution | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | Resolution class derived from the video dimensions, including common cropped widescreen sources. |
| HDR, when identified | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ` | Dolby Vision, HDR10+, HDR10, Hybrid Log-Gamma, or a PQ signal whose HDR10 classification has not been confirmed. |
| Audio format | `TrueHD`, `DD+`, `DD`, `DTS-HD MA`, `DTS:X`, `AAC`, `Opus`, `MP3` | Codec labels for the retained or detected audio tracks. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos` | Added when Atmos is detected on the corresponding Dolby track. |
| Channels | `1.0`, `2.0`, `5.1`, `7.1` | Channel layout of the corresponding track. |
| Filename language | `PL`, `EN`, `ES`, `PT`, `DE`, `FR`, `IT` | Language label used for the filename. A file can contain additional audio languages. |

The resolution classes use width or height thresholds. Starting from the largest class, those thresholds are 7000 px or 4000 px for `4320p`, 3500 px or 2000 px for `4K`, 2500 px or 1400 px for `2K`, 1800 px or 1000 px for `1080p`, and 1200 px or 700 px for `720p`. Below those thresholds, the measured height is used.

### Title Language and Audio Tracks

FilmRenamer uses verified catalog matches and audio metadata when deciding how to name a file. A confirmed Polish title and a suitable Polish track can give the file a `PL` label. The original-language title or another confirmed catalog title can still be used when appropriate. If the evidence is ambiguous, review the title warning in the log. Changing the interface language does not translate existing filenames or media titles.

## Settings

### Video

The Video tab saves your preferences for **HDR10**, **Dolby Vision**, and **HDR10+**, and lets you include **HLG** for movies and episodes in the full workflow. The app can remove a Dolby Vision enhancement from supported sources when it can verify a compatible HDR10 base layer. Full application of every saved HDR preference and standalone SDR-to-HDR10 conversion are still planned.

### Audio

| Selection mode | Behavior |
| --- | --- |
| **All tracks in the file** | Default mode. Preserves the source audio. The format, language, and channel filters apply in the other modes. |
| **All tracks selected below** | Keeps tracks matching the selected languages, formats, and maximum channel layout. |
| **One best track per language** | Keeps the highest-ranked eligible track in each selected language. |
| **TrueHD + DD+ Atmos** | Prefers TrueHD Atmos over standard TrueHD, and keeps an eligible DD+ Atmos track alongside it when available. If neither format is present, it chooses the best eligible remaining track. |

The format list includes DD, DD+, DD+ Atmos, TrueHD, TrueHD Atmos, DTS, DTS-HD MA, and DTS:X. **DD (minimum)** also allows AAC, Opus, or MP3 as a language fallback when no selected Dolby or DTS track matches. The **2.0**, **5.1**, and **7.1** limits filter eligible source tracks. If none of the selected formats supports 7.1 in the app, the limit is capped at 5.1. When no track meets the profile, the workflow reports the outcome and continues without discarding the source audio.

### AI Voice-over

Output languages are Polish, English, Spanish, Portuguese, German, French, Italian, and Russian. The optional country filter uses confirmed production countries from TMDB or Filmweb. With no country filter, Polish voice-over uses the existing Czech, Italian, Japanese, and Korean movie selection. Other output languages can cover eligible MKV movies that lack a track in the selected language. When included in the full workflow, voice-over runs before the standard audio selection.

## Run Modes

### Enter – Full Workflow

1. Scans the configured library, handles unfinished transactions, and checks whether confirmed movies or series belong in a different library category. Space, collisions, and file readiness are checked before applicable moves. HLG work from a previous run has a separate **RECOVERY | HLG** section and its own file count.
2. Runs optional AI Voice-over and HLG before the standard per-file processing. The workflow can then handle audio selection, supported Dolby Vision removal, TS-to-MKV conversion, supported Blu-ray folder imports, embedded MP4 title cleanup, naming, and Plex poster tasks.
3. Organizes shared folders and collections and cleans up eligible folders, orphaned posters, and cached data.
4. Shows the summary and writes reports to **History**. Where available, the log reports saved space and lists warnings and errors for review.

### SDR → HDR/HLG – HLG

Choose one or more **MKV**, **MP4**, or **AVI** files in standalone mode. In the full workflow, the option covers eligible **movies and episodes** in the configured library folders. The log shows separate counts for movies and episodes. The normal HLG queue skips files already marked as HDR, samples, and recognized extras.

- **H.264 and HEVC** are normally copied with updated HLG signaling. Compatible AVI sources are repackaged as MKV. For supported codecs that require re-encoding, such as MPEG-4 Part 2 and VP9, FilmRenamer encodes the video to H.264. Applicable damaged H.264 inputs can also be retried through a repair path. The app reports when that repair may have changed or lost damaged frames.
- **Verification before replacement** checks stream properties, retained tracks, packet data and timing, and chapters as applicable. Embedded MKV covers are checked separately and can be reused during repair. The app can restore MP4 chapter times from the source and retry some MKV timestamp problems without re-encoding. An unverified result leaves the source in place.
- **Recovery** can reuse a saved working copy when its source still matches. After successful verification and publication, the filename gets an `HLG` label. If only the name update was interrupted, recovery can finish that step without repeating the conversion.

### AI Voice-over

Run this mode by itself for eligible MKV movies. FilmRenamer uses the selected output language to create translated speech, mixes it with the original sound, and adds a DD+ voice-over track to the verified MKV. Existing registered voice-over outputs can also have their filenames verified. The app can remove the original after successful verification and publication.

## Configuration, History, and Requirements

- Settings and history are stored per Windows user under `%LOCALAPPDATA%\FilmRenamer`. The EN edition uses `work` and `history`. The PL edition uses `robocze` and `historia`. Earlier journals remain available to the app.
- If the working drive is short on space, supported operations can ask for another drive for the current run. Destination space is checked separately. For final HLG publication across volumes, the verified copy is staged in a hidden temporary folder on the destination volume. It is removed after a successful write. The app also cleans up eligible empty legacy HLG folders.
- Previously verified work can be reused when it still matches the source. Stale audio-remux copies can be removed after they are matched to the published file and verified with SHA-256. Reports, undo journals, and copies required for unfinished transactions remain available.
- TMDB and Filmweb caches are limited to **32 MiB per service**. Technical logs are limited to **30 days** and **128 MiB total**. Reports, undo journals, and recovery copies are excluded from those technical-log limits.
- Requirements include **Windows**, **Windows PowerShell**, **Python 3.10+ with tkinter**, **FFmpeg with ffprobe**, and **MediaInfo CLI**. The launcher can attempt to install missing prerequisites through `winget`. Internet access is needed for downloads, catalog lookups, and voice synthesis.
- The EN and PL packages localize the interface, live processing messages, and new user-facing logs and reports. Paths, filenames, media titles, and old logs keep their original text. Diagnostic details returned by Windows or external tools can appear in the language of those tools.

## Roadmap

The Video tab already saves HDR format preferences. Full application of those preferences and SDR-to-HDR10 conversion remain planned.

## Feedback

Include the FilmRenamer version, the run mode, an example filename, and the relevant log or report excerpt. [Open a GitHub issue](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
