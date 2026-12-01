## Najważniejsze zmiany w wersji 1.2.0

Wersja 1.2.0 dodaje bazę stałych kodów dostępu do sterowników, powiązanych z firmą, urządzeniem i numerem seryjnym. Rekordy można wprowadzać ręcznie albo importować z plików XLSX, XLS, ODS i TXT. Rozszerzono również kopie zapasowe o nową bazę. Poniżej opisano zmiany względem wersji 1.1.0.

## Stałe kody sterowników

- Kafelek pulpitu „Generator i kody stałe” otwiera wybór dwóch funkcji: „Generator kodów sterowników 7050” oraz „Stałe kody sterowników”. Dotychczasowy algorytm generatora pozostaje bez zmian.
- Nad czterema edytowalnymi polami generatora umieszczono opis „Wpisz kod ze sterownika”.
- Nowa baza przechowuje każdą firmę jako jeden wspólny wpis, a urządzenia przypisuje do niej identyfikatorem. Nazwa firmy nie jest powielana w rekordach urządzeń. Różnice wielkości liter i zbędnych spacji nie tworzą kolejnej firmy.
- Pod firmą znajdują się jej urządzenia z nazwą, numerem seryjnym oraz listą kodów dostępu. Firma i urządzenia wyświetlane są bez przerw; odstęp oddziela kolejne firmy.
- Przycisk „+ Urządzenie” dodaje urządzenie do wskazanej firmy. Dodawanie i import korzystają z istniejącej firmy, jeżeli jej nazwa jest już w bazie.
- Dodano wyszukiwanie po firmie, urządzeniu i numerze seryjnym.
- Jedna maszyna może mieć kilka kodów. Numery seryjne i kody są przechowywane jako tekst, z zachowaniem zer początkowych, liter i znaków specjalnych.

## Ręczne dodawanie i edycja

- Można dodawać urządzenia, edytować ich dane i kody oraz usuwać urządzenia po potwierdzeniu.
- „Zmień nazwę firmy” poprawia wspólną nazwę dla wszystkich jej urządzeń jednocześnie, bez zmieniania historii wydań. Zapis nazwy zajętej przez inną firmę jest blokowany.
- Pole firmy w formularzu urządzenia określa jego przypisanie. Zmiana wspólnej nazwy firmy odbywa się przez osobny przycisk na liście.
- Każdy kod znajduje się w osobnym edytowalnym polu. Można go zmienić, usunąć albo dodać kolejny przyciskiem „+ Dodaj kod”.
- Zapis wymaga firmy, urządzenia, numeru seryjnego i przynajmniej jednego niepustego kodu. Powtórzone identyczne kody nie są zapisywane wielokrotnie; wielkość liter w kodach jest rozróżniana.
- Podpowiedzi firmy pojawiają się po wpisaniu pierwszego znaku i korzystają z bazy stałych kodów oraz historii wydań magazynowych.
- Podpowiedzi urządzeń są ograniczone do wskazanej firmy, a numerów seryjnych do firmy i urządzenia. Można także wpisywać nowe dane ręcznie.
- Formularz wydania oraz edycja wydania korzystają z podpowiedzi firm, urządzeń i numerów seryjnych również z bazy stałych kodów. Części i ilości są nadal wczytywane wyłącznie z historii wydań.
- Poprawiono obsługę klawiatury w formularzu stałych kodów: miejsce na klawiaturę jest uwzględniane tylko raz, całą zawartość wraz z przyciskami można przewijać, a lista podpowiedzi ma ograniczoną wysokość.
- Edycja i usuwanie sprawdzają, czy rekord nie został zmieniony od chwili jego otwarcia, aby uniknąć przypadkowego zastąpienia nowszych danych.

## Import XLSX, XLS, ODS i TXT

- W bazie stałych kodów dostępny jest jeden przycisk „Importuj plik”, obsługujący wszystkie cztery formaty.
- Wymagane kolumny to: „Firma”, „Urządzenie”, „Nr seryjny” i „Kod”. Pierwszy wiersz zawiera nagłówki.
- W XLSX, XLS i ODS kilka kodów można umieścić w osobnych liniach jednej komórki „Kod” albo w kolejnych wierszach arkusza. W wierszach kontynuacji pola firmy, urządzenia i numeru seryjnego mogą pozostać puste. Można też powtarzać pełne dane maszyny.
- Rekordy tej samej maszyny są scalane według firmy, urządzenia i numeru seryjnego. Import dopisuje nowe kody bez duplikatów i nie usuwa kodów istniejących wcześniej.
- Przed zatwierdzeniem plik jest porównywany z bazą. Podgląd pokazuje liczby nowych firm, nowych urządzeń, urządzeń z nowymi kodami, nowych kodów oraz urządzeń bez zmian. Przy urządzeniach wyróżniono nowe kody i kody już istniejące.
- Przy ponownym wczytaniu identycznych danych pojawia się „Brak zmian — wszystkie dane już istnieją”, a przycisk „Importuj” jest nieaktywny. Import nie zmienia także dat rekordów, do których niczego nie dopisano.
- Końcowy komunikat zawiera rzeczywiste liczby dodanych danych. Porównanie jest ponawiane wewnątrz transakcji zapisu, aby uwzględnić aktualną zawartość bazy. Import nie usuwa kodów istniejących w bazie, których brakuje w pliku.
- Wybranie pliku ani anulowanie podglądu nie zmienia bazy.
- Błędy w danych blokują zapis całego importu. Zatwierdzony import jest wykonywany w jednej transakcji.

