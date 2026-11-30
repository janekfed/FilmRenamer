# FilmRenamer

[🇵🇱 Polski](README_PL.md) · [🇬🇧 English](README_EN.md)

**v12.83 · 1283. wersja projektu · 1282 aktualizacje od pierwszej wersji**

FilmRenamer porządkuje bibliotekę filmów i seriali w Windowsie. Dobiera tytuły do języka dźwięku, opisuje jakość obrazu i audio w nazwach plików, układa kolekcje i sezony oraz przygotowuje plakaty dla Plexa. Potrafi też zamienić nagranie telewizyjne lub skopiowaną strukturę płyty Blu-ray w jeden plik MKV i przygotować film z polskim lektorem.

## Status projektu

FilmRenamer jest na etapie ostatnich szlifów. W wersji **v12.83** część ustawień może wymagać ręcznej edycji kodu.

W mojej skonfigurowanej instalacji wystarczy uruchomić `FilmRenamer.bat`, aby program przeskanował całą bibliotekę i uporządkował pliki wymagające zmian.

Przy pierwszym uruchomieniu kolejnej wersji FilmRenamer poprosi w terminalu o foldery biblioteki i klucz TMDB. Wystarczy podać je raz. Program zapisze ustawienia i użyje ich przy kolejnych uruchomieniach. Przy ponownym uruchomieniu skryptu będzie można wrócić do konfiguracji z poziomu terminala i zmienić zapisane wartości bez edycji kodu.

## Jak wygląda biblioteka po obróbce

```text
{biblioteka filmów}/
├── {tytuł filmu} (2024) [2160p HDR10 DD+ 5.1 PL].mkv
├── {tytuł filmu} (2024) [2160p HDR10 DD+ 5.1 PL].pl.srt
└── {nazwa kolekcji}/
    ├── {tytuł części} (2018) 1 [1080p DD 5.1 EN].mkv
    ├── {tytuł części} (2022) 2 [2160p HDR10 DD+ 5.1 PL].mkv
    └── {nazwa kolekcji} Extras/
        └── {tytuł dodatku} [1080p].mkv

{biblioteka seriali}/
└── {tytuł serialu}/
    ├── {tytuł serialu} S01/
    │   ├── S1E1 – {tytuł odcinka} [1080p DD 2.0 PL].mkv
    │   └── S1E2 – {tytuł odcinka} [1080p DD 2.0 PL].mkv
    └── {tytuł serialu} S02/
        └── S2E1 – {tytuł odcinka} [1080p DD+ 5.1 PL].mkv
```

`2160p` oznacza obraz 4K, `HDR10` określa format HDR, `DD+ 5.1` oznacza dźwięk przestrzenny Dolby Digital Plus, a `PL` wskazuje język polski. Liczba `2` po roku oznacza drugą pozycję w kolekcji. `S2E1` to pierwszy odcinek drugiego sezonu. Powiązane napisy mają wspólny początek nazwy z filmem. Obok filmu może też pojawić się plakat dla Plexa.

## Szybki start

1. Umieść `FilmRenamer.bat` w osobnym folderze programu. Uruchom go i naciśnij **Esc**, gdy pojawi się menu, aby zacząć od konfiguracji. Moduły są już wtedy rozpakowane. **Po trzech sekundach bez wyboru BAT uruchamia pełny przebieg, który może zmieniać pliki.**
2. Do uruchamiania poleceń bezpośrednio w terminalu przygotuj **Python 3.10+**, **FFmpeg** wraz z **ffprobe** i **MediaInfo CLI**. Otwórz terminal w folderze programu i uruchom `python film_renamer.py --check-key`. Przy pierwszym użyciu polecenie tworzy `ustawienia.json` i pozwala sprawdzić własny klucz TMDB.
3. W `ustawienia.json` wpisz katalogi swojej biblioteki na liście `folders`. Jeśli wybrane katalogi znajdują się na dysku objętym filtrem zakresu skanowania, uzupełnij także oznaczone wartości `D_MEDIA_ROOTS` w `film_renamer.py`. Na pierwszą próbę możesz użyć folderu z kopiami kilku plików.
4. Uruchom `python film_renamer.py --all --preview`. Podgląd zapisuje raport i może zapisać metadane pomocnicze. Pliki multimedialne pozostają na miejscu.
5. Po przejrzeniu raportu uruchom ponownie `FilmRenamer.bat` i wybierz **Enter**, aby wykonać pełny przebieg.

