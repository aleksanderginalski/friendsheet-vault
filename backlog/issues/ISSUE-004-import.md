---
title: "ISSUE-004 — Import z kopii Firebase"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-004 — Import z kopii Firebase

> Najważniejsze zadanie w całym planie. Żadne spotkanie ani żadna notatka nie może zginąć — to pierwszy warunek autora.

## Scope
Aplikacja wczytuje plik pełnej kopii konta i buduje z niego bazę. Import można powtarzać od zera dowolną liczbę razy, aż do ISSUE-023.

## Acceptance Criteria
- [x] Na prawdziwej kopii z 2026-12-14 liczby po imporcie są równe liczbom z [[RECON]]: spotkania, notatki, osoby, pary, aktywności, tematy
      (także archiwalne), grupy i przypisania.
- [x] **Porównanie pole po polu** kopii z bazą: zero różnic poza polami pominiętymi w [[ISSUE-003-data-model]].
- [x] 17 spotkań bez uczestników wchodzi i jest widocznych.
- [x] Niezgodność zatrzymuje import i zostawia poprzednią bazę nietkniętą; komunikat mówi, czego brakuje.
- [x] Nieznane pole w pliku jest zgłaszane, nie pomijane po cichu.
- [x] Drugi import tego samego pliku daje ten sam odcisk danych.
- [x] Polskie znaki, emoji i puste nazwiska bez zmian (test na wymyślonych danych).

## Out of Scope
- Zdjęcia → ISSUE-018. Ostatni import i przejście → ISSUE-023.
- Przycisk „wczytaj kopię”, wybór pliku i komunikat na ekranie → [[ISSUE-005-data-state-screen]] (D1 = a, autor 2026-12-15).

## Technical Notes
- Testy w repo używają **wymyślonej** kopii o tym samym kształcie. Sprawdzenie na prawdziwej uruchamia się lokalnie, a do repo trafia sam
  wynik: zgodne albo nie, bez nazw.
- Skrypty, które zrobiły i porównały kopię 2026-12-14, leżą w folderze kopii, w podfolderze `narzedzia`. Tym samym skryptem powstanie
  świeża kopia w ISSUE-023. Plik źródłowy jest tylko czytany, nigdy zmieniany.
- Po imporcie działa na danych każda funkcja dodana później, więc błąd tutaj wychodzi najdrożej.
- **Z [[ISSUE-003-data-model]] (2026-12-15):**
  - mapa pól, zasady odczytu (brak pola = `null` = pusta lista) i lista pominiętych są w [[data-model]] → *Map*;
  - **dzień spotkania liczy się według polskiego kalendarza (CET/CEST), nigdy według strefy urządzenia.** Emulator chodzi w UTC, a 83
    spotkania różnią się dniem w UTC i w Polsce ([[ADR-002-meeting-day-and-instants]]);
  - `id` nadawane w kolejności `createdAt`, potem `legacy_id` ([[ADR-001-record-identity]]);
  - pary z wzajemnych `partnerId` ([[ADR-003-pair-as-one-record]]);
  - **sprawdzić przed zapisem reguły, których nie pilnuje SQL:** waga z ciągu, nazwa do 50 znaków, dwa poziomy drzewa, osoba w jednej parze;
  - pierwsze otwarcie bazy przez aplikację na Androidzie jest tutaj;
  - na kształt prawdziwej kopii: `dart run tool/copy_shape.dart <plik>` (same nazwy pól i liczby).

## Dependencies
| Dependency | Type | Status |
|---|---|---|
| [[ISSUE-003-data-model]] | technical | done 2026-12-15 |
| Kopia danych w drugim miejscu (autor) | non-code | zrobione 2026-12-14 |

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Dotyka danych (import)**, więc obowiązuje bramka „Dotyka danych” z `DEFINITION_OF_DONE.md`.
> **Bez `ui`, jeśli D1 = (a):** zadanie nie zmienia ekranu. Model i mapa: [[data-model]]. Decyzje: [[ADR-001-record-identity]] ·
> [[ADR-002-meeting-day-and-instants]] · [[ADR-003-pair-as-one-record]]. Wzór z Grobinga (`{grobing}/grobing-code`): odcisk danych
> `lib/data/data_state.dart`, położenie danych `DataLocation` (`lib/data/database.dart`), narzędzie na komputer `tool/fingerprint.dart`.
> Grobing nie miał importu ze starej aplikacji, więc samego silnika nie ma skąd wziąć. Reguły starej aplikacji: `Meeting.isValid()`
> (`{old_app}/lib/data/models/meeting.dart`): nazwa po obcięciu spacji niepusta, `name.length <= 50`, waga z ciągu.

### What the real copy showed
Sprawdzone na etapie planu dwoma skryptami, które wypisują tylko liczby i zamaskowane wzorce: `copy_shape` i jednorazową sondą w katalogu
tymczasowym sesji. Wszystkie wyniki zgadzają się z [[RECON]] i [[data-model]]. Nowe dla importu:
- **Reguły przechodzą na prawdziwej kopii:** wagi tylko z ciągu (1029 z 1029) · nazwa spotkania niepusta i najwyżej 50 znaków (1029 z 1029) ·
  drzewo aktywności ma dwa poziomy, 13 głównych · pary wzajemne, z tą samą datą, żadna osoba w dwóch parach · urodziny poprawne (47) ·
  zero odwołań donikąd i zero powtórzeń na listach. Import nie zatrzyma się więc na prawdziwych danych z powodu reguł.
