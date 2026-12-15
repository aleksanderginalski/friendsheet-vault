---
title: "ISSUE-005 — Ekran „Stan danych”"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-005 — Ekran „Stan danych"

## Scope
Ekran, na którym autor sam sprawdza, czy ma wszystko: liczby rekordów, wersja bazy, odcisk danych, data ostatniej kopii.
Z niego też wczytuje kopię pierwszej wersji: przycisk, wybór pliku i komunikat importu (decyzja autora D1 w [[ISSUE-004-import]], 2026-12-15).

## Acceptance Criteria
- [x] Pokazuje liczby: spotkania, notatki, osoby, pary, aktywności, tematy, grupy, zdjęcia.
- [x] Odcisk danych jest ten sam przy dwóch odczytach i zmienia się po zmianie jednej notatki.
- [x] Po imporcie widać obok siebie „w pliku" i „w aplikacji".
- [x] Data ostatniej udanej kopii, a gdy jest starsza niż 7 dni — wyraźna uwaga.

## Out of Scope
- Docelowy wygląd → ISSUE-008. Robienie kopii → [[ISSUE-006-backup]].

## Technical Notes
- Wzór: ekran „Stan danych" i odcisk z Grobinga.
- **Z [[ISSUE-004-import]] (2026-12-15):**
  - **ten ekran dostaje przycisk „wczytaj kopię”** — decyzja autora D1 = (a): wybór pliku bez wtyczki, wzór `documents.dart` Grobinga
    (kanał do systemowego wyboru dokumentu), i komunikat importu. Przechodzi przez `ui`;
  - silnik jest gotowy: `importCopyFile(db, file)` zwraca `ImportReport` z liczbami „w pliku” i „w bazie” (`controlCountLabels`) albo
    z listą problemów bez wartości z danych. Odcisk: `readDataState` (`lib/data/data_state.dart`), definicja Grobinga bez zmian;
  - `main.dart` otwiera bazę przy starcie, ale nie przekazuje jej jeszcze aplikacji — to zrobi ten ekran;
  - **czas importu prawdziwej kopii nie był mierzony** — zmierzyć przy pierwszym imporcie z aplikacji, zanim autor zobaczy ekran.

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Dotyka danych (import z ekranu)**, więc obowiązuje bramka „Dotyka danych” z `DEFINITION_OF_DONE.md`.
> Specyfikacja ekranu: [[stan-danych]] (`05_DESIGN/stan-danych.md`, `ui`, 2026-12-15) z decyzjami projektowymi D2–D10 i makietą.
> Wzór z Grobinga (`{grobing}/grobing-code`): ekran `lib/app/data_state_screen.dart`, wybór pliku `lib/backup/documents.dart`
> i `android/…/BackupDocuments.kt` (system Android, bez wtyczki), rejestracja w `MainActivity.kt`. Silnik i odcisk są gotowe
> z [[ISSUE-004-import]]: `importCopyFile`, `ImportReport`, `controlCountLabels`, `readDataState`.

### What we take from Grobing, and what differs
- **Bez zmian:** układ ekranu (wiersze etykieta–liczba, odcisk 16 znaków krojem o stałej szerokości, znane tabele po polsku, nieznane pod nazwą
  techniczną) · okno „Otwórz” systemu Android (`ACTION_OPEN_DOCUMENT`, typ `*/*`, bo Dysk różnie opisuje pliki) · kopiowanie dokumentu do pliku
  z limitem rozmiaru liczonym w trakcie czytania i usuwaniem niepełnego pliku · błędy kanału z kodem i typem wyjątku, nigdy ze ścieżką ani treścią.
- **Inaczej:** z kanału bierzemy tylko `openDocument`, `documentInfo` i `readFile`. Aplikacja dostaje jednorazowy odczyt jednego pliku i niczego
  nie trzyma na stałe; zapis, trwały dostęp i wolne miejsce przyjdą z kopią ([[ISSUE-006-backup]]). Nie ma sekcji kopii z przyciskami ani
  przycisków „wymyślone dane” (D10 w [[stan-danych]]), za to dochodzi wczytanie kopii pierwszej wersji z wynikiem.

### Decisions for stop #1
**✅ Autor przyjął plan 2026-12-15 („przyjmuję plan”): D1 = (A), D2 = (a) z zabezpieczeniami niżej — jedno przejście prawdziwej kopii
z 2026-12-14 przez ekran na emulatorze — oraz decyzje projektowe D2–D10 z [[stan-danych]] bez poprawek.**

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Jak się wchodzi na ekran** (⚠️ OPEN z [[stan-danych]], warianty na makiecie) | (A) ekran startowy zostaje, w pasku dochodzi menu ⋮ → „Stan danych”: 2 dotknięcia, a menu przetrwa ISSUE-009 · (B) aplikacja otwiera się na „Stanie danych”, a ISSUE-009 przenosi go potem do menu | **(A).** Rzadki ekran nie powinien być pierwszym, co widać. Menu w górnym pasku to miejsce Material 3 na działania drugorzędne, więc nic nie pójdzie do kosza |
| D2 | **Prawdziwa kopia przez ekran — raz, na emulatorze.** Warunek bramki „Dotyka danych” mówi: przejście na prawdziwej kopii. Silnik przeszedł je w ISSUE-004 na komputerze; nowa jest droga w aplikacji (okno systemu → plik → import na Androidzie) i czas | (a) **raz przez ekran na emulatorze:** kopia z 2026-12-14 trafia do folderu Pobrane emulatora, `qa` wczytuje ją przyciskiem, odczytuje z ekranu same liczby, odcisk i czas (tekst ekranu, **bez zrzutów**), potem plik i dane aplikacji są usuwane. Dowód: na Androidzie ten sam odcisk co na komputerze w ISSUE-004 · (b) **wymyślona kopia w rozmiarze prawdziwej** na emulatorze (czas i cała droga) + prawdziwa tylko na komputerze, w pamięci, jak w ISSUE-004. Droga w aplikacji na prawdziwych danych czeka do ISSUE-022 (telefon) · (c) tylko wymyślone kopie; bramkę zamyka wynik ISSUE-004 | **(a), z zabezpieczeniami niżej.** Jedyny sposób, żeby przed telefonem zobaczyć, że aplikacja na Androidzie robi z Twoich danych dokładnie to samo co komputer. Koszt: prawdziwe dane przez kilka minut leżą na emulatorze na tym komputerze (obok `personal_data_dir`). Pomiar czasu i tak robimy też na wymyślonej kopii w rozmiarze prawdziwej, więc (b) różni się tylko brakiem tego dowodu |

