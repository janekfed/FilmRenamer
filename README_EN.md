# FilmRenamer

[🇵🇱 Polski](README_PL.md) · [🇬🇧 English](README_EN.md)

**v12.83 · 1,283rd project version · 1,282 updates since the first version**

FilmRenamer organizes movie and TV libraries on Windows. It chooses titles based on the audio language, adds video and audio details to filenames, groups movies into collections and episodes into seasons, and prepares posters for Plex. It can also turn a TV recording or a copied Blu-ray folder structure into a single MKV file and add a Polish voice-over to a movie.

## Project status

FilmRenamer is undergoing final refinements. In **v12.83**, some settings may require manual edits to the code.

In my configured setup, launching `FilmRenamer.bat` is enough to scan the entire library and organize the files that need updating.

On the first launch of the next release, FilmRenamer will ask for your library folders and TMDB key in the terminal. You only need to enter them once. FilmRenamer will save your settings and use them on future runs. When you run the script again, you’ll be able to reopen the setup menu in the terminal and change your saved settings without editing the code.

## What your library looks like after processing

```text
{movie library}/
├── {movie title} (2024) [2160p HDR10 DD+ 5.1 PL].mkv
├── {movie title} (2024) [2160p HDR10 DD+ 5.1 PL].pl.srt
└── {collection name}/
    ├── {movie title} (2018) 1 [1080p DD 5.1 EN].mkv
    ├── {movie title} (2022) 2 [2160p HDR10 DD+ 5.1 PL].mkv
    └── {collection name} Extras/
        └── {bonus feature title} [1080p].mkv

{TV library}/
└── {series title}/
    ├── {series title} S01/
    │   ├── S1E1 – {episode title} [1080p DD 2.0 PL].mkv
    │   └── S1E2 – {episode title} [1080p DD 2.0 PL].mkv
    └── {series title} S02/
        └── S2E1 – {episode title} [1080p DD+ 5.1 PL].mkv
```

`2160p` means 4K video, `HDR10` identifies the HDR format, `DD+ 5.1` means Dolby Digital Plus surround sound, and `PL` indicates Polish. The number `2` after the year indicates the second movie in a collection. `S2E1` means season 2, episode 1. Matching subtitle files share the movie’s base filename. A poster for Plex can also appear alongside the movie.

## Quick start

1. Place `FilmRenamer.bat` in a separate program folder. Run it and press **Esc** when the menu appears to start with configuration. The modules have already been extracted by that point. **If you wait three seconds without choosing a mode, the BAT starts a full run that can modify files.**
2. To run commands directly in a terminal, install **Python 3.10+**, **FFmpeg** with **ffprobe**, and **MediaInfo CLI**. Open a terminal in the program folder and run `python film_renamer.py --check-key`. On first use, this creates `ustawienia.json` and lets you validate your TMDB key.
3. Add your library directories to the `folders` list in `ustawienia.json`. If your directories are on the drive covered by the scan filter, also fill in the marked `D_MEDIA_ROOTS` values in `film_renamer.py`. For your first test, you can use a folder containing copies of a few files.
4. Run `python film_renamer.py --all --preview`. Preview mode writes a report and may save metadata for later use. Your media files stay in place.
5. Review the report, run `FilmRenamer.bat` again, and press **Enter** to start the full run.

## Where to configure the TMDB key and library folders

| Setting | File and location | What to enter |
|---|---|---|
| TMDB key | `tmdb_key` in `ustawienia.json` | Your own TMDB key. You can also run `python film_renamer.py --check-key` and paste it when prompted. |
| Library folders | `folders` in `ustawienia.json` | A list of paths to the movie or TV folders you want FilmRenamer to scan. |
| Folders covered by the scan filter | `D_MEDIA_ROOTS` in `film_renamer.py`, around line **1300** | Replace the placeholders with your own paths if your library is on the drive covered by the filter. |
| Default folders for new configurations | `DEFAULT_MEDIA_FOLDERS` in `film_renamer.py`, directly below `D_MEDIA_ROOTS` | The paths used when creating a new `ustawienia.json`. For an existing configuration, edit the `folders` list in `ustawienia.json`. |

Line numbers refer to **v12.83**. In later versions, search for the setting by name.

**After editing `D_MEDIA_ROOTS` manually**, run `python film_renamer.py --all --preview` to preview changes or `python film_renamer.py --all` to start a full run. Running `FilmRenamer.bat` again extracts the modules and overwrites your local edits to `film_renamer.py`.

**Keep your TMDB key local.** Leave `DEFAULT_TMDB_KEY` in `film_renamer.py` (line **32**) empty in the public copy. Keep any `ustawienia.json` file containing your key out of the repository.

## Folder structure, file organization, and naming

- **Movies.** FilmRenamer cleans up titles and spacing, removes trailing release labels, and adds the confirmed release year and the video and audio properties read from the file. When renaming a movie, it can also rename and move matching external subtitles.
- **Collections.** It groups identified movies and orders them by release date using TMDB. The number after the year reflects the position in the full collection, even if earlier movies are missing from your library. Numbers that are part of the title keep their original position.
- **TV series.** It recognizes patterns such as `S01E02`, `1x02`, and `odc. 02`. It can read the season number from the folder, handle files containing multiple episodes, and convert continuous episode numbering into season-based numbering for recognized layouts.
- **Extras.** It recognizes bonus features, specials, and screenshots and organizes them into folders such as `Extras`, `Featurettes`, `Specials`, and `Screenshots`.

