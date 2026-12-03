# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Spójne nazwy filmów i odcinków oraz biblioteka uporządkowana pod Plex.**

FilmRenamer powstał z potrzeby odzyskania miejsca na dysku. Pierwszym celem była optymalizacja plików filmowych przez usuwanie zbędnych ścieżek audio i zachowanie wybranych ścieżek oraz jakości obrazu. Z czasem program rozwinął się w narzędzie do porządkowania filmów i seriali w Plex. Później doszła funkcja dodawania polskiego lektora do kwalifikujących się plików MKV z czeskim, włoskim, japońskim lub koreańskim dźwiękiem.

[Pobierz FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Szybki start

1. Pobierz `FilmRename_v13.05_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym możesz zapisywać pliki.
2. Uruchom **Utwórz skrót z ikoną.cmd**. Po zapisaniu skrótów **FilmRenamer** w folderze programu i na Pulpicie plik konfigurujący usuwa się. Uruchom aplikację skrótem.
3. W oknie **Klucz API TMDB** wklej **API Key** lub **API Read Access Token** i wybierz **Sprawdź i zapisz**. Pole ukrywa wpisany klucz. [Ustawienia API TMDB](https://www.themoviedb.org/settings/api) · [Oficjalna instrukcja TMDB](https://developer.themoviedb.org/docs/getting-started)
4. Wskaż osobno foldery **Filmy** i **Seriale**. Po wskazaniu folderu wybierz **Nie**, jeśli chcesz dodać kolejny w tej kategorii. Jedną z list możesz zostawić pustą. Wybierz **Zapisz**.
5. Po konfiguracji pełny przebieg ruszy automatycznie po **10 sekundach**. Wciśnij **Enter**, aby rozpocząć od razu, wybierz inny tryb lub naciśnij **Esc**, aby zamknąć okno.

> Pełny przebieg może zmieniać nazwy, przenosić i zastępować pliki. Pierwszą próbę wykonaj na kopiach kilku filmów i odcinków.

## Okno aplikacji

![Ciemne okno FilmRenamera z przyciskami, paskiem postępu i dziennikiem pracy](docs/screenshots/main-pl.png)

Pod nazwą programu widać odliczanie lub bieżący etap pracy. Pasek pokazuje postęp **bieżącej operacji**, gdy można go zmierzyć. Dziennik poniżej pokazuje aktualny plik, decyzje programu, ostrzeżenia i wyniki. Podczas dłuższych operacji wiersz postępu aktualizuje się w miejscu. Zależnie od operacji pokazuje procent, ilość danych, prędkość, upływ czasu i szacowany czas do końca. Zawijane wiersze zachowują wcięcie.

| Przycisk lub klawisz | Działanie |
| --- | --- |
| **Uruchom wszystko [Enter]** | Przetwarza skonfigurowaną bibliotekę, w tym dodaje lektora do kwalifikujących się plików. |
| **Polski lektor [L]** | Uruchamia osobno kolejkę plików MKV do polskiego lektora. |
| **TrueHD → DD+ [A]** | Wyszukuje film po fragmencie tytułu i tworzy osobną kopię MKV dla Plex. |
| **Foldery biblioteki [D]** | Otwiera listy filmów i seriali. Pozwala dodawać i usuwać foldery oraz przenosić je między listami. |
| **Historia** | Otwiera folder z logami, raportami i historią zmian. |
| **Esc lub zamknięcie okna** | Przed startem zamyka aplikację. W trakcie pracy zgłasza przerwanie i pozwala zakończyć sprzątanie plików roboczych. |

### Klucz API TMDB

![Okno konfiguracji TMDB z maskowanym polem, odsyłaczami oraz przyciskiem Sprawdź i zapisz](docs/screenshots/tmdb-pl.png)

Aplikacja otwiera okno, gdy brakuje zapisanego klucza. **Ustawienia API TMDB** otwierają stronę konta, a **Oficjalna instrukcja TMDB** prowadzi do dokumentacji. **Sprawdź i zapisz** zapisuje dane po udanej weryfikacji. Zrzuty przedstawiają wnętrza okien z przykładowym przebiegiem.

## Nazwy filmów i seriali

### Filmy

```text
Przykładowy film (2021) [4K HDR10 DD+ Atmos 5.1 PL].mkv
Przykładowa seria (2019) 2 [1080p DD+ 5.1 PL].mkv
Example Movie (2020) [1080p AAC 2.0 EN].mp4
```

Przed nawiasem kwadratowym jest dopasowany tytuł filmu, rok premiery w nawiasie okrągłym, gdy udało się go ustalić, i ewentualny numer części. W rozpoznanych kolekcjach numer po roku wskazuje pozycję filmu w serii. Rozszerzenie określa kontener pliku.

### Seriale

```text
Przykładowy serial/
└── Przykładowy serial S02/
    ├── S2E3 – Powrót (2021) [1080p DD+ 5.1 PL].mkv
    └── S2E4E5 – Dwa rozdziały (2021) [1080p DD+ 5.1 PL].mkv
```

W pliku odcinka `S2` oznacza sezon 2, a `E3` odcinek 3. Zapis `E4E5` oznacza dwa odcinki w jednym pliku. Po znaku `–` znajduje się tytuł odcinka. Rok w nawiasie pojawia się, gdy reguły nazewnictwa go ustalą. Folder sezonu używa dwucyfrowego numeru, np. `S02`. Jedyny sezon `S01` może pozostać bezpośrednio w folderze serialu.

### Co oznacza nawias kwadratowy

| Pozycja | Przykłady | Znaczenie |
| --- | --- | --- |
| Rozdzielczość | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | `4K` i `2K` to klasy rozdzielczości używane w aplikacji, typowo 2160p i 1440p. FilmRenamer bierze pod uwagę szerokość **lub** wysokość, dzięki czemu przycięte filmy panoramiczne mogą zachować swoją klasę. |
| HDR, jeśli rozpoznano | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ`, czasem `HDR` | `DV` to Dolby Vision. HDR10 używa statycznych metadanych, HDR10+ dodaje metadane dynamiczne, HLG to Hybrid Log-Gamma, a `HDR PQ` wskazuje krzywą PQ. Bez etykiety nazwa nie zawiera potwierdzonego formatu HDR. |
| Format audio | `TrueHD`, `DD+`, `DD`, `DTS`, `DTS-HD`, `DTS-HD MA`, `DTS-HD HR`, `AAC`, `FLAC`, `PCM`, `Opus`, `MP3`, `MP2`, `MPEG Audio` | `DD+` to Dolby Digital Plus (E-AC-3), `DD` to Dolby Digital (AC-3), a TrueHD to bezstratny format Dolby. `MA` oznacza Master Audio, a `HR` High Resolution Audio. Ogólne `Audio` może się pojawić, gdy brak dokładniejszej etykiety. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos`, `Atmos` | Atmos wykorzystuje informacje o obiektach dźwiękowych. TrueHD i DD+ mogą być jego nośnikami. Gdy Atmos jest rozpoznany, nazwa zwykle eksponuje tę ścieżkę i może pomijać etykiety innych kodeków Dolby. |
| Układ kanałów | `1.0`, `2.0`, `5.1`, `7.1`, np. `6ch` | `2.0` to stereo. `5.1` oznacza pięć kanałów głównych i kanał niskich częstotliwości (LFE), a `7.1` oznacza siedem i LFE. `6ch` podaje liczbę kanałów, gdy układu nie rozpoznano. |
| Język nazwy | `PL`, `EN`, czasem `CZ`, `IT`, `JA`, `KO` lub inny kod | Ostatni człon to pojedynczy język wybrany do nazwy. Listę dostępnych ścieżek sprawdzisz w odtwarzaczu. |

[Dokumentacja Dolby Atmos i TrueHD](https://professional.dolby.com/tv/dolby-truehd/)

Klasy rozdzielczości sprawdzane są od najwyższej. Progi szerokości lub wysokości wynoszą kolejno `7000 lub 4000` dla `4320p`, `3500 lub 2000` dla `4K`, `2500 lub 1400` dla `2K`, `1800 lub 1000` dla `1080p` oraz `1200 lub 700` dla `720p`. Poniżej aplikacja zapisuje rzeczywistą wysokość w pikselach z końcówką `p`.

### Język tytułu a ścieżki audio

Dla nowych, jednoznacznie oznaczonych plików **polski dźwięk ma pierwszeństwo przy doborze nazwy**. FilmRenamer szuka wtedy polskiego tytułu i stosuje `PL`. Jeżeli jest również angielska ścieżka, pełny przebieg wybiera dla niej najlepszy dostępny wariant. Film może więc mieć polski tytuł i oznaczenie `PL`, a w odtwarzaczu oferować polski **i** angielski. Przy angielskim audio i braku rozpoznanej polskiej ścieżki typowym wynikiem jest angielski tytuł z `EN`.

Istniejący znacznik języka w nazwie i niepełne dane audio mogą wpłynąć na wybór tytułu. Przy braku oznaczonych ścieżek program może użyć wskazówek z nazwy. Dokładny spis ścieżek daje odtwarzacz lub odczyt metadanych.

## Tryby uruchomienia

### Enter · Pełny przebieg

1. Skanuje wybrane foldery, sprawdza przerwane transakcje i korzysta z wyników poprzednich przebiegów. Rozpoznaje filmy i seriale na podstawie katalogów oraz informacji w plikach i folderach. Kolizje, blokady i niejednoznaczne dopasowania trafiają do raportu.
2. Przed standardowymi porządkami audio dodaje polskiego lektora do kwalifikujących się czeskich, włoskich, japońskich i koreańskich MKV. Jeżeli lektor się nie uda, źródło pozostaje do ponownej próby, a program przechodzi do reszty biblioteki. Zweryfikowane kopie z lektorem zachowują oryginalne strumienie.
3. Odczytuje strumienie przez **ffprobe** i **MediaInfo CLI**. Gdy materiał się kwalifikuje, importuje główny tytuł z obsługiwanej struktury Blu-ray, przygotowuje MKV z nagrania TS i optymalizuje wybrane ścieżki audio. Może usuwać zbędny tytuł osadzony w MP4.
4. Na podstawie dostępnych wskazówek, takich jak fragment tytułu, rok, numer odcinka lub nazwa folderu, wyszukuje w TMDB i Filmwebie katalogowy tytuł filmu lub serialu oraz tytuł odcinka, gdy jest dostępny. Oczyszcza nazwę z rozpoznanych oznaczeń wydania, zbędnych separatorów, adresów stron i reklam torrentowych. Gdy nie może wiarygodnie potwierdzić tytułu, zachowuje nazwę źródłową lub zgłasza plik do sprawdzenia. Porządkuje foldery sezonów i kolekcji, wyszukuje plakaty filmów i próbuje je zsynchronizować z obsługiwaną biblioteką Plex.
5. Sprawdza pliki wynikowe przed podmianą. Zależnie od operacji porównuje m.in. pakiety, SHA-256, czasy odtwarzania, ścieżki oraz parametry HDR. Raport pokazuje ukończone operacje i pozycje wymagające sprawdzenia.

**Wybór audio.** Dla PL i EN program oddzielnie wybiera po jednej najwyżej ocenionej ścieżce. Najpierw preferuje dźwięk główny, potem ścieżki z co najmniej sześcioma kanałami, a następnie pozostałe wielokanałowe. Kolejne kryteria to TrueHD z Atmos, pozostały Atmos, bezstratność, format kodeka, inne dane dźwięku obiektowego, liczba kanałów, głębia bitowa i przepływność. Przy remisie uwzględnia oznaczenie domyślnej ścieżki i kolejność strumieni.

**Optymalizacja audio.** Przy udanej optymalizacji nadmiarowe oznaczone ścieżki mogą zostać pominięte. Nieoznaczone lub nierozpoznane ścieżki program zachowuje ostrożnie, a bez PL i EN może zachować jedną użyteczną ścieżkę w innym języku. Gdy najlepszej ścieżki nie da się wiarygodnie odczytać, aplikacja zgłasza przypadek do sprawdzenia i zachowuje oryginał. Zgodne audio jest kopiowane. Jeśli do konwersji kwalifikuje się DTS lub TrueHD bez Atmos, pełny przebieg zapisuje zwykłe DD+ przy 48 kHz, maksymalnie 5.1, z przepływnością 768 kb/s dla dźwięku wielokanałowego, 256 kb/s dla stereo lub 192 kb/s dla mono. Potwierdzone **TrueHD Atmos** jest kopiowane, gdy ta ścieżka została wybrana.

**Dolby Vision i obraz.** Jeśli materiał ma zweryfikowaną bazę HDR10, program może usunąć dane Dolby Vision bez ponownego kodowania obrazu. Sprawdza zgodność warstwy obrazu i zachowanie wymaganych oznaczeń HDR. Gdy weryfikacja wykryje zmianę warstwy HDR10, dostępna jest próba z zachowaniem Dolby Vision. W konfiguracji autora chodzi o możliwość oglądania w HDR10 z funkcją **Dynamic Tone Mapping (DTM)** w telewizorze. DTM działa w telewizorze podczas odtwarzania.

#### Miejsce na dysku, sprzątanie i odzyskane miejsce

- **Sprawdzanie wolnego miejsca.** Przed optymalizacją dźwięku FilmRenamer szacuje rozmiar nowego pliku i sprawdza, czy na dysku roboczym zmieści się kopia wraz z zapasem. Przed przeniesieniem filmu lub sezonu na inny dysk sprawdza też, czy w miejscu docelowym zmieści się cały zestaw. Gdy miejsca brakuje, pozostawia źródło na miejscu i podaje przyczynę w dzienniku.
- **Sprzątanie po obróbce.** FilmRenamer usuwa własne pliki tymczasowe, gdy po weryfikacji może to zrobić bezpiecznie. Może również usunąć starsze kopie robocze po sprawdzeniu gotowego filmu. Rozpoznane śmieci, np. reklamy torrentów i zbędne pliki pomocnicze, archiwizuje przed usunięciem. Kopie potrzebne do wznowienia przerwanej operacji zachowuje.
- **Odzyskane miejsce.** Po optymalizacji filmu dziennik porównuje rozmiary oryginału i zweryfikowanego wyniku. Pokazuje, ile miejsca odzyskano na danym filmie, jaki rozmiar ma plik wynikowy i ile miejsca odzyskano netto w dotychczasowym przebiegu. Jeśli plik urósł, dziennik pokazuje wielkość wzrostu. Miejsce odzyskane przez usunięcie starych kopii roboczych jest raportowane osobno.

### L · Polski lektor

Ten etap wchodzi w skład pełnego przebiegu. Naciśnij **L**, aby uruchomić go osobno. Aplikacja wyszukuje kwalifikujące się MKV oznaczone jako czeskie (`CZ`/`CS`), włoskie (`IT`), japońskie (`JA`/`JPN`) lub koreańskie (`KO`/`KOR`). Pomija pliki z polską ścieżką. Gdy jest kilka pasujących ścieżek źródłowych, preferuje oznaczoną jako domyślną. Dla japońskiego i koreańskiego sprawdza oznaczenia audio. Przy braku pasującej ścieżki może użyć nieoznaczonej. Jeśli wszystkie ścieżki mają przypisane inne języki, pomija plik.

Program szuka użytecznych napisów, synchronizuje je i w razie potrzeby tłumaczy. Bez odpowiednich napisów używa rozpoznawania mowy. Syntetyczny polski lektor jest miksowany z oryginalnym dźwiękiem i zapisywany jako dodatkowa ścieżka **Polski – lektor** w DD+ **2.0** lub **5.1**. Tryb kopiuje obraz i istniejące ścieżki. Dopiero po weryfikacji wyniku może usunąć pierwotny plik. Zapisane kwestie pozwalają wznowić niedokończoną pracę. Synteza lektora przez usługę Edge TTS wymaga internetu.

### A · Kopia TrueHD → DD+

Wpisz fragment tytułu i wybierz film, jeśli pasuje kilka wyników. Tryb tworzy **oddzielną kopię MKV** i pozostawia oryginał. Konwertuje ścieżki TrueHD do zwykłego DD+ przy 48 kHz, z maksymalnie 5.1 kanałami i przepływnością 640 kb/s dla dźwięku wielokanałowego, 256 kb/s dla stereo lub 160 kb/s dla mono. Inne ścieżki pozostają w kopii. Konwersja do DD+ w tym trybie nie odtwarza ani nie przenosi metadanych Atmos.

Przy średniej przepływności obrazu do **40 Mb/s** strumień jest kopiowany. Powyżej progu tryb ponownie koduje obraz do HEVC z docelową przepływnością 39 Mb/s i limitem 40 Mb/s, a następnie sprawdza wynik, w tym obsługiwane metadane HDR.

**Dlaczego DD+?** W torze odtwarzania autora używanym z Plex dźwięk DTS jest niekompatybilny. Soundbar odtwarza Atmos przenoszony przez DD+, podczas gdy TrueHD Atmos w tym torze nie działa. Zwykła kopia DD+ pozwala odtworzyć dźwięk wybranych plików. Jeśli źródło ma już zgodną ścieżkę **DD+ Atmos**, jej skopiowanie pozwala zachować Atmos. Możliwości innych instalacji Plex zależą od klienta, telewizora, połączenia i urządzenia audio.

## Konfiguracja, historia i wymagania

- Konfiguracja i historia obu języków znajdują się w `%LOCALAPPDATA%\FilmRenamer`. Przycisk **Historia** otwiera podfolder `historia` z logami, raportami i zapisami zmian. Po migracji ze starszej wersji sprawdź przypisanie folderów do filmów i seriali.
- Pliki techniczne historii podlegają limitowi 30 dni i 128 MiB łącznie, z wyłączeniem raportów, dzienników cofania i kopii potrzebnych do odzyskiwania.
- Wymagania obejmują Windows z Windows PowerShell, Python 3.10+ z tkinter, FFmpeg z ffprobe i MediaInfo CLI. FilmRenamer próbuje zainstalować brakujące narzędzia przez `winget`. Internet jest potrzebny do pobrania zależności, zapytań do katalogów i syntezy lektora.

## Dalszy rozwój

Planowana jest **jednorazowa konfiguracja profilu przetwarzania przy pierwszym uruchomieniu**, z możliwością późniejszej edycji. Profil określi, jakie języki, ścieżki oraz formaty audio i HDR mają trafiać do plików docelowych. Kolejne pełne przebiegi będą stosowały te same wybory do biblioteki.

## Zgłaszanie problemów

Podaj numer wydania, użyty tryb, przykład nazwy pliku i istotny fragment logu lub raportu. [Zgłoszenia na GitHubie](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Wsparcie

Jeśli FilmRenamer jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