## Gdzie ustawić klucz TMDB i foldery biblioteki

| Ustawienie | Plik i miejsce | Co wpisać |
|---|---|---|
| Klucz TMDB | `ustawienia.json` → `tmdb_key` | Własny klucz TMDB. Możesz też uruchomić `python film_renamer.py --check-key` i wkleić klucz, gdy program o niego poprosi. |
| Foldery biblioteki | `ustawienia.json` → `folders` | Listę ścieżek do katalogów z filmami lub serialami, które program ma przeskanować. |
| Foldery objęte filtrem skanowania | `film_renamer.py` → `D_MEDIA_ROOTS`, okolice wiersza **1300** | Własne ścieżki w miejsce oznaczonych wartości, jeśli biblioteka znajduje się na dysku objętym filtrem. |
| Domyślne foldery nowej konfiguracji | `film_renamer.py` → `DEFAULT_MEDIA_FOLDERS`, tuż pod `D_MEDIA_ROOTS` | Ścieżki używane przy tworzeniu nowego `ustawienia.json`. W istniejącej konfiguracji zmień listę `folders` bezpośrednio w `ustawienia.json`. |

Numery wierszy dotyczą wersji **v12.83**. W kolejnych wersjach wyszukaj ustawienie po nazwie.

**Po ręcznej zmianie `D_MEDIA_ROOTS`** uruchamiaj podgląd przez `python film_renamer.py --all --preview`, a pełny przebieg przez `python film_renamer.py --all`. Ponowne uruchomienie `FilmRenamer.bat` rozpakowuje moduły i nadpisuje lokalną edycję `film_renamer.py`.

**Klucz przechowuj lokalnie.** Pole `DEFAULT_TMDB_KEY` w `film_renamer.py` (wiersz **32**) pozostaw puste w publicznej kopii. Nie publikuj `ustawienia.json` zawierającego Twój klucz.

## Formatowanie folderów, plików, struktury i nazewnictwa

- **Filmy.** FilmRenamer porządkuje tytuł i odstępy, usuwa końcowe dopiski wydania oraz dodaje potwierdzony rok i odczytane parametry obrazu i dźwięku. Przy zmianie nazwy może odpowiednio nazwać powiązane napisy zewnętrzne i przenieść je razem z filmem.
- **Kolekcje.** Grupuje rozpoznane części i ustala ich kolejność według dat premier w TMDB. Numer po roku uwzględnia pozycję w całej kolekcji, także gdy na dysku brakuje wcześniejszych części. Liczby należące do tytułu zachowują swoje miejsce.
- **Seriale.** Rozpoznaje zapisy takie jak `S01E02`, `1x02` i `odc. 02`. Odczytuje numer sezonu z folderu, obsługuje odcinki łączone i w rozpoznanych układach przelicza numerację ciągłą na numerację w obrębie sezonu.
- **Dodatki.** Rozpoznaje materiały dodatkowe, odcinki specjalne i zrzuty ekranu. Porządkuje je w folderach takich jak `Extras`, `Featurettes`, `Specials` i `Screenshots`.

### Jak FilmRenamer wybiera i tłumaczy tytuł

1. **Rozpoznaje produkcję.** Porównuje nazwę źródłową, alternatywne tytuły, rok i dostępne dane, np. czas trwania. Przy odcinkach bierze pod uwagę także serial, sezon i numer odcinka.
2. **Ustala język docelowy.** Uwzględnia wykryte ścieżki dźwiękowe i jawne oznaczenia języka w nazwie. Film zapisany pod angielską nazwą może więc otrzymać polski tytuł po wykryciu polskiego dźwięku.
3. **Szuka gotowego tytułu w tym języku.** Sprawdza **Filmweb** i **TMDB** oraz korzysta z wbudowanych katalogów odcinków. Przy polskich tytułach odcinków pierwszeństwo ma Filmweb, a przy angielskich TMDB.
4. **W razie potrzeby tłumaczy.** Jeśli produkcja i tytuł źródłowy są potwierdzone, a w bazach brakuje tytułu w wybranym języku, FilmRenamer może przetłumaczyć go przez **MyMemory**. Do usługi trafia sam tekst tytułu. Użycie tłumaczenia jest odnotowane w raporcie.
5. **Sygnalizuje brak pewności.** Gdy dostępne dane nie wystarczą do ustalenia wiarygodnego tytułu, program może zachować dotychczasowy tytuł i zgłosić pozycję do sprawdzenia.