**Przy D2 = (a) — zabezpieczenia, każde przed wgraniem pliku:**
- emulator ma **0 kont Google** (`dumpsys account`, wypisana sama liczba), a kopia systemu Android (`bmgr`) jest wyłączona. Inaczej Android
  mógłby wysłać dane aplikacji na konto, bo jej wyłączenie w manifeście przychodzi dopiero z [[ISSUE-006-backup]]. Konto jest albo kopia
  systemu włączona → **STOP**, pytanie do autora;
- żadnego zrzutu ekranu przy prawdziwych danych. Wynik jest odczytany z tekstu ekranu (`uiautomator dump`) skryptem, który wypisuje tylko liczby,
  odcisk i czas. Ekran nie pokazuje imion ani notatek, a komunikaty importu nie zawierają wartości;
- po przejściu: plik usunięty z Pobranych, dane aplikacji wyczyszczone (`pm clear`), plik tymczasowy importu sprawdzony jako usunięty
  (wypisana liczba plików). Logcat procesu jest skanowany listą blokady w katalogu tymczasowym sesji: wypisana sama liczba trafień, potem
  log usunięty;
- **czego to nie zabezpiecza:** usunięte pliki mogą zostać w obrazie dysku emulatora na tym komputerze, jak każdy skasowany plik. Twoje „tak”
  przy D2 = (a) obejmuje to jedno przejście.

**Przed czym się chronimy?** Przed tym, żeby prawdziwe dane wyszły z tego komputera: do repo, do zrzutów, do logów w sesji i do kopii
Androida na koncie Google. Zadanie nie robi kopii ani nie zmienia tego, co aplikacja wysyła — nadal nie ma uprawnienia do internetu.

**Decyzje projektowe z [[stan-danych]] (sprzeciw = poprawka na stopie):** D2 zwinięte „Wszystkie tabele” · D3 brak kopii daje tę samą uwagę co
kopia starsza niż 7 × 24 h · D4 bez okna „czy na pewno?” · D5 w wyniku nazwa i rozmiar pliku oraz czas · D6 wynik do wyjścia z ekranu,
bez zapisu · D7 „wstecz” zablokowane w trakcie wczytywania · D8 bez „Odśwież” · D9 przycisk także w wydaniu ze sklepu, do przejścia ·
D10 bez przycisku „wymyślone dane”; wymyślona kopia idzie tą samą drogą co prawdziwa.

### Technical choices (not for decision)
- **Plik trafia do pamięci podręcznej aplikacji**, tylko na czas importu: `readFile` z oknem systemu → `importCopyFile` → usunięcie w `finally`.
  Ten sam plik tymczasowy jest usuwany też na początku każdego importu, gdyby poprzedni przerwało zabicie aplikacji. Leży w prywatnym folderze
  aplikacji, obok bazy. **Limit 50 MB** (prawdziwa kopia ma 1,3 MB), bo import czyta cały plik do pamięci; przekroczenie → komunikat.
- **Bez wtyczek i bez nowych uprawnień.** Okno „Otwórz” nie wymaga uprawnień do plików. `aapt` na wydaniu jak w ISSUE-002 i ISSUE-004.
- **Wątek:** SQL już działa w osobnym wątku (`NativeDatabase.createInBackground`). Odczyt JSON-u i sprawdzenia działają w wątku ekranu.
  Krok 0 mierzy, czy to wystarczy.
- **Data ostatniej kopii:** `lastBackupAt` jest `null` do [[ISSUE-006-backup]], który poda prawdziwe źródło. Reguła uwagi to osobna czysta
  funkcja `backupWarning(DateTime? lastSuccess, DateTime now)`: brak kopii albo więcej niż 7 × 24 h → uwaga z liczbą pełnych dni. Testy
  podstawiają daty.
- **Aplikacja dostaje bazę z `main.dart`:** `FriendsheetApp(database, location, documents)`. Testy podają bazę w pamięci i udawane okno wyboru.
  `app_start_test` zmieni się w rękach `qa`.

### Steps (dev)
0. **Najpierw falsyfikator czasu.** `tool/write_fake_copy.dart <plik> [--full]` zapisuje wymyśloną kopię: małą (`fakeCopy()`
   z `test/support/fake_copy.dart`) albo pełną, w rozmiarach z [[RECON]]. Pełna ma 1029 spotkań (17 bez uczestników), 286 notatek w 64
   spotkaniach, 157 osób (47 z urodzinami, 43 z ksywką, 57 ksywek, 18 par), 67 aktywności (13 głównych), 141 tematów (18 w archiwum),
   10 grup ze 117 przypisaniami, 3907 uczestnictw i 2383 aktywności przy spotkaniach. Plik ma ok. 1,3 MB, a nazwy pochodzą wyłącznie z rdzeni
   „Wymyśl-”, „Testow-”, „Zmyśl-”, „Przykład-”. Jednorazowa sonda w `integration_test/` (usunięta po pomiarze) importuje pełną kopię na
   emulatorze i mierzy czas oraz najdłuższą przerwę między klatkami. **Ponad 10 s albo przerwa ponad 1 s** → odczyt i sprawdzenie pliku idą
   do osobnego wątku (`Isolate.run`), zanim powstanie ekran. Wynik trafia do *Dev report*.
1. `android/app/src/main/kotlin/com/friendsheet/journal/CopyDocuments.kt`: kanał `com.friendsheet.journal/documents` z `BackupDocuments.kt`
   Grobinga, okrojony do `openDocument`, `documentInfo` (nazwa, rozmiar) i `readFile(uri, path, maxBytes)`. `MainActivity.kt` go rejestruje
   i przekazuje mu `onActivityResult`.
