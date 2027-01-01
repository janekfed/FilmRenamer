# FilmRenamer 14.64

## English

FilmRenamer 14.64 compares four audio samples from a segment inside a compilation against episodes in the same library. A match can identify one story even when the rest is unknown. A sample match alone does not authorize deletion.

### Changes since 14.04

- **Episode identification.** Filmweb, TMDB and TVmaze catalogs, alternate titles, chapter and upload metadata, Polish and English title-card OCR, opening sequences, black frames, scene changes and keyframes help locate stories. Numbered two-part episodes have separate handling.
- **Dialogue and plot.** Local subtitles, Whisper transcription, multilingual plot matching, Polish TMDB descriptions and optional local EN–PL translation. Previously analyzed dialogue can be reused after a move or recovered from diagnostics. Some models download on first use.
- **Movies and series.** Unnumbered recordings and pending folders are checked within the series. Ambiguous movie matches can use subtitles or speech samples alongside TMDB metadata.
- **Splitting.** One full-run setting controls splitting. Partial plans preserve unresolved intervals. Added checks for keyframes, timestamps, packet continuity, decoding, audio and subtitle metadata. Existing episodes are checked individually.
- **Duplicates.** Audio, visual and dialogue comparisons narrow down candidates. Full recording checks can move verified redundant copies to a recovery folder. Uncertain versions stay available. Moving a file on the same drive does not free space.
- **File safety.** Busy or recently changed files are deferred for 90 seconds from creation or modification. Protected comparison targets are checked again. Added disk space checks, cross-drive transfer handling, recovery reconciliation and cleanup of verified temporary remnants.
- **Video and audio.** Improved MPEG-2 interlacing checks, mixed field order handling in HLG, H.264 segment joining and MP4 timestamp retries. Spoken-language checks can flag inconsistent track labels.
- **Interface and reporting.** Separate overall and queue progress, remaining counts, queue ETA, per-file episode results, comparison logs, remnant reports, Windows notification registration and settings scrolling.

Recognition depends on available evidence. The full file inventory below compares the distributed packages, including both launchers.

## Polski

W 14.64 program porównuje cztery próbki dźwięku z fragmentu kompilacji z odcinkami w bibliotece. Może rozpoznać jeden odcinek, gdy pozostałe są nieznane. Sama zgodność próbek nie wystarcza do usunięcia nagrania.

### Zmiany od 14.04

- **Rozpoznawanie odcinków.** Katalogi Filmweb, TMDB i TVmaze, alternatywne tytuły, rozdziały, metadane nagrań, odczyt plansz po polsku i angielsku, czołówki, czarne ekrany, zmiany scen i klatki kluczowe. Osobna obsługa oznaczonych podwójnych odcinków.
- **Dialogi i fabuła.** Lokalne napisy, transkrypcja Whisper, wielojęzyczne porównywanie fabuły, polskie opisy TMDB i opcjonalne tłumaczenie EN–PL. Indeks treści umożliwia wykorzystanie dialogów po przeniesieniu filmu i odzyskanie zapisów z diagnostyki. Pierwsze użycie może wymagać pobrania modeli.
- **Filmy i seriale.** Analiza nagrań bez numeru oraz folderu Nierozpoznane w obrębie serialu. Przy kilku pasujących filmach program może porównać napisy lub próbki mowy z opisami TMDB.
- **Podział.** Jeden przełącznik w pełnym przebiegu, częściowy podział z zachowaniem nierozpoznanych fragmentów i osobna kontrola istniejących odcinków. Poprawki dotyczą klatek kluczowych, znaczników czasu, ciągłości pakietów, dekodowania i metadanych audio oraz napisów.
- **Kopie.** Porównanie obrazu, dźwięku i dialogów oraz kontrola całego nagrania. Potwierdzone kopie mogą trafić do folderu odzyskiwania. Niepewne wersje pozostają do sprawdzenia. Przeniesienie na tym samym dysku nie zwalnia miejsca.
- **Ochrona plików.** Pomijanie trwającego zapisu i plików młodszych niż 90 sekund od utworzenia lub zmiany. Dodatkowa kontrola chronionych plików docelowych, sprawdzanie wolnego miejsca, przenoszenie między dyskami, wznawianie pracy i sprzątanie zweryfikowanych pozostałości.
- **Obraz i dźwięk.** Poprawki przeplotu MPEG-2, zmiennej kolejności półobrazów w HLG, łączenia H.264 i ponawiania zapisu MP4 przy problemach ze znacznikami czasu. Kontrola zgodności języka mowy z oznaczeniem ścieżki.
- **Interfejs i raporty.** Osobne paski przebiegu i kolejki, liczba pozostałych pozycji, szacowany czas kolejki, wyniki dla każdego pliku, dziennik porównań, raport pozostałości, rejestracja powiadomień Windows i przewijanie ustawień.

Dane TVmaze / TVmaze data: https://www.tvmaze.com/ ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).

### Added / Dodano (27)

- `FilmRenamer_Data/ReadEpisodeTitles.ps1`
- `FilmRenamer_Data/RegisterNotificationShortcut.ps1`
- `FilmRenamer_Data/dialogue_index.py`
- `FilmRenamer_Data/disk_preflight.py`
- `FilmRenamer_Data/episode_check.py`
- `FilmRenamer_Data/episode_compilations.py`
- `FilmRenamer_Data/episode_dialogue.py`
- `FilmRenamer_Data/episode_fingerprints.py`
- `FilmRenamer_Data/episode_full.py`
- `FilmRenamer_Data/episode_keyframes.py`
- `FilmRenamer_Data/episode_native.py`
- `FilmRenamer_Data/episode_ocr.py`
- `FilmRenamer_Data/episode_peers.py`
- `FilmRenamer_Data/episode_polish.py`
- `FilmRenamer_Data/episode_portals.py`
- `FilmRenamer_Data/episode_results.py`
- `FilmRenamer_Data/episode_story_profiles.py`
- `FilmRenamer_Data/episode_visual.py`
- `FilmRenamer_Data/movie_dialogue.py`
- `FilmRenamer_Data/queue_meter.py`
- `FilmRenamer_Data/recovery_reconcile.py`
- `FilmRenamer_Data/relocation_transfer.py`
- `FilmRenamer_Data/remnant_audit.py`
- `FilmRenamer_Data/reviewed_episode_fingerprints.json`
- `FilmRenamer_Data/short_stories.py`
- `FilmRenamer_Data/spoken_language.py`
- `FilmRenamer_Data/verified_work.py`

### Modified / Zmieniono (19)

- `FilmRenamer_Data/NotifyError.ps1`
- `FilmRenamer_Data/Start.ps1`
- `FilmRenamer_Data/audio_optimizer.py`
- `FilmRenamer_Data/bluray_import.py`
- `FilmRenamer_Data/english_messages.txt`
- `FilmRenamer_Data/film_renamer.py`
- `FilmRenamer_Data/filmweb_titles.py`
- `FilmRenamer_Data/hlg.py`
- `FilmRenamer_Data/launcher.pyw`
- `FilmRenamer_Data/library_routing.py`
- `FilmRenamer_Data/mp4_title.py`
- `FilmRenamer_Data/plex_copy.py`
- `FilmRenamer_Data/preferences.py`
- `FilmRenamer_Data/settings_panel.py`
- `FilmRenamer_Data/ts_converter.py`
- `FilmRenamer_Data/voiceover.py`
- `FilmRenamer_Data/work_files.py`
- `FilmRenamer_Data/worker.py`
- `README.txt`