## Porządki

- **Samodzielne filmy.** Jeśli program potwierdzi, że film nie należy do kolekcji, a w jego osobnym folderze znajduje się tylko jeden plik wideo, może przenieść film do katalogu nadrzędnego. Pozostałości folderu może zachować w archiwum ZIP na potrzeby cofania.
- **Kopie tego samego filmu.** Porównuje tytuł, rok, czas trwania, języki ścieżek, jakość obrazu, HDR i jakość dźwięku. Słabszą kopię może odłożyć do katalogu odzyskiwania na tym samym dysku. Jeśli jedna wersja ma lepszy obraz, a druga lepszy dźwięk, zachowuje obie i odnotowuje to w raporcie.
- **Pozostałości po wydaniach i puste katalogi.** Porządkuje zbędne pliki pomocnicze, osierocone plakaty i faktycznie puste katalogi związane z mediami. Zachowuje skonfigurowane katalogi główne oraz dowiązania.
- **Próbki.** Rozpoznaje jawnie oznaczone pliki lub foldery `Sample`. Sam krótki czas trwania nagrania nie wystarcza do uznania go za próbkę.
- **Starsze plakaty.** Archiwizuje zbędne warianty i starsze kopie w `historia/archiwum_okladek`. Brakujące plakaty może odzyskać z pamięci lub historii sprzątania.

## Konwersja formatów

| Co masz lub co chcesz uzyskać | Co robi FilmRenamer |
|---|---|
| **Nagranie telewizyjne w pliku `.ts`** | Zapisuje obraz i wybrane ścieżki dźwiękowe w jednym pliku `.mkv`. Najpierw próbuje skopiować obraz bez ponownego kodowania. W razie problemu może użyć wariantu naprawczego. Nieudane konwersje można ponowić. |
| **Skopiowaną strukturę płyty Blu-ray** | Odczytuje playlisty z folderu `BDMV`. Określają one, które fragmenty składają się na film i w jakiej kolejności je odtworzyć. Program wybiera główny materiał, zapisuje go w jednym MKV z rozdziałami i zgłasza playlisty o zbliżonej długości. Przy niektórych strukturach potrzebne są FFmpeg i ffprobe z obsługą `libbluray`. |
| **Film z dźwiękiem DTS lub TrueHD** | W trybie **Całość** może przekonwertować wybrane ścieżki do Dolby Digital Plus. Przy porządkowaniu audio uwzględnia język, układ kanałów i potwierdzony Atmos. |
| **Film z Dolby Vision i zgodną warstwą HDR10** | W kwalifikujących się plikach może usunąć warstwę Dolby Vision i zachować obraz HDR10. Najpierw potwierdza zgodną warstwę bazową, a po zapisie sprawdza zachowanie obrazu i danych HDR10/HDR10+. |
| **Osobną kopię filmu z dźwiękiem Dolby Digital Plus** | W trybie **A** wybierasz MKV po fragmencie tytułu. Program tworzy drugi plik MKV obok oryginału. Zamienia TrueHD na Dolby Digital Plus z maksymalnie 5.1 kanałami i zachowuje pozostałe ścieżki, napisy oraz rozdziały. Jeśli średni bitrate, czyli ilość danych obrazu na sekundę, przekracza 40 Mb/s, program koduje obraz do HEVC z celem 39 Mb/s i limitem 40 Mb/s. Obraz mieszczący się w limicie kopiuje bez ponownego kodowania. |
| **Plik MP4 z nieaktualnym tytułem w odtwarzaczu** | Czyści wewnętrzne pole tytułu, które odtwarzacz może wyświetlać niezależnie od nazwy pliku w folderze. Po zapisie sprawdza strukturę MP4. |

## Polski lektor

Tryb **L** wyszukuje kwalifikujące się pliki MKV w skonfigurowanych katalogach. Uwzględnia gotowe kopie lektorskie i pomija pliki z rozpoznanym polskim dźwiękiem.

