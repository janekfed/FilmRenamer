FilmRenamer v13.05 brings a dark desktop window to the Windows utility for organizing movies and TV series for Plex. The release includes two ZIP packages with the same version number, one in English and one in Polish.

## What’s New

- **Desktop controls and setup.** The new window includes a stage indicator, progress bar, live log, mode buttons, and a History shortcut. A dedicated TMDB dialog verifies and saves your API key or read access token. Movies and TV series have separate, editable folder lists.
- **Progress and reports.** Long operations update a single log row with progress, elapsed time, speed, and ETA when available. Wrapped text keeps its indentation. New console logs and user-facing reports use the selected edition’s language.
- **Library organization.** Filenames include available title, year, and technical details such as resolution, HDR, audio format, channels, and naming language. Episodes are grouped by season. Supported workflows include poster lookup for Plex, TS-to-MKV conversion, and Blu-ray folder import.
- **Playback and Polish voice-over.** The full workflow ranks Polish and English audio independently and can remove Dolby Vision without re-encoding a verified HDR10 base layer. The full workflow adds Polish voice-over to eligible Czech, Italian, Japanese, and Korean MKV files before standard audio cleanup. **L** runs the same voice-over step on its own. **A** creates a separate TrueHD-to-DD+ copy. It re-encodes video only when its average bitrate exceeds 40 Mbps, and the converted audio is standard DD+.
- **Recovery and cleanup.** The app checks interrupted transactions on later runs and removes its verified processing leftovers directly from disk. Files needed for recovery are kept.

## Get Started

1. Download `FilmRename_v13.05_EN.zip` from **Assets** and extract the entire archive.
2. Run **Create shortcut with icon.cmd** and open the **FilmRenamer** shortcut.
3. Enter your TMDB API credential and choose Movies and TV series folders. Start with copies of a few files, as the full workflow can rename, move, or replace media.
4. Press **Enter** for the full workflow, **L** for Polish voice-over, **A** for a DD+ playback copy, or **D** to edit the folder lists. If left idle after configuration, the full workflow starts after **10 seconds**.

**Requirements** · Windows with Windows PowerShell, Python 3.10+ with tkinter, FFmpeg with ffprobe, and MediaInfo CLI. The launcher can install missing tools through `winget`. Internet access is needed for downloads, lookups, and voice synthesis.

[English README](https://github.com/janekfed/FilmRenamer/blob/main/README.md)

---

## Wersja polska

FilmRenamer v13.05 wprowadza ciemne okno aplikacji do porządkowania filmów i seriali dla Plex w systemie Windows. Wydanie zawiera dwie paczki ZIP o tym samym numerze wersji, polską i angielską.

### Co nowego

- **Okno aplikacji i konfiguracja.** Nowe okno pokazuje bieżący etap, pasek postępu, dziennik, przyciski trybów i dostęp do Historii. Osobne okno TMDB weryfikuje i zapisuje klucz API lub token dostępu. Foldery filmów i seriali mają oddzielne listy, które można później edytować.
- **Postęp i raporty.** Długie operacje aktualizują jeden wiersz dziennika. Zależnie od operacji pokazują postęp, czas, prędkość i szacowany czas do końca. Zawijane linie zachowują wcięcia. Nowe logi konsoli i raporty dla użytkownika są w języku pobranej wersji.
- **Porządkowanie biblioteki.** Nazwa pliku zawiera dostępny tytuł, rok i dane techniczne, m.in. rozdzielczość, HDR, format audio, układ kanałów i język nazwy. Odcinki trafiają do sezonów. Program wyszukuje plakaty dla Plex, obsługuje konwersję TS do MKV i import obsługiwanych folderów Blu-ray.
- **Dźwięk i polski lektor.** Pełny przebieg ocenia polskie i angielskie ścieżki osobno i może usunąć Dolby Vision bez ponownego kodowania potwierdzonej bazy HDR10. Pełny przebieg dodaje polskiego lektora do kwalifikujących się czeskich, włoskich, japońskich i koreańskich MKV przed standardowymi porządkami audio. **L** uruchamia ten etap osobno. **A** tworzy oddzielną kopię TrueHD → DD+. Ponownie koduje obraz tylko przy średniej przepływności powyżej 40 Mb/s, a konwertowany dźwięk zapisuje jako zwykłe DD+.
- **Odzyskiwanie i sprzątanie.** Przy kolejnym uruchomieniu program sprawdza przerwane transakcje. Zweryfikowane pozostałości obróbki usuwa bezpośrednio z dysku. Pliki niezbędne do odzyskiwania zachowuje.

### Jak zacząć

1. Pobierz `FilmRename_v13.05_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Uruchom **Utwórz skrót z ikoną.cmd**, a potem otwórz skrót **FilmRenamer**.
3. Wklej klucz API lub token TMDB i wskaż foldery filmów i seriali. Zacznij od kopii kilku plików, ponieważ pełny przebieg może je przenieść, zmienić im nazwy lub je zastąpić.
4. Naciśnij **Enter**, aby rozpocząć pełny przebieg, **L**, aby dodać lektora, **A**, aby przygotować kopię DD+, lub **D**, aby edytować foldery. Po konfiguracji i **10 sekundach** bezczynności pełny przebieg wystartuje automatycznie.

**Wymagania** · Windows z Windows PowerShell, Python 3.10+ z tkinter, FFmpeg z ffprobe i MediaInfo CLI. Program może doinstalować brakujące narzędzia przez `winget`. Internet jest potrzebny do pobierania zależności, zapytań do katalogów i syntezy lektora.

[Polskie README](https://github.com/janekfed/FilmRenamer/blob/main/README_PL.md)
