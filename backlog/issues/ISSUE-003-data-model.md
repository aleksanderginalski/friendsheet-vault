---
title: "ISSUE-003 — Model danych i schemat v1"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-003 — Model danych i schemat v1

## Scope
Relacyjny model w SQLite (`drift`) i mapa „stare pole → nowe miejsce". Dom modelu: `04_ARCHITECTURE/data-model.md`.

## Source fields (z kopii, komplet)

| Źródło | Pola | Uwaga |
|---|---|---|
| spotkanie | `name` `date` `weight` `participantIds` `categoryIds` `notes[]` `createdAt` `updatedAt` | waga z ciągu 1, 2, 3, 5, 8, 13, 21; uczestników może nie być |
| osoba | `firstName` `lastName` `nicknames[]` `birthDayMonth` `partnerId` `partnerLinkedAt` `createdAt` | urodziny bez roku (miesiąc-dzień); para wskazuje się nawzajem |
| aktywność | `name` `iconIdentifier` `parentCategoryId` `isSelectableAsActivity` `createdAt` | dwa poziomy |
| temat | `text` `contextLabel` `createdAt` `isArchived` `archivedAt` | wisi pod osobą |
| grupa | `name` `iconIdentifier` `personIds` `createdAt` | |

**Do pominięcia, z powodem zapisanym w modelu:** `userId`, `linkedUserId`, `isGlobal`, `copiedFromId`, token udostępniania, data onboardingu.

## Acceptance Criteria
- [x] Każde pole z tabeli ma miejsce w schemacie albo zapisany powód pominięcia.
- [x] Każdy przeniesiony rekord pamięta stary identyfikator — potrzebuje go powtarzalny import i spis zdjęć.
- [x] Notatka jest osobnym rekordem z kolejnością, nie jednym długim tekstem.
- [x] Zdjęcia mają miejsce w modelu (przy spotkaniu i przy osobie), choć ekran powstaje w etapie 3.
- [x] Schemat v1 zapisany jako punkt odniesienia dla testów przyszłych zmian bazy.

## Out of Scope
- Samo przeniesienie danych → [[ISSUE-004-import]].

## Technical Notes
- **Ten sam temat jest dziś zapisany dwa razy, gdy osoby są parą.** Schemat ma pozwalać na temat wspólny dla kilku osób, ale import v1
  przenosi wszystkie rekordy, bez scalania: liczby kontrolne mają się zgodzić. Scalanie to osobna, widoczna decyzja w ISSUE-015.
- Dzień spotkania jest datą **lokalną**. Zapis w UTC bez przeliczenia przesunie spotkania o dzień.

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Dotyka danych (schemat)**, więc obowiązuje bramka z `DEFINITION_OF_DONE.md`. **Bez `ui`:** zadanie nie ma
> ekranu. Wzór: warstwa danych Grobinga (`{grobing}/grobing-code`: `lib/data/database.dart`, `drift_schemas/`, `test/drift/`, README → *Baza
> danych*). Model: [[data-model]]. Decyzje: [[ADR-001-record-identity]] · [[ADR-002-meeting-day-and-instants]] · [[ADR-003-pair-as-one-record]].

### What the real copy showed
Kopia z 2026-12-14 sprawdzona skryptem, który wypisuje tylko ścieżki pól, typy i liczby. Poza tabelą *Source fields*:
- Każdy dokument ma metadane Firestore (`path`, `createTime`, `updateTime`, `exists`, `collections`). **Stary identyfikator jest tylko w `path`.**
- `date` spotkania zapisane na trzy sposoby; **83 spotkania przesunęłyby się o dzień** przy odczycie w UTC ([[ADR-002-meeting-day-and-instants]]).
- `birthDayMonth` ma postać `MM-DD`. `isArchived` występuje zawsze razem z `archivedAt` (18 i 18), więc wystarczy jedna kolumna.
- Pary są wszystkie wzajemne, z tą samą datą po obu stronach ([[ADR-003-pair-as-one-record]]).
- Brak pola, `null` i pusta lista występują obok siebie i znaczą to samo.
- Zero odwołań donikąd: uczestnicy, aktywności, członkowie grup, partnerzy. Zero powtórzeń na listach. Drzewo aktywności ma dwa poziomy,
  a spotkania wskazują aktywności z obu poziomów.

