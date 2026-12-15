---
title: "ISSUE-007 — Odtworzenie i migawka przed zmianą bazy"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-007 — Odtworzenie i migawka przed zmianą bazy

> Kopia, której nikt nie odtworzył, jest obietnicą. To zadanie zamyka etap 1.

## Scope
Odtworzenie pełnej kopii na czystym urządzeniu oraz automatyczna migawka bazy przed każdą zmianą schematu.

## Acceptance Criteria
- [x] Kopia z prawdziwymi danymi odtworzona na **drugim** urządzeniu (emulator): ten sam odcisk i te same liczby. — *Verification → Data gate D2*:
      `a27902c2d1f15ef1` = ISSUE-004, osiem liczb = ISSUE-005 i [[RECON]], na jednorazowym emulatorze z wydaniem.
- [x] Przerwane odtworzenie nie rusza danych, które już były w aplikacji. — testy każdej odmowy i każdego kroku podmiany; emulator: zabicie
      w trakcie scryptu i między krokami.
- [x] Starsza kopia przechodzi przez zwykłe zmiany bazy; nowsza jest odrzucona z prośbą o aktualizację. — testy z syntetyczną v2.
- [x] Przed zmianą schematu powstaje migawka starej bazy; trzy ostatnie zostają. — `pre_update_snapshot_test`; start w `main.dart`.
- [x] **(5, dopisany przez `planning` 2026-12-15 z [[ADR-004-backup-format-and-history]] pkt 4 i *Technical Notes*; przyjęty przez autora na
      stopie #1)** Stan z wybranego dnia kopii odtworzony w aplikacji: skasowane spotkanie wraca, a odcisk danych = odcisk tego dnia w manifeście.
      — testy usługi i ekranu; emulator: 2026-12-14 → 1029 spotkań, odcisk dnia.

## Out of Scope
- Aktualizacja ze sklepu na telefonie → ISSUE-022.

## Technical Notes
- Wzór: `restore_service`, `restore_swap` i migawka z Grobinga.
- **Warunek wyjścia z etapu 1:** to zadanie zamknięte na prawdziwych danych, nie na wymyślonych.
- **Z [[ISSUE-006-backup]] (2026-12-15):** odtworzenie czyta format v1 z [[backup-format]]: `age(gzip(tar))`, `friendsheet.db`, stany dni
  `history/RRRR-MM-DD.db` i `history[]` w manifeście (dzień, schemat, odcisk). Gotowe w kodzie: odszyfrowanie w module `age`, `tar_reader.dart`
  (tylko zwykłe pliki, bezpieczne ścieżki, limit bajtów), `ReadOnlyDatabase` (stan czytany w swojej wersji, bez migracji). Do zrobienia: rozpakowanie
  gzipa przed tarem, odtworzenie **stanu z wybranego dnia** (warunek 3 ISSUE-006 sprawdzony dziś tylko na komputerze), blokada danych wspólna
  z kopią (`DataLock`), znacznik odtworzenia sprawdzany przez kopię w tle (`background_backup.dart` → komentarz), otwarcie pliku: `CopyDocuments`
  czyta pliki, a kanał kopii tylko pisze.

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Dotyka danych (odtworzenie, zmiana bazy)** — obowiązuje bramka „Dotyka danych” z `DEFINITION_OF_DONE.md`,
> a samo zadanie jest stopem „zawsze” z `autonomous-flow.md`. Specyfikacje od `ui` (2026-12-15): **nowa** [[odtworzenie]] (O1–O12, ⚠️ OPEN O3)
> i zmiany w [[stan-danych]] (#1a, D17). Makieta: `file:///C:/Users/user/AppData/Local/Temp/claude/s/281628492772/scratchpad/makieta-odtworzenie.html`
> (nietrwała). Kontrakt: [[backup-format]] v1, [[ADR-004-backup-format-and-history]]. Model: [[data-model]] → *Schema changes* („żadna zmiana
> schematu nie trafia na telefon z prawdziwymi danymi, zanim nie ma migawki sprzed zmiany”).
> Wzór z Grobinga (`{grobing}/grobing-code`): `lib/backup/restore_service.dart`, `restore_swap.dart`, `lib/app/restore_screen.dart` (jego ISSUE-009,
> decyzje D1–D4) i `lib/data/pre_update_snapshot.dart` (jego ISSUE-041).

### What we take from Grobing, and what differs
- **Bez zmian, poza nazwami:**
  - sprawdzenie kopii **przed** ruszeniem czegokolwiek: miejsce, plik klucza z hasłem (scrypt w osobnym wątku, limit work factor 20, plik ≤ 64 KiB),
    odszyfrowanie i rozpakowanie do prywatnego katalogu, sumy i rozmiary z manifestem, `integrity_check`, wersja, liczby, odcisk;
  - podmiana ze **znacznikiem jako punktem zatwierdzenia** (`restore.json`) i dokończeniem przy starcie, plik bazy zawsze razem ze swoim
    dziennikiem ([SQLite *Atomic Commit*](https://www.sqlite.org/atomiccommit.html), [*How To Corrupt* 1.3–1.4](https://www.sqlite.org/howtocorrupt.html));
  - starsza kopia przez zwykłe migracje aplikacji **w katalogu tymczasowym**, nowsza odrzucona;
  - D3 Grobinga: po odtworzeniu na świeżym telefonie kopia pisze dalej **tym samym kluczem do tego samego pliku**;
  - D4 Grobinga: ostrzeżenie i okno przy telefonie z danymi;
  - przeładowanie aplikacji na nowych danych bez restartu;
  - migawka bazy przed migracją, trzy najnowsze (warunek 4).
- **Inaczej:**
  - **dwa kroki zamiast jednego** ([[odtworzenie]] O1): „Otwórz kopię” sprawdza i pokazuje zawartość, a „Odtwórz stan z …” zastępuje dane.
    Listę dni zna się dopiero po odszyfrowaniu;
  - **stan z wybranego dnia** (warunek 5): `history/<dzień>.db` z kopii, sprawdzony odciskiem z `history[]`;
  - **stany dni po odtworzeniu** trafiają do telefonu (niżej, *Technical choices*). W Grobingu ich nie ma;
  - **gzip** w kopii, więc rozpakowane bajty są kilka razy większe od pliku. Budżet miejsca liczy się inaczej niż w Grobingu D2 (niżej);
  - wejście z menu ⋮ ekranu startowego, a nie z „Stanu danych” (O2, lekcja Grobinga z ISSUE-022). Wygląd domyślny Material;
  - **bez notki przekazania**, więc w tekstach nie ma odsyłaczy do niej.

### Scope diff vs the task (to accept at stop #1)
- **+ warunek 5** (stan z wybranego dnia). W zakresie z ADR-004 pkt 4 i *Technical Notes*, a dotąd bez warunku.
- **+ D3 Grobinga:** po odtworzeniu na świeżym telefonie kopia działa dalej bez nowej konfiguracji. Bez tego po zmianie telefonu powstałby nowy
  klucz, a stary plik klucza po cichu przestałby otwierać nowe kopie.
- **+ wejście ⋮ → „Odtwórz z kopii”** i komunikat po odtworzeniu na „Stanie danych” (#1a). Bez nich nie da się tego zrobić ani zobaczyć.
- **+ przeładowanie aplikacji po odtworzeniu** — ta sama funkcja podmiany działa po odtworzeniu i przy starcie po awarii.

### Decisions for stop #1
**✅ Autor przyjął plan 2026-12-15 („przyjmuję plan, buduj”): D1 = (B) arkusz „Stan z dnia”, D2 = (a) prawdziwa kopia z narzędzia na komputerze,
odtworzona raz na jednorazowym emulatorze, D3 = (A) bez migawki zastąpionych danych; warunek 5 i zmiany zakresu wyżej przyjęte; decyzje
projektowe O1–O12 i D17 bez poprawek.**

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Jak wybierasz dzień** (⚠️ OPEN O3 z [[odtworzenie]], warianty na makiecie) | (B) po otwarciu kopii od razu najnowszy stan z liczbami obok telefonu; wiersz „Stan z dnia ⌄” otwiera arkusz z dniami i liczbami (spotkania, notatki, osoby) · (A) wszystkie dni od razu na ekranie jako lista z wyborem, pod nią tabela i przycisk | **(B).** Najczęstsze odtworzenie, czyli nowy telefon, chce najnowszego stanu i omija listę. Starszy dzień, potrzebny przy zepsutych danych, kosztuje 2 dotknięcia więcej. W (A) przycisk stoi pod listą do 30 dni |
| D2 | **Bramka „Dotyka danych”: prawdziwa kopia odtworzona na drugim urządzeniu** (warunek 1) | (a) **narzędzie na komputerze** robi z kopii z 2026-12-14 plik kopii **testowym kluczem i hasłem** (ten sam kod Darta co telefon, jak ISSUE-006 D2). Pliki trafiają do Pobranych **jednorazowego emulatora**, a `qa` odtwarza je przez ekran i z tekstu ekranu odczytuje liczby i odcisk, **bez zrzutów**. Potem emulator jest usuwany w całości · (b) jak (a), ale plik kopii robi sama aplikacja na drugim jednorazowym emulatorze (najpierw wczytanie kopii pierwszej wersji, potem „Zrób kopię teraz”). Prawdziwe dane leżą wtedy na dwóch emulatorach · (c) tylko na komputerze, bez emulatora. Nie spełnia warunku 1 („drugie urządzenie”) | **(a).** Tylko tak warunek 1 przechodzi na prawdziwych danych przy jednej ekspozycji. Zapis kopii na Androidzie jest już sprawdzony w ISSUE-006, a tu dowodem jest odtworzenie. Zabezpieczenia jak w ISSUE-005: 0 kont Google na emulatorze, żadnego zrzutu, `pm clear` i usunięcie emulatora po przejściu, logcat sprawdzony listą blokady (sama liczba trafień). **Czego to nie zabezpiecza:** usunięte pliki mogą zostać w obrazie dysku emulatora na tym komputerze |
| D3 | **Co z danymi, które odtworzenie zastępuje** ([[odtworzenie]] O6) | (A) **nic nie zostaje** (Grobing D4): uwaga, okno „Zastąpić dane w telefonie?” i zdanie „Tego nie da się cofnąć” · (B) **migawka zastąpionych danych w telefonie**, tym samym mechanizmem co warunek 4 (3 najnowsze). Dziś nie da się jej otworzyć z ekranu: tylko poprawioną wersją aplikacji albo na komputerze z buildu testowego. Zdanie zmienia się na „Dane z telefonu zostaną w nim jako migawka”. Koszt ok. 0,2 dnia | **(A).** Najczęstszy przypadek to pusty telefon, który nie ma czego stracić. Przy pomyłce z dniem stan sprzed odtworzenia i tak zostaje: w pliku kopii w Dysku do następnej kopii w tle (ok. 10 min) i w stanach dni z poprzednich dni (niżej, *Stany dni*). (B) obiecuje cofnięcie, którego ekran nie umie zrobić. **Co obali:** pierwsza pomyłka z dniem na prawdziwym telefonie → (B) i przycisk „Cofnij odtworzenie” jako osobne zadanie |

**Decyzje projektowe z [[odtworzenie]] i [[stan-danych]] (sprzeciw = poprawka na stopie):**
- O1 — dwa kroki;
- O2 / D17 — wejście z ⋮, nie ze „Stanu danych”;
- O4 — osiem liczb „w kopii” obok „w telefonie”, z ≠ tylko przy telefonie z danymi;
- O5 — trzy liczby przy każdym dniu w arkuszu;
- O6 — uwaga i okno tylko przy danych w telefonie;
- O7 — komunikat #1a do wyjścia z ekranu;
- O8 — plik pierwszej wersji wskazuje „Wczytaj kopię”;
- O9 — uszkodzony stan dnia jest wygaszony;
- O10 — hasło znika po otwarciu, a „Wybierz inne pliki” usuwa rozpakowaną kopię;
- O11 — „wstecz” zablokowane w trakcie kroków;
- O12 — migawka przed migracją bez elementu na ekranie.

**Przed czym się chronimy?**
- **Zgubiony albo zepsuty telefon** → odtworzenie na nowym. Kopia działa dalej tym samym kluczem (D3 Grobinga).
- **Zepsute dane** (pomyłka, zły import, błąd aplikacji) → stan z dnia sprzed zepsucia, nawet gdy kopia zepsutych danych już nadpisała plik.
- **Zły albo uszkodzony plik, złe hasło, cudzy klucz, kopia z nowszej aplikacji** → odmowa **przed** zmianą czegokolwiek, „Dane w telefonie są
  nietknięte”.
- **Przerwanie w połowie** (zabita aplikacja, wyczerpana bateria) → stare dane albo nowe, nigdy żadne.
- **Kopia w tle w trakcie odtworzenia** → blokada danych i znacznik; kopia w tle nie czyta danych w połowie podmiany.
- **Wyciek hasła albo klucza** → hasło nigdy nie jest zapisywane i znika z ekranu po otwarciu. Klucz prywatny nie wychodzi z wątku, który
  otwiera kopię. Logi i komunikaty nie zawierają ścieżek ani danych.
- **Migracja, która zepsuje dane** (warunek 4) → migawka bazy sprzed zmiany, trzy najnowsze.

**Przed czym nie:**
- odtworzeniem złego dnia po świadomym „Zastąp dane” (D3 = A);
- zmianami, których nie ma w żadnej kopii;
- dwoma żywymi telefonami piszącymi do jednego pliku (znane z Grobinga, *Known limits*);
- bazą, której aplikacja nie umie otworzyć przy starcie: wtedy aplikacja staje, zanim pokaże menu (ISSUE-004), więc odtworzenia też nie ma.

### Technical choices (not for decision)
- **Dwa kroki w usłudze** (`lib/backup/restore_service.dart`):
  - `open(plik kopii, plik klucza, hasło)` → zawartość kopii: manifest, dni z liczbami i odciskami, katalog z rozpakowaną kopią;
  - `restore(zawartość, dzień)` → wynik dla #1a;
  - `discard(zawartość)` → usuwa rozpakowaną kopię.

  **Blokada danych** jest brana w każdym kroku osobno i zwalniana między nimi. Ekran między krokami może stać dowolnie długo i nie może przez
  ten czas wstrzymywać kopii w tle. Kopia w tle czyta tylko żywą bazę, nie katalog tymczasowy.
- **Katalog tymczasowy** `restore-staging/` leży w katalogu danych aplikacji, nie w cache. To ten sam system plików, więc `rename` działa, a
  system go nie wyczyści. Zawiera:
  - `opened/` — rozpakowana kopia po kroku 1;
  - `new/` — to, co wejdzie na miejsce danych, budowane w kroku 2: `friendsheet.db` wybranego stanu, `media/`, `history/`, ewentualnie `backup.json`.

  Bez znacznika start aplikacji usuwa `restore-staging/` (zabita aplikacja w kroku 1, między krokami albo przed zatwierdzeniem). Kopia w tle
  **nigdy** go nie usuwa: aplikacja może właśnie być w kroku 2.
- **Budżet miejsca (gzip):**
  - przed pobraniem: wolne ≥ rozmiar pliku + 200 MB zapasu;
  - w trakcie rozpakowania licznik bajtów `tar_reader` ma budżet `wolne − rozmiar pliku − 200 MB`. Przekroczenie → odmowa i sprzątanie.

  Bez sztywnego sufitu w GB: Grobing D2 wyjaśnia, dlaczego broni się wolnym miejscem. Zaszyfrowana kopia znika zaraz po odszyfrowaniu.
- **Sprawdzenie przy otwieraniu** (krok 5 na ekranie):
  - `format_version` ≤ 1 i `schema_version` ≤ wersja aplikacji, inaczej „Kopia pochodzi z nowszej wersji Friendsheet…”;
  - lista plików, rozmiary i SHA-256 = manifest, także każdy `history/*.db`;
  - bieżąca baza: `integrity_check`, `user_version`, liczby i odcisk = manifest.

  **Krok 6, liczby dni:** każdy stan otwarty tylko do odczytu (`ReadOnlyDatabase`), `quick_check` i trzy liczby. Błąd oznacza „stan uszkodzony” (O9).
  Liczenie zmierzone w kroku 0. **Ponad ok. 3 s** dla 30 stanów → arkusz pokazuje same daty (O5).
- **Odtwarzany plik:**
  - najnowszy stan → `friendsheet.db` z kopii, sprawdzony `data_fingerprint`;
  - starszy dzień → `history/<dzień>.db`, w kroku 2 sprawdzony: `integrity_check` i odcisk = `history[].data_fingerprint`. Odcisk liczy się
    z plikami zdjęć z tej kopii, dokładnie tak jak przy zapisie ([[backup-format]]).

  Stan w starszej wersji schematu przechodzi migracje aplikacji (`FriendsheetDatabase`) w `new/`: potem wersja = aplikacji, `integrity_check`
  i liczby każdej tabeli bez zmian. Na żywej bazie migracja nigdy się nie uruchamia.
- **Stany dni po odtworzeniu** (pytanie `ui`): `new/history/` = **suma stanów z telefonu i z kopii**. W tym samym dniu wygrywa kopia, a zostaje
  30 najnowszych dni. Dlaczego:
  - świeży telefon dostaje 30 dni historii, więc następna kopia w tle nie zetrze ich z Dysku;
  - ten sam telefon nie traci żadnego swojego dnia;
  - w tym samym dniu kopia, bo nowy telefon mógł zrobić kopie pustej bazy przed odtworzeniem.

  Dzisiejszy stan i tak zastąpi następna kopia, już z odtworzonymi danymi.
- **Kopia po odtworzeniu** (D3 Grobinga):
  - telefon z konfiguracją → bez zmian (`backup.json` zostaje);
  - świeży telefon, gdy dostawca pozwala pisać do pliku (`FLAG_SUPPORTS_WRITE`) i przyjmuje trwałe uprawnienie → `new/backup.json` z kluczem
    publicznym z pliku klucza i adresem tego pliku;
  - inaczej → „nie skonfigurowana”.

  Trzy zdania #1a. Po odtworzeniu dane się zmieniły, więc start po przeładowaniu zamawia kopię w tle jak zwykle.
- **Podmiana** `lib/backup/restore_swap.dart` z Grobinga. Pozycje: `friendsheet.db` (z `-journal`, `-wal`, `-shm`), `media/`, `history/`,
  `backup.json`, tylko gdy jest w `new/`. Folder `pre-update/` i ustawienia spoza tej listy nie są ruszane.
- **Start** (`lib/main.dart`), w tej kolejności:
  1. `completePendingRestore`;
  2. migawka przed migracją;
  3. otwarcie bazy.

  Kopia w tle (`background_backup.dart`): znacznik jest → `done` przed punktem 3 jej listy, więc dokończenie zostawia aplikacji.
- **Migawka przed migracją** (`lib/data/pre_update_snapshot.dart` z Grobinga ISSUE-041):
  - `pre-update/friendsheet-vN.db` obok bazy, `VACUUM INTO` do `.partial` i zmiana nazwy, 3 najnowsze wersje;
  - jedna linia w logach bez danych (`FRIENDSHEET_SNAPSHOT vN -> vM <bajty> B`);
  - tylko przed migracją przy starcie. Odtworzenie migruje w `new/`, więc jego dane przychodzą już w bieżącej wersji;
  - poza kopią, znacznikiem zmian, odciskiem i podmianą.

  Dziś schemat to v1, więc migawka na telefonie nie powstaje. Sprawdzają ją testy z syntetyczną v2.
- **Kanał otwierania plików** (`CopyDocuments.kt` / `copy_documents.dart`):
  - okno „Otwórz” prosi o odczyt, zapis i trwałość uprawnienia;
  - `documentInfo` mówi też, czy plik da się zapisać;
  - dochodzi `freeSpace` (`StatFs` katalogu danych).

  Trwałe uprawnienie bierze tylko odtworzenie, dla pliku kopii (`BackupDocuments.keepAccess`). Wczytanie kopii pierwszej wersji działa
  jak dotąd.
- **Przeładowanie:** `FriendsheetApp` umie zamknąć bazę, wywołać `completePendingRestore` i otworzyć nową bazę z nowym `BackupService`.
  Na starcie ma dwie trasy: ekran startowy i „Stan danych” z komunikatem. Grobing: wersja z `onGenerateInitialRoutes` padała na asercji
  w debug, więc trzeba to sprawdzić na emulatorze.
- **Bez nowych zależności i uprawnień.** `aapt` na wydaniu bez `INTERNET`.

### Steps (dev)
0. **Falsyfikatory (≤ 1 h), przed resztą:**
   - **drugie urządzenie:** wymyślona kopia z `Medium_Phone_API_36.1` (Pobrane) → `adb pull` → nowy AVD `Friendsheet_Restore` (tylko
     wymyślone dane, 0 kont Google) → `adb push` do Pobranych → okno „Otwórz” ją pokazuje, `readFile` daje bajty o tym samym SHA-256, rozmiar
     znany, zapis i trwałe uprawnienie przyjęte. Odczyt nie przechodzi → **STOP**. Zapis albo trwałość nie przechodzi → D3 Grobinga w wariancie
     „nie skonfigurowana”, zapisane w raporcie;
   - **czas liczb dni:** 30 stanów w rozmiarze prawdziwej bazy (`tool/write_fake_copy.dart --full`) na emulatorze → wypisany czas. Ponad ok. 3 s → O5
     w wariancie „same daty”.
1. Kanał otwierania plików: zapis, trwałość, `freeSpace` (Kotlin i Dart).
2. `lib/backup/restore_swap.dart` z Grobinga, z pozycjami wyżej.
3. `lib/backup/restore_service.dart`: `open` (kroki 1–6 z [[odtworzenie]]), `restore` (migracja w `new/`, suma stanów dni, D3, znacznik,
   podmiana), `discard`; komunikaty z listy [[odtworzenie]], bez ścieżek i hasła.
4. `lib/data/pre_update_snapshot.dart`; `lib/main.dart`: dokończenie odtworzenia → migawka → otwarcie bazy.
5. `lib/backup/background_backup.dart`: znacznik → koniec bez kopii.
6. `lib/app/friendsheet_app.dart` (przeładowanie, trasy startowe), `lib/app/start_screen.dart` (⋮ → „Odtwórz z kopii”), **nowy**
   `lib/app/restore_screen.dart` według [[odtworzenie]] element po elemencie i stan po stanie, `lib/app/data_state_screen.dart` (#1a).
7. `tool/backup_check.dart`: `fake <folder>` — wymyślona kopia z 12 dniami, w ostatnim część spotkań usunięta (scenariusz z makiety), testowy
   klucz i hasło. `restore <plik kopii> <plik klucza>` — ta sama usługa na komputerze do pustego katalogu; wypisuje tylko liczby, odcisk
   i „zgodne / niezgodne”.
8. README `friendsheet-code`: *Kopia zapasowa* → *Odtworzenie* (trzy rzeczy, dwa kroki, co jest sprawdzane, znacznik i dokończenie przy starcie,
   stany dni po odtworzeniu, kopia po odtworzeniu) i *Migawka przed zmianą bazy*.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 Prawdziwa kopia na drugim urządzeniu: ten sam odcisk i liczby | test: wymyślone dane → `setUp` (scrypt 18) → kopia → `open` + `restore` do pustego katalogu → odcisk i liczby = źródło · test widżetu: ⋮ → „Odtwórz z kopii” → pliki, hasło → „Otwórz kopię” → „Odtwórz stan z …” → aplikacja otwiera się od nowa na „Stanie danych” z #1a i odciskiem źródła · emulator: `Medium_Phone` → plik → `Friendsheet_Restore`, odcisk zgodny · **D2: prawdziwa kopia z 2026-12-14 → odcisk `a27902c2d1f15ef1` = ISSUE-004, liczby = RECON** |
| 2 Przerwane odtworzenie nie rusza danych | po jednym teście na każdą odmowę z listy [[odtworzenie]] (złe hasło, cudzy klucz, plik kopii jako plik klucza, JSON pierwszej wersji, zmieniony bit, ucięty plik, tar z `../` / dowiązaniem / nieznanym plikiem / duplikatem, SHA-256 ≠ manifest, odcisk ≠, uszkodzona baza, nowsza wersja, za mało miejsca, rozmiar nieznany ponad budżet, blokada zajęta) — **w każdym:** odcisk żywych danych bez zmian, baza otwarta, bez katalogu tymczasowego i znacznika · `restore_swap`: przerwanie po **każdym** kroku podmiany i w trakcie samego dokończenia → przy starcie nowe dane; przed znacznikiem → stare; dziennik starej bazy nigdy przy nowej · aplikacja zabita między krokami → start usuwa `restore-staging/`, dane bez zmian · kopia w tle przy znaczniku → koniec bez kopii, `restore-staging/` nietknięty · emulator: aplikacja zabita w trakcie „Otwieram plik klucza…” → po starcie ten sam odcisk |
| 3 Starsza przez zmiany bazy, nowsza odrzucona | test z syntetyczną klasą bazy v2 (dodana kolumna i krok migracji): kopia v1, także stan dnia v1 → `user_version` 2, liczby bez zmian, `integrity_check` ok · migracja, która nie dochodzi do v2 → odmowa „przenieść”, telefon nietknięty · `schema_version` 2 przy aplikacji v1 i `format_version` 2 → „Kopia pochodzi z nowszej wersji Friendsheet…” · test widżetu: zdanie #19 przy starszej wersji |
| 4 Migawka przed zmianą schematu, trzy ostatnie | test z wersją aplikacji 2: baza v1 → `pre-update/friendsheet-v1.db` z odciskiem bazy sprzed migracji; cztery kolejne wersje → zostają 3 najnowsze; resztka `.partial` usunięta; brak bazy, wersja 0 albo bieżąca → nic · `pre-update/` poza kopią, znacznikiem zmian i podmianą · start w `main.dart`: migawka przed otwarciem bazy |
| 5 Stan z wybranego dnia | test: dzień 1 wymyślone spotkanie → kopia; dzień 2 usunięte → kopia; `open` → 2 dni z liczbami; `restore(dzień 1)` → spotkanie jest, odcisk = `history[dzień 1]` · stan uszkodzony → wygaszony, reszta działa · suma stanów: świeży telefon dostaje wszystkie dni kopii; telefon z własnymi dniami zachowuje te spoza kopii, w tym samym dniu wygrywa kopia, zostaje 30 · emulator: `tool/backup_check.dart fake` → arkusz z 12 dniami → dzień sprzed usunięcia → spotkania wracają |
| (bramka danych) | przerwanie (wyżej) · prawdziwa kopia według D2 · migawka (warunek 4) · `aapt`: bez `INTERNET` i bez nowych uprawnień |

### When the task touches data
- **Przerwanie w połowie:**
  - **krok 1 (otwieranie) i czas między krokami:** dane w telefonie nie są ruszane, wszystko dzieje się w `restore-staging/`. Zabita aplikacja →
    start usuwa katalog. Odmowa → katalog usunięty od razu;
  - **krok 2 przed znacznikiem** (migracja, suma stanów, `backup.json` w `new/`): to samo;
  - **po znaczniku:** podmiana idzie w przód przy każdym starcie, plik po pliku, każdy krok można powtórzyć. Na każdym etapie są stare dane
    albo nowe, nigdy żadne. Stara baza nigdy nie dostaje cudzego dziennika;
  - **kopia w tle w tym czasie:** blokada w każdym kroku, a przy znaczniku kopia w tle kończy bez kopii.
- **Migracja i migawka:** schemat bez zmian (v1). Zadanie **buduje** migawkę przed migracją (warunek 4), więc reguła z [[data-model]] → *Schema
  changes* ma od dziś mechanizm. Migracje kopii idą wyłącznie w katalogu tymczasowym.
- **Prawdziwa kopia:** D2. Przy (a):
  1. `tool/backup_check.dart write` na kopii z 2026-12-14 tworzy plik kopii i plik klucza (hasło testowe) w folderze pod `personal_data_dir`;
  2. nowy AVD `Friendsheet_Real` (0 kont Google, sprawdzone przed wgraniem: wypisana sama liczba) dostaje oba pliki przez `adb push`;
  3. odtworzenie przez ekran;
  4. odcisk i liczby z tekstu ekranu (`uiautomator`), wypisane same;
  5. `pm clear`, pliki usunięte, emulator usunięty, folder w `personal_data_dir` usunięty (wypisana liczba plików);
  6. logcat sprawdzony listą blokady (sama liczba trafień), potem usunięty.
- **„Przed czym się chronimy?”** — wyżej, przy decyzjach.

### Verification steps
**Agent (emulatory `Medium_Phone_API_36.1` i nowy `Friendsheet_Restore`, wymyślone dane; jeden emulator naraz, jak w Grobingu):**
1. `dart format` → `flutter analyze` → `flutter test`.
2. Wydanie: `aapt dump permissions` bez `INTERNET` i bez nowych uprawnień.
3. Dwa urządzenia: kopia z `Medium_Phone` → `Friendsheet_Restore` (pusty telefon, bez okna) → odcisk = źródło; „Zrób kopię teraz” po
   odtworzeniu pisze do tego samego pliku (D3 Grobinga).
4. Złe hasło → odmowa; JSON pierwszej wersji jako plik kopii → komunikat O8; aplikacja zabita w trakcie otwierania → dane bez zmian.
5. Kopia `fake` z 12 dniami na telefonie z danymi → arkusz → dzień sprzed usunięcia → uwaga, okno → spotkania wracają, #1a.
6. Zmierzony czas otwierania (scrypt) i liczb dni.
7. Zrzuty, jasny i ciemny, tekst 200 %: stany z [[odtworzenie]] i #1a na [[stan-danych]].
8. Przegląd ekranów przez `ui` (subagent); usterki wracają do `dev`.
9. Bramka D2. Logcat bez awarii.

**Autor: odczucie (3), na emulatorze z wymyślonymi danymi:**
1. **Przepływ:** ⋮ → „Odtwórz z kopii” → dwa pliki z Pobranych → hasło → „Otwórz kopię” → „Odtwórz stan z …”. Czy na każdym kroku wiesz, co
   stanie się z danymi?
2. **Tempo:** czy otwieranie kopii (scrypt, do minuty) jest znośne, skoro zdarza się rzadko?
3. **Wygląd:** w arkuszu „Stan z dnia” — czy po liczbach od razu poznajesz dzień sprzed pomyłki?

### Closing (docs)
- **Kod:** pliki z kroków 1–8 i testy `qa`.
- **Vault:**
  - ten plik · `BACKLOG.md` · `CURRENT_STATE.md` (etap 1 zamknięty);
  - [[backup-format]] → *Known limits* (stany dni po odtworzeniu, dwa telefony) i *Evidence*;
  - [[ADR-004-backup-format-and-history]] → *Follow-ups*: pkt 4 zrobiony, dwa kroki;
  - [[data-model]] → *Schema changes*: migawka istnieje (`pre-update/`);
  - `05_DESIGN/odtworzenie.md` (nowy), `stan-danych.md`, `konfiguracja-kopii.md` od `ui`;
  - `DOC_MAP.md`: `odtworzenie.md` w wierszu `05_DESIGN/`.
- **Sprawdzian D2 ze [[stan-danych]]** („Wszystkie tabele”): `qa` zapisuje, czy lista była potrzebna przy odtworzeniu. Jeśli nie → zadanie na
  jej usunięcie (dopisek w wierszu ISSUE-008, gdzie i tak zmieniają się etykiety tej listy).
- **Dopiski:** wiersz ISSUE-022 — odtworzenie z prawdziwego Dysku na telefonie (pusty folder → wyszukiwarka okna) i czas otwierania na telefonie ·
  wiersz ISSUE-023 — po przejściu komunikat O8 wypada razem z „Wczytaj kopię”.

### What this plan does not give
- **Odtworzenia, gdy aplikacja nie umie otworzyć bazy przy starcie** — staje wcześniej (ISSUE-004). Tryb awaryjny to osobne zadanie, gdyby
  się zdarzyło.
- **Cofnięcia potwierdzonego odtworzenia** (D3 = A).
- **Scalania kopii z danymi w telefonie** — odtworzenie zastępuje całość. Jedno spotkanie ze starszego dnia wraca tylko razem z całym stanem tego dnia.
- **Zdjęć z dawnych dni** — kopia ma zdjęcia z dnia kopii ([[backup-format]]); do ISSUE-017 zdjęć nie ma.
- **Prawdziwego Dysku na drugim urządzeniu** — na emulatorach Pobrane; Dysk → ISSUE-022.
- **Docelowego wyglądu** (ISSUE-008).

## Dev report
> `dev`, 2026-12-15. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze lib tool` bez uwag, `dart format` zrobiony. Kod w `friendsheet-code`,
> niezacommitowany. Nowych zależności i uprawnień brak (`pubspec.yaml` bez zmian). Testy należą do `qa`.

### Step 0 — falsifiers
- **Kanał otwierania: ✅.** Wymyślona kopia z komputera (`tool/backup_check.dart fake`) przez `adb push` do Pobranych `Medium_Phone_API_36.1`,
  odczyt tymczasową sondą (usunięta po pomiarze):
  - SHA-256 odczytu = pliku na komputerze (`cbfc244348d8352c`);
  - `writable` = tak, trwałe uprawnienie przyjęte, `hasAccess` = tak → D3 Grobinga w wariancie podstawowym;
  - `freeSpace` = 2,38 GB.

  **Nauka:** dostawca podał **nieaktualny rozmiar**: 9858 B zamiast 2 324 067 B, bo `adb push` nadpisał plik, którego wpisu Android nie
  odświeżył. Budżet z rozmiaru dostawcy, jak w Grobingu D2, dałby fałszywą odmowę „za mało miejsca”. Stąd odstępstwo 1 niżej.
- **Czas liczb dni: ✅, O5 zostaje.** Emulator, build debug, 12 stanów w rozmiarze prawdziwej bazy: **0,09 s**, czyli dla 30 stanów
  ok. 0,2 s. Próg z planu to 3 s.

### What was built
| Plik (`friendsheet-code`) | Co |
|---|---|
| `lib/backup/restore_service.dart` (nowy) | `open` (kroki 1–6 z [[odtworzenie]]), `restore` (stan dnia sprawdzony odciskiem, migracja w `new/`, suma stanów dni, D3 Grobinga, znacznik i podmiana), `discard`; blokada danych w każdym kroku osobno; komunikaty z listy [[odtworzenie]] |
| `lib/backup/restore_swap.dart` (nowy) | z Grobinga: znacznik `restore.json`, podmiana w przód, `completePendingRestore`, `restorePending`; pozycje: `friendsheet.db` (z dziennikami), `media/`, `history/`, `backup.json` |
| `lib/data/pre_update_snapshot.dart` (nowy) | z Grobinga ISSUE-041: `pre-update/friendsheet-vN.db`, 3 najnowsze, linia `FRIENDSHEET_SNAPSHOT` w logach |
| `lib/main.dart` | `openAppData`: dokończenie odtworzenia → migawka → otwarcie bazy; to samo przy przeładowaniu |
| `lib/app/friendsheet_app.dart` | `AppData`, przeładowanie po odtworzeniu (`_generation`, trasy startowe: start + „Stan danych” z #1a) |
| `lib/app/start_screen.dart` | ⋮ → „Odtwórz z kopii” (O2) |
| `lib/app/restore_screen.dart` (nowy) | ekran według [[odtworzenie]]: fazy 1 i 2, arkusz „Stan z dnia” (O3 = B), uwaga i okno (O6), postęp, odmowy |
| `lib/app/restore_notice.dart` (nowy) | komunikat #1a i jego panel |
| `lib/app/data_state_screen.dart` | #1a nad „Danymi w aplikacji”; wspólne elementy wyniesione do `data_rows.dart` |
| `lib/app/data_rows.dart` (nowy) | `LabelValueRow`, `SectionHeader`, `CountsTable` (dwie dowolne kolumny), `formatLocal`, `daysAgo`, przeniesione bez zmiany zachowania |
| `lib/backup/background_backup.dart` | znacznik odtworzenia → koniec bez kopii; katalogu tymczasowego nie rusza |
| `lib/import/copy_documents.dart`, `CopyDocuments.kt` | `documentInfo.writable` (`FLAG_SUPPORTS_WRITE`), `freeSpace` (`StatFs`) |
| `tool/backup_check.dart` | `write … [hasło]` dokłada plik klucza chroniony testowym hasłem; `fake` to wymyślona kopia z 12 dniami (scena z makiety) |
| `README.md` | *Odtworzenie*, *Migawka przed zmianą bazy*, nowe polecenia narzędzia |

### Deviations from the plan
1. **Budżet miejsca bez rozmiaru od dostawcy** (z kroku 0):
   - wczesna odmowa tylko wtedy, gdy znany rozmiar + 200 MB > wolne;
   - odczyt do `wolne − 200 MB`;
   - rozpakowanie do `wolne − 200 MB − bajty przeczytane`.

   Wiersz „Plik kopii” w fazie 1 pokazuje rozmiar od dostawcy, a w fazie 2 rzeczywisty.
2. **Brak polecenia `tool/backup_check.dart restore`** (krok 7). Usługa używa typów kanałów Fluttera (`PlatformException`), a `dart run`
   nie ładuje Fluttera. Tę samą usługę na komputerze uruchamia `flutter test` (sprawdzone niżej). Do bramki D2 wystarcza `write … <hasło>`.
3. **Falsyfikator na `Medium_Phone_API_36.1`, nie na nowym AVD.** Wolne było 1,3 GB RAM przy działającym emulatorze, którego nie
   uruchamiałem, więc go nie zatrzymywałem. Plik powstał na komputerze, więc ten emulator był dla niego „drugim urządzeniem”. AVD
   `Friendsheet_Restore` jest założony (obraz jak `Medium_Phone`), ale jeszcze nieuruchomiony: czeka na sprawdzenie dwóch urządzeń przez `qa`.
4. **Wspólne elementy w `data_rows.dart`** (refaktor bez zmiany zachowania „Stanu danych”). `CountsTable` nazywa swoje kolumny, więc
   ekran odtworzenia nie powiela tabeli.
5. **Drobne zmiany na ekranie** (do przeglądu `ui`):
   - „dziś” stoi pod datą, wyrównane do prawej, zgodnie z uwagą z przeglądu ISSUE-006 (wiersz ISSUE-008);
   - twarde spacje w „w telefonie” w cudzysłowie, w „2,2 MB” i w parach „notatki 286” w arkuszu: przy tekście 200% łamały się;
   - wiersz „Stan z dnia” daje wartości do 60% szerokości, jak `LabelValueRow`: przy połowie szerokości data łamała się;
   - cudzysłowy „…” zamiast »…« w komunikatach O8 i #4. W specyfikacji »« stoją tylko dlatego, że cały tekst jest tam ujęty w cudzysłów.
6. **Dwa nowe komunikaty w tonie listy:** „Otwarta kopia zniknęła z telefonu. Otwórz kopię jeszcze raz.” (pliki rozpakowane w kroku 1
   usunięte przed krokiem 2) i „Stan z tego dnia jest uszkodzony — wybierz inny dzień.” (O9 przy samym odtwarzaniu).
7. **Wydanie na `Medium_Phone` odinstalowane:** podpis debug ≠ wydanie. Ten emulator miał tylko wymyślone dane z ISSUE-006.

### Smoke checks (dev)
- **Komputer** (`flutter test` na skrypcie w katalogu tymczasowym sesji, poza repo, wymyślone dane):
  - świeży telefon → otwarcie (3,8 s, z czego scrypt ok. 3 s) → 12 dni, najnowszy 1012 spotkań, 2026-12-14 1029 → odtworzony 2026-12-14:
    odcisk = manifest (`83a473fe9064fc6c`), D3 `continued`, `backup.json` jest, 12 stanów w `history/`, bez `restore-staging/`;
  - ten sam telefon z kopią → złe hasło („Złe hasło albo to nie jest plik klucza.”) i JSON pierwszej wersji (O8): odmowy bez resztek →
    najnowszy stan: `kept`, odcisk zgodny;
  - migawka: baza v1 przy aplikacji v2 → `pre-update/friendsheet-v1.db` z danymi; po kolejnych wersjach zostają v3, v4, v5; przy bieżącej
    wersji nic;
  - kopia w tle przy znaczniku → `done`, `restore-staging/opened` nietknięty.
- **Emulator `Medium_Phone_API_36.1`**, build debug, wymyślona kopia z 12 dniami w Pobranych, hasło testowe:
  - menu ⋮: dwie pozycje po 48 dp;
  - pusty telefon (`pm clear`) → faza 1 → otwarcie → faza 2: kolumna „w telefonie” z zerami, **bez ≠**, bez uwagi i bez okna →
    „Odtwórz stan z 2026-12-15” → 6,1 s → „Stan danych” z #1a, odcisk `2e61284c88c24bc1` w komunikacie = niżej, „Kopia działa dalej tym
    samym kluczem…”;
  - D3: „Zrób kopię teraz” po odtworzeniu nadpisuje **ten sam** plik w Pobranych (16:30 → 16:45), w kopii 12 dni;
  - telefon z danymi → arkusz (12 dni z liczbami, 72 dp na wiersz) → 2026-12-14 → ≠ przy spotkaniach, uwaga → okno: „Anuluj” nic nie
    zmienia, „Zastąp dane” → 1029 spotkań, odcisk `83a473fe9064fc6c`, „Kopia działa jak dotąd…”; „wstecz” → ekran startowy;
  - kopia w tle po odtworzeniu zrobiła się sama, z dopiskiem „(w tle)”;
  - **czasy kroków** (debug): scrypt 28,8 s · pobranie 0,3 s · odszyfrowanie i rozpakowanie 1,5 s · sprawdzenie 0,3 s · liczby dni 0,09 s;
  - **przerwania:** aplikacja zabita w trakcie scryptu i między krokami → start usuwa `restore-staging/` (razem z kopią pliku klucza),
    a odcisk danych jest bez zmian;
  - złe hasło → odmowa z „Dane w telefonie są nietknięte.”; JSON pierwszej wersji jako plik kopii → komunikat O8;
  - tryb ciemny (arkusz, faza 2, okno, #1a) i tekst 200% (faza 1, tabela, arkusz) — zrzuty w katalogu tymczasowym sesji. Po zrzutach
    rozmiar tekstu i tryb emulatora przywrócone.

### For qa
- **Cztery pliki testów się nie kompilują:** `FakeCopyDocuments` w `test/support/fake_documents.dart` nie ma nowej metody `freeSpace`, a nowe
  pole `DocumentInfo.writable` ma domyślną wartość. Dotyczy: `app/backup_section_test`, `app/data_state_screen_test`, `app_start_test`,
  `import/import_from_document_test`. Reszta: **232 przechodzą**.
- **Zaczepy do testów:**
  - `RestoreService(schemaVersion:, openDatabase:)` — syntetyczna v2 do warunku 3;
  - `commitRestore` / `completePendingRestore(onStep:)` — kroki `marker`, `aside:<pozycja>`, `in:<pozycja>`, `committed`; rzucenie
    z `onStep` symuluje przerwanie;
  - `restorePending`;
  - `takePreUpdateSnapshot(currentVersion:, keep:)`.
- **Stan emulatorów:**
  - `Medium_Phone_API_36.1` działa z buildem debug; dane wymyślone, z ostatniego odtworzenia (2026-12-13, 1027 spotkań); kopia
    skonfigurowana do `Download/friendsheet-kopia.age`;
  - w Pobranych `friendsheet-kopia.age` (nadpisywany przez kopie telefonu) i `friendsheet-klucz.age` (z `fake`, hasło testowe
    `probnehaslo`) oraz pliki JSON pierwszej wersji z ISSUE-005;
  - AVD `Friendsheet_Restore` założony, jeszcze nieuruchomiony. Dwa emulatory naraz nie zmieszczą się w RAM.
- **Pułapki emulatora:**
  - `adb push` na istniejącą nazwę zostawia w oknie wyboru stary rozmiar. Nowy plik wgrywaj pod nową nazwą;
  - hasło przez `adb input text` tylko małymi literami ASCII;
  - pole hasła nie ma tekstu w drzewie `uiautomator`, więc szukaj go po klasie `EditText`.
- **Bramka D2:** `dart run tool/backup_check.dart write <kopia z 2026-12-14> <folder pod personal_data_dir> <testowe hasło>` daje oba pliki dla
  ekranu. Odcisk oczekiwany: `a27902c2d1f15ef1` (ISSUE-004).
- **Nie sprawdzone przez `dev`:** ścieżka migracji (warunek 3) na syntetycznej v2 · przerwanie **po** znaczniku (tylko testy) · `aapt` na
  wydaniu · dwa urządzenia na `Friendsheet_Restore` · bramka D2 · stan „błąd odczytu danych w telefonie” na ekranie.

### After the ui review (2026-12-15)
- **U1:** po odtworzeniu na świeżym telefonie „Stan danych” mówił „kopii jeszcze nie było” i pokazywał czerwoną uwagę, choć #1a mówił, że kopia
  działa dalej. Ta sama rozbieżność była przy „ok” na stopie #2 w Grobingu (jego ISSUE-009). Teraz `backup.json` przy kontynuacji kopii
  zapisuje:
  - ostatnią udaną kopię = chwilę powstania kopii, z której odtworzono;
  - liczbę stanów i najstarszy dzień z manifestu (nowe pola `OpenedBackup.stateCount` i `oldestDay`);
  - bez znacznika danych, więc kopia w tle nadal przychodzi po zwykłej ciszy, a do tego czasu plik w Dysku trzyma stan sprzed odtworzenia
    (D3 = A).
- **U2:** dotknięcie zaznaczonego dnia nie zamykało arkusza, bo lista wyboru pomija dotknięcie zaznaczonego wiersza. Teraz zamyka go z tym
  samym wyborem.
- **Drobiazgi z przeglądu:**
  - zniknięta otwarta kopia (`RestoreOpenedGone`) → powrót do fazy 1 z komunikatem, pliki zostają;
  - dzień odrzucony dopiero w kroku 2 (`RestoreDayDamaged`) jest od tej chwili wygaszony w arkuszu, a jego przycisk nieaktywny;
  - #14 liczy stany z manifestu.

  Pozostałe drobiazgi przeglądu idą do ISSUE-008: kolor dopisku „najnowszy”, jednoliterowe słowa na końcu linii, łącznik w nazwie pliku
  przy 200 %.

## Verification
> `qa`, 2026-12-15. Dowody sprawdzone **niezależnie od deklaracji `dev`**: testy napisane od nowa (skrypty próbne `dev` zostały poza repo),
> złośliwe kopie budowane w testach z kopii zapisanej kodem aplikacji (otwarcie → zmiana → szyfrowanie tym samym kluczem). Flutter 3.41.1.

### Automated (`flutter test`: 373 passed · `flutter analyze`: no issues · `dart format`: clean)
| Warunek | Test | Wynik |
|---|---|---|
| 1 Ten sam odcisk i liczby na drugim urządzeniu | `test/backup/restore_service_test.dart` → *condition 1*: **pełna droga z konfiguracją aplikacji** (`BackupService.setUp`, scrypt 18) → otwarcie i odtworzenie na świeżym telefonie: kroki w kolejności, blokada wolna między krokami, odcisk i liczby wszystkich tabel = źródło, w katalogu danych tylko `friendsheet.db`, `media`, `history`, `backup.json` · telefon z innymi danymi dostaje dane kopii w całości · nieaktualny rozmiar od dostawcy (9858 B) nie zatrzymuje odtworzenia | ✅ 3 |
| 1 na ekranie | `test/app/restore_screen_test.dart`: całą aplikacją ⋮ → „Odtwórz z kopii” (pod „Stanem danych”) → pliki, hasło („Otwórz kopię” nieaktywny bez hasła) → faza 2 bez ≠ i bez uwagi na pustym telefonie, pole hasła znika → „Odtwórz stan z …” bez okna → aplikacja otwiera się od nowa na „Stanie danych” z #1a, odcisk w komunikacie = odcisk wiersza = kopia, „Kopia działa dalej…”, „wstecz” na ekran startowy | ✅ |
| 2 Przerwane odtworzenie nie rusza danych | `restore_service_test` → *condition 2*, po jednym teście: złe hasło · klucz innej kopii · plik kopii jako plik klucza · tekst jako plik klucza · work factor 21 · JSON pierwszej wersji (O8) · tekst jako plik kopii · zmieniony bit · ucięty plik · archiwum bez gzipa · nieznany plik w archiwum · plik zmieniony po sumie · zły odcisk w manifeście · stan dnia z manifestu, którego nie ma w archiwum · uszkodzona baza ze zgodnymi sumami · nowszy schemat · nowszy format · za mało miejsca (znany rozmiar: odmowa przed odczytem czegokolwiek) · nieznany rozmiar ponad budżet · odebrany dostęp · blokada zajęta (nic nie przeczytane). **W każdym:** odcisk żywych danych bez zmian, bez katalogu tymczasowego i znacznika, blokada zwolniona; żaden komunikat nie zawiera ścieżki, adresu ani hasła. *Step 2*: odmowa w kroku 2 zostawia telefon i otwartą kopię, druga próba działa · otwarta kopia zniknęła (zabicie między krokami) → komunikat, dane bez zmian · `discard` usuwa rozpakowaną kopię | ✅ 25 |
| 2 przerwanie podmiany | `test/backup/restore_swap_test.dart` (z Grobinga, pozycje Friendsheeta): przerwanie po **każdym** z 10 kroków → przy starcie nowe dane; pół znacznika → stare; przerwane samo dokończenie → nowe; bez znacznika (zabicie w kroku 1, między krokami, przed zatwierdzeniem) → katalog tymczasowy usunięty, dane bez zmian. Zawsze: `backup.json` i `history/` idą ze swoimi danymi, dziennik starej bazy (`-journal`, `-wal`) nigdy przy nowej, `pre-update/` nietknięte | ✅ 17 |
| 2 start i kopia w tle | `test/data/pre_update_snapshot_test.dart`: start (`openAppData` z `main.dart`) dokańcza odtworzenie z czekającym znacznikiem, zanim otworzy bazę · `test/backup/background_backup_test.dart`: znacznik → koniec bez kopii, katalog tymczasowy nietknięty; między krokami (bez znacznika) kopia idzie i nie rusza katalogu | ✅ 3 |
| 3 Starsza przez zmiany bazy, nowsza odrzucona | `restore_service_test` → *condition 3*: aplikacja w syntetycznej v2 (dodana kolumna) odtwarza kopię v1 i starszy dzień v1 → `user_version` 2, kolumna jest, `integrity_check` ok, liczby każdej tabeli = kopia, kroki „przenoszę → zastępuję” · migracja, która nie dochodzi do v2 → odmowa „przenieść”, telefon nietknięty, otwarta kopia zostaje · nowszy schemat i format → „Kopia pochodzi z nowszej wersji Friendsheet…” · na ekranie zdanie #19 | ✅ 4 |
| 4 Migawka przed zmianą schematu, trzy ostatnie | `pre_update_snapshot_test`: v1 → v2: `pre-update/friendsheet-v1.db` w wersji 1 z odciskiem bazy sprzed zmiany · cztery aktualizacje → 3 najnowsze · resztka `.partial` usunięta, nic pod prawdziwą nazwą · brak bazy, wersja 0, wersja bieżąca → nic · migawka poza odciskiem i znacznikiem zmian | ✅ 5 |
| 5 Stan z wybranego dnia | `restore_service_test` → *condition 5*: spotkania usunięte w dniu 2 wracają po odtworzeniu dnia 1, odcisk = `history[dzień 1]`, krok „czytam stany” · uszkodzony stan dnia wygaszony, jego odtworzenie odrzucone, inny dzień działa · suma stanów: dni telefonu spoza kopii zostają, w tym samym dniu wygrywa kopia, 30 najnowszych · na ekranie: arkusz, wybór 2026-12-14, ≠, uwaga, okno: „Anuluj” nic nie zmienia, „Zastąp dane” → odcisk dnia 1 · jeden stan → wiersz bez arkusza | ✅ 5 |
| D3 Grobinga | świeży telefon → `continued`: `backup.json` z kluczem publicznym pliku klucza i adresem pliku, trwałe uprawnienie wzięte, bez sekretu i hasła, **a ostatnia udana kopia = kopia, z której odtworzono, z jej liczbą stanów i najstarszym dniem, bez znacznika danych (U1)** · dostawca bez zapisu → `notConfigured`, bez `backup.json` · telefon z konfiguracją → `kept`, ustawienia bez zmian · sekret klucza nie trafia do żadnego pliku telefonu | ✅ 4 |
| Ekran: dotyk, kontrast, duży tekst | `restore_screen_test`: `androidTapTargetGuideline`, `labeledTapTargetGuideline`, `textContrastGuideline` i akcja dotknięcia każdego przycisku w trybie jasnym i ciemnym — faza 1, faza 2, arkusz · tekst 200 % bez przepełnienia · „wstecz” zablokowane w trakcie kroku (O11) · #1a: teksty ze specyfikacji, panel błędu w kolorze uwagi z ikoną | ✅ |
| Po przeglądzie `ui` | `restore_screen_test`: po odtworzeniu na świeżym telefonie sekcja kopii „2 dni, od …”, nigdzie „jeszcze nie było” (U1) · dotknięcie zaznaczonego dnia zamyka arkusz z tym samym wyborem (U2) · zniknięta otwarta kopia → faza 1 z komunikatem i wybranymi plikami · dane telefonu nieczytelne → „—” w kolumnie, wariant uwagi, okno zawsze · `restore_service_test`: typy `RestoreOpenedGone` i `RestoreDayDamaged` | ✅ 3 |
| Narzędzie | `test/tool/backup_check_test.dart`: `write` z hasłem testowym → plik klucza otwiera się hasłem i ma klucz kopii · `fake` → 12 dni, najnowszy z mniejszą liczbą spotkań, w folderze tylko oba pliki `.age`, wypisane same liczby | ✅ 2 |
| (dostosowane) | `test/support/fake_documents.dart` (`freeSpace`) · `test/app/data_state_screen_test.dart` (wiersz `LabelValueRow` po przeniesieniu do `data_rows.dart`) · nowe: `test/support/restore_fakes.dart` | ✅ |

### Release build (APK, `aapt`)
Uprawnienia: `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` (WorkManager, jak po ISSUE-006) i
`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (AndroidX). **Bez `INTERNET` i bez nowych uprawnień.** Nowych zależności brak.

### Two devices (emulators, made-up data, one at a time)
| | Wynik |
|---|---|
| Źródło `Medium_Phone_API_36.1` | „Zrób kopię teraz” 17:35 → odcisk **`89cd8427497f379d`**, 1027 spotkań, 12 dni; oba pliki przez `adb pull` |
| Drugie `Friendsheet_Restore` (nowy AVD, 0 kont Google, kopia systemu wyłączona) | pliki w Pobranych, SHA-256 = komputer (`3049066f…`) · okno „Otwórz” (pierwsze otwarcie na świeżym emulatorze wolne — drugie dotknięcie) → hasło → faza 2: „2026-12-15 · najnowszy”, odcisk w kopii `89cd8427497f379d` → odtworzenie → #1a: „Odtworzono kopię z 2026-12-15 17:35”, **odcisk `89cd8427497f379d` = źródło**, 1027 spotkań, „Kopia działa dalej tym samym kluczem…” |
| Źródło nietknięte | SHA-256 pliku kopii po odtworzeniu = przed (`3049066f…`) |
| D3 na drugim urządzeniu | 12 stanów z kopii w `history/` telefonu · „Zrób kopię teraz” → **ten sam plik** w Pobranych nadpisany (17:42, nowy SHA), w kopii 12 dni |
| Jeden stan (`write` z hasłem testowym) | „1 dzień, od 2026-12-15”, wiersz „Stan z dnia” nieaktywny (zrzut `q4`) |

### Data gate D2 — the real copy, restored on another device (numbers only, no screenshots)
| | Wynik |
|---|---|
| Plik | `tool/backup_check.dart write` na kopii z 2026-12-14 → plik kopii i plik klucza (hasło testowe) w folderze pod `personal_data_dir`. Narzędzie: 1029 spotkań, 286 notatek, 157 osób… (= [[RECON]]), odcisk **`a27902c2d1f15ef1`** = ISSUE-004, „OK odcisk w manifeście = odcisk migawki” |
| Emulator | nowy, jednorazowy `Friendsheet_Real` (`-wipe-data`, bez migawek): **0 kont Google**, kopia systemu Android **wyłączona** — sprawdzone przed wgraniem |
| Aplikacja | **wydanie** (to samo, co przeszło `aapt`) |
| Pliki | SHA-256 kopii na emulatorze = na komputerze (`404f494b…`) |
| Odtworzenie | ⋮ → „Odtwórz z kopii” → okno „Otwórz” → hasło → „Otwórz kopię” (**82,5 s**, zimny emulator, z narzutem odczytu ekranu) → „1 dzień, od 2026-12-15” → „Odtwórz stan z 2026-12-15” (**4,8 s**) |
| Wynik na „Stanie danych” | #1a: „Odtworzono kopię z …”, „ten sam co niżej”, kopia działa dalej (D3) · **odcisk `a27902c2d1f15ef1`** (jedyny odcisk na ekranie) · **osiem liczb 1029 · 286 · 157 · 18 · 67 · 141 · 10 · 0** = ISSUE-005 i [[RECON]] · po restarcie aplikacji ten sam odcisk |
| Źródło nietknięte | SHA-256 pliku kopii na emulatorze po odtworzeniu bez zmian |
| Log | bufor awarii: 0 wierszy awarii aplikacji. Lista blokady (1140 rdzeni): **2 trafienia na 126 wierszy procesów aplikacji** — dwa razy ten sam ostrzegawczy wiersz środowiska (poziom W, tag procesu, linia 488 listy). Jego skrót SHA-256 jest **taki sam** jak wiersza z logu tego samego przejścia na wymyślonych danych (`Medium_Phone`) → fałszywe trafienie, sprawdzone bez czytania treści (jak w ISSUE-005). Cały log: 117 trafień na 71 706 wierszy (zwykłe słowa systemu; na wymyślonych danych 91 na 24 820). Oba logi i skróty usunięte |
| Sprzątanie | `pm clear` · pliki usunięte z Pobranych (0) · emulator wyłączony i **usunięty w całości** (`avdmanager delete avd`; folder i `.ini` nie istnieją) · folder bramki w `personal_data_dir` usunięty (4 pliki); w `personal_data_dir` to samo co przed (4 pliki, 4 foldery) |

**Czego to nie zabezpiecza:** usunięte pliki mogą zostać w obrazie dysku hosta, jak każdy skasowany plik (jak w ISSUE-005).

### Emulator walk (`qa`, poza tym, co opisał `dev`)
- Wydanie i debug: menu ⋮ — dwie pozycje po 48 dp; faza 1, 2, arkusz, okno, #1a jak w specyfikacji; tryb ciemny i tekst 200 % — zrzuty w
  katalogu tymczasowym sesji (`a*`–`f*`, `q*`; tylko wymyślone dane). Po ostatnich poprawkach `dev` przy 200 %: „2,2 MB”, „notatki 286”
  i „w telefonie” się nie łamią (`f1`–`f3`).
- **Czas otwierania kopii** (scrypt): 28,8 s rozgrzany `Medium_Phone` (debug) · ponad 2 min świeżo uruchomiony `Friendsheet_Restore`
  (debug, host z 0,7 GB wolnej pamięci) · 82,5 s świeży `Friendsheet_Real` (wydanie). Tekst „to potrwa do minuty” na zimnych emulatorach
  przy małej pamięci hosta **nie wytrzymał**; telefon autora (ISSUE-022) da miarodajny czas — tam decyzja o tekście.
- Po poprawkach przeglądu (build końcowy, `Medium_Phone`, kopia z 12 dniami pod nazwą `…-proba.age`): świeży telefon po odtworzeniu —
  „Ostatnia udana kopia 2026-12-15 16:30 · dziś · Stany bazy w kopii 12 dni, od 2026-12-04”, bez uwagi (U1, zrzut `g1`) · dotknięcie
  zaznaczonego dnia zamyka arkusz (U2, `g2`) · faza 1 pokazuje prawdziwy rozmiar pliku (2,2 MB).
- Kopia w tle po odtworzeniu przyszła sama na `Medium_Phone` („(w tle)”, 16:59) i zapisała do pliku, z którego odtworzono.

### ui review (subagent, 2026-12-15)
- **Pierwszy przegląd:** wszystkie zrzuty (`a*`–`f*`, `q*`), kod pięciu plików ekranu i tokeny M3. Kontrast każdej pary z tokenów powyżej
  progu w obu trybach; cele dotyku zgodne; teksty dosłownie jak w specyfikacji; brak danych osobowych na zrzutach.
  - **Dwie usterki → `dev`:** U1 (sekcja kopii po odtworzeniu na świeżym telefonie mówiła „kopii jeszcze nie było”) i U2 (dotknięcie
    zaznaczonego dnia nie zamykało arkusza). Poprawki opisane w *Dev report → After the ui review*.
  - **Odstępstwa `dev` dopisane przez `ui` do [[odtworzenie]]:** „dziś” pod datą, wiersz #15 do 60 %, twarde spacje, „…” w komunikatach,
    dwa nowe komunikaty.
- **Ponowny przegląd:** usterek brak. Ostatni drobiazg (zbiór uszkodzonych dni czyszczony także przy otwarciu kopii) poprawiony od ręki.
  Werdykt: „można pokazać autorowi”.
- **Do ISSUE-008** (drobiazgi bez blokady): kolor dopisku „najnowszy” (`onSurfaceVariant`) · jednoliterowe słowa na końcu linii · łącznik
  w nazwie pliku przy 200 % · „dziś” pod datą także na „Stanie danych”.

### Manual (stop #2) — **„pomiń”** (autor, 2026-12-15)
Trzy kroki odczucia (przepływ, tempo otwierania, rozpoznanie dnia w arkuszu) na `Medium_Phone` z wymyślonymi danymi — **autor nie wykonał**;
odpowiedź zapisana, nie blokuje (`autonomous-flow.md`). Odczucie autora przy odtworzeniu przechodzi na telefon: ISSUE-022 (odtworzenie z Dysku
i czas otwierania) i ISSUE-023 (przejście). Przegląd `ui` i przejście agenta na emulatorach — wyżej.

### Check of decision D2 from [[stan-danych]] („Wszystkie tabele”)
Przy żadnym odtworzeniu (emulatory, bramka D2) lista nie była potrzebna: odcisk zawsze był zgodny. Według D2 („nikt nie rozwinie listy do
zamknięcia ISSUE-007 → usunąć”) lista jest do usunięcia → dla `docs`: dopisek w wierszu ISSUE-008, gdzie i tak zmieniają się jej etykiety.

### Not checked live
- odtworzenie z prawdziwego Dysku Google na drugim urządzeniu (emulatory: Pobrane) → ISSUE-022;
- czas otwierania kopii (scrypt) na telefonie autora, a z nim tekst „to potrwa do minuty” → ISSUE-022;
- przerwanie **po** znaczniku (zabicie procesu w tej milisekundzie nie jest powtarzalne) — tylko testy, każdy krok podmiany;
- ścieżka migracji i migawka przed zmianą schematu na urządzeniu — tylko testy z syntetyczną v2 (aplikacja ma jedną wersję schematu);
- odmowa w kroku 2 i dzień uszkodzony dopiero w kroku 2 na ekranie — testy usługi i kodu, bez zrzutu;
- #1a po błędzie za punktem zatwierdzenia i wariant „nie skonfigurowana” na ekranie — test widżetu i testy tekstów, bez zrzutu.

### Package for docs (files this task wrote)
- **`friendsheet-code`:**
  - zmienione: `README.md` · `android/app/src/main/kotlin/com/friendsheet/journal/CopyDocuments.kt` · `lib/app/data_state_screen.dart` ·
    `lib/app/friendsheet_app.dart` · `lib/app/start_screen.dart` · `lib/backup/background_backup.dart` · `lib/import/copy_documents.dart` ·
    `lib/main.dart` · `tool/backup_check.dart` · `test/app/data_state_screen_test.dart` · `test/backup/background_backup_test.dart` ·
    `test/support/fake_documents.dart` · `test/tool/backup_check_test.dart`;
  - nowe: `lib/app/data_rows.dart` · `lib/app/restore_notice.dart` · `lib/app/restore_screen.dart` · `lib/backup/restore_service.dart` ·
    `lib/backup/restore_swap.dart` · `lib/data/pre_update_snapshot.dart` · `test/app/restore_screen_test.dart` ·
    `test/backup/restore_service_test.dart` · `test/backup/restore_swap_test.dart` · `test/data/pre_update_snapshot_test.dart` ·
    `test/support/restore_fakes.dart`.
- **`friendsheet-vault`:** ten plik · `backlog/BACKLOG.md` · `05_DESIGN/odtworzenie.md` (nowy) · `05_DESIGN/stan-danych.md` ·
  `05_DESIGN/konfiguracja-kopii.md` — oraz to, co dopisze `docs` przy zamknięciu (*Closing*).
- **`friendsheet-agents`:** nic.
- **Poza repo (nie do commitu):** zrzuty, makieta, skrypty próbne i pomocnicze w katalogu tymczasowym sesji · AVD `Friendsheet_Restore`
  (wymyślone dane) · pliki `…-proba.age` i `jeden-stan-*.age` w Pobranych emulatorów (wymyślone, hasło testowe).

## Closure
`docs`, 2026-12-15. Bramka „Dotyka danych” spełniona: prawdziwa kopia z 2026-12-14 odtworzona przez ekran na jednorazowym emulatorze,
odcisk `a27902c2d1f15ef1` i liczby zgodne z ISSUE-004 i ISSUE-005; przerwanie sprawdzone testami każdego kroku i zabiciem aplikacji na
emulatorze; migawka przed zmianą schematu ma test. Stop #2: „pomiń”. **Etap 1 zamknięty.**

**Checklista z planu:**
- ✅ [[backup-format]] → *Known limits* (stany dni po odtworzeniu, kopia po odtworzeniu, dwa telefony) i *Evidence* (odtworzenie).
- ✅ [[ADR-004-backup-format-and-history]] → *Follow-ups*: pkt 4 zrobiony, dwa kroki.
- ✅ [[data-model]] → *Schema changes*: migawka istnieje (`pre-update/`).
- ✅ `05_DESIGN/odtworzenie.md` (nowy), `stan-danych.md`, `konfiguracja-kopii.md` — od `ui`; `DOC_MAP.md`: `odtworzenie.md` w wierszu `05_DESIGN/`.
- ✅ Sprawdzian D2 ze [[stan-danych]]: lista „Wszystkie tabele” niepotrzebna → dopisek w wierszu ISSUE-008.
- ✅ Wiersz ISSUE-022: odtworzenie z prawdziwego Dysku, czas otwierania i tekst „do minuty” · wiersz ISSUE-023: komunikat O8 wypada razem
  z „Wczytaj kopię”.
- ✅ Wiersz ISSUE-008: drobiazgi z przeglądu `ui` i „dziś” pod datą na „Stanie danych”.
- ✅ `BACKLOG.md` (`done`) · `CURRENT_STATE.md` (etap 1 zamknięty, następne ISSUE-008, retro 7 z 10).
