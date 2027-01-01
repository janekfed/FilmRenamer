# FilmRenamer

FilmRenamer przeszedł ponad 1300 iteracji rozwojowych, obejmujących rozszerzanie funkcjonalności, poprawki błędów, optymalizację wydajności i doskonalenie architektury. Każda iteracja została przeze mnie przetestowana manualnie.

[English version](README.md) · [Wersja polska](README_PL.md)

**Aplikacja desktopowa dla Windows do zaawansowanego przetwarzania multimediów i zarządzania biblioteką Plex.**

FilmRenamer skanuje skonfigurowane biblioteki filmów i seriali, odczytuje parametry techniczne plików, dopasowuje tytuły z wykorzystaniem TMDB i Filmweb, stosuje konfigurowalne procesy audio i wideo, dodaje ścieżki AI Lektora do kwalifikujących się filmów MKV, weryfikuje rezultaty i porządkuje bibliotekę docelową.

Cały przepływ danych można opisać za pomocą koncepcji ETL:

**Source → Extract → Staging → Transform → Load → Target**

FilmRenamer wykorzystuje te koncepcje do przetwarzania plików multimedialnych. Nie jest platformą ETL przeznaczoną do relacyjnych baz danych.

**Aktualne wydanie: [FilmRenamer 14.64](https://github.com/janekfed/FilmRenamer/releases/tag/v14.64)**

[Wszystkie zmiany od 14.04](CHANGELOG-14.64.md)

Opis wydania obejmuje zmiany od 13.62, w tym powiadomienia, obróbkę plik po pliku, bezpieczniejsze odzyskiwanie i poprawki sortowania biblioteki.

## Quick Start

1. Pobierz polskie archiwum ZIP z sekcji [Releases](https://github.com/janekfed/FilmRenamer/releases) i rozpakuj **całe** archiwum do wybranego folderu.
2. Uruchom `Utwórz skrót z ikoną.cmd` z folderu głównego. Program utworzy skrót `FilmRenamer.lnk` w folderze aplikacji i na Pulpicie, a następnie usunie pomocniczy plik konfiguracji skrótów.
3. Uruchamiaj aplikację za pomocą `FilmRenamer.lnk`. Jeśli później przeniesiesz folder programu, ponownie uruchom polecenie konfiguracji skrótów z archiwum ZIP.
4. Przy pierwszym uruchomieniu podaj i zweryfikuj klucz TMDB API lub API Read Access Token.
5. Najpierw wskaż foldery filmów, a następnie foldery seriali. Możesz dodać kilka folderów do każdej kategorii albo pozostawić jedną z nich pustą. Po wybraniu folderu kliknij **Nie**, aby dodać kolejny folder do tej samej kategorii, a następnie kliknij **Zapisz**.
6. Pełny przebieg rozpoczyna się po 60 sekundach. **Enter** uruchamia go natychmiast, a **Esc** anuluje odliczanie.

## Okno aplikacji

Główne okno zapewnia dostęp do:

- **Ustawienia** – ustawienia obrazu, dźwięku i AI Lektora.
- **Foldery biblioteki** – osobne foldery źródłowe dla filmów i seriali.
- **Historia** – logi diagnostyczne, raporty i historia zmian.
- **Pełny przebieg [Enter]** – pełny proces przetwarzania biblioteki.
- **SDR → HDR/HLG** – osobny proces konwersji wybranych plików.
- **AI Lektor** – osobny proces dodawania lektora do kwalifikujących się filmów.

Okno pokazuje wybrany profil przetwarzania, aktualny status, ogólny postęp i bieżący dziennik operacji. Naciśnięcie **Esc** podczas pracy zleca bezpieczne zatrzymanie; niedokończone transakcje pozostają dostępne do odzyskania.

![Okno aplikacji FilmRenamer](docs/screenshots/main-pl.png)

Liczniki **Gotowe**, **Ostrzeżenia** i **Błędy** pokazują stan bieżącego przebiegu. Dziennik zawiera postęp poszczególnych operacji i zmiany rozmiaru z odpowiednimi znakami. Kliknięcie licznika błędów lub ostrzeżeń przenosi do odpowiedniego wpisu. FilmRenamer powiadamia o błędzie i o pomyślnym zakończeniu. Jeśli Windows zgłosi niedostępność powiadomienia systemowego, aplikacja pokaże własny komunikat. Po udanym przebiegu okno samo się zamknie. Przy błędach wymagających sprawdzenia pozostanie otwarte.

## Klucz TMDB API

FilmRenamer korzysta z TMDB do identyfikacji tytułów i pobierania metadanych. Filmweb jest również wykorzystywany jako niezależne źródło i mechanizm awaryjny dla obsługiwanych informacji o filmach, serialach i odcinkach.

1. Załóż konto lub zaloguj się w serwisie [themoviedb.org](https://www.themoviedb.org/login).
2. Otwórz [Settings → API](https://www.themoviedb.org/settings/api).
3. Jeśli konto nie ma jeszcze dostępu API, złóż wniosek o jego przyznanie.
4. Skopiuj **API Key** albo **API Read Access Token**.
5. Wklej dane do FilmRenamera i zweryfikuj je.

Oficjalna dokumentacja: [TMDB API – Getting Started](https://developer.themoviedb.org/docs/getting-started).

Dane dostępowe są przechowywane lokalnie w ustawieniach FilmRenamera w `%LOCALAPPDATA%\FilmRenamer`. Nie publikuj swojego klucza API ani nie dodawaj go do repozytorium.

![Okno podawania klucza TMDB API](docs/screenshots/tmdb-pl.png)

## Architektura ETL

Schemat przedstawia mapowanie przepływu plików w aplikacji na główne koncepcje ETL. Staging Layer jest pojęciowym zbiorem przygotowanej inwentaryzacji, cache metadanych, stanu przetwarzania, plików roboczych, kolejek i danych transakcyjnych wykorzystywanych pomiędzy analizą źródła a transformacją – nie jest relacyjną bazą stagingową ani jednym fizycznym folderem. Reguły transformacji są konfigurowane oddzielnie i sterują etapem Transform.

![Architektura ETL FilmRenamera](docs/screenshots/etl-architecture.svg)

## Process Architecture – architektura procesu

Drugi schemat pokazuje szczegółowy przebieg działania aplikacji. Rozdziela standardowy pełny przebieg od opcjonalnych procesów AI Voice-over i SDR → HDR/HLG oraz wskazuje miejsca walidacji, bezpiecznej publikacji wyników, logowania i odzyskiwania operacji.

![Architektura procesu FilmRenamera](docs/screenshots/process-architecture.svg)

## Skanowanie i klasyfikacja biblioteki

FilmRenamer obsługuje osobne, skonfigurowane foldery źródłowe dla filmów i seriali. Podczas pełnego przebiegu aplikacja:

- tworzy inwentaryzację plików multimedialnych i powiązanych plików dodatkowych;
- rozpoznaje kontekst filmu, serialu, odcinka i materiałów bonusowych;
- odczytuje parametry multimediów przez FFprobe oraz – jeśli jest dostępny – MediaInfo;
- wykorzystuje dane TMDB i Filmweb do rozróżnienia filmów i seriali;
- sprawdza nieukończone pobierania, zablokowane pliki, kolizje nazw i dostępne miejsce;
- przenosi rozpoznaną grupę do odpowiedniej kategorii biblioteki tylko wtedy, gdy klasyfikacja i miejsce docelowe są wystarczająco pewne i bezpieczne.

Grupa nie jest przenoszona, jeśli nie można wiarygodnie ustalić jej kategorii albo operacja w miejscu docelowym nie jest bezpieczna.

Klasyfikacja uwzględnia tytuły alternatywne i dwujęzyczne, lata produkcji oraz kontekst folderu nadrzędnego. Jednoznaczne dopasowanie dokładnego tytułu filmu może pochodzić z sąsiedniego roku katalogowego. Niejednoznaczne przypadki trafiają do raportu przed przeniesieniem zawartości do innej kategorii.

### Import Blu-ray

Jeśli podczas pełnego przebiegu aplikacja znajdzie czytelny lokalny folder Blu-ray, może rozpoznać i zaimportować główny tytuł filmu. Import korzysta z playlisty płyty i informacji o multimediach, zamiast traktować każdy segment transport stream jako osobny film.

## Nazewnictwo filmów i seriali

FilmRenamer tworzy nazwy na podstawie danych katalogowych i parametrów odczytanych z końcowego pliku multimedialnego.

### Filmy

Przykładowy format:

```text
Tytuł filmu (2024) [4K HDR10 DD+ Atmos 5.1 PL].mkv
```

Nazwa może zawierać tytuł, rok premiery, rozdzielczość, potwierdzony format HDR, format audio, układ kanałów i język. Jeśli ma to zastosowanie, zachowywana jest również numeracja części kolekcji.

### Seriale

Przykładowy format:

```text
Tytuł serialu S01/
└── S1E1 – Tytuł odcinka [1080p DD 2.0 PL].mkv
```

Nazwy odcinków są dopasowywane do danych katalogowych, jeśli są dostępne. Foldery sezonów, numery odcinków i materiały bonusowe są porządkowane zgodnie z rozpoznaną strukturą serialu.

Materiały **Smerfy Klasyczne** są sprawdzane według polskich tytułów w katalogu *Smerfów* (1981) na Filmwebie. FilmRenamer może też wykorzystać odpowiedniki tytułów z Dubbingpedii, nazwane rozdziały, tytuł wewnętrzny, opisy, długość i metadane `.info.json`. Potwierdzone odcinki z jednego sezonu dostają numery w kolejności nagrania, a plik trafia do folderu sezonu. Nagrania z kilku sezonów i niejednoznaczne przypadki trafiają do raportu.

### Odczytywanie oznaczeń w nawiasach kwadratowych

| Element | Przykłady | Znaczenie |
|---|---|---|
| Rozdzielczość | `4K`, `2K`, `1080p`, `720p`, `576p` | Rozdzielczość odczytana ze strumienia wideo |
| HDR | `DV`, `HDR10+`, `HDR10`, `HLG`, `HDR PQ` | Potwierdzony format lub charakterystyka obrazu |
| Audio | `DD`, `DD+`, `TrueHD`, `DTS-HD MA`, `DTS:X` | Kodek lub format rozpoznany na podstawie ścieżek |
| Dźwięk przestrzenny | `DD+ Atmos`, `TrueHD Atmos` | Informacja o Atmos, jeśli została potwierdzona |
| Kanały | `2.0`, `5.1`, `7.1` | Układ kanałów odpowiedniej ścieżki audio |
| Język | `PL`, `EN`, `CZ` itd. | Język ustalony na podstawie ścieżek i obsługiwanych reguł nazewnictwa |

Nazwa pliku jest sprawdzana względem końcowych parametrów multimediów. Oznaczenie nie jest dodawane wyłącznie dlatego, że występowało w pierwotnej nazwie pliku.

Jeśli kilka ścieżek korzysta z tego samego kodeka, nazwa pokazuje jego najwyższy układ kanałów. Dwie ścieżki DD+ w 5.1 i 2.0 dają jedno oznaczenie `DD+ 5.1`. O zachowaniu ścieżek decydują ustawienia audio.

## Język tytułu i ścieżki audio

FilmRenamer wykorzystuje dopasowanie katalogowe i informacje ze ścieżek audio, aby ustalić sposób nazwania filmu lub odcinka. Potwierdzona polska ścieżka audio może stanowić podstawę do zastosowania polskiego tytułu. W pozostałych przypadkach aplikacja korzysta z dostępnych informacji o języku tytułu i reguł nazewnictwa.

Język interfejsu nie decyduje o języku nazw plików. Jeśli dane dotyczące tytułu lub języka są niejednoznaczne, FilmRenamer zgłasza problem zamiast wymuszać niepewne dopasowanie.

## Ustawienia

Ustawienia są podzielone na sekcje **Video**, **Audio** i **AI Voice-over**. Preferencje są zapisywane lokalnie i wykorzystywane w pełnym przebiegu, jeśli dana opcja została w nim włączona.

### Video

- Wybór formatów HDR zachowywanych w bibliotece: HDR10, Dolby Vision i HDR10+.
- Opcjonalne uwzględnienie konwersji SDR → HDR/HLG w pełnym przebiegu.
- Wybór trybu konwersji: HLG (fast), HLG (reference) lub HDR10 500 nits (slow).

Obsługa Dolby Vision jest zabezpieczona weryfikacją bazowej warstwy HDR10. FilmRenamer nie usuwa Dolby Vision wyłącznie dlatego, że oznaczenie DV występuje w nazwie pliku.

### Audio

Wybierz sposób zachowywania ścieżek audio:

| Tryb wyboru | Działanie |
|---|---|
| All tracks in the file | Zachowuje wszystkie ścieżki źródłowe. Filtry formatu, języka i kanałów nie mają wtedy zastosowania. |
| All tracks selected below | Zachowuje ścieżki zgodne z wybranymi formatami, językami i maksymalnym układem kanałów. |
| One best track per language | Wybiera najwyżej ocenioną ścieżkę dla każdego wybranego języka. |
| TrueHD + DD+ Atmos | Preferuje TrueHD (najpierw Atmos) oraz DD+ Atmos dla każdego wybranego języka. Jeśli żadna z nich nie jest dostępna, zachowuje najlepszą kwalifikującą się alternatywę. |

Dodatkowe preferencje:

- **Formaty:** DD, DD+, DD+ Atmos, TrueHD, TrueHD Atmos, DTS, DTS-HD MA i DTS:X.
- **Języki:** polski, angielski, hiszpański, portugalski, niemiecki, francuski i włoski.
- **Maksymalny układ kanałów:** 2.0, 5.1 lub 7.1.

AAC, Opus i MP3 mogą być użyte jako formaty zapasowe, gdy żadna z wybranych ścieżek Dolby lub DTS nie pasuje do żądanego języka. Kwalifikujące się ścieżki DTS i bezstratne ścieżki bez Atmos mogą być konwertowane zgodnie z wybraną polityką. Potwierdzony TrueHD Atmos jest chroniony przed niepotrzebnym ponownym kodowaniem.

### AI Voice-over

AI Voice-over dodaje wybrany język jako dodatkową ścieżkę audio do kwalifikujących się **filmów w formacie MKV**.

Dostępne języki wyjściowe:

- polski
- angielski
- hiszpański
- portugalski
- niemiecki
- francuski
- włoski
- rosyjski

Opcjonalny filtr krajów produkcji korzysta z danych TMDB lub Filmweb. Jeśli nie wybierzesz kraju, polski proces wykorzystuje istniejącą kolejkę filmów z czeskim, włoskim, japońskim i koreańskim audio. Dla pozostałych języków mogą być kwalifikowane filmy MKV z biblioteki, które nie mają jeszcze ścieżki w wybranym języku. Jeśli dostępne są odpowiednie napisy, mogą one stanowić źródło tekstu. W przeciwnym razie FilmRenamer może wykorzystać rozpoznawanie mowy Whisper. Tłumaczenie tekstu realizuje Argos Translate, syntezę mowy – Edge TTS, a wygenerowany głos jest synchronizowany i miksowany z materiałem.

Wynik jest zapisywany jako osobna kopia MKV i weryfikowany przed ewentualnym usunięciem źródła. Jeśli wyniku nie można zweryfikować, oryginał pozostaje na miejscu. Na początek warto wykonać próbę na kopiach kilku plików w osobnym folderze testowym.

## Tryby uruchomienia

### Full Workflow – pełny przebieg

Dziennik pokazuje cztery etapy pełnego przebiegu: skanowanie i odzyskiwanie, obróbkę plików, porządkowanie folderów i kolekcji oraz podsumowanie. W tych etapach FilmRenamer wykonuje następujące operacje:

1. Odzyskuje niedokończone transakcje HLG, audio i wewnętrznych tytułów MP4.
2. Skanuje skonfigurowane foldery i tworzy inwentaryzację multimediów.
3. Klasyfikuje i przenosi rozpoznane grupy filmów oraz seriali, jeśli miejsce docelowe jest bezpieczne.
4. Importuje obsługiwane główne tytuły z folderów Blu-ray.
5. Przetwarza kwalifikujące się pliki jeden po drugim, wraz z włączonymi trybami AI Lektor i SDR → HDR/HLG. Lektor korzysta ze ścieżki źródłowej przed porządkami audio, a kwalifikujące się pliki TS przechodzą konwersję do MKV przed obróbką SDR.
6. Weryfikuje metadane wyniku, synchronizuje wewnętrzny tytuł MP4 tam, gdzie ma to zastosowanie, i aktualizuje nazwę pliku.
7. Porządkuje foldery, sezony, kolekcje i wersje filmów; usuwa kwalifikujące się pliki tymczasowe i zbędne.
8. Zapisuje stan przetwarzania, dzienniki zmian i raporty oraz synchronizuje lokalne plakaty filmów z Plex, jeśli dostępne jest lokalne połączenie z serwerem Plex.

Aplikacja korzysta z sygnatur plików, cache metadanych i historii przetwarzania, aby nie powtarzać operacji na plikach, które nie uległy zmianie i nie wymagają ponownej kontroli.

Aplikacja wykorzystuje wyniki poprzednich kontroli, gdy zgadzają się sygnatury plików i ustawienia istotne dla danej operacji. Po odłączeniu dysku z biblioteką zachowuje jego wcześniejszą historię przetwarzania. Przy porządkowaniu kolekcji i folderów historia pomaga zweryfikować przeniesienia oraz przywrócić poprzedni folder tam, gdzie jest to możliwe. Przy pobieraniu plakatów dla Plexa FilmRenamer preferuje właściwy język i może skorzystać z Filmwebu jako źródła zapasowego.

### SDR → HDR/HLG

Panel konwersji oferuje trzy tryby:

- **HLG (fast):** dodaje sygnalizację HLG. Strumienie H.264 i HEVC mogą zostać zachowane, jeśli wystarcza zmiana metadanych. Źródła AVI są zapisywane jako MKV; inne obsługiwane kodeki mogą zostać przekonwertowane do H.264, jeśli jest to konieczne.
- **HLG (reference):** stosuje BBC LUT 5a65 i koduje obraz do HEVC Main 10. Obsługuje źródła SDR oraz oznaczone kopie z szybkiego trybu FilmRenamera; pozostałe pliki HLG są pomijane.
- **HDR10 500 nits (slow):** wykorzystuje krzywą tonalną z docelową jasnością szczytową 500 nitów.

Tryby kodowania HLG reference i HDR10 działają na CPU. Audio jest zachowywane. FilmRenamer weryfikuje wynik, ścieżki i rozdziały przed zastąpieniem oryginału. Niedokończone zapisy są sprawdzane i odzyskiwane przy kolejnym uruchomieniu.

W konwersji ręcznej można wskazać starsze kopie HLG, jeśli wiadomo, że powstały w szybkim trybie FilmRenamera. Obsługiwane źródła MPG i MPEG są zapisywane jako MKV. Po odzyskaniu obrazu ze źródła MPEG lub dźwięku MP2 aplikacja weryfikuje wynik i oznacza go do sprawdzenia.

BBC LUT 5a65 jest udostępniana na licencji Apache 2.0. Treść licencji znajduje się w `FilmRenamer_Data/BBC_LUT_LICENSE.txt` w paczce aplikacji.

### AI Voice-over

Ten tryb można również uruchomić niezależnie z głównego okna. Przetwarza kwalifikujące się filmy MKV z wykorzystaniem wybranego języka i opcjonalnego filtra krajów produkcji. Istniejące wyniki lektora są rejestrowane, dzięki czemu aplikacja może je rozpoznawać i obsługiwać podczas kolejnych przebiegów.

## Walidacja, integralność danych i odzyskiwanie

Walidacja i ochrona źródła obejmują cały proces przetwarzania:

- po transformacjach ponownie odczytywane są strumienie i parametry techniczne;
- w zależności od operacji sprawdzane są dane audio, pakiety, znaczniki czasu, rozdziały i właściwości HDR;
- tam, gdzie jest to wymagane, stosowane są sumy kontrolne i porównania bajtów;
- tymczasowe kopie robocze i dzienniki transakcji chronią pliki źródłowe podczas zapisu;
- zastąpienie lub usunięcie źródła następuje dopiero po pomyślnej weryfikacji;
- nieudane lub przerwane operacje pozostawiają dane umożliwiające odzyskanie i są zgłaszane do sprawdzenia lub ponowienia.

Przy kolejnym uruchomieniu aplikacja może odzyskać przerwane operacje HLG, audio i wewnętrznych tytułów MP4. Ostrzeżenie lub błąd nie oznacza automatycznego zastąpienia pliku źródłowego.

Jeśli potwierdzone uszkodzenie uniemożliwi zapis wyniku przy konwersji SDR → HDR/HLG, FilmRenamer dopisuje `– PLIK USZKODZONY` przed rozszerzeniem. Po udanym odczycie obrazu i dźwięku naprawionego pliku usuwa samą adnotację. FilmRenamer może wznowić kopiowanie między dyskami po sprawdzeniu zapisanej części kopii. Po odzyskaniu MKV/EBML sprawdza długość wyniku i pozostawia oryginał, jeśli nie można jej potwierdzić. Log podaje obie długości. Kolejny pełny przebieg pomija niezmienioną odrzuconą kopię, a ręczna konwersja może ponowić próbę. FilmRenamer może usunąć kopię `.original` w późniejszym pełnym przebiegu, jeśli wcześniejszy raport wiąże ją z udanym wynikiem, a wynik przechodzi ponowny odczyt.

## Historia, raporty i dane lokalne

Przycisk **Historia** otwiera folder zawierający logi diagnostyczne, raporty CSV i dzienniki zmian.

FilmRenamer przechowuje ustawienia i dane robocze użytkownika Windows w lokalizacji:

```text
%LOCALAPPDATA%\FilmRenamer
```

Polska i angielska edycja korzystają z tych samych ustawień i historii użytkownika. Aplikacja utrzymuje między innymi:

- stan przetwarzania i cache metadanych;
- tymczasowe pliki robocze;
- dzienniki zmian JSONL wykorzystywane do odzyskiwania i cofania operacji;
- raporty CSV ze statusem pliku, ścieżką źródłową, docelową i przyczyną operacji;
- logi diagnostyczne dotyczące nieudanych lub niejednoznacznych operacji.

Logi techniczne są usuwane po 30 dniach i ograniczone do łącznego rozmiaru 128 MiB. Cache katalogów jest ograniczony do 32 MiB na usługę. Raporty, dzienniki cofania zmian i kopie wymagane do odzyskiwania multimediów nie wliczają się do limitu logów technicznych.

Wcześniej zaakceptowane pozycje pozostają w historii i są pomijane na liście końcowej kolejnych przebiegów. Osobne tryby konwersji oraz AI Lektor również zapisują raporty.

## Wymagania

- Windows
- Windows PowerShell
- Python 3.10 lub nowszy z `tkinter`
- FFmpeg i FFprobe
- MediaInfo CLI

Launcher próbuje zainstalować Pythona i brakujące narzędzia multimedialne przez `winget`. Jeśli `winget` jest niedostępny lub ograniczony przez organizację, brakujące składniki należy zainstalować osobno.

AI Voice-over może przy pierwszym użyciu automatycznie doinstalować wymagane pakiety Pythona, między innymi `faster-whisper`, `argostranslate`, `ffsubsync` i `edge-tts`.

Połączenie z internetem jest wymagane do wyszukiwania danych katalogowych oraz korzystania z odpowiednich usług tłumaczenia i syntezy mowy.

## Zgłaszanie uwag

Błędy, problemy z kompatybilnością i propozycje funkcji można zgłaszać w sekcji [GitHub Issues](https://github.com/janekfed/FilmRenamer/issues).

## ☕ Wsparcie

Jeśli FilmRenamer jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)

---

FilmRenamer korzysta z danych i usług TMDB oraz Filmweb. Projekt nie jest powiązany z tymi serwisami ani przez nie zatwierdzony.