2. `lib/import/copy_documents.dart`: interfejs `CopyDocuments` (`openDocument`, `documentInfo`, `readFile`) i `PlatformCopyDocuments` nad kanałem.
   Kod bez Fluttera poza `services.dart`, jak w Grobingu.
3. `lib/import/import_from_document.dart`: `importFromDocument(db, documents, tempDir, {clock})` → wynik: **anulowane** (okno zamknięte) ·
   **błąd odczytu** (kod kanału → polski komunikat: brak dostępu, plik zniknął, za duży, nie da się odczytać) · **raport** (`ImportReport`,
   nazwa i rozmiar pliku, czas od wybrania pliku do końca importu). Plik tymczasowy usuwany na początku i w `finally`. Kod nie zależy od
   widżetów, więc testy podstawiają okno.
4. `lib/app/data_state_screen.dart` według [[stan-danych]], element po elemencie: osiem liczb (wiersze tabel `meetings`, `notes`, `persons`,
   `pairs`, `activities`, `topics`, `friend_groups`, `media` z `readDataState`) · wersja bazy · odcisk ze zdaniem · zwinięte „Wszystkie
   tabele” (15 tabel po polsku + „Pliki zdjęć”, nieznane na końcu) · „Kopia zapasowa” z `backupWarning` · „Kopia z pierwszej wersji”: zdanie,
   przycisk, wskaźnik, wynik z tabelą 17 liczb w kolejności `controlCountLabels` i znakiem ≠ przy różnicy. W trakcie importu `PopScope`
   blokuje „wstecz”. Po imporcie ekran czyta stan od nowa i przewija się do wyniku. Błąd odczytu bazy → komunikat i nieaktywny przycisk.
   Tylko kolory z `Theme.of(context).colorScheme`, bez własnych.
5. `lib/app/start_screen.dart` (przy D1 = A): obecny ekran z nazwą i menu ⋮ z pozycją „Stan danych”. Przy D1 = B ten krok odpada, a ekranem
   startowym jest „Stan danych” bez strzałki.
6. `lib/app/friendsheet_app.dart` i `lib/main.dart`: otwarta baza, `DataLocation` i `PlatformCopyDocuments` idą do aplikacji. Motyw bez zmian
   (domyślny jasny i ciemny według telefonu).
7. README: sekcja *Import z pierwszej wersji* — wczytanie z ekranu „Stan danych” (skąd plik, co widać, że plik się nie zmienia), sekcja
   *Stan danych* i linia *Stan*.

Testy pisze `qa`. Wymyślone kopie: `test/support/fake_copy.dart` i pełna z kroku 0.

### AC → evidence

| Warunek | Dowód |
|---|---|
| 1 Osiem liczb | test widżetu: baza po imporcie wymyślonej kopii → osiem etykiet w kolejności z warunku, każda z liczbą wierszy swojej tabeli (liczoną w teście osobno, SQL-em) · pusta baza → osiem zer · emulator: zrzut po wczytaniu wymyślonej kopii |
| 2 Odcisk ten sam przy dwóch odczytach, zmienia się po zmianie jednej notatki | test widżetu: dwa wejścia na ekran → ten sam tekst odcisku; jedna litera jednej notatki zmieniona SQL-em → po ponownym wejściu inny · `data_state_test` (z ISSUE-004): jedna litera zmienia odcisk · przy D2 = (a): odcisk prawdziwej kopii na Androidzie = `a27902c2d1f15ef1` z ISSUE-004 |
| 3 Po imporcie „w pliku” obok „w aplikacji” | test widżetu z udawanym oknem: wybór pliku → wynik z 17 wierszami i dwiema kolumnami równymi `ImportReport` · odmowa (nieznane pole, strażnik) → wniosek „Nie wczytano”, problemy z liczbą wystąpień, tabela tylko przy odczytanym pliku, ≠ przy różnicy, liczby wyżej bez zmian · zamknięte okno → ekran bez zmian · emulator: cała droga przez okno systemu z wymyśloną kopią w Pobranych |
| 4 Data kopii i uwaga po 7 dniach | test `backupWarning`: brak kopii → uwaga; równo 7 × 24 h → bez uwagi; minutę później → uwaga „ostatnia kopia ma 7 dni” (pełne dni); zmiana czasu letniego w środku okresu nie przesuwa progu · test widżetu: uwaga z ikoną i słowem „Uwaga:”, nie samym kolorem |
| Zakres: przycisk, wybór, komunikat | test `importFromDocument`: anulowanie, każdy kod błędu kanału → polski komunikat bez ścieżki, plik tymczasowy usunięty po sukcesie, po odmowie, po błędzie i po wyjątku w środku importu · plik pozostały po „zabitym” imporcie usuwany na starcie następnego · „wstecz” zablokowane w trakcie (udawane, powolne okno) |
| (bramka danych) | przerwanie: wyjątek w środku importu z ekranu → odcisk poprzednich danych bez zmian (silnik z ISSUE-004, tu sprawdzony przez nową drogę) · plik kopii nietknięty: SHA-256 w Pobranych przed i po (emulator) · przy D2 = (a) przejście na prawdziwej kopii (niżej) · `aapt`: bez `INTERNET` i bez nowych uprawnień |

### When the task touches data
- **Przerwanie w połowie:**
  - w oknie wyboru: nic się nie dzieje;
  - przy kopiowaniu pliku do pamięci podręcznej: baza nietknięta, a niepełny plik jest usuwany (przy błędzie od razu, przy zabiciu aplikacji
    na początku następnego importu);
  - w imporcie: jedna transakcja z ISSUE-004, więc dane zostają takie, jakie były;
  - po zatwierdzeniu, zanim ekran pokaże wynik: dane są kompletne i porównane, przepada tylko widok wyniku, a liczby u góry pokażą nowy stan.

  Pliku kopii aplikacja nie zmienia: ma tylko odczyt, a sprawdza to SHA-256 przed i po.
