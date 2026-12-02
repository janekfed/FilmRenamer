# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Consistent filenames and season folders for your Plex library.**

FilmRenamer is a Windows utility for organizing movies and TV series.
It looks up titles and release years, reads video and audio properties,
and renames files using a consistent format. It also groups TV episodes
by season and can prepare selected media files for Plex.

[Download FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Quick Start

1. Download the FilmRenamer `.bat` file from **Assets** and put it in a
   writable folder of its own.
2. Create a file named `ustawienia.json` beside the BAT file. Add the
   folders you want to process and enter your TMDB API key. For your first
   run, use a test folder containing copies of a few media files.

   ```json
   {
     "folders": ["C:\\MediaTest"],
     "tmdb_key": "YOUR_TMDB_API_KEY"
   }
   ```

3. Run the BAT file. Press **Enter** to start the full workflow or **Esc**
   to exit. If you leave the menu idle, the full workflow starts after
   three seconds.
4. Check the console summary and the reports in `historia`.

The full workflow can rename, move, or replace files depending on the
operation. Check the folder list before launching the program.

## Key Features

- Rename movies using their title, release year, and available media properties,
  including resolution, HDR format, and audio details.
- Organize TV episodes into season folders and include episode titles in filenames.
- Look up movie posters for use with Plex.
- Import supported Blu-ray folders and convert supported TS recordings to MKV.
- Reuse cached results on later runs and keep reports and change history in `historia`.

## How It Works

FilmRenamer scans the folders listed in `ustawienia.json`. It uses TMDB
and Filmweb for title lookups and reads technical properties with ffprobe
and MediaInfo. The full workflow checks TMDB access before scanning.

The console shows progress and reports files that need attention, such as
unresolved title matches or failed conversions.

## Run Modes

| Key | Mode | What it does |
| --- | --- | --- |
| **Enter** | Full workflow | Scans the configured folders and applies naming, organization, and media processing where applicable. |
| **L** | Polish voice-over | Adds Polish voice-over to eligible MKV files. The program removes the original after verifying the output. |
| **A** | TrueHD to Dolby Digital Plus | Creates a separate MKV copy of a selected film with TrueHD audio and converts the TrueHD tracks to Dolby Digital Plus. The program copies the video when its measured bitrate is at or below 40 Mb/s and re-encodes it above that threshold. |
| **Esc** | Exit | Closes the launcher from the startup menu. |

## Configuration and Reports

- `folders` lists the media folders to process. Add each folder as a
  separate entry and double each backslash in Windows paths, as in the
  example above.
- `tmdb_key` holds the TMDB API key. You can obtain a key from
  [your TMDB account settings](https://www.themoviedb.org/settings/api).
- `historia` contains processing reports and change history. Check it
  alongside the console summary when a file needs attention.

## Requirements

- Windows with Windows PowerShell.
- Python 3.10 or later.
- FFmpeg with ffprobe.
- MediaInfo CLI.
- Internet access for online lookups and dependency downloads.
- `winget` if the launcher needs to install missing tools.

## Feedback

When [opening an issue](https://github.com/janekfed/FilmRenamer/issues),
include the FilmRenamer version, the mode you used, and the relevant
message from the console or the report in `historia`.

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
