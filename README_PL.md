# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Spójne nazwy filmów i odcinków oraz biblioteka uporządkowana pod Plex.**

FilmRenamer powstał z potrzeby odzyskania miejsca na dysku przez usuwanie zbędnych ścieżek audio przy zachowaniu jakości obrazu. Z czasem rozwinął się w narzędzie do porządkowania filmów i seriali dla Plex. Wersja **13.35** dodaje zapisywany profil wyboru ścieżek audio, oznaczanie obsługiwanych plików SDR jako HLG oraz AI Lektora w ośmiu językach.

[Pobierz FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Szybki start

1. Pobierz `FilmRenamer_v13.35_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym możesz zapisywać pliki.
2. Uruchom **Utwórz skrót z ikoną.cmd**. Skrypt tworzy skróty **FilmRenamer** w folderze programu i na Pulpicie, a następnie usuwa plik instalacyjny skrótu. Otwórz aplikację skrótem **FilmRenamer**.
3. W oknie **Klucz API TMDB** wklej **API Key** lub **API Read Access Token** i wybierz **Sprawdź i zapisz**. Pole maskuje wpisany klucz. [Ustawienia API TMDB](https://www.themoviedb.org/settings/api) · [Oficjalna instrukcja TMDB](https://developer.themoviedb.org/docs/getting-started)
4. Wskaż osobno foldery **Filmów** i **Seriali**. Po wybraniu folderu odpowiedź **Nie** otwiera okno wyboru kolejnego folderu w tej kategorii. Jedną z list możesz zostawić pustą. Kliknij **Zapisz**.
5. Pełny przebieg ruszy automatycznie po **60 sekundach**. **Enter** uruchamia go wcześniej, **Esc** anuluje odliczanie, a **Ustawienia** pozwalają sprawdzić preferencje przed startem.

> Pełny przebieg może zmieniać nazwy, przenosić lub zastępować pliki. HLG i AI Lektor również mogą zastąpić plik źródłowy po weryfikacji. Pierwszą próbę wykonaj na kopiach kilku plików.

## Okno aplikacji

![Ciemne okno FilmRenamera w wersji 13.05](docs/screenshots/main-pl.png)

*Zrzut przedstawia wersję 13.05. Tabela poniżej opisuje elementy sterowania w wersji 13.35.*

Pod nazwą programu widać odliczanie lub bieżący etap. Niebieski pasek pokazuje postęp całego przebiegu, a dziennik pokazuje aktualny plik, decyzje programu, ostrzeżenia i wyniki. Podczas dłuższych operacji wiersz postępu aktualizuje się w miejscu. Zależnie od operacji pokazuje ilość danych, prędkość, upływ czasu i szacowany czas do końca. Zawijane linie zachowują wcięcia, a początek długiego dziennika pozostaje dostępny w oknie. HLG pokazuje pozycję w kolejce, np. `PLIK [3/12] | HLG`.

| Przycisk lub klawisz | Działanie |
| --- | --- |
| **Ustawienia** | Otwiera zakładki Obraz, Dźwięk i AI Lektor. Zmiany zapisują się po zamknięciu panelu. |
| **Foldery biblioteki** | Otwiera listy Filmów i Seriali. Możesz dodawać i usuwać foldery lub przenosić je między kategoriami. |
| **Historia** | Otwiera folder z logami konsoli, raportami i dziennikami zmian. |
| **Pełen przebieg [Enter]** | Przetwarza skonfigurowaną bibliotekę. AI Lektora i HLG można dołączyć w ustawieniach. |
| **SDR → HDR/HLG** | Pozwala wybrać pliki SDR do oznaczenia jako HLG lub ponowić poprzedni wybór. W tym wydaniu dostępny jest zapis HLG. |
| **AI Lektor** | Uruchamia osobno kolejkę lektora z ustawionym językiem i filtrem krajów produkcji. |
| **Esc** | Anuluje odliczanie lub prosi o bezpieczne zatrzymanie obróbki. Po zatrzymaniu okno pozostaje otwarte, a przyciski stają się ponownie dostępne. |
| **Zamknięcie okna** | Zamyka aplikację, pozwalając działającemu procesowi bezpiecznie się zatrzymać i obsłużyć pliki potrzebne do odzyskiwania. |

W oknie widać podsumowanie ustawień obrazu, formatów i języków audio oraz informację, czy AI Lektor jest dołączony do pełnego przebiegu. Podczas samodzielnego HLG lub AI Lektora można otworzyć **Ustawienia** i **Historię**. Zmiany preferencji wprowadzone podczas tych trybów są zapisywane dla kolejnych uruchomień. Pełny przebieg blokuje na czas pracy przyciski sterujące obróbką.

Samodzielne HLG i AI Lektor pozostawiają okno otwarte po zakończeniu. Udany pełny przebieg zwykle zamyka okno po krótkim odliczaniu. Przerwany przebieg lub przebieg zakończony błędem pozostaje dostępny do sprawdzenia lub ponowienia.

### Klucz API TMDB

![Okno konfiguracji TMDB z maskowanym polem i odsyłaczami do instrukcji](docs/screenshots/tmdb-pl.png)

Aplikacja otwiera to okno, gdy potrzebuje dostępu do TMDB. **Sprawdź i zapisz** weryfikuje klucz lub token, a następnie zapisuje go lokalnie. Podczas aktualizacji programu można nadal korzystać z zapisanego klucza.

## Nazwy filmów i seriali

### Filmy

```text
Przykładowy film (2021) [4K HDR10 DD+ Atmos 5.1 PL].mkv
Przykładowa seria (2019) 2 [1080p DD+ 5.1 PL].mkv
Inny film (2020) [1080p HLG AAC 2.0 PL].mp4
```

Nazwa zawiera dopasowany tytuł, rok wydania, gdy jest dostępny, oraz opcjonalny numer części lub pozycji w kolekcji. W nawiasie kwadratowym są dane techniczne i jeden kod języka nazwy. Rozszerzenie wskazuje kontener.

Różne wersje tego samego potwierdzonego filmu mogą trafić obok pierwszej lub wcześniej znajdującej się w bibliotece kopii. Program zachowuje obie wersje. Przeniesienie zależy od miejsca na dysku, dostępności bezpiecznego folderu i braku kolizji nazw.

### Seriale

```text
Przykładowy serial/
└── Przykładowy serial S02/
    ├── S2E3 – Powrót (2021) [1080p DD+ 5.1 PL].mkv
    └── S2E4E5 – Dwa rozdziały (2021) [1080p DD+ 5.1 PL].mkv
```

`S2E3` oznacza sezon 2, odcinek 3. `S2E4E5` oznacza dwa odcinki zapisane w jednym pliku. Tytuł odcinka jest po znaku `–`, a rok pojawia się, gdy jest dostępny. Foldery sezonów mają dwucyfrową numerację, np. `S02`. Jeżeli serial ma tylko sezon `S01`, odcinki mogą zostać bezpośrednio w folderze serialu.

### Co oznacza nawias kwadratowy

| Pozycja | Przykłady | Znaczenie |
| --- | --- | --- |
| Rozdzielczość | `4320p`, `4K`, `2K`, `1080p`, `720p`, `576p` | Klasa rozdzielczości uwzględnia szerokość lub wysokość. Przycięty obraz panoramiczny może zachować swoją klasę. |
| HDR, jeśli rozpoznano | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ`, `HDR` | `DV` oznacza Dolby Vision. HDR10 używa metadanych statycznych, HDR10+ dodaje dynamiczne, a HLG oznacza Hybrid Log-Gamma. `HDR PQ` wskazuje funkcję transferu PQ. |
| Format audio | `TrueHD`, `DD+`, `DD`, `DTS`, `DTS-HD MA`, `DTS-HD HR`, `AAC`, `FLAC`, `PCM`, `Opus`, `MP3` | `DD+` to Dolby Digital Plus (E-AC-3), `DD` to Dolby Digital (AC-3), a `MA` oznacza Master Audio. Gdy nie da się ustalić dokładnego formatu, może pojawić się `Audio`. |
| Atmos | `TrueHD Atmos`, `DD+ Atmos`, `Atmos` | TrueHD i DD+ mogą przenosić Atmos. Nazwa pliku może wyróżniać wykrytą ścieżkę Atmos. |
| Układ kanałów | `1.0`, `2.0`, `5.1`, `7.1`, `6ch` | Zapis oznacza układ kanałów albo samą ich liczbę, gdy dokładny układ jest nieznany. |
| Język nazwy | `PL`, `EN`, `CZ`, `IT`, `JA`, `KO` lub inny kod | Ostatni kod to pojedynczy język wybrany do nazwy. Pełną listę ścieżek pokazuje odtwarzacz. |

Klasy rozdzielczości są sprawdzane od najwyższej. Progi szerokości lub wysokości wynoszą `7000 lub 4000` dla `4320p`, `3500 lub 2000` dla `4K`, `2500 lub 1400` dla `2K`, `1800 lub 1000` dla `1080p` i `1200 lub 700` dla `720p`. Poniżej tych progów program używa zmierzonej wysokości z końcówką `p`.

[Dokumentacja Dolby Atmos i TrueHD](https://professional.dolby.com/tv/dolby-truehd/)

### Język tytułu a ścieżki audio

Dla nowych nazw i jednoznacznych metadanych polska ścieżka zwykle ma pierwszeństwo przy wyborze języka nazwy. Film może więc mieć polski tytuł i oznaczenie `PL`, a w odtwarzaczu oferować także angielską lub inne ścieżki. Jeśli program rozpozna angielskie audio i nie znajdzie polskiego, typowym wynikiem jest angielski tytuł z `EN`. Wcześniejsze oznaczenia w nazwie i niepełne metadane mogą wpłynąć na wybór tytułu. Potwierdzoną rozbieżność program może zgłosić do sprawdzenia.

## Ustawienia

### Obraz

Zakładka Obraz zapisuje preferencje dla **HDR10**, **Dolby Vision** i **HDR10+** oraz pozwala dołączyć **HLG** do pełnego przebiegu. W v13.35 wybór formatów HDR jest zapisywany i wyświetlany w oknie, a pełny przebieg stosuje dotychczasową regułę usuwania Dolby Vision po weryfikacji. W obsługiwanym pliku może usunąć Dolby Vision przy potwierdzonej, zgodnej warstwie HDR10. Jeśli kontrola wykryje zmianę chronionych danych HDR, program może ponowić przetwarzanie z zachowaniem Dolby Vision.

Opcja wyjściowa **HDR10** w interfejsie konwersji SDR czeka na implementację. Jeżeli chcesz dołączyć przetwarzanie SDR do pełnego przebiegu, wybierz **HLG**.

### Dźwięk

| Tryb wyboru | Działanie |
| --- | --- |
| **Wszystkie ścieżki z pliku** | Tryb domyślny. Zachowuje wszystkie ścieżki źródłowe. Filtry formatu, języka i kanałów są wtedy nieaktywne. |
| **Wszystkie zaznaczone niżej** | Zachowuje istniejące ścieżki pasujące do zaznaczonych języków, formatów i maksymalnego układu kanałów. |
| **Jedna najlepsza ścieżka na język** | Zachowuje najwyżej ocenioną pasującą ścieżkę w każdym wybranym języku. Ocena bierze pod uwagę m.in. główny dźwięk, format, wielokanałowość, Atmos i dostępne parametry ścieżki. |
| **TrueHD + DD+ Atmos** | Dla każdego wybranego języka zachowuje jedną pasującą ścieżkę TrueHD z pierwszeństwem dla TrueHD Atmos oraz jedną DD+ Atmos, jeśli jest dostępna. Gdy brakuje obu, wybiera najlepszą pasującą alternatywę. |

Do wyboru są **DD**, **DD+**, **DD+ Atmos**, **TrueHD**, **TrueHD Atmos**, **DTS**, **DTS-HD MA** i **DTS:X**. Po zaznaczeniu **DD (minimum)** program może użyć jednej istniejącej ścieżki **AAC**, **Opus** lub **MP3** jako rezerwy w wybranym języku, jeśli brakuje w nim pasującej ścieżki Dolby lub DTS. Gdy lista formatów zostanie wyczyszczona, program zaznacza DD jako minimum.

Filtr języków obejmuje polski, angielski, hiszpański, portugalski, niemiecki, francuski i włoski. Maksymalny układ to **2.0**, **5.1** lub **7.1**, zależnie od wybranych formatów. Gdy zaznaczono tylko DD i/lub DTS, najwyższy dostępny limit to **5.1**. Limit filtruje istniejące ścieżki, które program kopiuje w ich kodeku i układzie kanałów. Jeśli plik ma dźwięk, lecz żadna ścieżka nie spełnia profilu, etap audio zapisuje **Bez zmian**, a przebieg trwa dalej. Błędy odczytu i weryfikacji nadal są zgłaszane.

### AI Lektor

Dostępne języki lektora to **polski, angielski, hiszpański, portugalski, niemiecki, francuski, włoski i rosyjski**. Filtr krajów produkcji obejmuje Polskę, Wielką Brytanię, USA, Hiszpanię, Portugalię, Brazylię, Niemcy, Francję, Włochy i Koreę Południową. Film może wejść do kolejki, jeśli jeden z jego potwierdzonych krajów produkcji jest zaznaczony. Przy aktywnym filtrze program sprawdza kraj w TMDB lub Filmwebie.

Bez filtra krajów polski lektor obsługuje dotychczasową kolejkę kwalifikujących się filmów czeskich, włoskich, japońskich i koreańskich. Pozostałe języki pozwalają szerzej przeszukać kwalifikujące się filmy MKV. Program pomija filmy, które mają już audio w języku wybranego lektora. Aby uruchamiać lektora automatycznie, zaznacz **Dołącz AI Lektora do pełnego przebiegu**.

## Tryby uruchomienia

### Enter · Pełny przebieg

1. Skanuje skonfigurowaną bibliotekę, obsługuje odzyskiwanie po przerwanych operacjach i rozpoznaje filmy oraz seriale. Jednoznacznie rozpoznane materiały mogą zostać przeniesione do właściwej kategorii. Jeżeli serial nie mieści się w folderze docelowym, kwalifikujące się odcinki można dalej przetwarzać na miejscu. Program może też importować obsługiwane foldery Blu-ray.
2. Uruchamia opcjonalne etapy AI Lektor i HLG przed standardową obróbką plików. Obróbka może obejmować wybór audio, usuwanie Dolby Vision w obsługiwanych przypadkach, konwersję TS do MKV, tytuł wewnętrzny MP4, nazwy plików i plakaty Plex. Potwierdzone wersje filmu i przenoszenie do kolekcji są obsługiwane w trakcie obróbki. Przenoszenie wymagające danych o kilku plikach kończy się przed etapem sprzątania.
3. Porządkuje foldery, osierocone plakaty i odpowiednie dane pamięci podręcznej. Etap nosi nazwę **Wspólne foldery i kolekcje**. Dane potrzebne do dokończenia przerwanych operacji pozostają dostępne do odzyskiwania.
4. Pokazuje podsumowanie i zapisuje raporty w **Historii**. Dziennik pokazuje wyniki dla poszczególnych plików i sumę odzyskanego miejsca netto, gdy można ją wyliczyć.

Profil audio służy do wybierania istniejących ścieżek. Import TS i AI Lektor mogą tworzyć dźwięk według własnych reguł przetwarzania.

### SDR → HDR/HLG · HLG

Wybierz **HLG**, wskaż co najmniej jeden kwalifikujący się plik SDR **MKV** lub **MP4** z obrazem **H.264** albo **HEVC** i kliknij **Zastosuj HLG**. HLG można też włączyć dla kwalifikujących się filmów SDR w pełnym przebiegu.

Program zmienia oznaczenie funkcji transferu na HLG bez ponownego kodowania obrazu. Operacja dotyczy sygnalizacji. Nie tworzy nowych szczegółów w światłach ani nie wykonuje gradingu HDR. Materiały z istniejącym HDR są pomijane. Przed podmianą program weryfikuje parametry obrazu, skróty i czasy skompresowanych pakietów, właściwości strumieni, rozdziały oraz załączniki. Osadzone okładki MKV pozostają okładkami i są sprawdzane przez SHA-256. Po udanej operacji program dodaje `HLG` do nazwy i może odpowiednio zmienić nazwy towarzyszących plakatów.

Przerwany zapis może zostać wznowiony z zachowanej kopii. W starszych kopiach roboczych MKV aplikacja może przywrócić poprawne osadzenie okładek lub flagę domyślności napisów przed ponowną kontrolą. Dziennik osobno opisuje rozmiar odczytanej okładki i rozmiar całego ponownie zapisanego MKV.

### AI Lektor

Program szuka użytecznych napisów, synchronizuje je i w razie potrzeby tłumaczy. Gdy brakuje pasujących napisów, korzysta z rozpoznawania mowy. Syntetyczny głos jest mieszany z oryginalnym dźwiękiem i zapisywany jako dodatkowa ścieżka lektora **DD+ 2.0** lub **DD+ 5.1**. Obraz i istniejące ścieżki są kopiowane do weryfikowanego pliku MKV.

Oryginał może zostać usunięty po potwierdzeniu wyniku. Ponowienie może wykorzystać zachowane dane robocze, w tym wcześniej wygenerowane kwestie. Synteza przez Edge TTS wymaga dostępu do internetu. Program może również sprawdzić i poprawić nazwy zarejestrowanych plików z lektorem na podstawie zweryfikowanej ścieżki.

## Konfiguracja, historia i wymagania

- Obie wersje językowe zapisują ustawienia w `%LOCALAPPDATA%\FilmRenamer` oraz prowadzą logi konsoli, raporty i dzienniki zmian w folderze `historia`. Po aktualizacji ze starszej wersji z jedną listą folderów sprawdź przypisanie katalogów do Filmów i Seriali.
- Główne pliki obróbki trafiają do folderu obok `historia`, który nazywa się `robocze` w wersji polskiej i `work` w angielskiej. Gdy brakuje miejsca na dysku roboczym, obsługiwane operacje mogą poprosić o inny dysk na bieżący przebieg. Miejsce docelowe jest sprawdzane osobno.
- Przy końcowym zapisie HLG na inny wolumin kopia tymczasowa trafia do `FilmRenamer\robocze` w katalogu głównym tego woluminu, poza zwykłym folderem filmów. Na tym samym woluminie HLG używa głównego folderu roboczego. Starsze foldery HLG zapisane w rejestrze program może odzyskać lub przenieść przy kolejnym przebiegu.
- Pełny przebieg może usunąć stare kopie po obróbce audio po dopasowaniu ich do opublikowanego filmu i potwierdzeniu SHA-256. Starsze logi techniczne mają limit 30 dni i 128 MiB łącznie. Limity nie obejmują raportów, dzienników cofania zmian ani kopii potrzebnych do odzyskiwania. Pamięć odpowiedzi TMDB i Filmwebu ma limit 32 MiB na serwis.
- Wymagania obejmują **Windows**, **Windows PowerShell**, **Python 3.10+ z tkinter**, **FFmpeg z ffprobe** i **MediaInfo CLI**. Program może spróbować doinstalować brakujące narzędzia przez `winget`. Internet jest potrzebny do pobierania zależności, zapytań do katalogów i syntezy lektora.
- Wybrana wersja językowa określa język interfejsu oraz nowych logów i raportów dla użytkownika. Starsze logi i nazwy plików zachowują swój tekst.

## Dalszy rozwój

Ustawienia obrazu zapisują preferencje formatów HDR. Ich pełne zastosowanie przy przetwarzaniu oraz konwersja SDR do HDR10 pozostają do wdrożenia.

## Zgłaszanie problemów

Podaj wersję FilmRenamera, użyty tryb, przykładową nazwę pliku oraz odpowiedni fragment logu lub raportu. [Zgłoś problem na GitHubie](https://github.com/janekfed/FilmRenamer/issues)

## ☕ Wsparcie

Jeśli FilmRenamer jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