- **Dzień według polskiego kalendarza** (reguła UE liczona w kodzie, bez strefy urządzenia) zgadza się z czasem tego komputera
  (Europa Środkowa) w **1029 z 1029** spotkań. Od dnia w UTC różni się w **83** — tak jak w ADR-002. Falsyfikator ADR-002 przeszedł już tutaj.
- **101 nazw spotkań ma spację na początku albo końcu.** Import przenosi je bez zmian. Porównanie pole po polu wymaga dokładnej równości,
  a obcinanie spacji to osobna decyzja na później.
- **`createdAt` nie ma remisów** w żadnej kolekcji, więc kolejność `id` wynika z samej daty. Remis po `legacy_id` sprawdzą tylko testy.
- **Nagłówek `counts`** ma 7 kluczy, które są wzorcami kolekcji (`users/*/meetings/*` itd.). Wartości zgadzają się z liczbą dokumentów
  w pliku. Import używa ich jako sprawdzenia, czy plik jest kompletny.
- **`__timestamp__` przy chwili ma tylko milisekundy** i różni się od `seconds` + `nanoseconds` w 2296 z 3519 chwil. Import go nie czyta.
  Wszystkie `nanoseconds` są wielokrotnością 1000, więc mikrosekundy niczego nie gubią.
- Plik ma 1,3 MB i mieści się w pamięci w całości.

### Decisions for stop #1
**✅ Autor przyjął plan 2026-12-15 („przyjmuję plan”): D1 = (a), obie zasady ochrony danych i uruchomienie `import_check` przez `qa`
na kopii z 2026-12-14 (same liczby).**

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Skąd się uruchamia import.** Na telefonie plik kopii trzeba wskazać w aplikacji, a dziś aplikacja ma tylko pusty ekran z nazwą | (a) **teraz bez przycisku:** to zadanie buduje sam import i sprawdza go na komputerze (prawdziwa kopia) i na emulatorze (wymyślona). Przycisk „wczytaj kopię” z wyborem pliku i komunikatem dochodzi do ekranu „Stan danych” ([[ISSUE-005-data-state-screen]]), który i tak ma pokazać „w pliku” obok „w aplikacji” · (b) tymczasowy, zwykły przycisk teraz, do wymiany w ISSUE-005. Wymaga `ui`, natywnego wyboru pliku i stopu #2, a potem idzie do kosza · (c) osobny ekran importu projektowany przez `ui` teraz. Dubluje ISSUE-005 | **(a).** Do ISSUE-022 telefon i tak nie dostanie tej aplikacji, a pierwszy przycisk powstanie od razu z projektem. Po tym zadaniu ekran wygląda jak dziś. Dowodem są liczby w *Verification* |

**Zasady przyjęte bez pytania, bo chronią dane (sprzeciw = poprawka na stopie):**
- **Nieznane pole, kolekcja albo dokument w pliku zatrzymuje import** przed jakimkolwiek zapisem. Komunikat podaje ścieżkę pola i liczbę
  wystąpień. Tak brzmi warunek 5 w najbezpieczniejszym czytaniu: dane, których mapa nie zna, nie mogą zniknąć po cichu.
- **Import odmawia, gdy w bazie są wpisy zrobione w nowej aplikacji** (rekord bez `legacy_id` albo jakiekolwiek zdjęcie). Dziś takich wpisów
  nie da się zrobić. Gdy pojawią się w ISSUE-009, decyzja, co z nimi przy ponownym imporcie, należy do tamtego zadania. Do tego czasu import
  nie skasuje niczego, czego nie da się odtworzyć z pliku.

