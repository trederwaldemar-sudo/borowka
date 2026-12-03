# HydroData – Potrzeby-Borówka (wersja 28, aplikacja na telefon)

Ten folder to kompletna aplikacja do umieszczenia w internecie. Po umieszczeniu można ją zainstalować na telefonie i komputerze. Po pierwszym otwarciu działa bez internetu.

## Zawartość folderu

| Plik | Do czego służy |
|---|---|
| `index.html` | sama aplikacja (obliczenia bez zmian względem wersji 27) |
| `manifest.webmanifest` | nazwa, ikona i kolory aplikacji na telefonie |
| `sw.js` | zapis aplikacji w pamięci telefonu – praca bez internetu |
| `icons/` | ikony aplikacji |

Plik `index.html` działa też samodzielnie po otwarciu z dysku, ale wtedy nie da się go zainstalować jako aplikacji.

## Umieszczenie w internecie – GitHub Pages (bezpłatnie)

1. Załóż konto na github.com (jeśli jeszcze nie masz).
2. Kliknij **+** (prawy górny róg) → **New repository**. Nazwa np. `hydrodata-borowka`, zaznacz **Public**, kliknij **Create repository**.
3. Na stronie nowego repozytorium kliknij **uploading an existing file**. Przeciągnij **zawartość** tego folderu (plik `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` i folder `icons`), a nie sam folder. Kliknij **Commit changes**.
4. Wejdź w **Settings** → **Pages**. W polu **Branch** wybierz `main` i folder `/ (root)`, kliknij **Save**.
5. Po 1–2 minutach u góry tej strony pojawi się adres, np. `https://twoja-nazwa.github.io/hydrodata-borowka/`. To jest adres aplikacji.

## Instalacja na telefonie

**Android (Chrome):** otwórz adres aplikacji → menu **⋮** → **Zainstaluj aplikację** (albo **Dodaj do ekranu głównego**). Czasem Chrome sam pokaże przycisk instalacji; jest też przycisk na ekranie **Projekty**.

**iPhone (Safari):** otwórz adres w Safari → przycisk **Udostępnij** (kwadrat ze strzałką) → **Do ekranu początkowego** → **Dodaj**.

Po instalacji aplikacja ma własną ikonę i otwiera się na pełnym ekranie. Po pierwszym uruchomieniu działa także bez zasięgu.

## Aktualizacja aplikacji

1. Podmień `index.html` w repozytorium na nową wersję (**Add file** → **Upload files**).
2. W pliku `sw.js` zmień numer w wierszu `const CACHE = 'hd-borowka-v28-1';` na kolejny, np. `v28-2`, i zapisz zmianę.
3. Telefony pobiorą nową wersję przy kolejnym otwarciu aplikacji z dostępem do internetu. Czasem trzeba ją otworzyć dwa razy.

## Projekty na telefonie

- Bieżące dane zapisują się same – po ponownym otwarciu aplikacja wraca do ostatnich wartości.
- Ekran **Projekty**: zapis pod nazwą, lista zapisanych projektów, wczytywanie i usuwanie.
- Projekty są zapisane tylko na danym urządzeniu. Aby przenieść projekt na inne urządzenie, użyj **Eksport projektu do pliku** i **Wczytaj projekt z pliku**.
- Usunięcie danych przeglądarki lub odinstalowanie aplikacji usuwa zapisane projekty – ważne projekty warto eksportować do pliku.