## Przygotowanie plików

- **XLSX / XLS / ODS:** zalecane jest ustawienie wszystkich czterech kolumn jako Tekst przed wpisaniem danych, szczególnie numeru seryjnego i kodu. Import uwzględnia również obsługiwane formaty liczbowe nadające zera początkowe, np. „000000”. Nie odzyska jednak cyfr ani zer usuniętych przez arkusz przed importem.
- **TXT:** wymagane jest kodowanie UTF-8. Pola oddziela się tabulatorami, a każdy rekord musi znajdować się w osobnym wierszu. Zwykłe spacje mogą występować wewnątrz wartości pól. Wiersz kontynuacji zawiera trzy puste pola maszyny, czyli trzy tabulatory przed kodem.
- Umieszczenie dwóch pełnych rekordów w jednym wierszu TXT, czyli ośmiu pól zamiast czterech, jest zgłaszane jako błąd. Importer nie dzieli takiego wiersza automatycznie.
- Krótka instrukcja jest dostępna w aplikacji pod przyciskiem „Jak przygotować plik?”. Otwiera się w osobnym, powiększonym oknie z widocznym paskiem przewijania i wskazówką o dalszym tekście. Przycisk „Zamknij opis” pozostaje poza przewijaną treścią. Poprawiono jego położenie, aby nie nachodził na dolną belkę przycisków nawigacyjnych Androida. Okno uwzględnia marginesy głównego okna aplikacji, również po schowaniu klawiatury i zmianie orientacji.

## Wygląd i nawigacja

- Nowe ekrany korzystają ze wspólnego stylu aplikacji: niebieskiego tła z falami, pól formularzy i przycisków 3D z animacją wciśnięcia.
- Menu „Generator i kody stałe” ma fioletowy kafelek generatora z dotychczasową ikoną klawiatury oraz ciemnozielony kafelek stałych kodów z ikoną sterownika i złotego klucza. Tło kafelka stałych kodów zmieniono z pomarańczowego na ciemnozielone, aby złoty klucz był wyraźnie widoczny. Nazwy znajdują się bezpośrednio na kafelkach, bez osobnego ciemnego tła.
- Kafelki obu menu korzystają ze wspólnych wymiarów: na telefonie zajmują 60% dostępnej szerokości, mają wysokość równą szerokości podzielonej przez 1,5 (minimum 132 dp) i odstęp 14 dp. Na tablecie są ułożone obok siebie z ograniczeniem szerokości do 330 dp.
- Zachowano wspólny nagłówek z domkiem i napisem „Wróć”. Z edytora wraca się do listy kodów, z listy lub generatora do menu „Generator i kody stałe”, a z tego menu do pulpitu głównego.
- Pola tekstowe i treść rekordów zawijają się zgodnie z dostępną szerokością ekranu.

## Wybór jednostki przy ręcznym dodawaniu części

- Nową część dodaje się z jednostką wybraną z rozwijanej listy. Pole jednostki nie pozwala wpisywać dowolnego tekstu i nie otwiera klawiatury.
- Lista obejmuje: szt., kpl., opak., para, zestaw, m, cm, mm, m², m³, kg, g, l i ml. Ten sam wybór obowiązuje dla nowych części w formularzu przyjęcia.
- Nowe ręczne wpisy są zapisywane ze standardową nazwą jednostki. Gdy wybierana istniejąca część ma zapis spoza listy (również alias „sztuki” zamiast „szt.”), pojawia się monit wyboru poprawnej jednostki.
- Wybór poprawia na razie szkic. Kartoteka jest korygowana dopiero przy zapisie całego przyjęcia lub wydania, w jednej transakcji z operacją. Anulowanie formularza nie zmienia kartoteki. Sama zmiana oznaczenia nie przelicza ilości.
- Poprawne jednostki ze stałej listy nie są zmieniane automatycznie; różne wybory dla tej samej części w kilku pozycjach są blokowane.

## Import przesunięć MM — jednostki i numeracja

