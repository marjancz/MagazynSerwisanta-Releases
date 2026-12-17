## Najważniejsze zmiany w wersji 1.3.1

- Eksport całej bazy stałych kodów sterowników do pliku XLSX.
- Firmy i urządzenia w arkuszu w tej samej kolejności co w aplikacji, z zachowaniem pozycji kodów i zer początkowych.
- Czytelniejszy ekran stałych kodów z wyróżnionym przyciskiem dodawania urządzenia i instrukcją przy imporcie.

## Eksport stałych kodów

Na ekranie „Stałe kody sterowników” przycisk „Eksportuj do XLSX” otwiera okno wyboru miejsca zapisu. Plik obejmuje całą bazę, również przy aktywnym wyszukiwaniu.

Arkusz zawiera kolumny **Firma**, **Urządzenie**, **Nr seryjny** i **Kod**. Wszystkie urządzenia tej samej firmy są obok siebie. W obrębie firmy kolejność wyznacza nazwa urządzenia, a przy tej samej nazwie numer seryjny. Każdy kod zajmuje osobny wiersz i zachowuje swoją pozycję. Numery seryjne i kody są zapisane jako tekst, dzięki czemu zachowują zera na początku.

## Ponowny import

Wyeksportowany arkusz można wczytać przez „Importuj plik”. Aplikacja sprawdza poprawność danych przed zapisem i po zakończeniu pokazuje krótki komunikat.

- Nowe urządzenie dostaje kody w kolejności z pliku. Powtórzone wartości zachowują swoje osobne pozycje.
- Dla istniejącego urządzenia aplikacja zachowuje kolejność zapisanych kodów. Brakujące kody dopisuje na końcu, w kolejności z pliku.

## Wygląd ekranu

„Dodaj urządzenie” jest zielonym przyciskiem z ikoną sterownika i znakiem plus. „Importuj plik” i „Eksportuj do XLSX” są obok siebie. „Instrukcja importu” znajduje się pod przyciskiem importu i opisuje przygotowanie plików XLSX, XLS, ODS i TXT.

## Weryfikacja

Ekran i działanie eksportu oraz ponownego importu sprawdzono na fizycznym telefonie i tablecie. Końcową kolejność firm, urządzeń i kodów w arkuszu potwierdzono na telefonie. Kompilacja release i 71 testów jednostkowych zakończyły się poprawnie.

## Instalacja

Pobierz app-release.apk z załączników tego wydania. Zainstaluj jako aktualizację, bez odinstalowywania aplikacji.

## Dane techniczne

Wersja: 1.3.1
versionCode: 15
Pakiet: pl.magazynserwisanta
SHA-256 APK: EA9C90516AA9592A73B287DA27ED559DA213B109DCC89F1AA98A4A970C093C81
Certyfikat SHA-256: A11C0E278C952009D22C3A02A65EC7692C97231B7FE6721ABC7989D815F2C213
