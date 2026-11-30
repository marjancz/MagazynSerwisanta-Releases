## Najważniejsze zmiany w wersji 1.1.0

Wersja 1.1.0 dodaje import przesunięć magazynowych MM z plików PDF, ODS i XLSX. Pozwala przyjąć cały dokument bez ręcznego przepisywania części i ilości. Zaimportowane pozycje zwiększają stany magazynowe i są zapisywane jako jedno przyjęcie wielopozycyjne z numerem MM. Poniżej opisano zmiany względem wersji 1.0.4.

## Import przesunięcia MM

- W ekranie „Import / eksport”, pod panelem „Import magazynu”, dodano panel „Import przesunięcia MM”.
- Panel zawiera ikonki formatów PDF, ODS i XLSX oraz jeden przycisk „Wybierz plik”, obsługujący wszystkie trzy formaty.
- Import odczytuje symbole katalogowe, nazwy części, ilości i jednostki miary. Rozpoznaje nagłówek „Ilość” oraz jego odpowiedniki „Stan” i „Stany”.
- Numer przesunięcia MM jest pobierany z treści dokumentu. Jeżeli nie zostanie rozpoznany, trzeba go uzupełnić w podglądzie przed zatwierdzeniem. Odczytany numer można również poprawić.
- Import MM dodaje ilości do bieżących stanów. Jeżeli część nie istnieje w magazynie, zostaje utworzona z danymi i ilością z dokumentu.
- Dotychczasowy „Import magazynu” zachowuje swoje działanie: zastępuje stany pasujących pozycji ilościami z arkusza. Import MM jest osobną funkcją przyjęcia części.

## Podgląd przed zapisem

- Wybranie pliku nie zmienia stanów magazynowych. Zapis następuje dopiero po zatwierdzeniu przyciskiem „Importuj MM”.
- Podgląd pokazuje numer MM, liczbę pozycji oraz symbol, nazwę, ilość i jednostkę każdej części. Prezentuje także stan przed przyjęciem i przewidywany stan po przyjęciu, według danych z chwili odczytu pliku.
- Nowe części są oznaczane w podglądzie. Pozycje zachowują kolejność dokumentu.
- Brak wymaganych danych, nieprawidłowe lub niedodatnie ilości oraz niezgodność jednostki dokumentu z jednostką części w magazynie blokują zatwierdzenie.
- Anulowanie podglądu pozostawia magazyn i historię bez zmian.

## Odczyt tabel PDF i przenoszonych wyrazów

- Odczyt PDF uwzględnia położenie tekstu i granice kolumn tabeli. Symbole zawierające spacje, np. „FE 1205 KIT” lub „6309 ZZ C3”, pozostają jednym numerem katalogowym.
- Nazwy zajmujące kilka linii w tej samej pozycji są łączone. Podziały wyrazów, np. „konte-” / „-ner” i „aku-” / „-mulator”, są scalane odpowiednio do „kontener” i „akumulator”.
- Po usunięciu znaków przeniesienia podgląd wyświetla ostrzeżenie z prośbą o sprawdzenie nazwy. Łączniki występujące wewnątrz jednej linii tekstu są zachowywane.
- PDF musi zawierać tekst oraz tabelę o rozpoznawalnym układzie i krawędziach. Skany i zdjęcia dokumentów nie są obsługiwane przez OCR. Jeżeli nie można wiarygodnie rozpoznać tabeli, aplikacja prosi o wybranie ODS lub XLSX zamiast zgadywać dane.

## Historia operacji i zabezpieczenia

- Cały dokument jest zapisywany jako jedno przyjęcie wielopozycyjne. Numer trafia do osobnego pola „Przesunięcie MM”, tak jak przy ręcznym przyjęciu.
- Datą przyjęcia jest chwila zatwierdzenia importu, zgodnie z działaniem przyjęcia ręcznego.
- Ponowny import numeru MM znajdującego się już w historii przyjęć jest blokowany, aby zapobiec podwójnemu zwiększeniu stanów. Kontrola obejmuje także numery wcześniej wpisane ręcznie.
- Numer MM, jednostki i wynikowe stany są sprawdzane ponownie podczas zapisu. Zmiany magazynu i historii są wykonywane w jednej transakcji Room; błąd nie pozostawia częściowo przyjętego dokumentu.

## Zgodność danych i weryfikacja

- Zachowano dotychczasowy schemat bazy Room w wersji 7. Nowa funkcja nie wymaga migracji ani usuwania danych.
- Zachowano dotychczasowy podpis aplikacji, obsługę historii, przyjęć ręcznych i kopii zapasowych.
- Kompilacja release i 10 testów automatycznych zakończyły się poprawnie. Sprawdzono m.in. kolejność pozycji, symbole ze spacjami, przenoszenie wyrazów, nagłówki, stopki i odrzucanie błędnych ilości.
- Odczyt przykładowego PDF MM4596 potwierdził numer 4596/MS/2026 i wszystkie 23 pozycje. Kontrola czytników testowych arkuszy ODS i XLSX utworzonych z tej samej tabeli również zakończyła się poprawnie.
- Działanie zoptymalizowanej wersji release sprawdzono na fizycznym telefonie — test użytkownika zakończył się pozytywnie.

## Rozmiar aplikacji

- Zmniejszono rozmiar instalatora release przez optymalizację nieużywanego kodu i zasobów oraz wykluczenie tablic algorytmów PQC, niewykorzystywanych do odczytu przesunięć MM.
- Rozmiar APK zmalał z około 17,7 MiB do 6,68 MiB, czyli o 62,2% względem kompilacji z importem MM przed optymalizacją.
- Zachowano fonty i mapy znaków czytnika PDF, dotychczasowy podpis aplikacji oraz schemat i dane bazy Room.

## Instalacja

Pobierz app-release.apk z załączników tego wydania. Zainstaluj jako aktualizację, bez odinstalowywania aplikacji.

## Dane techniczne

Wersja: 1.1.0
versionCode: 11
Pakiet: pl.magazynserwisanta
SHA-256 APK: 27F4628A070B68AB761D250A78F6D658782F44AE560B86F8A307F6B46F624568
Certyfikat SHA-256: A11C0E278C952009D22C3A02A65EC7692C97231B7FE6721ABC7989D815F2C213