### Technical choices (not for decision)
- **Cały import to jedna transakcja SQLite w żywej bazie:** usunięcie poprzedniej zawartości → zapis → porównanie z plikiem → zatwierdzenie.
  Inne opcje: (2) nowa baza w osobnym pliku i podmiana jak `restore_swap` Grobinga. Ta będzie potrzebna, gdy obok bazy dojdą zdjęcia
  ([[ISSUE-007-restore]]), a dziś to nadmiar. (3) Usunięcie i zapis w osobnych krokach gubi dane przy przerwaniu, więc odpada.
  Zatwierdzenie transakcji jest jedynym punktem, w którym dane się zmieniają (https://www.sqlite.org/atomiccommit.html).
- **Każde `id` nadawane jawnie** (1, 2, 3… w kolejności z ADR-001), nigdy przez `AUTOINCREMENT`. `sqlite_sequence` pamięta najwyższy numer
  po usunięciu wierszy, więc drugi import dostałby inne `id` i inny odcisk. Kolejność dla tabel bez daty: notatki według spotkania
  i miejsca, pary według `person_a_id`.
- **Porównanie pole po polu jest napisane niezależnie od zapisu.** Czyta bazę przez SQL z łączeniem po `legacy_id`, a nie przez mapy
  identyfikatorów importu, więc błąd w zapisie nie powtórzy się w sprawdzeniu. Ten sam kod sprawdza w aplikacji (różnica = wycofanie)
  i w narzędziu na komputerze.
- **Kod importu i danych nie importuje Fluttera,** więc ten sam kod działa w aplikacji i w `dart run tool/…` na komputerze (wzór Grobinga).

### Steps (dev)
0. **Najpierw falsyfikator ADR-001.** Wymyślona kopia (krok 6), import dwa razy do tej samej bazy i raz do świeżej: trzy odciski muszą być
   równe. Nie są → **STOP**, powrót do `planning`.
1. `pubspec.yaml`: `crypto: ^3.0.7` (odcisk), `path_provider: ^2.1.6` (folder danych aplikacji); dev: `integration_test` (z SDK). Wersje jak
   w Grobingu, z komentarzem, po co każda.
2. `lib/data/data_location.dart`: `DataLocation.inDirectory` z Grobinga (`friendsheet.db`, `media/`) i `FriendsheetDatabase.atFile`.
   `lib/data/data_state.dart`: `readDataState` z Grobinga **bez zmian w definicji odcisku**. Zdjęć jeszcze nie ma, a ich część w odcisku
   liczy się już teraz, więc ISSUE-017 nie zmieni definicji. `main.dart` otwiera bazę przy starcie i przekazuje ją aplikacji. To jest
   pierwsze otwarcie bazy na Androidzie.
3. `lib/import/polish_day.dart`: `polishCalendarDay(DateTime utc)` → `RRRR-MM-DD`. CET albo CEST według reguły UE: od ostatniej niedzieli
   marca, 01:00 UTC, do ostatniej niedzieli października, 01:00 UTC. Chwila sprzed 1996 → problem „inna reguła czasu letniego”.
4. `lib/import/firebase_copy.dart`: odczyt pliku do rekordów i **wszystkie sprawdzenia przed zapisem**. Każde zwraca problem z polskim
   komunikatem, bez wartości: rodzaj rekordu, ścieżka pola, liczba wystąpień.
   - lista znanych pól = [[data-model]] → *Map* razem z *Pominięte*. Pole, kolekcja, podkolekcja albo `legacyRootDocuments` spoza niej → problem;
   - kompletność: liczba dokumentów każdej kolekcji = `counts`, a nieznany klucz `counts` → problem;
   - chwila z `seconds` + `nanoseconds`, nigdy z `__timestamp__`. `nanoseconds` niebędące wielokrotnością 1000 → problem, bo nie zgubimy części
     chwili po cichu;
   - brak pola, `null` i pusta lista znaczą to samo. Brak `lastName` → `NULL`, a pusty tekst zostaje pustym tekstem. **Teksty bez obcinania
     spacji;**
   - reguły z [[data-model]] → *Rules that are not tables*, mierzone jak w starej aplikacji: nazwa spotkania po obcięciu spacji niepusta,
     `length` ≤ 50 · waga z ciągu · rodzic aktywności bez rodzica · pary wzajemne z tą samą datą i osoba w najwyżej jednej parze · urodziny
     `MM-DD` jako prawdziwy dzień (29 lutego dozwolony) · odwołania istnieją · brak powtórzeń na listach. Spotkanie bez uczestników **nie jest**
     problemem (warunek 3).
5. `lib/import/importer.dart`: `importCopy(db, copy)` → `ImportReport`: liczby „w pliku” i „w bazie” dla ISSUE-005 albo lista problemów.
   - Problemy z kroku 4 → nic się nie zapisuje.
   - Strażnik: rekord bez `legacy_id` albo wiersz w `media` → odmowa, nic się nie zapisuje.
   - W jednej transakcji: usuń zawartość (najpierw dzieci, potem rodziców) → zapisz według *Map*, z jawnymi `id`, aktywności najpierw główne
     → `compareWithCopy` → różnica = wyjątek = wycofanie.
   - Dzień spotkania z kroku 3. Para to jeden wiersz z wzajemnych `partnerId`. Temat dostaje jedną osobę z `path`.
   - `importCopyFile(db, File)` czyta plik tylko do odczytu.
6. `lib/import/compare.dart`: `compareWithCopy(db, copy)` → lista różnic: rodzaj rekordu, pole, liczba, bez wartości. Każdy rekord po
   `legacy_id`, każde pole z *Map*, listy razem z kolejnością, notatka i ksywka po rodzicu i miejscu. Poza porównaniem są tylko pola
   z *Pominięte*. Dzień porównuje się z dniem polskiego kalendarza (wyjątek ADR-002).
7. `tool/import_check.dart <plik>`: narzędzie na komputer, uruchamiane lokalnie przez `qa` na prawdziwej kopii. **Baza tylko w pamięci, więc
   żaden plik z danymi nie powstaje.** Wypisuje wyłącznie liczby:
   - wynik sprawdzeń z kroku 4;
   - liczby jak w [[RECON]]: spotkania (pierwszy i ostatni dzień), notatki i spotkania z notatką, osoby, z urodzinami, z ksywką, pary,
     aktywności (główne i podrzędne), tematy i w archiwum, grupy i przypisania, spotkania bez uczestników, do tego liczba wierszy każdej tabeli;
   - wynik porównania pole po polu;
   - odcisk po imporcie do świeżej bazy, po drugim imporcie do niej samej i po imporcie do drugiej świeżej bazy;
   - liczbę spotkań, w których dzień różni się od dnia w czasie tego komputera, razem z nazwą strefy;
   - SHA-256 pliku kopii przed i po.
   Wyjście 0 tylko wtedy, gdy wszystko jest zgodne.
8. README: sekcja *Import* — co robi, że jest powtarzalny i odmawia zamiast zgadywać, jak uruchomić `import_check` (tylko na tym komputerze,
   wypisuje same liczby) — oraz linia *Stan*.

Testy pisze `qa`. Wymyślona kopia w `test/support/fake_copy.dart` ma kształt prawdziwej i osoby wyłącznie z rdzeni „Wymyśl-”, „Testow-”
i „Zmyśl-”. Używa jej też `integration_test/`.

### AC → evidence

| Warunek | Dowód |
|---|---|
| 1 Liczby jak w [[RECON]] | `import_check` na prawdziwej kopii, lokalnie: każda liczba z RECON obok liczby z bazy · test: wymyślona kopia → liczby w bazie = liczby w pliku · test: `counts` różne od liczby dokumentów → odmowa |
| 2 Pole po polu bez różnic | `import_check`: 0 różnic · test: po imporcie 0 różnic · test: zepsute po imporcie jedno pole, jedna kolejność notatek, jeden uczestnik → porównanie wskazuje dokładnie tę różnicę · **mutanty:** zapis obcinający spacje i zapis gubiący ostatnią notatkę → import wycofany |
| 3 Spotkania bez uczestników | `import_check`: 17 w pliku, 17 w bazie · test: spotkanie bez uczestników wchodzi i zapytanie po dniu (indeks `meetings_day`, z którego skorzysta lista) je zwraca |
| 4 Niezgodność zatrzymuje, poprzednia baza nietknięta | test: odcisk bazy przed i po odmowie jest równy (niekompletny plik, złamana reguła, różnica po zapisie, wyjątek wstrzyknięty w środku zapisu) · test: komunikat podaje rodzaj rekordu, pole i liczbę, a nie wartość · **mutant bez transakcji** wywraca test przerwania |
| 5 Nieznane pole zgłoszone | test: dodatkowe pole w spotkaniu, w temacie, nieznana kolekcja i niepusty `legacyRootDocuments` → odmowa z nazwaną ścieżką, baza bez zmian |
| 6 Drugi import = ten sam odcisk | `import_check`: trzy równe odciski · test: to samo na wymyślonej kopii, także z remisem `createdAt` · **mutant z `AUTOINCREMENT`** wywraca test |
| 7 Polskie znaki, emoji, puste nazwiska | test: „Zażółć gęślą jaźń”, emoji z łącznikiem, nazwa ze spacją na końcu, brak `lastName` → `NULL`, pusty `lastName` → pusty tekst — wszystko bajt w bajt |
| (bramka danych) | test: rekord bez `legacy_id` w bazie → odmowa, baza nietknięta · test dnia: przejścia czasu w 2006 i 2026, polska północ (22:00 i 23:00 UTC), chwila sprzed 1996 → problem · `import_check`: dzień = dzień w czasie komputera w 1029 z 1029 · test: `import_check` na wymyślonej kopii nie wypisuje żadnego rdzenia ani nazwy |

### When the task touches data
- **Przerwanie w połowie:** import to jedna transakcja. Przerwany przed zatwierdzeniem — wyłączony telefon, zabita aplikacja, wyjątek,
  różnica w porównaniu — zostawia bazę taką, jaka była, bo SQLite przy następnym otwarciu cofa niedokończoną transakcję ze swojego dziennika.
  Po zatwierdzeniu dane są kompletne i już porównane z plikiem. Pliku kopii import nigdy nie zmienia: `import_check` pokazuje SHA-256 przed
  i po. Na komputerze baza jest tylko w pamięci, więc nic z danymi nie zostaje na dysku.
- **Migracja i migawka:** schemat się nie zmienia (dalej v1), więc migracji nie ma. Migawki przed importem nie ma, bo do ISSUE-023 wszystko
  w bazie da się odtworzyć z pliku kopii, a strażnik odmawia, gdy w bazie jest coś, czego z pliku odtworzyć się nie da. Migawki przyjdą
  w [[ISSUE-007-restore]].
- **Prawdziwa kopia:** `tool/import_check.dart`, uruchamiany lokalnie, wypisuje liczby kontrolne i odcisk, bez nazw. **Twoje „tak” na tym
  stopie obejmuje uruchomienie go przez `qa` na kopii z 2026-12-14.** Do *Verification* trafia sam wynik.
- **„Przed czym się chronimy?”** — nie dotyczy: zadanie nie robi kopii i nie zmienia prywatności. Na marginesie, dla ISSUE-006 → *Closing*.

### Verification steps
**Agent:**
1. `dart format` → `flutter analyze` → `flutter test`.
2. `import_check` na prawdziwej kopii, lokalnie.
3. Build release i `aapt dump permissions`: nowe pakiety, a lista ma zostać bez `INTERNET`.
4. Na emulatorze: start bez awarii; plik `friendsheet.db` w folderze aplikacji (build debug, `run-as`) z `user_version` = 1.
5. `flutter test integration_test/` na emulatorze: import wymyślonej kopii do bazy aplikacji, dwa razy ten sam odcisk, baza otwarta
   ponownie po restarcie.
6. Logcat bez awarii.

**Autor: odczucie (0)** przy D1 = (a): zadanie bez ekranu, więc bez stopu #2. Agent sprawdza sam i zapisuje wynik w *Verification*.

### Closing (docs)
- **Kod:** `pubspec.yaml` · `pubspec.lock` · `lib/main.dart` · `lib/app/friendsheet_app.dart` · `lib/data/data_location.dart` ·
  `lib/data/data_state.dart` · `lib/import/` (`polish_day.dart`, `firebase_copy.dart`, `importer.dart`, `compare.dart`) ·
  `tool/import_check.dart` · `test/` (nowe pliki `qa`, `test/support/fake_copy.dart`) · `integration_test/` · `README.md`. Do tego pliki,
  które `dev` dopisze w *Dev report*.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md`.
- **Przy D1 = (a), dla `docs`:**
  - do [[ISSUE-005-data-state-screen]] → *Scope*: przycisk „wczytaj kopię” z wyborem pliku (wzór: `documents.dart` Grobinga, bez wtyczki)
    i komunikat importu; ekran przechodzi przez `ui`;
  - do *Out of Scope* tego pliku: przycisk → ISSUE-005.
- **Do [[ISSUE-006-backup]] → *Technical Notes*:** wyłączyć kopię systemu Android (`allowBackup`, reguły `data_extraction_rules`), zanim
  baza z danymi trafi na telefon. Dziś Android domyślnie wysyła dane aplikacji na konto Google, poza zaszyfrowaną kopią z briefu. Grobing
  wyłączył ją w swoim ADR-004, pkt 4.

### What this plan does not give
- **Nie da się jeszcze zaimportować na telefonie ani na emulatorze z poziomu aplikacji.** Przycisk i wybór pliku → ISSUE-005 (D1).
- **Prawdziwe dane nie trafiają na emulator.** Sprawdzenie na prawdziwej kopii odbywa się na komputerze, tym samym kodem. Pierwszy import
  prawdziwych danych w aplikacji będzie z przycisku ISSUE-005.
- **Zdjęcia** → ISSUE-018. **Scalanie zdublowanych tematów par** → ISSUE-015. **Obcinanie spacji w nazwach** — nikt o nie nie prosił, a import
  zachowuje dane bez zmian.
- **Ponowny import przy wpisach zrobionych w nowej aplikacji** — dziś tylko odmowa. Co wtedy robić, rozstrzygnie ISSUE-009.
- **Stałość `id` między kopiami:** rekord usunięty w starej aplikacji między kopiami przesunie numery późniejszych. Nic poza bazą nie pamięta
  dziś `id` (ADR-001 → *Negative*).

## Dev report
> `dev`, 2026-12-15, auto-flow. Flutter 3.41.1 przed i po; globalny SDK nietknięty. `dart format` czysto, `flutter analyze` *No issues
> found*, `flutter test` 37 z 37 dotychczasowych.

### Step 0 — falsifier of ADR-001
Jednorazowa sonda `tool/_probe_import.dart` na wymyślonej kopii, usunięta zaraz po uruchomieniu. Wyniki:
- **Import dwa razy do tej samej bazy i raz do świeżej daje trzy równe odciski.** ADR-001 stoi.
- Remis `createdAt` rozstrzyga `legacy_id`. Aktywność podrzędna starsza od głównej dostaje niższe `id`, a mimo to wchodzi, bo
  główne zapisują się pierwsze.
- Chwila wraca jako `…T22:13:20.123456Z`.
- Dzień przy polskiej północy zimą i latem jest właściwy.
- Wyjątek po zapisie (`onStep`) zostawia odcisk bez zmian.
- Nieznane pole, nieznany klucz (wypisany jako `<?>`), zła waga i niepełny plik → odmowa, odcisk bez zmian.
- Osoba bez `legacy_id` → odmowa strażnika, odcisk bez zmian.

### What was built

| Plik | Co |
|---|---|
| `pubspec.yaml` · `pubspec.lock` | `crypto` ^3.0.7 (rozwiązane 3.0.8) · `path_provider` ^2.1.6 (2.1.6, a pod spodem `path_provider_android` 2.3.1 z `jni` 1.2.1 i `jni_flutter` 1.1.0 — te same wersje co w Grobingu) · dev: `integration_test` z SDK |
| `lib/data/database.dart` | tylko `FriendsheetDatabase.atFile` (konstruktor); tabele i `database.g.dart` bez zmian |
| `lib/data/data_location.dart` | `DataLocation.inDirectory`: `friendsheet.db` i `media/` (układ Grobinga) |
| `lib/data/data_state.dart` | `readDataState` z Grobinga, **definicja odcisku bez zmian** |
| `lib/import/polish_day.dart` | `polishCalendarDay`, `isPolishDayKnown` (od 1996) |
| `lib/import/firebase_copy.dart` | `readFirebaseCopy` → `FirebaseCopy` albo lista `ImportProblem`. Każde sprawdzenie z kroku 4 planu; `parseBirthDayMonth`; stałe `meetingWeights`, `meetingNameMaxLength` |
| `lib/import/compare.dart` | `compareWithCopy` — SQL z łączeniem po `legacy_id`; przelicza wstecz (urodziny → `MM-DD`, tekst → chwila) |
| `lib/import/importer.dart` | `importCopy`, `importCopyFile` → `ImportReport` (problemy, liczby „w pliku” i „w bazie”) · `countsInCopy`, `countsInDatabase` (osobno, SQL) · `controlCountLabels` · `recordsMadeInThisApp` (strażnik) · haczyk testowy `onStep`: `deleted` / `written` / `compared` |
| `lib/main.dart` | otwiera bazę przy starcie (`openAppDatabase`) |
| `tool/import_check.dart` | `runImportCheck(file, out)` + `main`; baza w pamięci; kod wyjścia 0 tylko przy pełnej zgodności |
| `README.md` | *Baza danych*: położenie i odcisk · nowa sekcja *Import z pierwszej wersji* · linia *Stan* |

**Uprawnienia:** `crypto` to czysty Dart. `path_provider_android`, `jni` i `jni_flutter` nie deklarują w swoich bibliotekach żadnego
uprawnienia. `INTERNET` mają tylko ich przykładowe aplikacje, które nie wchodzą do budowy. Sprawdzenie na APK release (`aapt`) robi `qa`.

### Deviations from the plan
- **`main.dart` nie przekazuje bazy aplikacji, a `lib/app/friendsheet_app.dart` jest bez zmian.** Żaden ekran jej jeszcze nie czyta.
  Nowy wymagany parametr zepsułby `test/app_start_test.dart` (teren `qa`) dla czegoś, czego nikt nie używa. `main` otwiera bazę przy
  starcie i wymusza pierwsze zapytanie: plik powstaje, a zła wersja schematu zatrzymuje start. Przekazanie bazy przyjdzie z ekranem
  ISSUE-005. **Do *Closing*: bez `lib/app/friendsheet_app.dart`.**
- **Dodatkowa ochrona przy zapisie:** oprócz porównania pole po polu import porównuje w tej samej transakcji liczby kontrolne pliku i bazy.
  Różnica oznacza wycofanie.
- **Strażnik widzi nowe rekordy, ale nie nowe notatki ani łącza przy rekordach z importu.** Notatka i łącze nie mają `legacy_id`. Dziś nie
  da się ich zrobić w aplikacji. Gdy pojawi się dopisywanie notatek (ISSUE-011) albo spotkań (ISSUE-009), tamto zadanie musi zdecydować, jak
  import je rozpozna, np. po odcisku zapisanym przy ostatnim imporcie. **Propozycja dla `docs`:** dopisać to do *Technical Notes* ISSUE-009.
- **Poprawka po `qa`:** komunikat o odwołaniu donikąd brzmiał „aktywność, którego nie ma w pliku”. Teraz brzmi „… spoza pliku” dla
  uczestnika, aktywności i członka grupy (`_checkReferences`). Ścieżka udanego importu bez zmian.

### Steps for qa
1. **Wymyślona kopia** `test/support/fake_copy.dart`: buduj ją przez `jsonDecode(jsonEncode(…))`. Odczyt wymaga map z kluczami-tekstami,
   jak po `jsonDecode`; mapa `Map<dynamic, dynamic>` z literału kończy się problemem „brak pola data”. Klucze `counts`:
   `users/*`, `users/*/activity_categories/*`, `users/*/friend_groups/*`, `users/*/meetings/*`, `users/*/persons/*`,
   `users/*/persons/*/catch_up_topics/*`, `users/*/sharing_tokens/*`. Ścieżka tematu: `users/<u>/persons/<p>/catch_up_topics/<t>`.
2. **Testy z planu** (*AC → evidence*). Przerwanie: wyjątek rzucony w `onStep` przy `deleted`, `written` i `compared`. Mutanty:
   - zapis bez `db.transaction`;
   - nazwa z `.trim()` w `_write`;
   - pominięta ostatnia notatka;
   - `id` bez `Value(...)`, czyli z `AUTOINCREMENT`;
   - porównanie list bez kolejności.

   Import `package:drift/drift.dart` w testach z `hide isNull, isNotNull`.
3. `dart run tool/import_check.dart "<personal_data_dir>/2026-12-14/firebase-konto.json"`. **Zgoda autora z tego stopu obejmuje to jedno
   uruchomienie.** Do *Verification* trafia sam wynik. Test `runImportCheck` na wymyślonej kopii: wyjście bez żadnego rdzenia ani nazwy.
4. Build release + `aapt dump permissions`.
5. Emulator, build debug:
   - start bez awarii;
   - `adb exec-out run-as com.friendsheet.journal cat files/friendsheet.db` do katalogu tymczasowego sesji: plik istnieje, `user_version` = 1.
6. `flutter test integration_test/ -d <emulator>`: `getApplicationSupportDirectory` → `DataLocation` → `FriendsheetDatabase.atFile` →
   `importCopy` dwa razy → ten sam odcisk → zamknięcie i ponowne otwarcie bazy z tymi samymi danymi.

## Verification
> `qa`, 2026-12-15, auto-flow. Flutter 3.41.1. `dart format` 0 zmian · `flutter analyze` *No issues found* · `flutter test --timeout 120s`
> **127 z 127** (37 dotychczasowych + 90 nowych) · `integration_test` na emulatorze 1 z 1. Jeden powrót do `dev`: komunikat
> o odwołaniu donikąd (*Dev report* → *Deviations*).

### Real copy — `tool/import_check.dart`, lokalnie, jedno uruchomienie za zgodą autora
Kopia z 2026-12-14. Wyjście zawiera same liczby, sumy i odciski. Wynik: **kod wyjścia 0, wszystko zgodne**.

| Liczba | [[RECON]] | w pliku | w bazie |
|---|---|---|---|
| spotkania (2006-03-21 → 2027-04-17) | 1029 | 1029 | 1029 |
| spotkania bez uczestników | 17 | 17 | 17 |
| notatki / spotkania z notatką | 286 / 64 | 286 / 64 | 286 / 64 |
| osoby / z urodzinami / z ksywką / pary | 157 / 47 / 43 / 18 | 157 / 47 / 43 / 18 | 157 / 47 / 43 / 18 |
| aktywności (główne) | 67 | 67 (13) | 67 (13) |
| tematy / w archiwum | 141 / 18 | 141 / 18 | 141 / 18 |
| grupy / przypisania | 10 / 117 | 10 / 117 | 10 / 117 |
| uczestnictwa · aktywności przy spotkaniach · ksywki | — | 3907 · 2383 · 57 | 3907 · 2383 · 57 |

- **Porównanie pole po polu: 0 różnic.**
- **Odcisk** `a27902c2d1f15ef1…`, ten sam po imporcie, po drugim imporcie do tej samej bazy i w drugiej, świeżej bazie.
- **Dzień:** w Polsce = w czasie tego komputera (strefa środkowoeuropejska) w **1029 z 1029**; od dnia w UTC różni się w 83, jak w ADR-002.
- **Plik kopii nietknięty:** SHA-256 przed i po jest takie samo (`0a2263a5…`).
- Baza powstała tylko w pamięci. Żaden plik z danymi nie został na dysku, a prawdziwe dane nie trafiły na emulator.

### AC → evidence

| Warunek | Dowód | |
|---|---|---|
| 1 Liczby jak w RECON | tabela wyżej · `importer_test` → *AC-1*: 17 liczb kontrolnych w pliku i w bazie (liczone osobno, SQL-em) = wymyślonej kopii; wiersze każdej z 15 tabel · `firebase_copy_test` → *completeness*: brak dokumentu, brak tematu, nieznana liczba kontrolna, kolekcja bez liczby → odmowa | ✅ |
| 2 Pole po polu bez różnic | prawdziwa kopia: 0 różnic · `compare_test`: poprawny import bez różnic, a 14 testów psuje w nim po jednej rzeczy (nazwa, dzień, waga, chwila o 1 µs, treść, kolejność i dziura w notatkach, uczestnik, aktywność, `NULL` zamiast pustego nazwiska, urodziny, ksywka, para, data pary, rodzic aktywności, kolejność członków, osoba tematu, rekord bez `legacy_id`, rekord spoza pliku, brak rekordu) i dostaje dokładnie tę różnicę · `importer_test`: zapis zmieniony wyzwalaczem SQL → import cofnięty, odcisk bez zmian | ✅ |
| 3 Spotkania bez uczestników | prawdziwa kopia: 17 / 17 · `importer_test` → *AC-3*: oba wchodzą; zapytanie po dniu je zwraca i idzie przez indeks `meetings_day` (`EXPLAIN QUERY PLAN`) | ✅ |
| 4 Niezgodność zatrzymuje, poprzednia baza nietknięta | `importer_test` → *AC-4*: niepełny plik, złamana reguła, przerwanie po `deleted` / `written` / `compared` → odcisk poprzednich danych bez zmian, a następny import przechodzi · **zabity proces:** pliki bazy i dziennika skopiowane w chwili przerwania (zmiana była już w pliku bazy, dziennik istniał) otwierają się jako poprzednie dane · komunikat bez wartości: tekst każdego problemu sprawdzony względem wszystkich tekstów wymyślonej kopii | ✅ |
| 5 Nieznane pole zgłoszone | `firebase_copy_test` → *AC-5*: pole w spotkaniu, temacie, osobie, aktywności, grupie; pole dokumentu, chwili, konta i pliku; nieznana kolekcja i podkolekcja; niepusty `legacyRootDocuments`; klucz wyglądający na dane wypisany jako `<?>` · `importer_test`: odmowa przed zapisem, baza bez zmian | ✅ |
| 6 Drugi import = ten sam odcisk | prawdziwa kopia: trzy równe odciski · `importer_test` → *AC-6*: ta sama baza, import na inne dane, świeża baza; `id` według `createdAt`, potem `legacy_id` (remisy w spotkaniach i osobach), niezależnie od kolejności w pliku · `data_state_test`: odcisk zmienia się po jednej literze, jednym `id`, `''` zamiast `NULL`, 1 µs i jednym wierszu — równość coś znaczy | ✅ |
| 7 Polskie znaki, emoji, puste nazwiska | `importer_test` → *AC-7*: nazwa z emoji z łącznikiem i spacją na końcu — bajty (`hex`) = UTF-8 źródła; nazwa z 50 jednostek; notatki, ksywka i temat z pangramem i emoji; brak `lastName` → `NULL`, `''` → `''` | ✅ |

**Mutanty** (kod zmieniony na chwilę, potem przywrócony i sprawdzony `diff`):

| Mutant | Wynik |
|---|---|
| zapis bez transakcji | 5 testów czerwonych |
| obcinanie spacji w nazwie | 33 czerwone |
| zgubiona ostatnia notatka | 33 czerwone |
| `id` spotkań z `AUTOINCREMENT` | 6 czerwonych |
| porównanie list bez kolejności | 2 czerwone |

Wszystkie pięć zabite.

**Bramka danych:**
- **Prawdziwa kopia:** liczby = RECON, odcisk zgodny po trzech importach (wyżej).
- **Przerwanie w połowie:** wyjątek w trzech miejscach transakcji i symulacja zabitego procesu na plikach. Po każdym odcisk poprzednich danych
  jest bez zmian.
- **Zmiana schematu:** nie dotyczy, schemat dalej v1.
- **Kopia i odtworzenie:** nie dotyczy, to [[ISSUE-006-backup]] i [[ISSUE-007-restore]].
- **Źródło nietknięte:** SHA-256 prawdziwej kopii przed i po jest równe. Test robi to samo z datą modyfikacji.
- **Reguły poza SQL:** test odmowy dla każdej z nich (waga, nazwa ≤ 50 i niepusta, trzeci poziom drzewa, para niewzajemna, z inną datą, bez
  daty, z samą sobą, z nieistniejącą osobą, niemożliwe urodziny, odwołanie donikąd, powtórzenie na liście, archiwum bez daty, chwila
  dokładniejsza niż µs, data sprzed 1996). Na prawdziwej kopii żadna nie zadziałała.
- **Strażnik:** rekord bez `legacy_id` i zdjęcie → odmowa, odcisk bez zmian.
- **Dzień (ADR-002):** `polish_day_test`: przejścia czasu w 2006 i 2020–2027 według opublikowanych dat UE, polska północ zimą i latem,
  każdy dzień 2006–2027 w południe UTC, chwila lokalna = chwila UTC, odmowa przed 1996.

**Emulator i prywatność** (`Medium_Phone_API_36.1`, strefa GMT):
- **Release:** `aapt dump permissions` bez `INTERNET`. Jedyny wpis to `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` z AndroidX, jak
  w [[ISSUE-002-code-repo]]. W APK doszła `libdartjni.so` (`jni` przez `path_provider_android`), obok `libsqlite3.so` dla trzech architektur.
  Instalacja i start: `Status: ok`, proces żyje, bufor awarii pusty, ekran ten sam co przed zadaniem.
- **Debug, pierwsze otwarcie bazy przez aplikację:** po starcie jest `files/friendsheet.db` (151 552 B, nagłówek `SQLite format 3`,
  `user_version` = 1). Plik pobrany przez `run-as` do katalogu tymczasowego sesji; pusty, bez danych.
- **`integration_test` na emulatorze:** import wymyślonej kopii do folderu w danych aplikacji, dwa razy ten sam odcisk, po zamknięciu
  i ponownym otwarciu ten sam odcisk i 0 różnic, dni według polskiego kalendarza mimo strefy GMT urządzenia.
- **Logcat** procesu aplikacji: tylko komunikaty systemu (`ashmem`, `HWUI`), żadnego błędu aplikacji. W całym logu 0 wystąpień rdzeni
  „Wymyśl-”, „Zmyśl-”, „Testow-”, „Przykład-”.
- W testach wyłącznie rdzenie „Wymyśl-”, „Zmyśl-”, „Testow-”, „Przykład-”, polski pangram i nazwy ikon.

**Autor: odczucie:** brak — zadanie bez ekranu (D1 = a), więc bez stopu #2.

**Nie sprawdzone na żywo:**
- import z poziomu aplikacji — nie ma jeszcze przycisku ani wyboru pliku (ISSUE-005);
- prawdziwe zabicie procesu Androida w trakcie importu — zamiast tego test na plikach bazy i dziennika z chwili przerwania na komputerze;
  na urządzeniu transakcja przerwana wyjątkiem;
- otwarcie bazy na telefonie autora (`arm64-v8a`) — emulator to `x86_64` (wiersz ISSUE-022);
- czas importu prawdziwej kopii — nie mierzony ani na komputerze, ani na telefonie; zmierzy go ISSUE-005, który pierwszy uruchomi import
  z aplikacji;
- drugie uruchomienie `import_check` po poprawce komunikatu — zgoda autora była na jedno; poprawka nie dotyka ścieżki udanego importu;
- blokada danych osobowych na nowych plikach — sprawdzi je hook przy commicie (`docs`).

### Package for docs
- **`friendsheet-code`:**
  - zmienione: `README.md` · `pubspec.yaml` · `pubspec.lock` · `lib/main.dart` · `lib/data/database.dart`;
  - nowe: `lib/data/data_location.dart` · `lib/data/data_state.dart` · `lib/import/polish_day.dart` · `lib/import/firebase_copy.dart` ·
    `lib/import/importer.dart` · `lib/import/compare.dart` · `tool/import_check.dart` · `test/support/fake_copy.dart` ·
    `test/support/database_helpers.dart` · `test/import/polish_day_test.dart` · `test/import/firebase_copy_test.dart` ·
    `test/import/importer_test.dart` · `test/import/compare_test.dart` · `test/data/data_state_test.dart` ·
    `test/tool/import_check_test.dart` · `integration_test/import_on_device_test.dart`.
  - **Nie** `lib/app/friendsheet_app.dart` (bez zmian).
- **`friendsheet-vault`:** ten plik · `backlog/BACKLOG.md` · `00_START_HERE/CURRENT_STATE.md` · dopiski `docs` z *Closing*:
  [[ISSUE-005-data-state-screen]] (przycisk), [[ISSUE-006-backup]] (kopia systemu Android), ISSUE-009 w `BACKLOG.md` (strażnik ponownego
  importu; zadanie nie ma jeszcze pliku).
- **`friendsheet-agents`:** bez zmian.

## Closure
`docs`, 2026-12-15. Bramka „Dotyka danych” spełniona: wynik na prawdziwej kopii jest w *Verification* (liczby = RECON, 0 różnic, trzy równe
odciski, plik kopii nietknięty). Commity: `friendsheet-code` i `friendsheet-vault` — po jednym, opis „ISSUE-004: …”; hashe w dzienniku sesji.
`friendsheet-agents` bez zmian.
- [[ISSUE-005-data-state-screen]] → *Scope* i *Technical Notes*: przycisk, wybór pliku, komunikat importu, pomiar czasu.
- [[ISSUE-006-backup]]: wyłączenie kopii systemu Android już tam jest (z [[ISSUE-002-code-repo]]), więc bez dopisku.
- `BACKLOG.md`: wiersz ISSUE-009 dostał strażnika ponownego importu, a wiersz ISSUE-022 sprawdzenie przerwanego importu na telefonie.
- [[ADR-001-record-identity]] i [[ADR-002-meeting-day-and-instants]] → *Verified*: falsyfikatory z tego zadania przeszły.