- **Migracja i migawka:** schemat bez zmian (v1). Migawki przed importem nie ma z tego samego powodu co w ISSUE-004: do przejścia wszystko w bazie
  da się odtworzyć z pliku, a strażnik odmawia, gdy jest inaczej.
- **Prawdziwa kopia:** D2. Przy (a) przejście opisane wyżej, z liczbami i odciskiem porównanymi z ISSUE-004. Przy (b) `import_check`
  na komputerze, jak w ISSUE-004, i dopisek do wiersza ISSUE-022.
- **„Przed czym się chronimy?”** — wyżej, przy D2.

### Verification steps
**Agent (emulator `Medium_Phone_API_36.1`, 411×914 dp):**
1. `dart format` → `flutter analyze` → `flutter test`.
2. Build release i `aapt dump permissions`: bez `INTERNET` i bez nowych uprawnień.
3. Wymyślona kopia mała, pełna i zepsuta (nieznane pole) w Pobranych, wgrana przez `adb push`. Na buildzie debug, przez ⋮ → „Stan danych” →
   „Wczytaj kopię” → okno systemu:
   - wynik 17 z 17;
   - czas pełnej kopii z ekranu;
   - odmowa przy zepsutej;
   - zamknięte okno → bez zmian;
   - plik tymczasowy usunięty;
   - SHA-256 plików w Pobranych przed i po.
4. Zrzuty, jasny i ciemny: pusty, po wczytaniu, odmowa, rozwinięte „Wszystkie tabele”, menu ⋮, tekst 200 %.
5. Przy D2 = (a): przejście na prawdziwej kopii z zabezpieczeniami wyżej. Do *Verification* trafiają same liczby, odcisk i czas.
6. Przegląd ekranu przez `ui` (subagent) według [[stan-danych]]; usterki wracają do `dev`.
7. Logcat bez awarii.

**Autor: odczucie (3), na emulatorze z wymyśloną kopią:**
1. **Przepływ:** ⋮ → „Stan danych” → „Wczytaj kopię” → plik w Pobranych → wynik. Czy wiesz, co się stało i co zrobić dalej?
2. **Tempo:** czy czekanie przy kopii w rozmiarze prawdziwej jest znośne?
3. **Wygląd:** czy uwaga o kopii rzuca się w oczy, a liczby czyta się bez wysiłku, w jasnym i ciemnym?