- Korzysta z lokalnych napisów tekstowych, preferując polskie, i synchronizuje je z dźwiękiem. Gdy brakuje użytecznych napisów, **Whisper** lokalnie rozpoznaje mowę i ustala czasy kwestii.
- W razie potrzeby **Argos Translate** z MiniSBD tłumaczy kwestie na polski. **Edge TTS** generuje głos **Marek** na podstawie tekstu przekazanego do usługi. Przy pierwszym użyciu program przygotowuje potrzebne pakiety i modele.
- Dodaje do kopii MKV ścieżkę `Polski – lektor` i zachowuje oryginalne ścieżki. W miksie 5.1 ścisza kanał centralny podczas kwestii lektora. W innych obsługiwanych układach może utworzyć miks stereo.
- Zapisuje rozpoznane kwestie, tłumaczenia, nagrania lektora i gotowy miks. Po przerwaniu wznawia pracę, wykorzystując zapisane etapy i ponawiając brakujące kwestie.

## Zabezpieczenia i kontrole

### Co dzieje się z oryginałami

| Operacja | Co dzieje się z plikiem źródłowym |
|---|---|
| **Podgląd lub audyt** | Pliki multimedialne pozostają na miejscu. Program zapisuje wyniki sprawdzenia. |
| **Tryb A** | Oryginał pozostaje obok zweryfikowanej kopii z DD+. |
| **Import Blu-ray** | Źródłowa struktura płyty pozostaje na dysku. Program zapisuje osobny MKV. |
| **Konwersja TS** | Program może usunąć źródłowy TS po pomyślnej weryfikacji MKV. |
| **Tryb L** | Program może usunąć źródłowy MKV po zweryfikowaniu kopii z lektorem. Kopia zawiera oryginalne ścieżki. |
| **Porządkowanie audio, obrazu HDR i tytułu MP4** | Tam, gdzie operacja przewiduje podmianę, program weryfikuje nowy plik przed zastąpieniem oryginału. |
| **Sprzątanie biblioteki** | Odłożone kopie i zarchiwizowane pozostałości można odzyskać w zakresie zapisanym w historii. **Usunięcia `Sample` nie można cofnąć z dziennika zmian.** |

### Jak program sprawdza pliki

- **Odczytuje rzeczywiste parametry obrazu i dźwięku.** Korzysta z **ffprobe** i **MediaInfo CLI**. Sprawdza rozdzielczość, kodeki, profile, kanały, języki oraz oznaczenia HDR10, HDR10+, HLG, Dolby Vision, Dolby Atmos i DTS:X. W razie potrzeby analizuje klatki obrazu. Rozróżnia potwierdzony układ `5.1` od samej informacji o sześciu kanałach.
- **Chroni jakość i języki audio.** Ocenia najlepszą ścieżkę PL i najlepszą EN osobno. Chroni potwierdzony Atmos oraz dźwięk wielokanałowy. Błąd odczytu wybranej ścieżki lub sprzeczne oznaczenia języka mogą wstrzymać podmianę. Przy ustawianiu pierwszej ścieżki filmu uwzględnia język oryginału, a w serialach zachowuje kolejność wybranych ścieżek ze źródła.
- **Sprawdza wynik przed zatwierdzeniem.** Zależnie od operacji porównuje czas trwania, obraz, ścieżki dźwiękowe, napisy, rozdziały i dane HDR. Sprawdza również dekodowanie. Dla wybranych kopiowanych strumieni porównuje sumy SHA-256, aby potwierdzić identyczność danych.
- **Sprawdza miejsce i kolizje.** Chroni istniejące pliki przed nadpisaniem. Przy wybranych operacjach sprawdza wolne miejsce i wykrywa zmianę pliku źródłowego w trakcie pracy.
- **Obsługuje przerwania i błędy.** Przy kolejnym uruchomieniu próbuje odzyskać obsługiwane przerwane operacje audio i MP4. Blokada startowa chroni przed jednoczesną pracą dwóch kopii w tym samym folderze programu. Błąd pojedynczego pliku trafia do raportu, a pełny przebieg może przejść do następnej pozycji.
- **Prowadzi historię zmian.** Zapisuje zmiany nazw, przeniesienia i archiwizację. Cofanie przywraca obsługiwane operacje z dziennika i sprawdza przy tym kolizje.

