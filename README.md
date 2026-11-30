## Najważniejsze zmiany w wersji 1.0.4

Wersja 1.0.4 przyspiesza tworzenie wydań dla konkretnych urządzeń. Dodano powiązanie firmy, urządzenia i numeru seryjnego oraz możliwość wczytywania części z wcześniejszych wizyt. Poprawiono też dostępność dolnych przycisków formularza i kolejność pozycji w historii. Poniżej opisano zmiany względem wersji 1.0.3.

## Urządzenia i numery seryjne

- W formularzu wydania dodano pola „Urządzenie” i „Numer seryjny”, powiązane z firmą klienta. Dane firmy i maszyny znajdują się przed listą części.
- Nazwy firm, urządzenia i numery seryjne można wybierać z podpowiedzi albo wprowadzać ręcznie. Podpowiedzi urządzeń i numerów seryjnych rozbudowują się na podstawie zapisanych wydań z kompletnym przypisaniem maszyny.
- W nowym wydaniu, jeśli podano firmę, urządzenie i numer seryjny są obowiązkowe. Próba zapisu bez wymaganych danych wyświetla monit i podświetla brakujące pola; po zamknięciu monitu kursor przechodzi do pierwszego z nich.
- Starsze wydania mogą pozostać bez danych urządzenia. Można je sukcesywnie uzupełniać przez edycję historii. Rozpoczęte przypisanie wymaga podania firmy, urządzenia i numeru seryjnego.
- Po uzupełnieniu starszego wydania jego pozycje stają się dostępne do ponownego wykorzystania dla wskazanej maszyny. Samo przypisanie urządzenia, bez zmiany pozycji i ilości, nie zmienia stanów magazynowych.

## Wczytywanie pozycji z historii

- Po wskazaniu firmy, urządzenia i numeru seryjnego dostępny jest wybór trzech opcji:
  - **„Wczytaj pozycje z ostatniej wizyty”** — części i ilości z ostatniego wydania dla tej maszyny.
  - **„Wczytaj wszystkie używane części”** — każda część raz, z ilością z jej ostatniego wydania dla tej maszyny. Ilości z różnych wizyt nie są sumowane.
  - **„Nic nie wczytuj”** — pozostawia bieżące pozycje bez zmian i pozwala wprowadzić je ręcznie.
- Wyszukiwanie wcześniejszych pozycji uwzględnia łącznie firmę, urządzenie i numer seryjny, aby nie mieszać wydań różnych maszyn.
- Wczytane pozycje są roboczą propozycją. Przed zapisem można zmienić ilości, dodać części albo usunąć niepotrzebne pozycje. Magazyn zmienia się dopiero po zatwierdzeniu wydania i sprawdzeniu dostępności części.
- Jeśli formularz zawiera już pozycje, zastąpienie ich danymi z historii wymaga potwierdzenia. Numer protokołu, Przesunięcie MM i notatka nie są automatycznie kopiowane z poprzedniej wizyty.

## Historia operacji i obsługa formularzy

- Dane urządzenia i numer seryjny są zachowywane podczas edycji, widoczne w szczegółach operacji oraz uwzględniane w wyszukiwaniu historii i raportach PDF.
- Pozycje przyjęć i wydań są wyświetlane w kolejności ich wprowadzania. Ta sama kolejność obowiązuje w edycji, raportach PDF i przy wczytywaniu ostatniej wizyty. Same operacje nadal są prezentowane od najnowszej.
- Poprawiono obszar pełnoekranowej edycji historii: przyciski „Anuluj” i „Zapisz zmiany” pozostają nad belką nawigacyjną Androida również po schowaniu klawiatury. Marginesy dostosowują się do obrotu ekranu i sposobu nawigacji systemowej.

## Zgodność danych i kopie zapasowe

- Dodano migrację bazy Room z wersji schematu 6 do 7, rozszerzającą zapis o dane urządzenia bez kasowania istniejących rekordów. Przed migracją wykonywana jest kopia dotychczasowej bazy przez istniejący mechanizm zabezpieczenia migracji.
- Dotychczasowe wydania nie są automatycznie przypisywane do urządzeń. Użytkownik może uzupełniać je we własnym tempie.
- Nowe kopie zapasowe w formacie v3 obejmują dane urządzeń i numerów seryjnych. Zachowano możliwość odczytu i przywracania starszych kopii w formatach v1 i v2.
- Zachowano transakcyjny zapis historii i stanów magazynowych, kontrolę dostępnych ilości oraz dotychczasową obsługę przyjęć, importu i przywracania kopii.

## Instalacja

Pobierz app-release.apk z załączników tego wydania. Zainstaluj jako aktualizację, bez odinstalowywania aplikacji.

## Dane techniczne

Wersja: 1.0.4
versionCode: 10
Pakiet: pl.magazynserwisanta
SHA-256 APK: A876408A542993EE4A026713142C626AF154FEB2574EAE922E2B29D7735A94A0
Certyfikat SHA-256: A11C0E278C952009D22C3A02A65EC7692C97231B7FE6721ABC7989D815F2C213