### Decisions for stop #1
**✅ Autor przyjął D1 (a) i D2 według rekomendacji, 2026-12-15.** ADR-001…003 i [[data-model]] przyjęte razem z planem.

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Dzień spotkania.** Stara aplikacja ma tylko wybór daty, ale przy 93 spotkaniach zapisała też godzinę: chwilę zapisu, której nigdy nie pokazała | (a) sam dzień, taki jak widzisz dziś w starej aplikacji, a godzina wypada · (b) dzień i ukryta godzina zapisu w bazie, nigdzie niepokazywana · (c) chwila, a dzień liczony na telefonie — odpada: 83 spotkania zmieniają dzień, gdy telefon jest w innej strefie | **(a)**. Godzina nie jest niczym, co wpisałeś, a plik kopii z nią zostaje nietknięty w folderze danych |
| D2 | **Co nie przechodzi.** Sześć pól z *Source fields* plus to, co pokazała kopia | Pełna lista z powodami: [[data-model]] → *Map* → *Pominięte*. Nowe: metadane chmury (kiedy dokument powstał i zmienił się w Firebase — „poprawione” spotkania zostaje, bo jest w danych) · godzina z D1 · znacznik formatu w pliku kopii · opis pliku kopii (jego liczby kontrolne wykorzysta import) | **Przyjąć.** Nic z listy nie jest Twoim wpisem; plik kopii zostaje w folderze danych |

**Wybory techniczne, opisane w ADR-ach, nie do decyzji:** liczba z bazy jako `id` i stary identyfikator obok · chwile bez strat (tekst UTC
z mikrosekundami) · para jako jeden rekord · każda lista ze starej aplikacji zachowuje kolejność · temat może dotyczyć kilku osób · zdjęcia
jako puste tabele już w v1 (warunek 4), w kształcie, do którego doszedł Grobing.

### Steps (dev)
0. **Najpierw falsyfikator ADR-002:** zależności niżej → `flutter pub get` na przypiętym Flutterze → test: chwila UTC z mikrosekundami zapisana
   przez `drift` w trybie tekstowym wraca identyczna. Nie wraca → **STOP**, powrót do `planning` (opcja trzecia w ADR-002).
1. `pubspec.yaml`: `drift: 2.34.0`, `sqlite3: ^3.5.2`; dev: `drift_dev: 2.34.0`, `build_runner: ^2.15.1`. To ten sam zestaw co w Grobingu,
   z komentarzem, dlaczego para jest przypięta.
2. `build.yaml` według Grobinga: baza `friendsheet: lib/data/database.dart`, `schema_dir: drift_schemas/`, `test_dir: test/drift/`, plus
   `store_date_time_values_as_text: true`.
3. `lib/data/database.dart`: 15 tabel z [[data-model]] → *Tables*, przy każdej komentarz „dlaczego taki kształt”. `FriendsheetDatabase`,
   `schemaVersion` 1:
   - `onCreate` w jednej transakcji, razem z `PRAGMA user_version`;
   - `onUpgrade` bez kroków rzuca błąd, nigdy nie buduje od nowa;
   - `beforeOpen` włącza klucze obce.

   `CHECK`: `day` to prawdziwa data (`date(day) IS day`; jeśli SQLite nie przyjmie `date()` w `CHECK` — wzór GLOB i wpis w *Dev report*) ·
   miesiąc i dzień urodzin oba albo żaden, w zakresie · `person_a_id < person_b_id`. Do tego indeksy z *Tables*.
4. Generowanie: `dart run build_runner build --delete-conflicting-outputs` → `database.g.dart`. Potem `dart run drift_dev make-migrations` →
   `drift_schemas/friendsheet/drift_schema_v1.json` i `test/drift/friendsheet/generated/`.
5. `tool/copy_shape.dart`: dostaje ścieżkę kopii i wypisuje **tylko** ścieżki pól, typy i liczby. Klucze, które nie wyglądają jak nazwy pól,
   maskuje, więc nie wypisze żadnej wartości. Ten sam skrypt posłuży przy świeżej kopii w ISSUE-023.
6. Testy (pkt *AC → evidence*): `test/drift/friendsheet/schema_v1_test.dart` (wzór Grobinga) · `test/data/database_test.dart` ·
   `test/tool/copy_shape_test.dart` na wymyślonej kopii zapisanej w katalogu tymczasowym. Osoby wyłącznie z rdzeni „Wymyśl-” i „Testow-”.
7. README → nowa sekcja *Baza danych* według Grobinga: gdzie leży schemat, przypięta para, polecenia generowania, „zmiana schematu = migracja”,
   odnośnik do [[data-model]].

