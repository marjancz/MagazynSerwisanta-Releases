## Najważniejsze zmiany w wersji 1.3.0

- Zgłaszanie błędów i propozycji zmian.
- Panel administratora z obsługą zgłoszeń i powiadomieniami.
- Ujednolicone nagłówki, położenie kafelków i wyraźniejsze przyciski 3D.

## Zgłaszanie błędów i propozycji zmian

Wersja 1.3.0 wprowadza zgłaszanie błędów i propozycji zmian bezpośrednio z aplikacji oraz chroniony panel administratora do ich obsługi. Zgłoszenia są przechowywane na serwerze, bez korzystania z poczty e-mail. Ujednolicono również wygląd nagłówków, menu i przycisków.

- W „O aplikacji” dostępny jest przycisk „Zgłoś błąd lub propozycję”. Formularz umożliwia wybór rodzaju zgłoszenia.
- Wymagane są imię lub pseudonim oraz opis. Nazwa autora jest zapamiętywana na telefonie, aby nie wpisywać jej ponownie. Jest to nazwa podana przez testera, bez zakładania konta i weryfikacji tożsamości.
- Kroki prowadzące do problemu, oczekiwane działanie oraz kontakt zwrotny są opcjonalne.
- Można dołączyć maksymalnie cztery obrazy, obejrzeć podglądy i usunąć dowolny załącznik przed wysłaniem. Obrazy są zmniejszane i ponownie zapisywane jako JPEG bez metadanych EXIF.
- Aplikacja dołącza swoją wersję, model urządzenia i wersję Androida. Nie dołącza automatycznie bazy magazynu ani kodów dostępu do sterowników.
- Jedno naciśnięcie zapisuje zgłoszenie w prywatnej kolejce telefonu. Przy problemach z siecią wysyłka jest ponawiana; po wyczerpaniu prób można ją ponowić ręcznie lub usunąć oczekujące zgłoszenie.
- Potwierdzenie pojawia się po przyjęciu zgłoszenia przez serwer. Identyfikator zgłoszenia ogranicza tworzenie duplikatów przy ponowieniach.

## Panel administratora

- Panel jest dostępny w „O aplikacji” i wymaga prywatnego klucza sprawdzanego przez serwer. Testerzy korzystają z tego samego APK, lecz bez klucza nie mają dostępu do zgłoszeń.
- Klucz nie jest częścią instalatora. Na telefonie jest przechowywany w postaci zaszyfrowanej, z wykorzystaniem Android Keystore.
- Lista pokazuje autora, rodzaj zgłoszenia, datę, skrót opisu, liczbę obrazów i stan przeczytania.
- Szczegóły zawierają pełny opis, kontakt i dane techniczne. Otwarcie zgłoszenia oznacza je jako przeczytane.
- Zrzuty można otwierać oddzielnie, powiększać i przesuwać, również po zmianie orientacji telefonu.
- Usunięcie wymaga potwierdzenia i trwale usuwa opis wraz ze zrzutami. Pozostaje niewielki znacznik techniczny zapobiegający odtworzeniu treści przez ponowioną wysyłkę.
- Panel pokazuje miejsce zajmowane przez pliki zgłoszeń, pozostały przydział i ostrzeżenie przy wykorzystaniu 80%. Osobno prezentuje szacunek wolnego miejsca całego hostingu; dokładną kwotę konta wskazuje panel OVH.

## Powiadomienia administratora

- Po aktywacji administratora telefon sprawdza serwer w tle co około 15 minut. Android może opóźniać sprawdzanie, szczególnie przy oszczędzaniu baterii lub braku sieci.
- Powiadomienia dotyczą nowych, nieprzeczytanych zgłoszeń. Odczytanie zgłoszenia przed sprawdzeniem w tle zapobiega zbędnemu alarmowi.
- Treść powiadomienia nie zawiera autora, opisu ani zrzutów. Dotknięcie otwiera panel administratora.
- O zgodę na powiadomienia aplikacja prosi dopiero po aktywacji administratora. Starsze zgłoszenia są widoczne na liście, ale sama aktywacja nie wywołuje zaległych powiadomień.

## Interfejs aplikacji

- Ujednolicono nagłówki ekranów: domek i „Wróć” po lewej, tytuł pośrodku oraz właściwa ikona po prawej. Dłuższe tytuły zawijają się w środkowej części zamiast tworzyć osobny blok pod przyciskiem powrotu.
- Grupy kafelków w menu „Przyjęcia i wydania” oraz „Generator i kody stałe” są wyśrodkowane w poziomie i pionie. Na mniejszych ekranach oraz w orientacji poziomej pozostaje możliwość przewijania.
- W „O aplikacji” przycisk aktualizacji ma fioletowy gradient, a przycisk zgłoszeń zielony. Wzmocniono ich cień, dolną krawędź 3D i zachowano animację wciśnięcia.
- Nowe formularze uwzględniają miejsce zajmowane przez klawiaturę i systemową belkę nawigacji bez podwójnego doliczania tych samych marginesów.

## Zgodność danych

- System zgłoszeń nie zmienia stanów magazynowych, historii operacji ani schematu bazy magazynu. Nie zastosowano migracji usuwających dane.
- Zgłoszenia na serwerze i klucz administratora nie są częścią kopii zapasowych magazynu.
- Starsze oczekujące zgłoszenia pozostają obsługiwane; jeśli nie zawierały autora, panel wyraźnie wskazuje brak tej informacji.
- Zachowano dotychczasowy podpis aplikacji oraz konfigurację Gradle i JDK.

## Instalacja

- Aplikację należy zainstalować jako aktualizację, bez odinstalowywania poprzedniej wersji i bez czyszczenia danych.
- Tester nie potrzebuje konta pocztowego ani klucza administratora do wysłania zgłoszenia.
- Aktywacja administratora jest jednorazowa na danym telefonie i pozostaje zachowana przy zwykłej aktualizacji aplikacji.
- Wysyłanie i odbieranie zgłoszeń wymaga internetu. Wymuszone zatrzymanie aplikacji w Androidzie wstrzymuje zadania w tle do jej ponownego uruchomienia.

## Weryfikacja

- Budowa wariantu release i kontrola 70 testów jednostkowych zakończyły się poprawnie. Zweryfikowano dotychczasowy podpis APK.
- Część serwerowa przeszła 42 kontrole obejmujące autoryzację, zapis, załączniki, ponowienia, stan przeczytania, usuwanie i zwalnianie miejsca.
- Test na fizycznym telefonie potwierdził wysłanie zgłoszenia z trzema zrzutami i odczyt zgłoszenia w panelu administratora.
- Powiadomienia w tle oraz ostatnie poprawki wyglądu pozostają do sprawdzenia na urządzeniu.

## Instalacja

Pobierz app-release.apk z załączników tego wydania. Zainstaluj jako aktualizację, bez odinstalowywania aplikacji.

## Dane techniczne

Wersja: 1.3.0
versionCode: 14
Pakiet: pl.magazynserwisanta
SHA-256 APK: 4F723A176568F2062732B98DF9392131D6D143CC114A555D8DEDBEF0BF750190
Certyfikat SHA-256: A11C0E278C952009D22C3A02A65EC7692C97231B7FE6721ABC7989D815F2C213