### Closing (docs)
- **Kod:** `android/app/src/main/kotlin/com/friendsheet/journal/CopyDocuments.kt` · `MainActivity.kt` · `lib/import/copy_documents.dart` ·
  `lib/import/import_from_document.dart` · `lib/app/data_state_screen.dart` · `lib/app/start_screen.dart` (D1 = A) ·
  `lib/app/friendsheet_app.dart` · `lib/main.dart` · `tool/write_fake_copy.dart` · `README.md` · testy `qa`. Do tego pliki z *Dev report*.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md` · `05_DESIGN/stan-danych.md` (nowy folder) · `DOC_MAP.md`: wiersz `05_DESIGN/`
  z powodem (pierwsza specyfikacja ekranu, ten plik) i poprawiona linia *Powstaną*.
- **Dopiski:**
  - [[ISSUE-006-backup]] → *Technical Notes*: ekran ma już sekcję „Kopia zapasowa” i regułę `backupWarning`. ISSUE-006 podaje datę ostatniej
    udanej kopii i dokłada nieudaną kopię (warunek 5) przez `ui`;
  - wiersz ISSUE-022: czas importu prawdziwej kopii na telefonie, widoczny na ekranie;
  - wiersz ISSUE-023: po przejściu przycisk „Wczytaj kopię” znika (D9).
- **Propozycja dla `friendsheet-agents`:** w `doc-growth.md` sygnałem dla `05_DESIGN/` jest pierwsza specyfikacja ekranu; stało się to przy
  ISSUE-005, nie przy ISSUE-008.

### What this plan does not give
- **Kopii zapasowej:** sekcja pokazuje „jeszcze nie było” i uwagę aż do [[ISSUE-006-backup]].
- **Czasu importu na telefonie:** emulator działa na procesorze komputera. Telefon pokaże swój czas na tym samym ekranie w ISSUE-022.
- **Zapamiętanego wyniku ostatniego importu** (D6).
- **Docelowego wyglądu** → ISSUE-008. **Odtworzenia z kopii** → [[ISSUE-007-restore]].
- **Decyzji, co ponowny import robi z wpisami zrobionymi w nowej aplikacji** → ISSUE-009. Do tego czasu jest tylko odmowa strażnika.

## Dev report
> `dev`, 2026-12-15, auto-flow. Flutter 3.41.1 przed i po; globalny SDK nietknięty. `dart format` czysto · `flutter analyze lib tool
> integration_test` *No issues found* · dotychczasowe testy **123 ze 127**. Pozostałe 4 to `test/app_start_test.dart`, który się nie kompiluje,
> bo `FriendsheetApp` dostaje teraz bazę, zgodnie z planem (*Technical choices*). Ten test przepisuje `qa`.

### Step 0 — falsifier of time
`tool/write_fake_copy.dart --full` daje kopię z liczbami z [[RECON]] co do jednej. `import_check` na komputerze: wszystko zgodne,
0 różnic, trzy równe odciski. Plik ma 1 297 197 B, a prawdziwy 1 299 937 B; porównane były tylko rozmiary, bez otwierania. Jednorazowa sonda
w `integration_test/` (usunięta) mierzyła na emulatorze, build debug, trzy przebiegi:

| Przebieg | Import | Najdłuższe zatrzymanie wątku ekranu | Odczyt stanu dla ekranu | Zatrzymanie |
|---|---|---|---|---|
| 1 (zimny) | 2756 ms | 833 ms | 581 ms | 50 ms |
| 2 | 1564 ms | 203 ms | 552 ms | 41 ms |
| 3 | 1224 ms | 97 ms | 483 ms | 32 ms |

**Progi (10 s, 1 s) nie przekroczone** → import zostaje w wątku ekranu, bez `Isolate.run`. Build debug jest wolniejszy od wydania, więc to
górna granica dla emulatora. Na telefonie czas pokaże ekran (ISSUE-022).

### What was built

| Plik | Co |
|---|---|
| `android/…/journal/CopyDocuments.kt` (nowy) | kanał `com.friendsheet.journal/documents`: `openDocument` (okno „Otwórz”, dowolny typ), `documentInfo` (nazwa, rozmiar), `readFile` (kopiowanie z limitem liczonym w trakcie, usunięcie niepełnego pliku). Błędy: kod i typ wyjątku |
| `android/…/journal/MainActivity.kt` | rejestruje kanał i przekazuje mu `onActivityResult` |
| `lib/import/copy_documents.dart` (nowy) | `CopyDocuments`, `DocumentInfo`, `PlatformCopyDocuments` |
| `lib/import/import_from_document.dart` (nowy) | `importFromDocument` → `ImportCancelled` · `ImportReadFailed` (polski komunikat z kodu) · `ImportFailed` (sam typ błędu) · `ImportDone` (raport, nazwa, rozmiar, czas). Plik `import-kopii.json` w pamięci podręcznej, usuwany na początku i w `finally`. `copyMaxBytes` = 50 MB. `onPicked` sygnalizuje ekranowi początek pracy |
| `lib/app/data_state_screen.dart` (nowy) | ekran według [[stan-danych]]; `backupWarning`, `dataStateMainCounts`, `dataStateTableLabels` publiczne dla testów |
| `lib/app/start_screen.dart` (nowy) | ekran z nazwą i menu ⋮ („Więcej”) z pozycją „Stan danych” (D1 = A) |
| `lib/app/friendsheet_app.dart` · `lib/main.dart` | aplikacja dostaje bazę, `DataLocation`, okno wyboru i katalog tymczasowy; `openAppDatabase(location)` |
| `tool/write_fake_copy.dart` (nowy) | kopia mała, `--full` (`fullSizeFakeCopy`, `fullSizeFakeCopyCounts`) i `--broken` (nieznane pole); JSON z wcięciem jednej spacji |
| `README.md` | linia *Stan* · *Baza danych* → ekran „Stan danych” · *Import* → wczytanie w aplikacji i wymyślona kopia na emulator |

Bez nowych pakietów i uprawnień. Kanał korzysta tylko z systemowego `ACTION_OPEN_DOCUMENT` i `ContentResolver`.

### Deviations from the plan and the spec
- **Bez parametru `clock` w `importFromDocument`.** Czas mierzy `Stopwatch` od wybrania pliku. Test sprawdza tylko, że czas jest.
- **Wynik znika w chwili wybrania nowego pliku**, a nie dopiero po imporcie. Na emulatorze stary wynik wisiał pod „Wczytuję kopię…”
  i opisywał dane, które właśnie się zmieniały. Zamknięte okno nadal zostawia wynik bez zmian. Propozycja dla `ui`: dopisać do
  [[stan-danych]] → *States*.
- **Tabela wyniku ma drugi układ na duży tekst.** Przy 200 % kolumny liczb (ich szerokość wyznaczają nagłówki) zostawiały etykietom ok. 1/3
  szerokości i słowa łamały się w środku („aktywnoś/ci”). Teraz ekran mierzy najdłuższe słowo etykiety i szerokość kolumn przy bieżącym
  powiększeniu tekstu. Gdy słowo się nie mieści, każdy wiersz pokazuje etykietę, a pod nią „w pliku X · w aplikacji Y”. Przy 100 % jest
  tabela. Propozycja dla `ui`: dopisać do [[stan-danych]] → *States / skrajny*.
- **Odcisk przy 200 % łamie się na dwie linie** (13 + 3 znaki, wszystkie widoczne). Specyfikacja mówi „liczby nie łamią się”, a odcisk
  liczbą nie jest. Zostawione do oceny przez przegląd `ui`.
- **Ikony przy nagłówkach wyniku i uwagi mają stały rozmiar** i nie rosną z tekstem, tak jak domyślnie w Material.
- **Poprawki po `qa`** (dwa powroty, oba mechaniczne):
  - `tool/write_fake_copy.dart`: ksywka „Testek N” → „Testowiec N”. „Testek” nie pasuje do żadnego z rdzeni z `personal-data.md`;
  - `lib/app/data_state_screen.dart`: „Wczytuję kopię…” w `Expanded`. Przy dużym tekście albo na wąskim telefonie wiersz wychodził poza
    ekran (test przy 200 %: przepełnienie o 84 px).

### Walked on the emulator (`Medium_Phone_API_36.1`, build debug, wymyślone dane)
Zrzuty są w katalogu tymczasowym sesji (`zrzuty/01…25`), poza repo.
- **Wejście:** ⋮ ma 48 dp i granice samego przycisku. Pozycja „Stan danych” ma 48 dp wysokości, a menu otwiera się na ⋮, jak domyślnie
  we Flutterze.
- **Pusty:** osiem zer, wersja 1, odcisk pustej bazy, uwaga „kopii jeszcze nie było” z ikoną i słowem „Uwaga:”. Przycisk ma 48 dp, granice
  `[42,2127][1038,2253]` i stoi nad paskiem gestów.
- **Okno systemu → Pobrane → mała kopia:** wynik 17 z 17, `kopia-wymyslona.json · 16 kB · trwało 2,3 s`. Ekran sam przewinął się do wyniku,
  a liczby u góry są takie jak w kopii.
- **Pełna kopia:** 17 z 17, 1029 spotkań…, trwało 3,3 s (drugi raz 2,8 s) **razem z kopiowaniem pliku**. Odcisk na emulatorze
  `842266aa2a33dc79` = odcisk tej samej kopii z `import_check` na komputerze (`842266aa2a33dc79…`).
- **W trakcie:** „Wczytuję kopię…” zamiast przycisku, strzałka wstecz wygaszona. **Systemowe „wstecz” w trakcie nie zamyka ekranu**,
  a wynik pojawia się po zakończeniu.
- **Zepsuta kopia:** „Nie wczytano — dane w aplikacji bez zmian”, `• spotkanie: nieznane pole data.testowePole`, zdanie o braku liczb.
  Liczby i odcisk wyżej bez zmian.
- **Zamknięte okno** → ekran i wynik bez zmian, bez komunikatu.
- **Restart aplikacji** → te same liczby i ten sam odcisk.
- **Tryb ciemny:** te same role kolorów z motywu ciemnego (wynik, uwaga, przycisk). **„Wszystkie tabele”** rozwinięte: 15 tabel po polsku
  i „Pliki zdjęć”.
- **Tekst 200 %:** etykiety łamią się, liczby nie. Tabela wyniku przechodzi na układ wierszami (wyżej). Przycisk mieści napis.
- **Plik kopii nietknięty:** SHA-256 trzech plików w Pobranych = SHA-256 plików na komputerze. **Pamięć podręczna aplikacji pusta** po każdym
  imporcie (`run-as … ls cache`).
- **Logcat:** bufor awarii pusty, z procesu aplikacji tylko systemowe `ashmem`.
- **Nie sprawdzone na urządzeniu:** błąd odczytu bazy i `ImportFailed` (nie da się ich wywołać bez zmiany kodu; testy widżetu) · plik
  pozostały po zabitej aplikacji (test `importFromDocument`) · uwaga po 7 dniach (do ISSUE-006 nie ma daty kopii; test `backupWarning`).

### Notes for qa
- **Instalacja:** na emulatorze był build release z ISSUE-004, więc `flutter test integration_test/` zgłosiło inny podpis i przeinstalowało
  aplikację. Przed buildem release i `aapt` trzeba odinstalować debug.
- **`uiautomator dump` na ekranach Fluttera bywa pusty** (sam `FrameLayout`, bez drzewa dostępności). W oknie systemu działa zawsze.
  Na ekranach aplikacji przydają się współrzędne ze zrzutów; przycisk „Wczytaj kopię” po wyniku jest w (540, 612). **Przy prawdziwej
  kopii (D2 = a) wynik trzeba odczytać z tekstu ekranu, bez zrzutów.** Pewniej będzie ponawiać `dump` aż do skutku albo włączyć drzewo
  dostępności w inny sposób, i sprawdzić to najpierw na wymyślonej kopii.
- **Folder Pobrane emulatora** ma też zaszyfrowane pliki kopii Grobinga (`grobing-*.age`) z jego testów; nie ruszane.
- **Etykiety dostępności Fluttera są po angielsku** („Back”, „Dismiss menu”, „Collapsed”), bo aplikacja nie ma polskiej lokalizacji Material
  (`flutter_localizations`). Poza zakresem; do decyzji przy ISSUE-008.
- **Do testów:** `test/app_start_test.dart` (nowy podpis `FriendsheetApp`, menu ⋮) · `importFromDocument` z udawanym `CopyDocuments` (kody
  błędów, plik tymczasowy, wyjątek w imporcie → `ImportFailed`, `onPicked`) · ekran z bazą w pamięci (osiem liczb, odcisk przy dwóch
  wejściach i po zmianie notatki, wynik i odmowa, ≠, `PopScope` z powolnym oknem, błąd odczytu bazy → nieaktywny przycisk, tekst 200 % →
  układ wierszami) · `backupWarning` (granice 7 × 24 h, zmiana czasu) · `write_fake_copy` (liczby `--full` = `fullSizeFakeCopyCounts`,
  wyjście bez rdzeni spoza „Wymyśl-”, „Testow-”, „Zmyśl-”, „Przykład-”).

## Verification
> `qa`, 2026-12-15, auto-flow. Flutter 3.41.1. `dart format` 0 zmian · `flutter analyze` *No issues found* · `flutter test --timeout 120s`
> **171 ze 171** (127 dotychczasowych, z czego 4 w przepisanym `app_start_test`, i 44 nowe). Mutanty: **10 z 10 zabitych**. Trzy powroty do
> `dev`: rdzeń „Testek”, przepełnienie „Wczytuję kopię…” przy 200 %, usterki U1–U5 z przeglądu `ui`.

### AC → evidence

| Warunek | Dowód | |
|---|---|---|
| 1 Osiem liczb | `data_state_screen_test` → *AC-1*: pusta baza = osiem zer w kolejności z warunku (położenie na ekranie); po imporcie każda liczba = `COUNT(*)` swojej tabeli, liczony w teście osobno · „Wszystkie tabele”: 15 tabel i pliki zdjęć = `readDataState` · emulator: qa-03 (pusta), qa-07 (1029 / 286 / 157 / 18 / 67 / 141 / 10 / 0 po pełnej wymyślonej kopii), qa-08 | ✅ |
| 2 Odcisk ten sam przy dwóch odczytach, inny po zmianie jednej notatki | `data_state_screen_test` → *AC-2*: dwa otwarcia ekranu dają ten sam odcisk (16 znaków = `readDataState`); jedna litera jednej notatki zmieniona SQL-em daje inny odcisk · emulator: ten sam odcisk po restarcie aplikacji; odcisk pełnej wymyślonej kopii na Androidzie (`842266aa2a33dc79`) = odcisk tej kopii z `import_check` na komputerze · **prawdziwa kopia przez ekran: `a27902c2d1f15ef1` = ISSUE-004** (Data gate) | ✅ |
| 3 Po imporcie „w pliku” obok „w aplikacji” | `data_state_screen_test` → *AC-3*: tabela 17 liczb w kolejności `controlCountLabels`, obie kolumny = kopia; „17 z 17”; plik i czas; ekran przewija się do wyniku · odmowa (nieznane pole): problem bez tabeli, odcisk bez zmian · odmowa strażnika: „— 2 razy”, nagłówek „(bez zmian)”, ≠ i pogrubienie, kolor panelu · plik nieczytelny: powód · błąd w środku zapisu: typ błędu bez treści, odcisk bez zmian · zamknięte okno: wynik zostaje · emulator przez systemowe okno: qa-05, qa-06, qa-09, qa-16…19 | ✅ |
| 4 Data kopii i uwaga po 7 dniach | `backupWarning`: brak → uwaga; równo 7 × 24 h → bez; +1 min → „7 dni”; 12 dni; zmiana czasu 2026-03-29 nie przesuwa progu · widżet: kontener `errorContainer`, ikona, „Uwaga:” (jasny i ciemny); kopia sprzed 3 dni: data i „3 dni temu” bez uwagi; sprzed 12 dni: uwaga · emulator: qa-03, qa-11 | ✅ |
| Zakres: przycisk, okno, komunikat | `import_from_document_test`: sukces (nazwa, rozmiar, czas, `maxBytes` = 50 MB, plik tymczasowy usunięty) · zamknięte okno · pozostałość po zabitym imporcie usuwana na starcie · 5 kodów błędu → polski komunikat bez ścieżki · okno już otwarte · brak nazwy od dostawcy · odmowa · przerwanie w zapisie → `ImportFailed`, dane bez zmian · ekran: „wstecz” zablokowane w trakcie, stary wynik znika po wybraniu pliku, drugie dotknięcie nic nie robi (U4), nieczytelna baza → przycisk nieaktywny · `app_start_test`: ⋮ → „Stan danych” | ✅ |
| Dotyk, opisy, kontrast | `meetsGuideline` (cel dotyku Androida, opisy celów, kontrast tekstu) na ekranie startowym, otwartym menu, pustym ekranie i z wynikiem, w trybie jasnym i ciemnym · każdy aktywny węzeł-przycisk ma akcję dotknięcia · emulator: ⋮, pozycja menu i przycisk mają 48 dp, a „Wszystkie tabele” ok. 57 dp | ✅ |

**Mutanty** (kod zmieniony na chwilę, przywrócony z kopii, zgodność SHA-256 sprawdzona): bez `PopScope` · stary wynik w trakcie · bez usunięcia
pliku tymczasowego · próg 7 dni włącznie · zawsze tabela · bez uwagi przy braku kopii · przycisk aktywny przy nieczytelnej bazie · bez blokady
drugiego dotknięcia (U4) · odcisk zawsze obok etykiety (U1) · tabela bez koloru panelu (U3). Wszystkie wywracają co najmniej jeden test.

### Data gate
- **Przerwanie w połowie, na urządzeniu.** Wydanie na emulatorze, wymyślone dane. Najpierw mała kopia (`e6993474870fa747`), potem import pełnej,
  zabity `force-stop` po 150, 300, 450, 600, 625, 650, 675, 700, 850, 1000 i 1300 ms od wyboru pliku. Po każdym restarcie odcisk był
  **poprzedni (7 razy, do 675 ms) albo pełnej kopii (4 razy, od 700 ms)**, nigdy inny. Liczby zgadzały się z odciskiem. Cały import trwa ok.
  0,8 s, więc zabicia tuż przed 700 ms trafiają w transakcję.
- **Przerwanie błędem w środku zapisu** (wyzwalacz SQL): `ImportFailed`, odcisk poprzednich danych bez zmian (test).
- **Źródło nietknięte:** SHA-256 trzech wymyślonych plików w Pobranych = SHA-256 na komputerze, po wszystkich importach.
- **Zmiana schematu:** nie dotyczy (v1). **Kopia i odtworzenie:** nie dotyczy (ISSUE-006, ISSUE-007).
- **Prawdziwa kopia przez ekran (D2 = a).** Przed wgraniem pliku emulator `Medium_Phone_API_36.1` miał **1 konto Google** (typ `com.google`;
  kopia systemu Android wyłączona). Plan mówił wtedy: STOP, więc plik nie trafił na ten emulator. **Autor, 2026-12-15: „tak, nowy czysty
  emulator bez konta”** — przejście na osobnym, jednorazowym emulatorze, usuwanym w całości po przejściu. Wynik:

  | | Wynik |
  |---|---|
  | Emulator | nowy `Friendsheet_Przejscie` (ten sam obraz, `-wipe-data`, bez migawek): **0 kont**, kopia systemu Android **wyłączona** — oba warunki spełnione bez zmian w ustawieniach |
  | Aplikacja | wydanie (to samo, co przeszło `aapt` i przegląd `ui`) |
  | Plik | kopia z 2026-12-14 wgrana do Pobranych; SHA-256 na emulatorze = na komputerze = ISSUE-004 (`0a2263a5…`) |
  | Wczytanie | ⋮ → „Stan danych” → „Wczytaj kopię” → systemowe okno → plik. Ekran: **„Kopia wczytana — 17 z 17 liczb zgodnych”**, 1,2 MB, **3,5 s** |
  | 17 liczb „w pliku │ w aplikacji” | 1029 │ 1029 · 17 │ 17 · 64 │ 64 · 286 │ 286 · 3907 │ 3907 · 2383 │ 2383 · 157 │ 157 · 47 │ 47 · 43 │ 43 · 57 │ 57 · 18 │ 18 · 67 │ 67 · 13 │ 13 · 10 │ 10 · 117 │ 117 · 141 │ 141 · 18 │ 18 — **wszystkie = [[RECON]] i ISSUE-004** |
  | Odcisk na Androidzie po restarcie | **`a27902c2d1f15ef1` = odcisk z `import_check` na komputerze (ISSUE-004)** |
  | Osiem liczb na ekranie | 1029 · 286 · 157 · 18 · 67 · 141 · 10 · 0 |
  | Plik kopii po | SHA-256 bez zmian na emulatorze i na komputerze |
  | Log | bufor awarii bez aplikacji. Lista blokady (1141 rdzeni) na wierszach procesów aplikacji: 2 trafienia z 87 — oba to ten sam ostrzegawczy komunikat systemu, którego identyczny tekst jest w logu z samymi wymyślonymi danymi (fałszywe trafienie, sprawdzone bez czytania treści). Cały log systemu: 399 trafień na 95 tys. wierszy, wobec 350 w logu emulatora, który nigdy nie widział prawdziwej kopii (zwykłe słowa). Zrzut logu usunięty |
  | Sprzątanie | plik usunięty z Pobranych · dane aplikacji wyczyszczone · emulator wyłączony i **usunięty w całości** (`avdmanager delete avd`; folder i plik konfiguracji nie istnieją) |

  Odczyt wyłącznie z tekstu ekranu (`uiautomator`, przy włączonej usłudze dostępności „Accessibility Menu”, która na świeżym emulatorze raz
  padła i zasłoniła ekran swoim oknem — zamknięte). **Żadnego zrzutu ekranu z prawdziwymi danymi.** Czas 3,5 s zmierzony na zimnym, świeżo
  uruchomionym emulatorze; wymyślona kopia tej samej wielkości: 0,8 s na rozgrzanym. Telefon pokaże swój czas w ISSUE-022.

### Privacy
- **Wydanie:** `aapt dump permissions` bez `INTERNET` i bez nowych uprawnień (jedyny wpis to `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`
  z AndroidX, jak w ISSUE-002 i ISSUE-004). Podpis zweryfikowany (`apksigner`, kod 0), nie kluczem debug.
- **Logcat po wszystkich przejściach:** 0 wystąpień „Wymyśl”, „Zmyśl”, „Testow”, „Przykład”, „testowePole”, „Zażółć”. Z procesu aplikacji
  tylko systemowe `ashmem` i informacja silnika o sposobie rysowania. Bufor awarii pusty.
- **Testy i generator:** każda nazwa, ksywka, grupa, aktywność i temat pełnej kopii zaczyna się od dozwolonego rdzenia (test).
- **Zrzuty** (katalog tymczasowy sesji, poza repo): wyłącznie wymyślone dane.

### Screen review (`ui`, subagent)
Pięć usterek, wszystkie poprawione i sprawdzone testem albo zrzutem:
- **U1:** odcisk przy 200 % stoi pod etykietą;
- **U2:** pary „w pliku X” i „w aplikacji ≠ Y” się nie rozdzielają (qa-17, qa-19);
- **U3:** tabela ma kolor panelu (qa-16);
- **U4:** drugie dotknięcie nic nie robi;
- **U5:** jedno zdanie zamiast dwóch.

Dopiski A–E i U4 trafiły do [[stan-danych]]. Obserwacja na później (ISSUE-008): rozwinięta lista tabel powtarza etykiety ośmiu liczb.

### Author: feel (stop #2)
Autor, 2026-12-15: **„pomiń”** — trzy kroki (przepływ, tempo, wygląd) na emulatorze z wymyśloną kopią nie zostały ocenione. Zapisane,
zamknięcia nie blokuje. Ocena wróci przy pierwszym użyciu ekranu na telefonie (ISSUE-022).

### Not checked live
- odczucie autora na ekranie: „pomiń” (wyżej);
- czas importu na telefonie autora: emulator to procesor komputera (wydanie: 0,8 s dla kopii w rozmiarze prawdziwej, debug 2,8–3,3 s) → ISSUE-022;
- błąd odczytu bazy na urządzeniu: tylko test (baza nowsza niż aplikacja);
- pozostałość pliku tymczasowego po zabiciu na wydaniu: na wydaniu nie da się zajrzeć do pamięci podręcznej (`run-as`); sprawdzone testem
  i na debugu (pusta po każdym imporcie);
- polskie etykiety dostępności Material („Back”, „Dismiss menu”) → do decyzji przy ISSUE-008.

### Package for docs
- **`friendsheet-code`:**
  - zmienione: `README.md` · `android/app/src/main/kotlin/com/friendsheet/journal/MainActivity.kt` · `lib/app/friendsheet_app.dart` ·
    `lib/main.dart` · `test/app_start_test.dart`;
  - nowe: `android/app/src/main/kotlin/com/friendsheet/journal/CopyDocuments.kt` · `lib/app/data_state_screen.dart` ·
    `lib/app/start_screen.dart` · `lib/import/copy_documents.dart` · `lib/import/import_from_document.dart` · `tool/write_fake_copy.dart` ·
    `test/app/data_state_screen_test.dart` · `test/import/import_from_document_test.dart` · `test/support/fake_documents.dart` ·
    `test/tool/write_fake_copy_test.dart`.
  - Jednorazowe sondy w `integration_test/` usunięte; `integration_test/` bez zmian.
- **`friendsheet-vault`:** ten plik · `backlog/BACKLOG.md` · `05_DESIGN/stan-danych.md` (nowy folder) · do zamknięcia przez `docs`:
  `00_START_HERE/CURRENT_STATE.md`, `00_START_HERE/DOC_MAP.md` i dopiski z *Closing* planu.
- **`friendsheet-agents`:** bez zmian (propozycja do `doc-growth.md` z *Closing* planu, jeśli `docs` ją przyjmie).

## Closure
`docs`, 2026-12-15. Bramka „Dotyka danych” spełniona: prawdziwa kopia z 2026-12-14 wczytana przyciskiem na jednorazowym emulatorze —
17 liczb = [[RECON]] i ISSUE-004, odcisk `a27902c2d1f15ef1` = ISSUE-004, plik kopii nietknięty, emulator usunięty (*Verification* →
*Data gate*). Odczucie autora: „pomiń”. Commity w `friendsheet-code`, `friendsheet-vault` i `friendsheet-agents`, po jednym, opis
„ISSUE-005: …”; hashe w dzienniku sesji.
- `05_DESIGN/` — nowy folder z wierszem w [[DOC_MAP]] (pierwsza specyfikacja ekranu); w `doc-growth.md` sygnał poprawiony z ISSUE-008
  na pierwszą specyfikację ekranu.
- [[ISSUE-006-backup]] → *Technical Notes*: ekran ma już sekcję „Kopia zapasowa” i regułę `backupWarning`.
- `BACKLOG.md`: wiersz ISSUE-008 (polskie etykiety dostępności, powtórzone etykiety w „Wszystkie tabele”), ISSUE-022 (czas i odczucie
  na telefonie), ISSUE-023 (przycisk znika po przejściu).