### AC → evidence

| Warunek | Dowód |
|---|---|
| 1 Każde pole ma miejsce albo powód | [[data-model]] → *Map* · `copy_shape` na prawdziwej kopii, lokalnie: każda wypisana ścieżka ma wiersz w *Map*. W *Verification* tylko wynik „N z N, zgodne” |
| 2 Stary identyfikator | test: `legacy_id` w pięciu tabelach — powtórzony odrzucony, pusty dozwolony wiele razy · notatka i ksywka: to samo miejsce na liście u jednego rodzica odrzucone |
| 3 Notatka osobnym rekordem z kolejnością | test: trzy notatki wymyślonego spotkania wracają w kolejności; polskie znaki i emoji bez zmian |
| 4 Zdjęcia w modelu | test: jedno zdjęcie przy spotkaniu i przy dwóch osobach; to samo zdjęcie dwa razy przy jednym spotkaniu odrzucone |
| 5 Schemat v1 jako punkt odniesienia | `drift_schema_v1.json` · test: zapisany schemat v1 = schemat z kodu · test: baza utworzona przez aplikację = schemat z kodu |
| (bramka danych) | test: baza nowsza niż aplikacja się nie otwiera, a jej wiersz zostaje · test: po utworzeniu `user_version` = 1 i 15 tabel · test: uczestnik wskazujący nieistniejącą osobę odrzucony · test: `2027-02-30` odrzucone, spotkanie bez uczestników przyjęte · test: chwila z mikrosekundami bez zmian (krok 0) |

### When the task touches data
- **Przerwanie w połowie:** nowa aplikacja nie ma jeszcze żadnych danych autora, a telefon dostaje tylko wersje ze sklepu (ISSUE-022). Baza
  powstaje w jednej transakcji razem z numerem wersji. Plik jest więc pusty albo kompletny, a następne otwarcie zaczyna od nowa.
- **Migracja i migawka:** v1 nie ma poprzednika. Kod bez kroku migracji zatrzymuje otwarcie i niczego nie buduje od nowa. W [[data-model]]
  zapisana zasada: żadna zmiana schematu nie trafia na telefon z danymi przed migawką z [[ISSUE-007-restore]].
- **Prawdziwa kopia:** `copy_shape` uruchamia się lokalnie i wypisuje same liczby i nazwy pól. Odcisk danych tu nie dotyczy, bo baza jest
  pusta do importu; pierwszy odcisk na prawdziwych danych przyjdzie w [[ISSUE-004-import]].
- **„Przed czym się chronimy?”** — nie dotyczy: zadanie nie zmienia ani kopii, ani prywatności.

### Verification steps
**Agent:** `dart format` → `flutter analyze` → `flutter test` → build release i `aapt dump permissions` (nowa biblioteka natywna, a lista
uprawnień ma zostać pusta) → instalacja na emulatorze i start bez regresji → `copy_shape` na prawdziwej kopii porównany z *Map*.
**Autor: odczucie (0):** zadanie bez ekranu, więc bez stopu #2. Agent sprawdza sam i zapisuje wynik w *Verification*.