### How FilmRenamer finds and translates titles

1. **Identifies the movie or series.** It compares the source filename, alternate titles, year, and available details such as runtime. For episodes, it also checks the series, season, and episode number.
2. **Chooses the target language.** It considers detected audio tracks and explicit language labels in the filename. For example, a movie with an English filename can receive a Polish title when FilmRenamer detects Polish audio.
3. **Looks for a title in that language.** It checks **Filmweb** and **TMDB** and uses built-in episode catalogs. Filmweb takes priority for Polish episode titles, and TMDB takes priority for English episode titles.
4. **Translates when needed.** If FilmRenamer can confirm the production and the source title but cannot find a title in the selected language, it can translate the title using **MyMemory**. Only the title text is sent to the service. The report records when a translation was used.
5. **Flags uncertain matches.** If there is too little information to establish a reliable title, FilmRenamer can keep the existing title and flag the file for review.

## Library cleanup

- **Standalone movies.** If FilmRenamer confirms that a movie is outside a collection and its dedicated folder contains only one video file, it can move the movie up to the parent folder. It can store the leftover contents in a ZIP archive for recovery.
- **Multiple copies of the same movie.** It compares the title, year, runtime, audio languages, video quality, HDR, and audio quality. It can move the lower-quality copy to a recovery folder on the same drive. If one copy has better video and the other has better audio, it keeps both and records the result in the report.
- **Release leftovers and empty folders.** It tidies up leftover release files, orphaned posters, and empty media folders. It preserves configured library roots and filesystem links.
- **Samples.** It recognizes files and folders explicitly marked `Sample`. A short runtime alone does not qualify a video as a sample.
- **Older posters.** It archives surplus variants and older copies in `historia/archiwum_okladek`. It can restore missing posters from the cache or cleanup history.

## Format conversion

| What you have or want | What FilmRenamer does |
|---|---|
| **A TV recording in a `.ts` file** | Saves the video and selected audio tracks in a single `.mkv` file. It first tries to copy the video without re-encoding. If that fails, it can try a repair method. Failed conversions can be retried. |
| **A copied Blu-ray folder structure** | Reads playlists from the `BDMV` folder. These playlists identify the segments that make up the movie and the order in which they play. FilmRenamer identifies the main feature, saves it as one MKV with chapters, and reports playlists with similar runtimes. Some Blu-ray layouts require FFmpeg and ffprobe with `libbluray` support. |
| **A movie with DTS or TrueHD audio** | During a full run, FilmRenamer can convert selected tracks to Dolby Digital Plus. It considers language, channel layout, and confirmed Atmos when organizing audio. |
| **A Dolby Vision movie with a compatible HDR10 base layer** | For eligible files, FilmRenamer can remove the Dolby Vision layer and preserve the HDR10 video. It confirms the compatible base layer before processing and checks that the video and HDR10/HDR10+ data are preserved after saving. |
| **A separate movie copy with Dolby Digital Plus audio** | In mode **A**, you select an MKV by typing part of its title. FilmRenamer creates a second MKV alongside the original. It converts TrueHD to Dolby Digital Plus with up to 5.1 channels and preserves the other tracks, subtitles, and chapters. If the average video bitrate exceeds 40 Mb/s, it encodes the video to HEVC with a target of 39 Mb/s and a limit of 40 Mb/s. It copies video already within the limit without re-encoding. |
| **An MP4 that shows an outdated title in a player** | Clears the internal title field, which a media player can display independently of the filename. FilmRenamer checks the MP4 structure after saving. |

## Polish voice-over

Mode **L** searches configured directories for eligible MKV files. It checks for existing voice-over copies and skips files with detected Polish audio.

- It uses local text subtitles, preferring Polish subtitles, and synchronizes them with the audio. If there are no usable subtitles, **Whisper** transcribes the speech locally and records the timing of each line.
- When needed, **Argos Translate** with MiniSBD translates the dialogue into Polish. **Edge TTS** generates speech with the **Marek** voice using the dialogue text sent to the service. FilmRenamer sets up the required packages and models on first use.
- It adds a track named `Polski – lektor` to the MKV copy and preserves the original tracks. For a 5.1 mix, it lowers the center channel while the narrator speaks. For other supported layouts, it can create a stereo mix.
- It saves the transcript, translations, generated speech, and final mix. After an interruption, it can reuse completed work and retry missing lines.

## Safeguards and verification

### What happens to the originals