## Formatowanie wizualne procesu w terminalu

```text
============================================================================
FILMRENAMER V12.83
============================================================================

[Enter] Całość
[L]     Lektor PL
[A]     TrueHD → DD+ | 40 Mb/s
[Esc]   Zakończ
```

- **Nagłówek i odliczanie.** Czerwony nagłówek pokazuje wersję programu. Po trzech sekundach bez wyboru menu uruchamia tryb **Całość**.
- **Numerowane etapy i osobne bloki plików.** Nagłówki pokazują bieżący etap. Ścieżki, odstępy i wcięcia pomagają powiązać komunikaty, czynności i wyniki z konkretnym plikiem.
- **Postęp na żywo.** Dłuższe operacje aktualizują wiersz w miejscu. W trybie lektora osobno widać rozpoznawanie mowy, tłumaczenie i generowanie głosu. Tryb **A** pokazuje analizę, konwersję i weryfikację.
- **Kolory i statusy.** Żółty oznacza ostrzeżenie, czerwony błąd wymagający sprawdzenia. `GOTOWE` sygnalizuje zakończoną obróbkę pliku.
- **Podsumowanie.** Zbiera zgłoszone problemy i wskazuje raport. W trybie **Całość** klawisz **V** pozwala zatwierdzić wybrane lub wszystkie zgłoszone pozycje. **Esc** umożliwia wyjście bez zatwierdzania.

## Plakaty i Plex

- Pobiera plakaty z **TMDB**, a w razie potrzeby z **Filmwebu**. Dobiera wariant językowy oraz sprawdza wymiary i proporcje grafiki.
- Zapisuje plakat obok filmu i może przesłać go do jednoznacznie dopasowanej pozycji w lokalnej bibliotece Plex.
- Rozróżnia nowe przesłania, wcześniej potwierdzone plakaty, brak pewnego dopasowania i filmy spoza bibliotek Plexa.

## Wymagania, raporty i opcje terminala

FilmRenamer działa w **Windowsie**. `FilmRenamer.bat` używa PowerShella do rozpakowania 11 modułów Pythona i instrukcji. Wykrywa **Python 3.10+**, **FFmpeg**, **ffprobe** oraz **MediaInfo CLI**. Brakujące narzędzia może doinstalować przez WinGet. Do pełnego przebiegu potrzebny jest własny klucz TMDB. Program obsługuje klucz zapisany w ustawieniach, odczyt ze schowka i maskowane wklejanie w terminalu.

Program skanuje wskazane katalogi wraz z podfolderami. Rozpoznaje m.in. MKV, MP4, AVI, MOV, TS, M2TS i WEBM. Dostępne operacje zależą od formatu pliku. Metadane i wyniki wcześniejszej obróbki przechowuje lokalnie, dzięki czemu w kolejnych przebiegach może pominąć pracę wykonaną już dla niezmienionych plików. Raporty CSV, dzienniki zmian JSONL i diagnostyka JSON trafiają do katalogu `historia`.

Poniższe opcje są dostępne przy bezpośrednim uruchomieniu `python film_renamer.py`.

| Opcja | Działanie |
|---|---|
| `--all` | Pełny przebieg |
| `--all --preview` | Podgląd pełnego przebiegu |
| `--audit` | Sam audyt techniczny obrazu i dźwięku |
| `--all --refresh-metadata` | Pełny przebieg z wymuszonym odczytem metadanych |
| `--all --refresh-names` | Pełny przebieg z ponowną kontrolą nazw |
| `--all --retry-ts` | Pełny przebieg z ponowieniem nieudanych konwersji TS |
| `--check-key` | Sprawdzenie dostępu do TMDB |
| `--lektor` | Tryb polskiego lektora |
| `--audio-ddplus` | Tryb tworzenia osobnej kopii DD+ |
| `--undo [plik_historii]` | Cofnięcie ostatniej lub wskazanej sesji |

## Źródła danych

FilmRenamer korzysta z TMDB i Filmwebu do wyszukiwania tytułów oraz plakatów. Do tłumaczenia tytułów może używać MyMemory. [TMDB](https://www.themoviedb.org/) · [Filmweb](https://www.filmweb.pl/) · [MyMemory](https://mymemory.translated.net/)

*This product uses the TMDB API but is not endorsed or certified by TMDB.*
