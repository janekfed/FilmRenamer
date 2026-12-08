# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Spójne nazwy filmów i odcinków oraz biblioteka uporządkowana pod Plex.**

FilmRenamer powstał z potrzeby odzyskania miejsca na dysku przez usuwanie zbędnych ścieżek audio przy zachowaniu obrazu. Z czasem rozwinął się w aplikację dla Windows do porządkowania filmów i seriali dla Plex, zapisu oznaczenia HLG w obsługiwanych materiałach SDR oraz dodawania AI Lektora w ośmiu językach.

[Pobierz FilmRenamer v13.56](https://github.com/janekfed/FilmRenamer/releases/tag/v13.56)

## Szybki start

1. Pobierz `FilmRenamer_v13.56_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym aplikacja może zapisywać pliki.
2. Uruchom **Utwórz skrót z ikoną.cmd**. Otwórz skrót **FilmRenamer** utworzony w folderze programu lub na Pulpicie.
3. W oknie **Klucz API TMDB** wklej **API Key** lub **API Read Access Token** i wybierz **Sprawdź i zapisz**. [Ustawienia API TMDB](https://www.themoviedb.org/settings/api) · [Oficjalna instrukcja TMDB](https://developer.themoviedb.org/docs/getting-started)
4. Wskaż foldery **Filmy** i **Seriale**, a następnie kliknij **Zapisz**. Jedna z kategorii może pozostać pusta. Po aktualizacji sprawdź proponowane przypisanie folderów i ustawienia obróbki.
5. Pełny przebieg ruszy po **60 sekundach**. **Enter** uruchamia go wcześniej, a **Esc** anuluje odliczanie i pozostawia otwarte okno.

> Pełny przebieg może zmieniać nazwy, przenosić lub zastępować pliki. HLG i AI Lektor także mogą zastąpić plik źródłowy po weryfikacji. Pierwszą próbę wykonaj na kopiach kilku plików w folderze testowym.

## Okno aplikacji

![Okno aplikacji FilmRenamer](docs/screenshots/main-pl.png)

Zrzut przedstawia układ aplikacji. W wersji 13.56 log ma wyraźniejsze nagłówki odzyskiwania HLG, a w wydaniu angielskim uzupełniono tłumaczenia komunikatów.

Pod nazwą programu widać bieżącą operację albo odliczanie. Niebieski pasek pokazuje postęp całego przebiegu, a dziennik podaje aktualny plik, czas, prędkość i szacowany czas do końca, gdy są dostępne. Zielony znak oznacza sukces, żółty kolor ostrzeżenie, a czerwony błąd. Wcześniejsze wpisy pozostają w oknie podczas dalszej pracy.

| Przycisk lub klawisz | Działanie |
| --- | --- |
| **Ustawienia** | Otwiera zakładki Obraz, Dźwięk i AI Lektor. Zmiany zapisują się po zamknięciu panelu. |
| **Foldery biblioteki** | Otwiera listy Filmy i Seriale. Pozwala dodawać i usuwać foldery lub przenosić je między kategoriami. |
| **Historia** | Otwiera folder z dziennikami konsoli, raportami i rejestrem zmian. |
| **Pełen przebieg [Enter]** | Przetwarza skonfigurowaną bibliotekę. W ustawieniach można dołączyć HLG i AI Lektora. |
| **SDR → HDR/HLG** | Otwiera wybór plików do samodzielnego zapisu HLG. |
| **AI Lektor** | Uruchamia lektora z zapisanym językiem wyjściowym i filtrem krajów produkcji. |
| **Esc** | Anuluje odliczanie albo zgłasza bezpieczne zatrzymanie. Okno pozostaje otwarte, a przyciski wracają po zatrzymaniu procesu. |
| **Zamknięcie okna** | Zamyka aplikację. W trakcie pracy najpierw zgłasza bezpieczne zatrzymanie. |

W trakcie samodzielnego HLG lub AI Lektora można otworzyć **Ustawienia** i **Historię**. Zmiany preferencji dotyczą kolejnych uruchomień. Po zakończeniu tych trybów okno zostaje otwarte, a HLG może ponownie użyć poprzedniego wyboru plików. Gdy pełny przebieg wyświetli panel przeglądu problemów, wpisz w nim numery z dziennika albo `*`, aby zaakceptować całą listę.

### Klucz API TMDB

![Okno klucza API TMDB w FilmRenamerze](docs/screenshots/tmdb-pl.png)

Aplikacja otwiera okno, gdy potrzebuje dostępu do TMDB. **Sprawdź i zapisz** weryfikuje klucz lub token, a następnie zapisuje go lokalnie. Prawidłowe dane dostępowe są wykorzystywane także po aktualizacji.

## Nazwy filmów i seriali

### Filmy

```text
Incepcja (2010) [4K HDR10 DD+ Atmos 5.1 PL].mkv
The Biscuit Eater (1972) [1080p HLG AAC 2.0 EN].mp4
Boss w spódnicy (1964) [720p AAC 2.0 PL].mkv
```

Nazwa zawiera dopasowany tytuł i rok premiery oraz numer części lub kolekcji, jeśli ma zastosowanie. Różne wersje tego samego potwierdzonego filmu mogą trafić obok siebie, gdy jest wystarczająco dużo miejsca i nie ma kolizji nazw. Potwierdzone przeniesienia są wykonywane w trakcie obróbki plików, gdzie jest to możliwe. Pozostałe wspólne rozmieszczenie obsługuje przebieg biblioteki.

### Seriale

```text
Przykładowy serial/
└── Przykładowy serial S01/
    ├── S1E1 – Przybycie (2025) [1080p DD+ 5.1 PL].mkv
    └── S1E2 – Przeprawa (2025) [1080p HLG DD+ 5.1 PL].mkv
```

`S1E1` oznacza sezon 1, odcinek 1. Zakres odcinków może mieć zapis `S1E1E2`. Tytuł występuje po oznaczeniu odcinka, a rok w nawiasie. Odcinki serialu z jednym sezonem mogą leżeć bezpośrednio w folderze serialu i zachowują oznaczenia `SxEy`.

### Co oznacza nawias kwadratowy

| Pozycja | Przykłady | Znaczenie |
| --- | --- | --- |
| Rozdzielczość | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | Klasa wyliczana z wymiarów obrazu, także dla popularnych materiałów panoramicznych z przyciętym kadrem. |
| HDR, jeśli rozpoznano | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ` | Dolby Vision, HDR10+, HDR10, Hybrid Log-Gamma lub sygnał PQ bez potwierdzonego oznaczenia HDR10. |
| Format audio | `TrueHD`, `DD+`, `DD`, `DTS-HD MA`, `DTS:X`, `AAC`, `Opus`, `MP3` | Oznaczenia kodeków zachowanych lub wykrytych ścieżek dźwiękowych. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos` | Dopisek dodawany po wykryciu Atmos w odpowiedniej ścieżce Dolby. |
| Układ kanałów | `1.0`, `2.0`, `5.1`, `7.1` | Układ kanałów danej ścieżki. |
| Język nazwy | `PL`, `EN`, `ES`, `PT`, `DE`, `FR`, `IT` | Oznaczenie języka użyte w nazwie pliku. Plik może zawierać dodatkowe ścieżki językowe. |

Klasy rozdzielczości zależą od szerokości lub wysokości obrazu. Progi od najwyższej klasy to 7000 px lub 4000 px dla `4320p`, 3500 px lub 2000 px dla `4K`, 2500 px lub 1400 px dla `2K`, 1800 px lub 1000 px dla `1080p` i 1200 px lub 700 px dla `720p`. Poniżej tych progów aplikacja podaje zmierzoną wysokość obrazu.

### Język tytułu i ścieżki audio

FilmRenamer uwzględnia potwierdzone dopasowanie katalogowe i metadane audio podczas ustalania nazwy. Potwierdzony polski tytuł i odpowiednia polska ścieżka mogą dać oznaczenie `PL`. Gdy pasuje do materiału, program może użyć tytułu oryginalnego lub innego potwierdzonego tytułu katalogowego. Przy niejednoznacznych danych sprawdź ostrzeżenie dotyczące tytułu w dzienniku. Zmiana języka interfejsu nie tłumaczy istniejących nazw plików ani tytułów.

## Ustawienia

### Obraz

Zakładka zapisuje preferencje dla **HDR10**, **Dolby Vision** i **HDR10+** oraz pozwala włączyć **HLG** dla filmów i odcinków w pełnym przebiegu. FilmRenamer może usunąć Dolby Vision z obsługiwanych źródeł, jeśli potwierdzi zgodną warstwę bazową HDR10. Pełne stosowanie wszystkich zapisanych preferencji HDR i osobna konwersja SDR do HDR10 pozostają w planach.

### Dźwięk

| Tryb wyboru | Działanie |
| --- | --- |
| **Wszystkie ścieżki z pliku** | Tryb domyślny. Zachowuje dźwięk źródłowy. Filtry formatu, języka i kanałów mają zastosowanie w pozostałych trybach. |
| **Wszystkie zaznaczone niżej** | Zachowuje ścieżki zgodne z wybranymi językami, formatami i maksymalnym układem kanałów. |
| **Jedna najlepsza ścieżka na język** | Zachowuje najwyżej ocenioną zgodną ścieżkę w każdym wybranym języku. |
| **TrueHD + DD+ Atmos** | Wybiera TrueHD Atmos przed zwykłym TrueHD i zachowuje obok zgodną ścieżkę DD+ Atmos, jeśli jest dostępna. Gdy brakuje obu formatów, wybiera najlepszą z pozostałych zgodnych ścieżek. |

Do wyboru są DD, DD+, DD+ Atmos, TrueHD, TrueHD Atmos, DTS, DTS-HD MA i DTS:X. **DD (minimum)** dopuszcza także AAC, Opus lub MP3 jako wariant rezerwowy, gdy w danym języku nie ma wybranej ścieżki Dolby ani DTS. Limity **2.0**, **5.1** i **7.1** filtrują istniejące ścieżki. Jeśli żaden z zaznaczonych formatów nie obsługuje w aplikacji 7.1, limit wynosi maksymalnie 5.1. Gdy żadna ścieżka nie odpowiada profilowi, program odnotuje wynik i będzie kontynuował bez usuwania źródłowego dźwięku.

### AI Lektor

Dostępne języki wyjściowe to polski, angielski, hiszpański, portugalski, niemiecki, francuski, włoski i rosyjski. Opcjonalny filtr krajów korzysta z potwierdzonych danych TMDB lub Filmwebu. Bez wybranego kraju polski lektor korzysta z dotychczasowego wyboru filmów czeskich, włoskich, japońskich i koreańskich. Pozostałe języki mogą obejmować kwalifikujące się filmy MKV, które nie mają wybranej ścieżki językowej. W pełnym przebiegu AI Lektor działa przed standardowym wyborem audio.

## Tryby uruchomienia

### Enter – Pełny przebieg

1. Skanuje skonfigurowaną bibliotekę, obsługuje niedokończone operacje i sprawdza, czy potwierdzone filmy lub seriale wymagają przeniesienia do innej kategorii. Przed odpowiednimi przeniesieniami sprawdza miejsce, kolizje i gotowość plików. HLG z poprzedniego uruchomienia ma osobną sekcję **ODZYSKIWANIE | HLG** i własny licznik.
2. Uruchamia opcjonalnego AI Lektora i HLG przed standardową obróbką plików. Przebieg może następnie wybrać ścieżki audio, usunąć Dolby Vision z obsługiwanego źródła, przekonwertować TS do MKV, zaimportować obsługiwany folder Blu-ray, wyczyścić wewnętrzny tytuł MP4, zmienić nazwy i obsłużyć okładki dla Plex.
3. Porządkuje wspólne foldery i kolekcje oraz usuwa kwalifikujące się puste foldery, osierocone plakaty i zbędne dane pamięci programu.
4. Pokazuje podsumowanie i zapisuje raporty w **Historii**. Dziennik podaje odzyskane miejsce tam, gdzie można je wyliczyć, oraz pokazuje ostrzeżenia i błędy do sprawdzenia.

### SDR → HDR/HLG – HLG

W trybie samodzielnym wybierz jeden lub więcej plików **MKV**, **MP4** lub **AVI**. Po włączeniu w pełnym przebiegu opcja obejmuje kwalifikujące się **filmy i odcinki** z folderów biblioteki. Log podaje liczby filmów i odcinków osobno. Zwykła kolejka HLG pomija pliki już oznaczone jako HDR, próbki i rozpoznane materiały dodatkowe.

- **H.264 i HEVC** są zwykle kopiowane ze zmienionym oznaczeniem HLG. Zgodne źródła AVI trafiają do MKV. Gdy obsługiwany kodek, np. MPEG-4 Part 2 lub VP9, wymaga ponownego kodowania, FilmRenamer zapisuje obraz jako H.264. W określonych przypadkach uszkodzonego H.264 program może również podjąć próbę naprawy. Informuje, jeśli taka naprawa mogła zmienić lub pominąć uszkodzone klatki.
- **Weryfikacja przed podmianą** obejmuje właściwości strumieni, zachowane ścieżki, dane i czasy pakietów oraz rozdziały, zależnie od ścieżki obróbki. Osadzone okładki MKV są sprawdzane osobno i można je ponownie wykorzystać podczas naprawy. Program może odtworzyć czasy rozdziałów MP4 ze źródła i ponowić zapis przy wybranych problemach z czasami pakietów MKV bez rekompresji. Jeśli wynik nie przejdzie kontroli, plik źródłowy pozostaje na miejscu.
- **Odzyskiwanie** może skorzystać z zapisanej kopii roboczej, jeśli nadal odpowiada źródłu. Po weryfikacji i zapisie wynik dostaje `HLG` w nazwie. Jeśli przerwano tylko aktualizację nazwy, odzyskiwanie może dokończyć ten krok bez powtarzania konwersji.

### AI Lektor

Tryb samodzielny działa na kwalifikujących się filmach MKV. FilmRenamer tworzy przetłumaczoną mowę w wybranym języku, miesza ją z oryginalnym dźwiękiem i dodaje ścieżkę DD+ do zweryfikowanego MKV. Program może też zweryfikować nazwy już zarejestrowanych plików z lektorem. Po skutecznej weryfikacji i zapisie aplikacja może usunąć źródło.

## Konfiguracja, historia i wymagania

- Ustawienia i historia są przechowywane oddzielnie dla każdego użytkownika Windows w `%LOCALAPPDATA%\FilmRenamer`. Wydanie PL używa folderów `robocze` i `historia`, a wydanie EN – `work` i `history`. Wcześniejsze dzienniki pozostają dostępne dla aplikacji.
- Przy braku miejsca na dysku roboczym obsługiwane operacje mogą poprosić o inny dysk na bieżący przebieg. Wolne miejsce na dysku docelowym jest sprawdzane osobno. Przy końcowym zapisie HLG między woluminami aplikacja używa ukrytego folderu tymczasowego na woluminie docelowym. Po skutecznym zapisie go usuwa. Program sprząta też kwalifikujące się puste foldery robocze starszych wersji.
- Zweryfikowaną pracę można wykorzystać ponownie, jeśli nadal odpowiada źródłu. Starsze kopie robocze po obróbce audio można usunąć po dopasowaniu do opublikowanego pliku i potwierdzeniu SHA-256. Raporty, dzienniki zmian i kopie potrzebne do niedokończonych transakcji pozostają dostępne.
- Pamięć TMDB i Filmwebu ma limit **32 MiB na serwis**. Logi techniczne są przechowywane do **30 dni** i zajmują łącznie do **128 MiB**. Limity logów technicznych nie obejmują raportów, dzienników zmian ani kopii potrzebnych do odzyskiwania.
- Wymagania obejmują **Windows**, **Windows PowerShell**, **Python 3.10+ z tkinter**, **FFmpeg z ffprobe** i **MediaInfo CLI**. Program może spróbować doinstalować brakujące narzędzia przez `winget`. Internet jest potrzebny do pobierania zależności, zapytań do katalogów i syntezy głosu.
- Wydania PL i EN lokalizują interfejs, komunikaty wyświetlane podczas pracy oraz nowe logi i raporty użytkownika. Ścieżki, nazwy plików, tytuły i wcześniejsze dzienniki zachowują oryginalną pisownię. Szczegóły zwracane przez Windows lub narzędzia zewnętrzne mogą pojawić się w języku tych narzędzi.

## Dalszy rozwój

Zakładka Obraz już zapisuje preferencje formatów HDR. Pełne stosowanie tych preferencji i konwersja SDR do HDR10 pozostają w planach.

## Zgłaszanie problemów

Podaj wersję FilmRenamera, użyty tryb, przykładową nazwę pliku oraz odpowiedni fragment logu lub raportu. [Zgłoś problem na GitHubie](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Wsparcie

Jeśli FilmRenamer jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę.

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
