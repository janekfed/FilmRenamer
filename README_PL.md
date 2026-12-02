# FilmRenamer

[English version](README.md) · [Wersja polska](README_PL.md)

**Spójne nazwy plików i foldery sezonów w bibliotece Plex.**

FilmRenamer to narzędzie dla systemu Windows do porządkowania filmów
i seriali. Wyszukuje tytuły i lata premier, odczytuje parametry obrazu
i dźwięku oraz nadaje plikom nazwy według spójnych zasad. Układa też
odcinki w folderach sezonów i może przygotować wybrane pliki do odtwarzania
w Plex.

[Pobierz FilmRenamer](https://github.com/janekfed/FilmRenamer/releases/latest)

## Szybki start

1. Pobierz plik `.bat` FilmRenamera z sekcji **Assets** i umieść go
   w osobnym folderze, w którym możesz zapisywać pliki.
2. Utwórz plik `ustawienia.json` obok pliku BAT. Wpisz foldery, które
   chcesz przetworzyć, oraz swój klucz API TMDB. Przy pierwszym uruchomieniu
   użyj folderu testowego zawierającego kopie kilku plików wideo.

   ```json
   {
     "folders": ["C:\\MediaTest"],
     "tmdb_key": "TWÓJ_KLUCZ_API_TMDB"
   }
   ```

3. Uruchom plik BAT. Naciśnij **Enter**, aby rozpocząć pełny przebieg,
   lub **Esc**, aby wyjść. Bez wyboru pełny przebieg ruszy po trzech sekundach.
4. Sprawdź podsumowanie w konsoli i raporty w folderze `historia`.

Pełny przebieg może zmieniać nazwy, przenosić lub zastępować pliki,
zależnie od wykonywanej operacji. Sprawdź listę folderów przed
uruchomieniem programu.

## Najważniejsze funkcje

- Nadawanie filmom nazw zawierających tytuł, rok premiery i dostępne
  parametry pliku, takie jak rozdzielczość, format HDR i informacje o dźwięku.
- Porządkowanie odcinków w folderach sezonów i dodawanie tytułów odcinków
  do nazw plików.
- Wyszukiwanie plakatów filmowych do wykorzystania w Plex.
- Import obsługiwanych folderów Blu-ray i konwersja obsługiwanych nagrań
  TS do MKV.
- Ponowne wykorzystanie zapisanych wyników i prowadzenie raportów oraz
  historii zmian w folderze `historia`.

## Jak działa program

FilmRenamer skanuje foldery wskazane w `ustawienia.json`. Korzysta z TMDB
i Filmwebu do wyszukiwania tytułów, a parametry techniczne odczytuje za
pomocą ffprobe i MediaInfo. Przed skanowaniem w trybie pełnym sprawdza
dostęp do TMDB.

Konsola pokazuje postęp i wskazuje pliki wymagające uwagi, na przykład
gdy programu nie udało się dopasować tytułu lub konwersja zakończyła
się błędem.

## Tryby uruchomienia

| Klawisz | Tryb | Działanie |
| --- | --- | --- |
| **Enter** | Pełny przebieg | Skanuje skonfigurowane foldery, zmienia nazwy, porządkuje bibliotekę i przetwarza pliki, gdy dana operacja ma zastosowanie. |
| **L** | Polski lektor | Dodaje polskiego lektora do kwalifikujących się plików MKV. Program usuwa oryginał po sprawdzeniu pliku wynikowego. |
| **A** | TrueHD do Dolby Digital Plus | Tworzy oddzielną kopię MKV wybranego filmu z dźwiękiem TrueHD i konwertuje ścieżki TrueHD do Dolby Digital Plus. Program kopiuje obraz przy średniej przepływności do 40 Mb/s, a powyżej tego progu koduje go ponownie. |
| **Esc** | Wyjście | Zamyka program z poziomu menu startowego. |

## Konfiguracja i raporty

- `folders` zawiera listę folderów do przetworzenia. Dodaj każdy folder
  jako osobny wpis, a w ścieżkach Windows zapisuj ukośniki odwrotne
  podwójnie, jak w przykładzie powyżej.
- `tmdb_key` zawiera klucz API TMDB. Klucz uzyskasz w
  [ustawieniach konta TMDB](https://www.themoviedb.org/settings/api).
- `historia` zawiera raporty z przetwarzania i historię zmian. Jeśli plik
  wymaga uwagi, sprawdź raport i podsumowanie w konsoli.

## Wymagania

- Windows z Windows PowerShell.
- Python 3.10 lub nowszy.
- FFmpeg z ffprobe.
- MediaInfo CLI.
- Dostęp do internetu do wyszukiwania metadanych i pobierania zależności.
- `winget`, jeśli program musi doinstalować brakujące narzędzia.

## Zgłaszanie problemów

W [zgłoszeniu na GitHubie](https://github.com/janekfed/FilmRenamer/issues)
podaj wersję FilmRenamera, użyty tryb oraz odpowiedni komunikat z konsoli
lub raportu w folderze `historia`.

## ☕ Wsparcie

Jeśli FilmRenamer jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
