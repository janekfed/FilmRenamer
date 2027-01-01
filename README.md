# FilmRenamer

FilmRenamer has evolved through more than 1,300 development iterations, including functional improvements, bug fixes, performance optimizations and architectural refinements. I have manually tested every iteration.


[English version](README.md) · [Wersja polska](README_PL.md)

**A Windows desktop application for metadata-driven media processing and Plex library management.**

FilmRenamer scans configured movie and TV libraries, reads technical media properties, matches titles using TMDB and Filmweb, applies configurable audio and video workflows, creates AI voice-over tracks for eligible MKV movies, verifies processing results, and organizes the final library.

Its overall data flow can be understood through ETL concepts:

**Source → Extract → Staging → Transform → Load → Target**

FilmRenamer applies these ideas to multimedia files. It is not a relational-database ETL platform.

**Current release: [FilmRenamer 14.64](https://github.com/janekfed/FilmRenamer/releases/tag/v14.64)**

[All changes since 14.04](CHANGELOG-14.64.md)

See the release notes for changes since 13.62, including notifications, file-by-file processing, safer media recovery, and improved library sorting.

## Quick Start

1. Download the English ZIP archive from [Releases](https://github.com/janekfed/FilmRenamer/releases) and extract the **entire** archive to a folder.
2. Run `Create shortcut with icon.cmd` from the main folder. It creates `FilmRenamer.lnk` in the application folder and on the Desktop, then removes the shortcut-setup helper.
3. Launch the application using `FilmRenamer.lnk`. If you move the application folder later, run the shortcut-setup command from the ZIP again.
4. On first launch, enter and verify your TMDB API Key or API Read Access Token.
5. Select your Movies folders first, then your TV series folders. You can add multiple folders to either category or leave a category empty. Choose **No** after a folder selection to add another folder to that category, then click **Save**.
6. The full workflow starts after a 60-second countdown. Press **Enter** to start immediately or **Esc** to cancel the countdown.

## Desktop Window

The main window provides access to:

- **Settings** – video, audio and AI voice-over preferences.
- **Scan folders** – separate Movies and TV series roots.
- **History** – diagnostic logs, reports and change records.
- **Full run [Enter]** – the complete library workflow.
- **SDR → HDR/HLG** – a separate conversion workflow for selected files.
- **AI Voice-over** – a separate voice-over workflow for eligible movies.

The window displays the selected processing profile, current status, overall progress and a live processing log. Pressing **Esc** during a run requests a safe stop; unfinished transactions are retained for recovery.

![FilmRenamer desktop window](docs/screenshots/main-en.png)

The **Done**, **Warnings**, and **Errors** counters reflect the current run. The log shows individual operations and signed size changes. Select an error or warning counter to jump to the relevant entry. FilmRenamer notifies you of processing errors and successful completion, with an in-app popup if Windows reports that the system notification is unavailable. Successful runs close automatically after notification. Unresolved errors keep the app open for review.

## TMDB API Key

FilmRenamer uses TMDB for title identification and metadata lookups. Filmweb is also used as an independent source and fallback for supported title and series information.

1. Create or sign in to your TMDB account: [themoviedb.org](https://www.themoviedb.org/login).
2. Open [Settings → API](https://www.themoviedb.org/settings/api).
3. Apply for API access if your account does not already have it.
4. Copy either the **API Key** or the **API Read Access Token**.
5. Paste the credential into FilmRenamer and verify it.

Official documentation: [TMDB API – Getting Started](https://developer.themoviedb.org/docs/getting-started).

The credential is stored locally in the FilmRenamer settings under `%LOCALAPPDATA%\FilmRenamer`. Do not publish your personal API credential or commit it to the repository.

![TMDB API credential dialog](docs/screenshots/tmdb-en.png)

## ETL Architecture

The diagram maps the application's file-based workflow to the main ETL concepts. The Staging Layer is a conceptual grouping of prepared inventory, cached metadata, processing state, work files, queues and transaction records used between discovery and transformation – not a relational staging database or a single physical folder. Transformation Rules are configured separately and feed the Transform stage.

![FilmRenamer ETL architecture](docs/screenshots/etl-architecture.svg)

## Process Architecture

This second diagram expands the actual application workflow. It distinguishes the normal full run from optional AI Voice-over and SDR-to-HDR/HLG passes, and shows where validation, safe publication, logging and recovery apply.

![FilmRenamer end-to-end process architecture](docs/screenshots/process-architecture.svg)

## Library Scanning and Classification

FilmRenamer maintains separate configured roots for Movies and TV series. During a full run, it:

- inventories supported media files and related sidecar files;
- identifies movie, series, episode and bonus-material context;
- reads media properties using FFprobe and, when available, MediaInfo;
- uses TMDB and Filmweb evidence to distinguish movies from TV series;
- checks incomplete downloads, locked files, destination collisions and available disk space;
- moves a recognized group to the appropriate library category only when the classification and destination are sufficiently clear.

A group is not moved when its category cannot be established confidently or when the destination is unsafe or unavailable.

Classification can use alternate and bilingual titles, production years, and the context of a parent folder. A movie can match an adjacent catalog year when the exact title resolves to one result. Uncertain matches are reported before any category move.

### Blu-ray Import

When a readable local Blu-ray folder is found during a full run, FilmRenamer can identify and import its main feature title. The import uses the disc playlist and media information rather than treating every transport-stream segment as an independent movie.

## Movie and TV Filenames

FilmRenamer builds names from catalog information and the properties read from the resulting media file.

### Movies

Typical pattern:

```text
Movie Title (2024) [4K HDR10 DD+ Atmos 5.1 PL].mkv
```

The name can include the title, release year, resolution, confirmed HDR format, audio format, channel layout and language. Collection numbering is retained where applicable.

### TV Series

Typical pattern:

```text
Series Name S01/
└── S1E1 – Episode Title [1080p DD 2.0 PL].mkv
```

Episode names are matched against catalog information where available. Season folders, episode numbers and bonus material are organized according to the detected series structure.

For **Smurfs Classic** recordings, FilmRenamer checks Polish titles against Filmweb’s catalog for *Smurfs* (1981) and uses Dubbingpedia title equivalents when available. It can also use named chapters, an embedded title, descriptions, duration and `.info.json` metadata. Confirmed episodes from the same season are named in playback order and placed in its folder. Ambiguous or cross-season recordings are reported.

### Reading the Square Brackets

| Element | Examples | Meaning |
|---|---|---|
| Resolution | `4K`, `2K`, `1080p`, `720p`, `576p` | Resolution read from the video stream |
| HDR | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ` | Confirmed video dynamic-range / transfer information |
| Audio | `DD`, `DD+`, `TrueHD`, `DTS-HD MA`, `DTS:X` | Audio codec or format identified from the tracks |
| Spatial audio | `DD+ Atmos`, `TrueHD Atmos` | Atmos information when confirmed |
| Channels | `2.0`, `5.1`, `7.1` | Channel layout of the relevant audio track |
| Language | `PL`, `EN`, `CZ`, etc. | Language evidence from audio tracks and supported naming rules |

The filename is checked against the final media properties. A tag is not added simply because it appeared in the source filename.

When tracks use the same codec, the filename displays its highest channel layout. For example, two DD+ tracks in 5.1 and 2.0 produce the single label `DD+ 5.1`. The audio settings govern which tracks are kept.

## Title Language and Audio Tracks

FilmRenamer uses catalog matches and audio-track evidence when deciding how to name a movie or episode. A confirmed Polish audio track can support a Polish title; otherwise, the application uses the available title-language evidence and naming rules.

The interface language does not determine the language used in media filenames. If the title or language evidence is ambiguous, FilmRenamer reports the issue instead of silently forcing an uncertain match.

## Settings

Settings are divided into **Video**, **Audio** and **AI Voice-over**. Preferences are saved locally and used by the full workflow where applicable.

### Video

- Select the HDR formats to retain in the library: HDR10, Dolby Vision and HDR10+.
- Optionally include SDR-to-HDR/HLG processing in the full workflow.
- Choose the conversion mode: HLG (fast), HLG (reference) or HDR10 500 nits (slow).

Dolby Vision handling is guarded by verification of the HDR10 base layer. FilmRenamer does not remove Dolby Vision solely because a filename contains a DV label.

### Audio

Choose how audio tracks should be retained:

| Selection mode | Behaviour |
|---|---|
| All tracks in the file | Preserve the source audio tracks. The format, language and channel filters below do not apply. |
| All tracks selected below | Keep tracks matching the selected formats, languages and maximum channel layout. |
| One best track per language | Select the highest-ranked eligible track for each selected language. |
| TrueHD + DD+ Atmos | Prefer TrueHD (Atmos first) and DD+ Atmos for each selected language. If neither is available, retain the best eligible alternative. |

Additional preferences:

- **Formats:** DD, DD+, DD+ Atmos, TrueHD, TrueHD Atmos, DTS, DTS-HD MA and DTS:X.
- **Languages:** Polish, English, Spanish, Portuguese, German, French and Italian.
- **Maximum channel layout:** 2.0, 5.1 or 7.1.

AAC, Opus and MP3 can be used as fallback formats when no selected Dolby or DTS track matches the requested language. Eligible DTS and non-Atmos lossless tracks can be converted according to the selected policy. Verified TrueHD Atmos is protected from unnecessary re-encoding.

### AI Voice-over

AI Voice-over adds a selected language as an additional audio track to eligible **MKV movie files**.

Available output languages:

- Polish
- English
- Spanish
- Portuguese
- German
- French
- Italian
- Russian

An optional production-country filter uses TMDB or Filmweb metadata. With no country selected, the Polish workflow uses the application's existing Czech, Italian, Japanese and Korean film queue. For other output languages, eligible MKV movies without a track in the selected language can be considered. When suitable subtitles are available, they can provide the text source. Otherwise, FilmRenamer can use Whisper speech recognition. Text translation uses Argos Translate, speech synthesis uses Edge TTS, and the generated speech is synchronized and mixed into the output.

The result is written as a separate MKV copy and verified before the source is retired. If the output cannot be verified, the original is retained. For an initial trial, use copies of a few files in a test folder.

## Run Modes

### Full Workflow

The full workflow is shown in four stages in the log: scan and recover, process files, organize folders and collections, and summarize. Within those stages, FilmRenamer performs the following operations:

1. Recover pending HLG, audio and MP4-title transactions.
2. Scan the configured library roots and inventory the media.
3. Classify and route recognizable movie and TV groups where the destination is safe.
4. Import supported Blu-ray main features.
5. Process each eligible file, including the configured AI Voice-over and SDR-to-HDR/HLG operations. FilmRenamer creates voice-over before audio cleanup when it needs the source track and converts eligible TS input to MKV before SDR processing.
6. Verify final metadata, synchronize the embedded MP4 title where applicable, and update the filename.
7. Organize folders, seasons, collections and movie versions; clean eligible temporary or junk files.
8. Save processing state, change journals and reports, and synchronize local movie posters with Plex when a local Plex connection is available.

The application uses signatures, cached metadata and processing history to avoid repeating work on files that have not changed and do not require another check.

Results from previous runs are reused when the file signatures and relevant settings still match. If a library drive is disconnected, FilmRenamer retains its previous processing history. Collection and folder cleanup uses that history to verify moves and, where possible, restore the previous folder. Plex poster lookup prefers the appropriate language and can fall back to Filmweb.

### SDR → HDR/HLG

The conversion panel offers three modes:

- **HLG (fast):** applies HLG signaling. H.264 and HEVC video can be preserved when a metadata-only change is sufficient. AVI sources are saved as MKV; supported other codecs can be encoded to H.264 when required.
- **HLG (reference):** applies the BBC LUT 5a65 and encodes HEVC Main 10. It accepts SDR sources and tagged FilmRenamer fast-mode copies; other HLG files are skipped.
- **HDR10 500 nits (slow):** uses a tone curve with a 500-nit target peak.

The HLG reference and HDR10 encoding modes run on the CPU. Audio is preserved. FilmRenamer verifies the output, tracks and chapters before replacing the original. Interrupted writes are checked and recovered on a later run.

The BBC LUT 5a65 is distributed under Apache 2.0. See `FilmRenamer_Data/BBC_LUT_LICENSE.txt` in the application package.

Standalone conversion can explicitly include older HLG copies that you know were made in FilmRenamer’s fast mode. Compatible MPG and MPEG sources are saved as MKV. When FilmRenamer recovers a usable copy from a damaged MPEG source or MP2 track, it verifies the result before publishing and flags the copy for review.

### AI Voice-over

This mode can also be started independently from the main window. It processes eligible MKV movies using the selected language and optional country filter. Existing voice-over outputs are tracked so the application can recognize and manage them during later runs.

## Validation, Data Integrity and Recovery

Validation and source protection are applied throughout media operations:

- media streams and technical metadata are re-read after transformations;
- audio payloads, packet data, timestamps, chapters and HDR properties are checked where relevant to the operation;
- hashes and byte comparisons are used for operations that require content-level verification;
- temporary work copies and transaction journals protect source files during writes;
- source replacement or retirement happens only after the required verification succeeds;
- failed or interrupted operations retain recoverable data and are reported for review or retry.

The application can recover interrupted HLG, audio and embedded MP4-title operations on a later run. A warning or failure does not mean that the source has automatically been replaced.

When confirmed source damage prevents SDR-to-HDR/HLG processing from saving a result, FilmRenamer adds `– DAMAGED FILE` before the extension. A repaired file must pass a video and audio readback before the suffix is removed. FilmRenamer can resume a verified partial copy across drives. After MKV/EBML recovery, it checks that the output duration is consistent with the source and retains the original when that check fails. The log records both durations. A full run skips an unchanged rejected copy, while a manual conversion can retry it. A retained `.original` backup is eligible for cleanup in a later full run only when a previous report identifies its successful replacement and that replacement passes another readback.

## History, Reports and Local Data

The **History** button opens the folder containing diagnostic logs, CSV reports and change journals.

FilmRenamer stores its settings and working data per Windows user under:

```text
%LOCALAPPDATA%\FilmRenamer
```

The English and Polish editions share the same user settings and history. The application maintains:

- processing state and media-metadata caches;
- temporary work files;
- JSONL change journals used for recovery and undo;
- CSV reports with file status, source path, destination path and processing reason;
- diagnostic logs for failed or uncertain operations.

Technical logs are pruned after 30 days and are limited to 128 MiB in total. Catalog caches are limited to 32 MiB per service. Reports, undo journals and copies required for media recovery are not included in the technical-log limit.

Previously acknowledged issues remain in history and are omitted from later final lists. The standalone conversion and AI Voice-over modes also write reports.

## Requirements

- Windows
- Windows PowerShell
- Python 3.10 or later with `tkinter`
- FFmpeg and FFprobe
- MediaInfo CLI

The launcher attempts to install Python and missing media tools through `winget`. If `winget` is unavailable or restricted by your organization, install the missing prerequisites separately.

AI Voice-over may install the required Python packages when first used, including `faster-whisper`, `argostranslate`, `ffsubsync` and `edge-tts`.

An internet connection is required for online catalog lookups and the relevant translation / speech services.

## Feedback

For bugs, compatibility issues or feature requests, please use [GitHub Issues](https://github.com/janekfed/FilmRenamer/issues).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)

---

FilmRenamer uses TMDB and Filmweb data services. It is not affiliated with or endorsed by TMDB or Filmweb.