| Operation | What happens to the source |
|---|---|
| **Preview or audit** | Media files stay in place. FilmRenamer saves the inspection results. |
| **Mode A** | The original remains alongside the verified DD+ copy. |
| **Blu-ray import** | The source Blu-ray folder structure stays on disk. FilmRenamer saves a separate MKV file. |
| **TS conversion** | FilmRenamer can remove the source TS after successfully verifying the MKV. |
| **Mode L** | FilmRenamer can remove the source MKV after verifying the voice-over copy. The copy contains the original tracks. |
| **Audio, HDR, and MP4 title processing** | When an operation calls for replacement, FilmRenamer verifies the new file before replacing the original. |
| **Library cleanup** | Copies set aside for recovery and archived leftovers can be restored when recorded in the change history. **Deleted `Sample` files cannot be restored from the change log.** |

### How FilmRenamer checks files

- **Reads video and audio properties from the file.** It uses **ffprobe** and **MediaInfo CLI** to check resolution, codecs, profiles, channels, languages, and indicators for HDR10, HDR10+, HLG, Dolby Vision, Dolby Atmos, and DTS:X. It inspects video frames when needed. It distinguishes a confirmed `5.1` layout from a track reported simply as having six channels.
- **Protects audio quality and language tracks.** It evaluates the best Polish and English tracks separately and protects confirmed Atmos and multichannel audio. A read error on a selected track or conflicting language metadata can stop replacement. It considers the original language when setting the first audio track in movies and preserves the source order of selected tracks in TV episodes.
- **Verifies output before accepting it.** Depending on the operation, it compares runtime, video, audio tracks, subtitles, chapters, and HDR data. It also checks decoding and uses SHA-256 checksums to confirm that selected copied streams contain identical data.
- **Checks for conflicts and available disk space.** It protects existing files from being overwritten. For selected operations, it checks free space and detects changes to the source file during processing.
- **Handles interruptions and errors.** On restart, it attempts to recover supported interrupted audio and MP4 operations. A startup lock prevents two copies from running at the same time from the same program folder. Individual file errors go into the report, and a full run can continue to the next item.
- **Keeps a change history.** It records renames, moves, and archiving. Undo restores supported operations from the log and checks for conflicts during recovery.

## Terminal layout and progress display

The current terminal interface uses Polish labels.

```text
============================================================================
FILMRENAMER V12.83
============================================================================

[Enter] Całość
[L]     Lektor PL
[A]     TrueHD → DD+ | 40 Mb/s
[Esc]   Zakończ
```

**Całość** means full run, **Lektor PL** means Polish voice-over, and **Zakończ** means exit.

- **Version header and countdown.** The red header shows the program version. The full run starts automatically after three seconds if you make no selection.
- **Numbered stages and separate sections for each file.** Stage headings show what the program is doing. File paths, spacing, and indentation make it easier to match messages and results to a specific file.
- **Live progress.** Longer operations update the current line in place. Voice-over mode shows transcription, translation, and speech generation separately. Mode **A** shows analysis, conversion, and verification.
- **Colors and status messages.** Yellow signals a warning. Red marks an error that needs review. `GOTOWE` means processing is complete for that file.
- **Summary.** It lists reported issues and shows the report path. In a full run, **V** lets you acknowledge selected or all reported issues. **Esc** exits without acknowledging them.

## Posters and Plex

- Downloads posters from **TMDB** and uses **Filmweb** when needed. It chooses a language variant and checks image dimensions and aspect ratio.
- Saves the poster next to the movie and can upload it to a matching item in a local Plex library when it can identify that item reliably.
- Reports new uploads, previously confirmed posters, files without a reliable match, and movies outside the Plex libraries.

## Requirements, reports, and command-line options

FilmRenamer runs on **Windows**. `FilmRenamer.bat` uses PowerShell to extract 11 Python modules and an instruction file. It detects **Python 3.10+**, **FFmpeg**, **ffprobe**, and **MediaInfo CLI** and can install missing tools through WinGet. A full run requires your own TMDB key. FilmRenamer supports a saved key, reading a key from the clipboard, and pasting it into a masked prompt.

FilmRenamer scans configured directories and their subdirectories. It recognizes formats including MKV, MP4, AVI, MOV, TS, M2TS, and WEBM. Available operations depend on the file format. Metadata and previous results are stored locally so later runs can skip work already done for unchanged files. CSV reports, JSONL change logs, and JSON diagnostics are saved in the `historia` folder.

Use these options when running `python film_renamer.py` directly.

| Option | Action |
|---|---|
| `--all` | Run the full workflow |
| `--all --preview` | Preview the full workflow |
| `--audit` | Audit video and audio properties |
| `--all --refresh-metadata` | Run the full workflow and read media metadata again |
| `--all --refresh-names` | Run the full workflow and check filenames again |
| `--all --retry-ts` | Run the full workflow and retry failed TS conversions |
| `--check-key` | Validate TMDB access |
| `--lektor` | Run Polish voice-over mode |
| `--audio-ddplus` | Create a separate DD+ copy |
| `--undo [history_file]` | Undo the most recent session or the session recorded in the specified history file |

## Data sources

FilmRenamer uses TMDB and Filmweb to look up titles and posters. It can use MyMemory to translate titles. [TMDB](https://www.themoviedb.org/) · [Filmweb](https://www.filmweb.pl/) · [MyMemory](https://mymemory.translated.net/)

*This product uses the TMDB API but is not endorsed or certified by TMDB.*