- Import rozpoznaje równoważne zapisy jednostek, np. „szt.”, „sztuka”, „sztuki” i „sztuk”, a także pełne nazwy kilogramów, metrów, litrów, kompletów i opakowań. Te same reguły obowiązują w podglądzie, walidacji powtarzanych pozycji MM i zapisie.
- Numeracja „Lp” nie musi zaczynać się od 1 ani być ciągła lub unikalna. Importer liczy odczytane pozycje i zachowuje ich kolejność.
- Ilości nie są przeliczane. „kg” i „g”, „m” i „cm” oraz „opakowanie” i „sztuka” pozostają różnymi jednostkami. Nieznane skróty nie są dopasowywane przez zgadywanie.
- Gdy istniejąca część ma pustą jednostkę lub oznaczenie spoza stałej listy, podgląd MM wymaga wyboru poprawnej jednostki. Dokument może podpowiedzieć wybór, ale użytkownik musi go zatwierdzić. Korekta kartoteki i przyjęcie ilości następują razem przy zapisie; anulowanie niczego nie zmienia. Jednostki różniące się skalą nadal blokują import.
- Zapisy ilości „1.0”, „1,0”, „1.000” i „1,00” oznaczają 1. Tysiąc można zapisać jako „1000” lub „1 000”. Mieszane separatory, np. „1.000,00”, są odrzucane, aby nie zgadywać wartości.

## Jednostki w historii i imporcie magazynu

- Nowe pozycje historii zachowują jednostkę z chwili operacji. Późniejsza zmiana kartoteki nie zmienia jej w zapisanej historii.
- Starsze wpisy bez zapisanej jednostki pokazują aktualną jednostkę części z oznaczeniem „(z kartoteki)”. Gdy nie ma jej również w kartotece, wyświetlane jest „brak jednostki”, bez automatycznego podstawiania „szt.”.
- Ilość i jednostka są widoczne również w szczegółach edycji historii oraz w zapisywanym i udostępnianym PDF. Przy edycji tej samej części zachowywana jest zapamiętana jednostka; nowa część otrzymuje jednostkę swojej kartoteki.
- Pusta jednostka w importowanym arkuszu magazynu nie kasuje jednostki istniejącej części. Nowa część bez jednostki jest odrzucana z komunikatem wymagającym uzupełnienia danych.
- Usunięto pozorne wyświetlanie „szt.” dla pustej jednostki kartoteki. Brak danych jest jawnie sygnalizowany.

## Zgodność danych i kopie zapasowe

- Dodano migrację Room 7 → 8 wprowadzającą bazę kodów oraz 8 → 9 rozdzielającą wspólne firmy i przypisane urządzenia. Dotychczasowe urządzenia, ich identyfikatory, numery seryjne i kody są zachowywane. Historia wydań nie jest scalana ani przepisywana.
- Dodano migrację Room 9 → 10: nową kolumnę jednostki w historii. Stare wpisy pozostają bez historycznej jednostki — migracja nie przypisuje im dzisiejszych oznaczeń.
- Przed migracją wykonywana i weryfikowana jest kopia starej bazy. Kopia schematu 8 obejmuje również stałe kody. Nie zastosowano migracji usuwającej dane.
- Format kopii podniesiono do v5, aby zachować jednostki zapisane w historii. Podczas odtwarzania wspólne firmy są tworzone automatycznie. Po usunięciu lub przeniesieniu ostatniego urządzenia pusty wpis firmy jest usuwany z bazy kodów.
- Dodawanie, edycja, usuwanie i import stałych kodów nie zmieniają stanów magazynowych ani historii wydań.
- Kopie v5 obejmują magazyn, historię z jednostkami oraz bazę stałych kodów. Suma kontrolna obejmuje również jednostki historii. Odczyt starszych kopii v1–v4 pozostaje obsługiwany; brakująca historyczna jednostka nie jest wymyślana.
- Przywrócenie kopii v4 odtwarza również bazę kodów. Przywracanie starszych kopii v1–v3 zachowuje aktualne stałe kody, ponieważ nie ma ich w tych plikach. Podgląd informuje o tym przed zatwierdzeniem.
- Zachowano dotychczasowy podpis aplikacji oraz wersje Gradle i JDK. Utrzymano optymalizację rozmiaru APK release.

## Weryfikacja

- Budowa APK release 1.2.0 (versionCode 12) zakończyła się poprawnie. Wszystkie 55 testów przeszły. Zweryfikowano testy logiki obejmujące import kodów, deduplikację, podpowiedzi, migracje SQLite, kopie zapasowe i reguły jednostek.
- Nowe testy sprawdzają zachowanie historycznej jednostki po zmianie kartoteki, oznaczanie starszych wpisów, brak domyślnej jednostki przy niepełnych danych, migrację 9 → 10 oraz zgodność kopii v5 ze starszym v4.
- Sprawdzono wymaganie zatwierdzenia jednostki przed importem MM oraz ochronę jednostki kartoteki przed wymazaniem przez pustą komórkę arkusza.
- Wcześniejsze poprawki użytkownik sprawdził na urządzeniach. Ostatnie rozszerzenia dotyczące jednostek i historii wymagają jeszcze testów fizycznych.

## Instalacja

Pobierz app-release.apk z załączników tego wydania. Zainstaluj jako aktualizację, bez odinstalowywania aplikacji.

## Dane techniczne

Wersja: 1.2.0
versionCode: 12
Pakiet: pl.magazynserwisanta
SHA-256 APK: E0DAB32329B5CD6E97D63F4974F9E713469631DB5C9F5DE34A02F0DEED9D1C15
Certyfikat SHA-256: A11C0E278C952009D22C3A02A65EC7692C97231B7FE6721ABC7989D815F2C213