### Closing (docs)
- **Kod:** `pubspec.yaml` · `pubspec.lock` · `build.yaml` · `lib/data/database.dart` · `lib/data/database.g.dart` ·
  `drift_schemas/friendsheet/drift_schema_v1.json` · `test/drift/friendsheet/` (wygenerowane i `schema_v1_test.dart`) ·
  `test/data/database_test.dart` · `tool/copy_shape.dart` · `test/tool/copy_shape_test.dart` · `README.md`.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md` · **`DOC_MAP.md` — wiersz dla nowego `04_ARCHITECTURE/`** · `04_ARCHITECTURE/data-model.md`
  i `decisions/ADR-001…003` (status `accepted` po „tak”).
- **Propozycja dla `docs`:** w *Technical Notes* [[ISSUE-004-import]] dopisać, że mapa pól i zasady odczytu są w [[data-model]] → *Map*, a dzień
  liczy się według polskiego kalendarza, nigdy strefy urządzenia — emulator chodzi w UTC.

### What this plan does not give
- **Nie ma kodu przeliczeń:** dnia z chwili, `MM-DD`, pary z `partnerId`. Pisze je [[ISSUE-004-import]] według *Map*.
- **Aplikacja jeszcze nie otwiera bazy.** Pierwsze otwarcie na Androidzie będzie w ISSUE-004. To, że dołączony SQLite ładuje się na tym SDK,
  zmierzył Grobing, nie to zadanie.
- **Reguły poza SQL** (waga, długość nazwy, dwa poziomy drzewa, jedna para na osobę) są tylko zapisane. Pilnować ich zaczną import i ścieżki
  zapisu od ISSUE-009 i ISSUE-013.
- **Tabele zdjęć są minimalne.** Kadr, tło i datę zdjęcia doda migracja w ISSUE-017 i ISSUE-018.
- **Ikony aktywności i grup** to klucze ze starej aplikacji (43 różne). Jak wyglądają w nowej, ustalą ISSUE-008 i ISSUE-014.
- **Odcisk danych, położenie pliku bazy i ustawienia połączenia** przyjdą w ISSUE-005 i ISSUE-006.

## Dev report
> `dev`, 2026-12-15, auto-flow. Flutter 3.41.1 przed i po; globalny SDK nietknięty.

### Step 0 — falsifier of ADR-002
Sonda w pliku testu, usunięta zaraz po uruchomieniu. Chwila UTC zapisana przez `drift` w trybie tekstowym do SQLite i odczytana z powrotem
**wraca identyczna** w czterech przypadkach: `…42.123456Z`, `…42.000001Z`, pełna sekunda i 23:00 UTC z 2006 roku. Dołączony SQLite ma wersję
**3.53.4**. `CHECK (date(day) IS day)` odrzuca `2027-02-30` i przyjmuje `2027-04-17`, więc wzór GLOB nie jest potrzebny. ADR-002 stoi.
Z kodu `drift` (`mapping.dart`): chwilę lokalną zapisuje z przesunięciem strefy i odczytuje jako lokalną, dlatego ścieżka zapisu ma podawać
UTC. Zapisane w komentarzu `database.dart` i w README.

### What was built
| Plik | Co |
|---|---|
| `pubspec.yaml` · `pubspec.lock` | `drift` 2.34.0 i `sqlite3` ^3.5.2 (rozwiązane 3.5.2); dev: `drift_dev` 2.34.0, `build_runner` ^2.15.1. `analyzer` 10.0.1 — ten sam zestaw co w Grobingu |
| `build.yaml` | baza `friendsheet`, `drift_schemas/`, `test/drift/`, `store_date_time_values_as_text: true` |
| `lib/data/database.dart` · `database.g.dart` | 15 tabel i 2 indeksy z [[data-model]] → *Tables*. `FriendsheetDatabase` v1: `onCreate` w transakcji z `user_version`, `onUpgrade` rzuca błąd w obu kierunkach, `beforeOpen` włącza klucze obce |
| `drift_schemas/friendsheet/drift_schema_v1.json` | zapis schematu v1 (`make-migrations`) |
| `test/drift/friendsheet/generated/schema.dart` · `schema_v1.dart` | pomocniki weryfikatora dla testu schematu `qa` (`drift_dev schema generate`) — wygenerowane, nie testy |
| `tool/copy_shape.dart` | `describeShape(json)` i `main`: ścieżki, typy, liczby; klucze niewyglądające jak pola maskuje (`<*>` mapa, `<?>` pojedynczy) |
| `README.md` | sekcja *Baza danych*; linia *Stan* mówi o schemacie |

Sprawdzone przez `dev` przed oddaniem:
- druga sonda, też usunięta: baza w pamięci ma `user_version` = 1, `foreign_keys` = 1 i 15 tabel, a `created_at` zapisuje się jako `…T20:53:42.123456Z`;
- `copy_shape` na prawdziwej kopii, lokalnie: 143 ścieżki, zamaskowane tylko klucze `counts` (nazwy kolekcji), ani jednej wartości;
- `dart format`, `flutter analyze` — czysto; `flutter test` — 11 z 11 dotychczasowych.

**Uprawnienia:** `drift` i `sqlite3` nie mają folderu `android/`, manifestu ani wtyczki Fluttera, więc nie wnoszą żadnego uprawnienia.
Biblioteka natywna SQLite przychodzi przez build hooks. Sprawdzenie APK release (`aapt`) robi `qa`.

### Deviations from the plan
- **`--delete-conflicting-outputs` nie istnieje w `build_runner` 2.15.1** (ostrzeżenie „removed and ignored”), więc README podaje samo
  `dart run build_runner build`.
- **`make-migrations` przy jednej wersji zapisuje tylko schemat.** Pomocniki weryfikatora zrobiłem przez `drift_dev schema generate`, jak
  w Grobingu.
- **Kolumna `text` → `content`** (`notes`, `nicknames`, `topics`), także w SQL. Najpierw tylko getter w Darcie nazywał się `content`
  (`.named('text')`), bo getter `text` zasłoniłby metodę `text()` z `drift`. `qa` znalazło jednak, że generowany pomocnik weryfikatora
  (`drift_dev schema generate`) nazywa gettery nazwą kolumny SQL i przy `text` się nie kompiluje. Ręczna poprawka pliku generowanego
  wróciłaby przy każdej wersji, więc kolumna zmieniła nazwę. Schemat v1 i pomocniki wygenerowane od nowa. **[[data-model]] → *Tables*
  do poprawki przy zamknięciu (`docs`):** `text` → `content` w trzech tabelach.
- **`@ReferenceName('pairsAsA' / 'pairsAsB')`** przy kolumnach `pairs`: dwa odwołania do `persons` dawały w generowanym menedżerze
  `drift` tę samą nazwę, a wtedy menedżer pomija filtry. Schemat bez zmian.

### Steps for qa
1. Testy z planu (*AC → evidence*): `test/drift/friendsheet/schema_v1_test.dart` według Grobinga (import `generated/schema.dart`),
   `test/data/database_test.dart`, `test/tool/copy_shape_test.dart`. Wiersze danych tylko z rdzeni „Wymyśl-” i „Testow-”.
2. Import `package:drift/drift.dart` w teście koliduje z `isNull` i `isNotNull` z `matcher`. Użyj `hide isNull, isNotNull`.
3. Baza nowsza niż aplikacja: plik z `PRAGMA user_version = 2` i wierszem kontrolnym → otwarcie rzuca `StateError`, wiersz i `user_version`
   zostają. `drift` zapisuje wersję dopiero po udanej migracji (`engines.dart`).
4. `copy_shape` na prawdziwej kopii, lokalnie: ścieżki porównane z [[data-model]] → *Map*, w *Verification* sam wynik.
5. Build release + `aapt dump permissions`: lista ma zostać pusta.

## Verification
> `qa`, 2026-12-15, auto-flow. Flutter 3.41.1. `dart format` 0 zmian · `flutter analyze` *No issues found* · `flutter test --timeout 120s`
> **37 z 37** (11 dotychczasowych + 26 nowych). Jeden powrót do `dev`: kolumna `text` (*Dev report* → *Deviations*).

| Warunek | Dowód | |
|---|---|---|
| 1 Każde pole ma miejsce albo powód | [[data-model]] → *Map* · `copy_shape` na prawdziwej kopii, lokalnie, porównany z *Map* skryptem w katalogu tymczasowym sesji: **143 ścieżki, 143 z wierszem, 0 bez**; w *Map* żadnego pola, którego nie ma w kopii · `copy_shape_test`: żadna wartość ani klucz będący danymi nie trafia na wyjście, mapy z kluczami-danymi jako `<*>`, pojedynczy dziwny klucz jako `<?>` | ✅ |
| 2 Stary identyfikator | `database_test`: `legacy_id` w pięciu tabelach — powtórzony odrzucony, pusty dwa razy przyjęty · to samo miejsce notatki u spotkania i ksywki u osoby odrzucone | ✅ |
| 3 Notatka osobnym rekordem z kolejnością | trzy notatki zapisane od końca wracają według `position`; polskie znaki, emoji i „cudzysłów” bez zmian · 34 notatki przy jednym spotkaniu i zero przy drugim | ✅ |
| 4 Zdjęcia w modelu | jedno zdjęcie przy spotkaniu i dwóch osobach (jeden wiersz `media`) · drugie łącze do tego samego spotkania odrzucone · ta sama ścieżka pliku dwa razy odrzucona | ✅ |
| 5 Schemat v1 jako punkt odniesienia | `drift_schema_v1.json` · `schema_v1_test`: zapisany schemat v1 = schemat z kodu; baza utworzona przez aplikację = schemat z kodu | ✅ |

**Bramka danych:**
- **Prawdziwa kopia:** wynik wyżej (143 z 143). Odcisk i liczby kontrolne nie dotyczą tego zadania: baza jest pusta do importu, więc
  pierwszy odcisk na prawdziwych danych przyjdzie w [[ISSUE-004-import]]. Skrypty wypisały tylko nazwy pól i liczby.
- **Źródło nietknięte:** SHA-256 pliku kopii przed i po uruchomieniu `copy_shape` jest takie samo.
- **Przerwanie w połowie:** test na pliku. Obiekt o nazwie ostatniego indeksu, wstawiony do pliku zawczasu, wywraca tworzenie po
  utworzeniu wszystkich 15 tabel. Po błędzie w pliku jest tylko tabela kontrolna, a `user_version` = 0.
  **Mutant bez transakcji** (`Future` zamiast `transaction`) wywraca ten test: zostaje 15 tabel.
- **Zmiana schematu:** v1 nie ma poprzednika, więc nie ma testu migracji ani migawki ([[ISSUE-007-restore]]). Test: baza z `user_version` = 2
  się nie otwiera (`StateError`), a jej wiersz kontrolny i wersja zostają. **Mutant z pustym `onUpgrade`** wywraca ten test.
  Kontrolnie: plik utworzony i otwarty drugi raz ma wersję 1 i swój wiersz.
- **Kopia i odtworzenie:** nie dotyczy, to [[ISSUE-006-backup]] i [[ISSUE-007-restore]].

**Reszta modelu (`database_test`):** klucze obce włączone (uczestnik wskazujący nieistniejącą osobę odrzucony; usunięcie osoby ze spotkania
odrzucone, łącze zostaje) · spotkanie bez uczestników przyjęte · dzień: `2027-04-17`, `2006-03-21` i `2028-02-29` przyjęte, a `2027-02-30`,
`2027-4-17`, `17.04.2027`, chwila i pusty tekst odrzucone · chwila wraca z mikrosekundami, w UTC, w bazie jako `….123456Z` · urodziny: oba
albo żadne, miesiąc 1–12, dzień 1–31, 29 lutego przyjęte · osoba bez nazwiska przyjęta · para: wyższe `id` pierwsze odrzucone, ta sama osoba
dwa razy odrzucona, osoba dwa razy jako `person_a` odrzucona · temat dla dwóch osób przyjęty, ta sama para temat–osoba odrzucona · aktywność
z rodzicem, łącza do obu poziomów, rodzic nieistniejący odrzucony · grupa i spotkanie trzymają kolejność, osoba raz.

**Emulator i prywatność:**
- Build release: `libsqlite3.so` w APK dla `arm64-v8a`, `armeabi-v7a` i `x86_64`.
- `aapt dump permissions`: bez `INTERNET`. Jedyny wpis to `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` z AndroidX, jak w [[ISSUE-002-code-repo]].
- Instalacja na `Medium_Phone_API_36.1`: start `Status: ok`, proces żyje, bufor awarii logcat pusty. Zrzut pokazuje ten sam ekran z nazwą
  co przed zadaniem.
- W testach wyłącznie rdzenie „Wymyśl-”, „Testow-” i „Zmyśl-” oraz polski pangram.

**Autor: odczucie:** brak — zadanie bez ekranu, więc bez stopu #2.

**Nie sprawdzone na żywo:**
- otwarcie bazy przez aplikację na Androidzie — aplikacja jej jeszcze nie otwiera; pierwsze otwarcie w ISSUE-004;
- odcisk i liczby kontrolne na prawdziwych danych — ISSUE-004;
- reguły poza SQL (waga, długość nazwy, dwa poziomy drzewa, osoba w jednej parze w dowolnej kolumnie) — tylko zapisane, ISSUE-004 i dalej;
- blokada danych osobowych na nowych plikach — strażnik nie ma trybu dla plików nieśledzonych, więc sprawdzi je przy commicie (`docs`);
- logcat pod kątem imion i notatek — aplikacja nie ma żadnych danych, sprawdzony tylko brak awarii.

## Closure
`docs`, 2026-12-15. Commity: `friendsheet-code` 6dc1bee (wypchnięty; blokada danych osobowych przeszła przy commicie) · `friendsheet-vault` —
ten commit. `friendsheet-agents` bez zmian.
- [[data-model]] poprawiony po powrocie `qa` do `dev`: `text` → `content`.
- Nowy folder `04_ARCHITECTURE/` ma wiersz w `DOC_MAP.md`.
- Do [[ISSUE-004-import]] → *Technical Notes*: mapa, zasada dnia, reguły poza SQL, pierwsze otwarcie bazy.
- Do wiersza ISSUE-022: otwarcie bazy na telefonie (`arm64-v8a`; emulator to `x86_64`).
