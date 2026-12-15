---
title: "ISSUE-006 — Kopia zapasowa ze stanami z 30 dni"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-006 — Kopia zapasowa ze stanami z 30 dni

## Scope
Automatyczna, szyfrowana w telefonie kopia na Dysk autora. Moduł z Grobinga (`lib/backup`, zależny tylko od trzech plików warstwy danych)
plus jedna nowa rzecz: historia.

## Acceptance Criteria
- [x] Kopia powstaje w tle po zmianie danych, bez otwierania aplikacji i bez dostępu Friendsheeta do internetu.
- [x] W pliku są: bieżąca baza, zdjęcia i **osobne stany bazy z ostatnich 30 dni**, po jednym na dzień, w którym coś się zmieniło.
- [x] Da się odzyskać stan sprzed wskazanego dnia, gdy dzisiejsza baza jest zepsuta (test: skasowane spotkanie wraca).
- [x] Plik otwiera się na komputerze bez aplikacji: standardowe odszyfrowanie, archiwum, SQLite.
- [x] Nieudana kopia jest widoczna na ekranie „Stan danych", nie tylko w logu.

## Out of Scope
- Odtworzenie w aplikacji → [[ISSUE-007-restore]].
- Kopiowanie zdjęć plik po pliku — zaparkowane do progu 500 MB (H3).

## Technical Notes
- **Dlaczego historia:** kopia Grobinga nadpisuje jeden plik, więc kopia zepsutych danych zastępuje dobrą. Sama baza to szacunkowo 1–2 MB (kopia tekstowa ma 1,3 MB), więc 30 stanów po kompresji
  nie zmienia rozmiaru w odczuwalny sposób.
- Format ma pozwolić komputerowi czytać kopię bez wpisywania hasła za każdym razem (ISSUE-027): `planning` sprawdza drugiego odbiorcę klucza.
- **Wyłączyć kopię systemową Androida** (z [[ISSUE-002-code-repo]], 2026-12-15). Android sam wysyła dane aplikacji na Dysk Google, także bez
  uprawnienia internetu, czyli poza naszą szyfrowaną kopią. Wzór z Grobinga: `android:allowBackup="false"` oraz reguły `dataExtractionRules`
  wykluczające każdą domenę w `cloud-backup` i `device-transfer`, z testem. Musi być gotowe, zanim prawdziwe dane trafią do aplikacji na telefonie.
- **Z [[ISSUE-005-data-state-screen]] (2026-12-15):** ekran „Stan danych” ma już sekcję „Kopia zapasowa” — wiersz „Ostatnia udana kopia”
  i regułę `backupWarning` (brak kopii albo więcej niż 7 × 24 h → uwaga; `lib/app/data_state_screen.dart`). Parametr `lastBackupAt` jest dziś
  `null`. To zadanie podaje datę ostatniej udanej kopii i, przez `ui` ([[stan-danych]]), dokłada widok nieudanej kopii (warunek 5).

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Dotyka danych (kopia)**, więc obowiązuje bramka „Dotyka danych” z `DEFINITION_OF_DONE.md`.
> Specyfikacje: [[stan-danych]] (sekcja kopii: #7–#8d, D11–D16) i **nowa** [[konfiguracja-kopii]] (K1–K5), obie od `ui` z 2026-12-15, plus makieta
> `file:///C:/Users/user/AppData/Local/Temp/claude/s/784469436323/scratchpad/makieta-kopia.html` (nietrwała).
> Decyzja o formacie: [[ADR-004-backup-format-and-history]] (proposed) i kontrakt [[backup-format]].
> Wzór z Grobinga (`{grobing}/grobing-code`): `lib/backup/` (bez odtworzenia), `lib/app/backup_setup_screen.dart`, sekcja kopii
> z `lib/app/data_state_screen.dart`, `android/…/BackgroundBackup.kt`, `BackupDocuments.kt`, `res/xml/data_extraction_rules.xml`; decyzje
> Grobinga: ADR-004, `backup-format.md`, ISSUE-008 (zapis), ISSUE-010 (tło).

**Odkryte w trakcie, do Twojej wiadomości:** zadanie potrzebuje **nowego ekranu „Konfiguracja kopii”** (hasło i dwa okna „Zapisz jako”). Bez niego
kopia nie ruszy, a brief każe, żeby plik klucza i hasło trzymał autor. Warunki zadania się nie zmieniają; zmienia się tylko to, co ich wymaga.

### What we take from Grobing, and what differs
- **Bez zmian, poza nazwami:** moduł `age` (szyfrowanie i odszyfrowanie, wektory C2SP) · zapis tar · konfiguracja: klucz chroniony hasłem, plik
  klucza, plik kopii, pierwsza kopia · kopia przyciskiem i w tle (`androidx.work`, 10 min ciszy, najwyżej 60 min, ponowienia) · znacznik zmiany
  danych bez czytania danych (`data_stamp`) · blokada danych w kodzie Androida, wspólna dla wszystkich silników Fluttera · ustawienia kopii
  w `backup.json` obok bazy, **poza bazą** (czas kopii w bazie zmieniałby odcisk) · komunikaty błędów · `allowBackup="false"` i reguły
  wykluczające wszystko.
- **Inaczej:**
  - **stany z 30 dni** (ADR-004, pkt 2–3): folder `history/` w telefonie, a w kopii `history/RRRR-MM-DD.db` i `history[]` w manifeście;
  - **gzip całego archiwum**, żeby 30 stanów nie wysyłać tekstem;
  - **blokada obejmuje też „Wczytaj kopię”** z [[ISSUE-005-data-state-screen]], bo import i kopia piszą i czytają ten sam plik bazy;
  - **bez sprzątania zdjęć** (przyjdzie z ISSUE-017) i bez notki przekazania;
  - odczyt pliku (`tar_reader`) przenosimy już teraz, ale **tylko dla testów i narzędzia na komputerze**. Odtworzenie w aplikacji robi
    [[ISSUE-007-restore]].

### Decisions for stop #1
**✅ Autor przyjął plan 2026-12-15 („przyjmuję plan, buduj”): D1 = (A) 30 najnowszych dni ze zmianą, D2 = (a) prawdziwa kopia tylko na
komputerze, D3 = (A) plik klucza w tym samym folderze Dysku co kopia, oraz decyzje projektowe K1–K5 i D11–D16 bez poprawek.**

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Jak wygląda historia** (warunek 2; [[ADR-004-backup-format-and-history]]) | (A) **telefon trzyma stan bazy z każdego dnia, w którym była kopia, 30 najnowszych takich dni; każda kopia zabiera wszystkie.** Na komputerze po rozpakowaniu widzisz `friendsheet.db` i folder `history/` z plikami `2026-12-03.db`, `2026-12-04.db`…; na „Stanie danych”: „Stany bazy w kopii: 12 dni, od 2026-12-03” · (B) jak A, ale dokładnie 30 dni kalendarza wstecz od dziś: przy rzadkich zmianach mniej stanów, a przestawiony zegar telefonu może skasować wszystkie · (C) każdy stan osobnym plikiem w Dysku: przy konfiguracji 30 okien „Zapisz jako” | **(A).** Zawiera każdy stan z ostatnich 30 dni kalendarza i nie zależy od zegara. Koszt: do 30 kopii bazy w telefonie (rząd 30–45 MB w prywatnym folderze) i każda kopia wysyła wszystkie stany (krok 0 mierzy rozmiar) |
| D2 | **Bramka „Dotyka danych”: prawdziwa kopia** | (a) **tylko na komputerze:** narzędzie importuje kopię z 2026-12-14 w pamięci, zapisuje z niej plik kopii **testowym kluczem** w folderze danych osobowych, a `qa` otwiera go oficjalnym `age`, `tar` i SQLite. Wychodzą same liczby i odcisk, równe z ISSUE-004 (`a27902c2d1f15ef1`). Potem pliki są usuwane. Na emulatorze cała droga na wymyślonej kopii w rozmiarze prawdziwej · (b) jak (a) **plus** jednorazowy emulator z prawdziwymi danymi, jak w ISSUE-005 | **(a).** Dane przetwarza ten sam kod Darta na komputerze i w telefonie. Android tylko przenosi zaszyfrowane bajty (okno, zapis w Dysku, praca w tle). Prawdziwe dane na emulatorze drugi raz to ekspozycja bez nowego dowodu |
| D3 | **Gdzie leży plik klucza** (przed czym się chronimy, niżej) | (A) **ten sam folder w Dysku co kopia** (Grobing; tekst na [[konfiguracja-kopii]]): przed kimś, kto przejmie konto Google, chroni wtedy samo hasło · (B) **poza Dyskiem:** okno „Zapisz jako” → Pobrane w telefonie, potem przenosisz plik na komputer albo pendrive. Przejęte konto Google nic wtedy nie daje, ale łatwiej zgubić plik klucza, a razem z nim kopię. Tekst ekranu się zmienia | **(A), z hasłem z kilku słów.** Utrata pliku klucza = utrata kopii, a Dysk jest najtrwalszym miejscem, jakie masz. Klucz chroni scrypt: każda próba hasła kosztuje sekundy, więc długie hasło wystarcza |

**Decyzje projektowe ze specyfikacji (sprzeciw = poprawka na stopie):** K1 osobny ekran konfiguracji · K2 hasło dwa razy, bez wymogu długości ·
K3 „hasło zapisz poza telefonem i poza Dyskiem” · K4 przy „od nowa” uwaga, że stara kopia zostaje (rozstrzygnięte: **stany z 30 dni przechodzą do
nowej kopii**, bo leżą w telefonie) · K5 błąd pod polem, którego dotyczy · D11 wejście w konfigurację z sekcji kopii · D12 wiersz „Stany bazy
w kopii” (rozstrzygnięte: telefon zna liczbę i najstarszy dzień, zapisuje je przy udanej kopii) · D13 nieudana próba w tej samej uwadze co wiek
kopii · D14 „Zrób kopię teraz” · D15 zdania o Dysku i terminie · D16 uwaga tylko na „Stanie danych”.

**Przed czym się chronimy?**
- **Zgubiony albo zniszczony telefon** → zaszyfrowana kopia w Dysku, najwyżej kilkadziesiąt minut za danymi.
- **Zepsute dane** (błąd aplikacji, zły import) → stan sprzed wskazanego dnia, nawet gdy kopia zepsutych danych już nadpisała plik.
- **Ktoś przejmie konto Google** → widzi tylko zaszyfrowany plik. Przy D3 = (A) chroni samo hasło, przy (B) także brak pliku klucza.
- **Android sam wysyła dane aplikacji na konto Google albo na nowy telefon, bez szyfrowania** → wyłączone (`allowBackup="false"` i reguły,
  z testem). Dziś jest włączone, bo manifest tego nie zmienia.

**Przed czym nie:** zmianami od ostatniej kopii, gdy telefon zginie przed nią · zepsutymi danymi starszymi niż 30 dni z kopią · utratą hasła albo
pliku klucza · kimś, kto ma Twój odblokowany telefon.

### Technical choices (not for decision)
- **Format** [[backup-format]]: `age(gzip(tar))`, w środku `friendsheet.db`, `history/*.db`, `media/` (puste do ISSUE-017) i na końcu
  `manifest.json` z polem `history[]`. Pliki: `friendsheet-klucz.age` i `friendsheet-kopia.age`.
- **Stan dnia:** po `VACUUM INTO` migawka jest kopiowana do `history/RRRR-MM-DD.db.part` i przemianowana (zastępuje dzisiejszy plik), potem
  folder jest przycinany do 30 najnowszych dni. Dzieje się to **przed** zapisem w Dysku: stan jest prawdą o bazie, niezależnie od Dysku. Dzień
  liczony z kalendarza telefonu w chwili kopii. Folder `history/` leży obok bazy i **nie wchodzi do odcisku ani do znacznika zmian**.
- **Ustawienia kopii** (`backup.json` obok bazy, zapis przez plik tymczasowy i zmianę nazwy): klucz publiczny, adres pliku w Dysku, ostatnia udana
  kopia (czas, w tle czy nie, znacznik, **liczba stanów i najstarszy dzień**), ostatnia nieudana (czas, polski powód). Bez hasła i klucza
  prywatnego.
- **Blokada danych** w Kotlinie (`DataLock`), jak w Grobingu. Biorą ją: konfiguracja (razem z oknami „Zapisz jako”), „Zrób kopię teraz”, kopia
  w tle i **wczytanie kopii pierwszej wersji**, od chwili przed oknem „Otwórz” do końca importu. Zajęta przy wczytaniu → odmowa „Trwa kopia
  w tle — spróbuj za chwilę.” w panelu wyniku ([[stan-danych]] → *Teksty wyniku*).
- **Kopię w tle zamawiają:** start aplikacji (po otwarciu bazy) · każdy zapis przez drift (`tableUpdates`, gotowe na ISSUE-009) · **koniec
  udanego importu**, bo import pisze `customStatement`, którego drift nie zgłasza.
- **Zdanie #7b:** „Kopia w tle: ok. 10 minut po ostatniej zmianie, przy dłuższej pracy co godzinę; dokładny termin wyznacza Android.”
- **Zależności, przypięte co do wersji jak w Grobingu:** `cryptography` 2.9.0, `pointycastle` 4.0.0 (czysty Dart, bez sieci), w Androidzie
  `androidx.work:work-runtime` 2.11.2. Bez wtyczki `workmanager`, bo nie widzi kanałów aplikacji (Grobing ISSUE-010).
- **Znacznik zmian** czyta licznik zmian z nagłówka pliku SQLite. To działa w trybie dziennika rollback, a Friendsheet go ma (kod nie ustawia
  `journal_mode`); test tego pilnuje.
- **ISSUE-027 (drugi odbiorca klucza):** sprawdzone, format go nie blokuje. `age` pozwala dopisać drugiego odbiorcę przy konfiguracji, a komputer
  może też raz odszyfrować plik klucza i trzymać klucz u siebie. Wybiera ISSUE-027; tu nic nie dochodzi.
- **Okno kopii w Kotlinie** to nowy kanał `com.friendsheet.journal/backup-documents` (zapis, trwały dostęp, sprawdzenie dostępu). `CopyDocuments`
  z ISSUE-005 zostaje bez zmian.

### Steps (dev)
0. **Najpierw falsyfikatory (≤ 2 h), przed resztą:**
   - **moduł `age`** przeniesiony z Grobinga przechodzi wektory C2SP i round-trip, a plik zaszyfrowany w Darcie otwiera oficjalne `age` v1.3.2
     (`{grobing}/_notka/age.exe`, tylko uruchamiane) i odwrotnie. Nie przechodzi → **STOP**;
   - **rozmiar:** wymyślona kopia w rozmiarze prawdziwej (`tool/write_fake_copy.dart --full`) → baza → wypisany rozmiar bazy, rozmiar po gzipie
     i szacunek kopii z 31 stanami. **Ponad 50 MB** → **STOP**, wracamy do D1 (nowy ADR). Wynik idzie do *Dev report*.
1. `android/app/src/main/AndroidManifest.xml`: `android:allowBackup="false"`, `android:dataExtractionRules="@xml/data_extraction_rules"`;
   `res/xml/data_extraction_rules.xml` z Grobinga (każda domena wykluczona w `cloud-backup` i `device-transfer`).
2. `lib/backup/age/age.dart`, `age/bech32.dart`, `tar_writer.dart`, `tar_reader.dart` z Grobinga, bez zmian poza nagłówkami.
3. `lib/backup/backup_history.dart` (nowy): zapis stanu dnia (`.part` → zmiana nazwy), przycinanie do 30, lista dni.
4. `lib/backup/backup_archive.dart`: format z [[backup-format]]: gzip, `friendsheet.db`, `history/*.db` z `history[]` (dzień, schemat, odcisk
   każdego stanu, liczone przy archiwizacji, tylko do odczytu), `media/`, manifest na końcu.
5. `lib/backup/backup_settings.dart` (+ liczba stanów i najstarszy dzień), `data_stamp.dart` (`friendsheet.db`), `background.dart`,
   `background_backup.dart` z Grobinga.
6. `lib/backup/backup_documents.dart` + `android/…/journal/BackupDocuments.kt`: `createDocument`, `keepAccess`, `releaseAccess`, `hasAccess`,
   `writeFile` (tryb `"wt"`).
7. `lib/backup/backup_service.dart`: `setUp` (kroki z [[konfiguracja-kopii]]), `backUpNow`, `backUpWhileLocked` (migawka → stan dnia → archiwum
   w osobnym wątku → Dysk → ustawienia), zamawianie kopii w tle. Folder roboczy w prywatnym folderze aplikacji, usuwany przed i po każdej kopii
   oraz na starcie.
8. `android/…/journal/BackgroundBackup.kt` (worker, `DataLock`, kanał `com.friendsheet.journal/background`), `MainActivity.kt` (rejestracja
   kanałów, wynik okien), `android/app/build.gradle.kts` (`work-runtime`), `lib/main.dart`: punkt wejścia `backgroundBackupMain`
   z `@pragma('vm:entry-point')`, `BackupService`, zamówienie na starcie.
9. `lib/import/import_from_document.dart`: blokada przed oknem „Otwórz”, zwolnienie w `finally`; zamówienie kopii po udanym imporcie.
10. `lib/app/backup_setup_screen.dart` (nowy) według [[konfiguracja-kopii]], element po elemencie.
11. `lib/app/data_state_screen.dart`: sekcja kopii według [[stan-danych]] #7–#8d i stanów; odczyt stanu kopii przy wejściu, po działaniach
    ekranu, po powrocie z konfiguracji i po powrocie do aplikacji (D8). `friendsheet_app.dart`: subskrypcja zmian bazy.
12. `tool/backup_check.dart` (nowy): `measure <kopia.json>` (krok 0) · `write <kopia.json> <folder>`: import w pamięci, migawka i kopia
    z testowym kluczem w `<folder>` · `verify <rozpakowany folder>`: sumy i rozmiary z manifestem, `integrity_check`, liczby, odcisk bieżący
    i każdego stanu równy manifestowi. Wypisuje **tylko liczby, odciski i „zgodne / niezgodne”**; folder poza każdym repo.
13. README: sekcja *Kopia zapasowa*: trzy rzeczy, otwarcie na komputerze (`age -o`, `tar -xzf`, SQLite), uwaga o PowerShellu.

### AC → evidence

| Warunek | Dowód |
|---|---|
| 1 Kopia w tle po zmianie, bez internetu | test `background_backup` z Grobinga (nic nie skonfigurowane → koniec; blokada zajęta → ponowienie; bez zmian → koniec; cisza i limit 60 min; nieudana → ponowienie) · test: udany import zamawia kopię · emulator: zmiana danych → wyjście z aplikacji → worker uruchomiony (wymuszony przez `cmd jobscheduler` albo po 10 min) → „Stan danych”: nowa data z „(w tle)” · `aapt` na wydaniu: bez `INTERNET` · test manifestu: `allowBackup="false"` i reguły z każdą domeną · emulator, wydanie: `bmgr backupnow` odmawia |
| 2 Stany z 30 dni | test `backup_history` z podstawionym zegarem: trzy dni → trzy stany; dwie kopie jednego dnia → jeden stan z późniejszą wersją; 35 dni ze zmianą → 30 najnowszych; `.part` po „zabitej” kopii usunięty · test archiwum: `history[]` i pliki zgodne z folderem · ekran: „Stany bazy w kopii N dni, od …” |
| 3 Stan sprzed wskazanego dnia (skasowane spotkanie wraca) | test: dzień 1 wymyślone spotkanie → kopia; dzień 2 spotkanie usunięte → kopia; plik odszyfrowany modułem `age`, rozpakowany `tar_reader` → `history/<dzień 1>.db` ma spotkanie, `friendsheet.db` go nie ma, odciski = manifest · to samo na komputerze oficjalnymi narzędziami (`qa`) |
| 4 Otwiera się bez aplikacji | `qa` na komputerze: plik z emulatora (wymyślone dane) i plik z bramki D2 → `age.exe -d -i` (klucz z hasłem) → `tar -xzf` → `sqlite3` w Pythonie: `integrity_check` = ok, liczby = manifest; `tool/backup_check.dart verify` = zgodne · wektory C2SP i round-trip w `flutter test` |
| 5 Nieudana kopia na „Stanie danych” | test usługi: zapis w Dysku rzuca → ustawienia z nieudaną próbą i polskim powodem, data udanej bez zmian · testy widżetu: stany A–D z makiety, uwaga z ikoną i „Uwaga:”, zdanie (1) nad (2), znika po udanej · emulator: odebrany dostęp do pliku (plik usunięty z Pobranych) → nieudana kopia w tle widoczna po wejściu |
| (bramka danych) | przerwanie (niżej) w testach · prawdziwa kopia według D2 · odcisk i liczby z pliku = z ISSUE-004 |

### When the task touches data
- **Przerwanie w połowie:**
  - **konfiguracja:** ustawienia zapisują się na końcu, więc zamknięte okno albo zabita aplikacja = nic nie skonfigurowane. Zapisany już plik klucza
    sam nic nie otwiera. Dane aplikacji nietknięte;
  - **kopia:** baza jest tylko czytana (`VACUUM INTO` do folderu roboczego). Zabita w trakcie → folder roboczy usuwany przy następnej kopii i na
    starcie; stan dnia zapisuje się przez `.part` i zmianę nazwy, więc w `history/` nigdy nie ma pół pliku; `backup.json` też przez zmianę nazwy.
    **Zapis do Dysku przerwany w połowie** może zostawić tam niepełny plik. Ustawienia nie dostają wtedy „udana”, znacznik się nie zgadza
    i następna okazja robi kopię od nowa. Dane i stany w telefonie są nietknięte;
  - **wczytanie kopii pierwszej wersji:** jedna transakcja jak dotąd, a teraz także pod blokadą, więc nie wpada na kopię.
- **Migracja i migawka:** schemat bez zmian (v1). Stan kopii leży w `backup.json`, poza bazą. Migawka przed zmianą schematu to [[ISSUE-007-restore]].
- **Prawdziwa kopia:** D2. Przy (a) `tool/backup_check.dart write` na kopii z 2026-12-14 → oficjalne `age`, `tar`, SQLite → `verify`. Wypisane
  liczby i odcisk = ISSUE-004. Folder z plikami w `personal_data_dir`, usunięty po przejściu (wypisana liczba plików).
- **„Przed czym się chronimy?”** — wyżej, przy decyzjach.

### Verification steps
**Agent (emulator `Medium_Phone_API_36.1`, bez konta Google, wymyślone dane):**
1. `dart format` → `flutter analyze` → `flutter test` (z wektorami C2SP i testami przeniesionymi z Grobinga).
2. Wydanie: `aapt dump permissions` bez `INTERNET`; `bmgr backupnow com.friendsheet.journal` odmawia.
3. Wymyślona kopia w rozmiarze prawdziwej, wczytana → „Skonfiguruj kopię” → hasło testowe → oba pliki do Pobranych → „Stan danych” z datą
   „dziś”. Zmierzony czas kroku „Zabezpieczam klucz” (tekst mówi „ok. 15 s”).
4. Kopia w tle po zmianie (ponowne wczytanie) → „(w tle)”. Nieudana: plik kopii usunięty z Pobranych → uwaga z powodem. „Od nowa” → nowy plik.
5. Plik kopii przez `adb pull` do folderu danych → oficjalne narzędzia na komputerze (AC 4).
6. Zrzuty, jasny i ciemny: stany A–D i E–I z makiety, tekst 200 %.
7. Przegląd ekranów przez `ui` (subagent) według obu specyfikacji; usterki wracają do `dev`.
8. Bramka D2 na komputerze. Logcat bez awarii.

**Autor: odczucie (3), na emulatorze z wymyślonymi danymi:**
1. **Przepływ:** ⋮ → „Stan danych” → „Skonfiguruj kopię” → hasło → dwa okna „Zapisz jako” → z powrotem. Czy wiesz, co zapisałeś i gdzie?
2. **Tempo:** czy ok. 15 s na zabezpieczenie klucza jest znośne, skoro dzieje się raz?
3. **Wygląd:** czy nieudana kopia (uwaga z powodem) rzuca się w oczy i mówi, co zrobić?

### Closing (docs)
- **Kod:** pliki z kroków 1–13 i testy `qa`.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md` · [[ADR-004-backup-format-and-history]] (status `accepted`) · [[backup-format]] (status, *Evidence*) ·
  `05_DESIGN/konfiguracja-kopii.md` (nowy) i `stan-danych.md` · `DOC_MAP.md`, jeśli wymienia pliki `04_ARCHITECTURE/` i `05_DESIGN/`.
- **Dopiski:**
  - [[ISSUE-007-restore]]: odczyt formatu v1 ze stanami dni; `tar_reader` i odszyfrowanie gotowe; odtworzenie stanu z wybranego dnia;
  - wiersz ISSUE-009: czy uwaga o kopii ma być też na ekranie startowym (D16);
  - wiersz ISSUE-022: kopia do prawdziwego Dysku i kopia w tle na telefonie autora (oszczędzanie baterii), czas zabezpieczenia klucza na telefonie;
  - wiersz ISSUE-027: drugi odbiorca albo klucz odszyfrowany raz na komputerze, bez zmiany formatu.

### What this plan does not give
- **Odtworzenia w aplikacji**, także z wybranego dnia → [[ISSUE-007-restore]]. Do tego czasu stan dnia otwiera się na komputerze.
- **Zmian sprzed ostatniej kopii, gdy telefon zginie** — kopia w tle idzie 10–60 min po zmianie, a termin wyznacza Android.
- **Wcześniejszej wersji z tego samego dnia:** jeden stan na dzień. Wczytanie kopii pierwszej wersji tego samego dnia zastępuje dzisiejszy stan.
- **Potwierdzenia, że plik jest w chmurze** — aplikacja widzi tylko, że Dysk w telefonie go przyjął.
- **Prawdziwego Dysku na emulatorze:** okna zapisu idą do Pobranych. Dysk na telefonie → ISSUE-022.
- **Uwagi o kopii poza „Stanem danych”** (D16) i **docelowego wyglądu** (ISSUE-008).

## Dev report
> `dev`, 2026-12-15. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze lib tool` bez uwag, `dart format` zrobiony. Testy należą do `qa`.

### Step 0 — falsifiers
- **Moduł `age`** (z Grobinga, bez zmian poza nagłówkami): **92 z 92** wektorów C2SP (czytane z testkitu Grobinga, tylko odczyt), round-trip
  przy 0 B, 64 KiB i 300 kB, **Dart → oficjalne `age` v1.3.2: OK**, **oficjalne `age` → Dart: OK**, plik klucza chroniony hasłem otwiera się
  modułem. Scrypt na komputerze: 3,0 s. Skrypt jednorazowy w katalogu tymczasowym sesji, poza repo.
- **Rozmiar** (wymyślona kopia w rozmiarze prawdziwej, `tool/backup_check.dart measure`): baza **0,56 MB**, po gzipie 0,17 MB; kopia z 31 stanami
  **tar 17,33 MB → tar.gz 5,31 MB** (gzip 0,45 s na komputerze). Próg 50 MB z ADR-004 daleko. W telefonie 30 stanów to ok. **17 MB**, mniej niż
  szacunek 30–45 MB z planu.

### What was built
| Plik | Co |
|---|---|
| `lib/backup/age/age.dart`, `age/bech32.dart`, `tar_writer.dart`, `tar_reader.dart` | z Grobinga bez zmian (krok 2); `tar_reader` na razie tylko dla narzędzia i testów |
| `lib/backup/backup_history.dart` (nowy) | stany dni w `history/RRRR-MM-DD.db`: zapis przez `.part` i zmianę nazwy, 30 najnowszych dni i zawsze dzień właśnie zapisany, lista od najstarszego, `.part` po zabitej kopii usuwany |
| `lib/backup/backup_archive.dart` | format v1 z [[backup-format]]: `age(gzip(tar))`, `friendsheet.db`, `history/*.db`, `media/`, manifest z `history[]`; nazwy plików `friendsheet-klucz.age`, `friendsheet-kopia.age`; `ReadOnlyDatabase` |
| `lib/backup/backup_settings.dart` | z Grobinga + `last_success_days`, `last_success_oldest_day` (D12) |
| `lib/backup/backup_service.dart` | z Grobinga: konfiguracja, „Zrób kopię teraz”, kopia pod blokadą (migawka → stan dnia → archiwum w osobnym wątku → Dysk → ustawienia), zamawianie w tle; bez sprzątania zdjęć; folder roboczy usuwany też na starcie |
| `lib/backup/background.dart`, `background_backup.dart`, `data_stamp.dart` | z Grobinga (bez planów cmentarzy i znacznika odtworzenia) |
| `lib/backup/backup_documents.dart` + `android/…/BackupDocuments.kt` | kanał `com.friendsheet.journal/backup-documents`: okno „Zapisz jako”, trwały dostęp, zapis `"wt"` |
| `android/…/BackgroundBackup.kt` | `DataLock`, kanał `com.friendsheet.journal/background`, `BackupWorker` (WorkManager 2.11.2) |
| `android/…/MainActivity.kt` | rejestracja obu nowych kanałów, wynik okien, zwolnienie blokady przy zniszczeniu silnika |
| `android/app/build.gradle.kts` | `androidx.work:work-runtime:2.11.2` |
| `AndroidManifest.xml`, `res/xml/data_extraction_rules.xml` (nowy) | `allowBackup="false"`, reguły z Grobinga |
| `pubspec.yaml` | `cryptography` 2.9.0, `pointycastle` 4.0.0 (przypięte) |
| `lib/import/import_from_document.dart` | wymagany `lock` (przed oknem „Otwórz”, zwolnienie w `finally`; zajęta → `ImportReadFailed('Trwa kopia w tle — spróbuj za chwilę.')`), `onImported` po zatwierdzonym imporcie |
| `lib/app/backup_setup_screen.dart` (nowy) | [[konfiguracja-kopii]] element po elemencie |
| `lib/app/data_state_screen.dart` | sekcja kopii #7–#8d według [[stan-danych]]; `backup` zamiast `lastBackupAt`; ponowny odczyt przy wejściu, po działaniach, po konfiguracji i po powrocie do aplikacji; „Wczytaj kopię” nieaktywne w trakcie kopii; `backupDaysLabel`, `backupWarningSentences` (czyste funkcje dla testów) |
| `lib/app/warning_box.dart` (nowy) | kontener uwagi wspólny dla obu ekranów (wcześniej prywatny `_Warning`) |
| `lib/app/friendsheet_app.dart`, `lib/main.dart` | `BackupService`, subskrypcja zmian bazy, zamówienie na starcie, `backgroundBackupMain` z `@pragma('vm:entry-point')` |
| `tool/backup_check.dart` (nowy) | `measure` · `write` (kopia z testowym kluczem) · `verify` (manifest, sumy, `integrity_check`, liczby, odcisk bieżący i każdego stanu); wypisuje same liczby |
| `README.md` | sekcja *Kopia zapasowa*, stan |

### Deviations from the plan and the spec
1. **`BackgroundBackup.kt`: przepływ (`getWorkInfosForUniqueWorkFlow(...).first()`) zamiast `ListenableFuture.get()` z Grobinga.** WorkManager nie
   wystawia klasy Guavy na ścieżkę kompilacji aplikacji; Grobing dostaje ją przez wtyczkę zdjęć. Dołożenie `com.google.guava:listenablefuture:1.0`
   nie pomogło (Gradle wybiera pustą wersję „9999.0-empty…”). Logika zamawiania bez zmian.
2. **Odcisk stanu dnia w manifeście liczy się z plikami zdjęć tej kopii**, bo stanów zdjęć z dawnych dni kopia nie ma — tyle da odtworzenie tego
   dnia. Do ISSUE-017 zdjęć nie ma, więc bez różnicy. **Dla `docs`:** dopisać to zdanie do [[backup-format]] → `history[]`.
3. **Stany i migawka czytane przez `ReadOnlyDatabase`** (wersja schematu = wersja pliku), nie klasą bazy aplikacji: stan sprzed przyszłej zmiany
   schematu przeczytany klasą aplikacji uruchomiłby migrację.
4. **Nazwy plików kopii w `backup_archive.dart`, nie w `backup_service.dart`**: narzędzie na komputerze nie może ciągnąć Fluttera.
5. **Uprawnienia w scalonym manifeście** (`aapt` na debug): WorkManager dokłada `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`,
   `FOREGROUND_SERVICE`; androidx — wewnętrzne `com.friendsheet.journal.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. `INTERNET` na debug pochodzi
   od narzędzi Fluttera; **wydanie sprawdza `qa`**. Żadne z nowych nie daje dostępu do sieci.
6. **Czas zabezpieczenia klucza na emulatorze, debug: 35 s** (dwa pomiary), a tekst mówi „ok. 15 s” (Grobing, wydanie). Debug działa bez AOT.
   **`qa` mierzy na wydaniu**; jeśli wyjdzie wyraźnie ponad 15 s, tekst #8 to decyzja `ui`.
7. Ponowna konfiguracja zaczyna nowy zapis prób (stara nieudana próba znika razem ze starym plikiem), jak w Grobingu.
8. Folder roboczy kopii leży w pamięci podręcznej aplikacji (`cache/backup`, jak w Grobingu) — też prywatny folder aplikacji.

### Walked on the emulator (`Medium_Phone_API_36.1`, build debug, wymyślone dane)
Ten emulator nigdy nie miał prawdziwych danych (przejście ISSUE-005 szło na osobnym, usuniętym). Ma 1 konto Google — przy D2 = (a) bez znaczenia.

| Krok | Wynik |
|---|---|
| A — pusta aplikacja | „jeszcze nie było”, uwaga, „Skonfiguruj kopię” 48 dp |
| Wczytanie pełnej wymyślonej kopii (pod blokadą) | 17 z 17, 1,2 MB, 3,4 s |
| E, F — konfiguracja, puste hasło | trzy zdania, „Wpisz hasło.” pod pierwszym polem, kroki nie ruszają |
| G — kroki | „Zabezpieczam klucz hasłem (ok. 15 s)…” → okno „Zapisz jako” w Pobranych z `friendsheet-klucz.age` (35 s) → `friendsheet-kopia.age` → „Stan danych” po 6 s |
| B — świeża | „2026-12-15 14:27”, „dziś”, „Stany bazy w kopii 1 dzień, od 2026-12-15”, dwa zdania, „Zrób kopię teraz”, „od nowa”; jasny i ciemny |
| Plik z emulatora na komputerze | plik klucza otwarty testowym hasłem → **oficjalne `age` → `tar -xzf` → `verify`: wszystko OK**, odcisk `842266aa2a33dc79` = ekran |
| Kopia w tle | wczytanie małej kopii (zmiana) → `WM-SystemJobScheduler: Scheduling work` → wyjście z aplikacji → **kopia w tle po 10,5 min**, na ekranie „14:39 (w tle)” |
| Kopia systemu Android | `bmgr backupnow com.friendsheet.journal` → „Backup is not allowed” |
| D — nieudana | plik kopii usunięty w aplikacji Pliki → „Zrób kopię teraz” → uwaga „ostatnia próba kopii (2026-12-15 14:41) nie powiodła się: Aplikacja nie ma już dostępu do pliku kopii. Skonfiguruj kopię od nowa.”, data udanej bez zmian |
| I, H — od nowa, zamknięte okno | uwaga o nowym kluczu; „Przerwano — konfiguracja kopii nie powstała.”, pola zostają |
| Od nowa do końca | nowy klucz `friendsheet-klucz (1).age` (system dodał „(1)”), stary został; uwaga zniknęła; **stan dnia przeszedł do nowej kopii (K4)**; stary klucz nie otwiera nowej kopii („no identity matched”), nowy otwiera, `verify` OK, odcisk `e6993474870fa747` = ekran |
| Tekst 200 % | etykiety się łamią, data i „1 dzień, od …” nie; dłuższa wartość schodzi pod etykietę |
| Pliki aplikacji po wszystkim | `files/history/2026-12-15.db` (jeden stan), `cache/backup` nie istnieje, pliku importu brak; bufor awarii pusty |

Zrzuty: `C:\Users\user\AppData\Local\Temp\claude\s\784469436323\scratchpad\shots\` (nietrwałe).

### Notes for qa
- **Zepsute testy (11 błędów analizy w 3 plikach):** `data_state_screen_test.dart` (`backup` zamiast `lastBackupAt`), `app_start_test.dart` (`backup`),
  `import_from_document_test.dart` (wymagany `lock`). Fałszywa blokada i fałszywe okno zapisu jak w Grobingu (`test/support/backup_fakes.dart`).
- **Do przeniesienia z Grobinga:** `test/backup/age_testkit/` (wektory C2SP, publiczne) i `age_testkit_test`, `age_test`, `tar_reader_test`,
  `backup_archive_test` (dopisać gzip i `history[]`), `backup_service_test`, `background_backup_test`.
- **Nowe:** `backup_history` (warunek 2, z zegarem), test warunku 3 (spotkanie usunięte drugiego dnia jest w stanie pierwszego), test manifestu
  (`allowBackup`, każda domena w regułach), blokada przy wczytaniu (zajęta → odmowa bez okna), `onImported` tylko po zatwierdzonym imporcie,
  stany widżetu A–D i ekranu konfiguracji E–I, `backupDaysLabel` („1 dzień”), `backupWarningSentences` (kolejność zdań), `ReadOnlyDatabase`.
- **Na emulatorze:** `rm` pliku z powłoki **nie** symuluje awarii (dostawca Pobranych odtwarza plik pod tym samym adresem) — usuwać w aplikacji
  Pliki. `adb shell input text` z wielką literą w polu hasła dał różne hasła — wpisywać małymi. `uiautomator` widzi drzewo Fluttera tylko przy
  włączonej usłudze „Accessibility Menu” (zostawiona włączona). Oficjalne `age`: `{grobing}/_notka/age.exe` v1.3.2, tylko uruchamiane; z hasłem
  pyta w terminalu, więc w skrypcie plik klucza otwiera moduł aplikacji.
- **Na wydaniu:** `aapt` (bez `INTERNET`; nowe uprawnienia z punktu 5), czas zabezpieczenia klucza (punkt 6), `bmgr`.
- **Bramka D2:** `tool/backup_check.dart write` na kopii z 2026-12-14 → `age` → `tar` → `verify`, w folderze pod `personal_data_dir`, potem
  usunięty; oczekiwany odcisk `a27902c2d1f15ef1…`.

### Fixes after qa (2026-12-15)
Usterki znalezione testami `qa`, poprawione w kodzie aplikacji:
1. **Sekcja kopii znikała na czas ponownego odczytu `backup.json`** (po wczytaniu kopii, po działaniu, po powrocie do aplikacji), więc wszystko
   pod nią skakało, a wynik importu uciekał poza ekran. Teraz do końca odczytu zostaje ostatni znany stan (`_knownBackup` w `data_state_screen.dart`).
2. **Przycinanie stanów przy cofniętym zegarze:** gdy nowy dzień był najstarszy, nic nie było usuwane i stanów robiło się 31. Teraz odpada najstarszy
   inny dzień (`backup_history.dart`).
3. **Błąd w środku archiwum był zastępowany przez „File closed”** z zamykania pliku, więc ekran pokazałby „Kopia nie powiodła się
   (FileSystemException)” zamiast polskiego powodu (warunek 5). Teraz zamknięcie po błędzie nie przykrywa pierwotnego błędu (`backup_archive.dart`).
4. **Z przeglądu `ui`:** krok 1 konfiguracji „Zabezpieczam klucz hasłem — to potrwa do minuty…” zamiast „(ok. 15 s)”; konfiguracja łapie też
   `Error`, nie tylko wyjątek (`backup_setup_screen.dart`).

## Verification
> `qa`, 2026-12-15. Flutter 3.41.1. **`flutter test`: 293 zielone** · `flutter analyze`: bez uwag · `dart format`: bez zmian.
> Emulator `Medium_Phone_API_36.1`, wyłącznie wymyślone dane (nigdy nie miał prawdziwych).

### AC → evidence

| Warunek | Dowód |
|---|---|
| 1 Kopia w tle, bez internetu | `background_backup_test` (15): nic nie skonfigurowane → koniec bez blokady; blokada zajęta → ponowienie; inna wersja schematu → koniec; bez zmian → koniec; zmiana 3 min temu → „później” za 7 min; cisza 10 min → kopia „w tle” ze stanem dnia; limit 60 min; zegar cofnięty; nieudana → ponowienie i zapisany powód; zmiana w trakcie → „jeszcze raz” · znacznik zmian: otwarcie, odczyt i `VACUUM INTO` go nie zmieniają, zapis tak, `history/` i `backup.json` nie są danymi · `app_start_test`: zapis przez drift zamawia kopię · `import_from_document_test`: udany import zamawia, odmowa i zamknięte okno nie · emulator (debug): zmiana → `WM-SystemJobScheduler: Scheduling work` → **kopia w tle po 10,5 min**, ekran „14:39 (w tle)” · **wydanie, `aapt`: bez `INTERNET`**; są `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` (WorkManager) i wewnętrzne `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` · `allowBackup=0` i reguły w manifeście wydania; test reguł (każda domena w obu sekcjach) · **`bmgr backupnow` na wydaniu: „Backup is not allowed”** |
| 2 Stany z 30 dni | `backup_history_test` (11): trzy dni → trzy stany; dwie kopie dnia → jeden, późniejszy; 35 dni → 30 najnowszych; rzadkie zmiany zostają; zegar cofnięty → nowy dzień zostaje, a i tak ≤ 30 (usterka znaleziona i poprawiona); `.part` nigdy nie jest stanem; dzień kalendarza telefonu · `backup_archive_test`: `history[]`, ścieżki i odciski = pliki · `backup_service_test`: K4 — stany przechodzą do nowej kopii · ekran: „1 dzień, od 2026-12-15”, test „1 dzień / N dni” |
| 3 Stan sprzed wskazanego dnia | `backup_service_test`: wymyślone spotkanie dzień 1 → kopia; dzień 2 usunięte → kopia; plik otwarty kluczem z pliku klucza i hasła → `history/2026-12-14.db` **ma spotkanie**, `history/2026-12-15.db` i `friendsheet.db` nie; odcisk dnia 1 w manifeście = odcisk danych z dnia 1 |
| 4 Otwiera się bez aplikacji | **wektory C2SP 92/92** i zgodność z oficjalnym `age` v1.3.2 w obie strony (skrypt poza repo, na module z repo; kod wyjścia 0 tylko przy zerze porażek) · `age_test` i `tar_reader_test` z Grobinga · pliki z emulatora (konfiguracja i „od nowa”) → **oficjalne `age` → `tar -xzf` (Windows) → `verify`: wszystko OK**, odcisk = ekran; stary klucz nie otwiera nowej kopii · bramka D2 niżej · plik klucza z hasłem otwierany modułem aplikacji (oficjalne `age` pyta o hasło w terminalu — bez sprawdzenia ręcznego) |
| 5 Nieudana kopia na „Stanie danych” | `backup_service_test`: `not_found`, `no_access`, `write_failed` → polski powód, data udanej bez zmian, dane i stare pliki nietknięte; następna udana kasuje uwagę · `backup_section_test` (14): A, B, „(w tle)”, D z dwoma zdaniami w kolejności, błąd odczytu `backup.json`, C, #8d, wejście w konfigurację · `backup_setup_screen_test` (12): E–I, pierwsza kopia nieudana po obu plikach → konfiguracja jest, próba zapisana · emulator (debug i wydanie): plik kopii usunięty w aplikacji Pliki → „Zrób kopię teraz” → uwaga z datą i powodem (zrzuty D jasny i ciemny) |

### Data gate
- **Prawdziwa kopia (D2 = a), tylko na komputerze**, folder pod `personal_data_dir`:
  `tool/backup_check.dart write` → oficjalne `age` → `tar -xzf` → `verify` → SQLite w Pythonie.

  | | Wynik |
  |---|---|
  | Kopia z prawdziwych danych | 0,46 MB, 1 stan dnia, schemat v1 |
  | Liczby wierszy (w kopii = po rozpakowaniu) | spotkania 1029 · notatki 286 · osoby 157 · pary 18 · aktywności 67 · tematy 141 · grupy 10 · uczestnictwa 3907 · aktywności przy spotkaniach 2383 · ksywki 57 · przypisania do grup 117 · osoby przy tematach 141 · zdjęcia 0 — **= [[RECON]] i ISSUE-004/005** |
  | Odcisk | **`a27902c2d1f15ef1…` = ISSUE-004 i ISSUE-005**, ten sam w manifeście, po rozpakowaniu i w stanie dnia |
  | `verify` | format 1 · pliki = manifest (2) · rozmiar i SHA-256 2 z 2 · `integrity_check` ok · liczby = manifest · odcisk = manifest · stan dnia ok |
  | SQLite niezależny (Python 3.50.4) | `integrity_check` ok · 1029 spotkań · 286 notatek · 157 osób · `user_version` 1 |
  | Plik kopii pierwszej wersji | SHA-256 przed i po: oba zaczynają się od `0A2263A5` (porównane pierwsze 8 znaków; narzędzie plik tylko czyta) |
  | Sprzątanie | folder bramki usunięty w całości; w `personal_data_dir` to samo co przed (4 pliki, 4 foldery) |
- **Przerwanie w połowie:**
  - testy: błąd zapisu po migawce → dane, stary plik w Dysku i stany nietknięte, folder roboczy usunięty; zamknięte okno w konfiguracji → nic
    skonfigurowane; folder roboczy po zabitej kopii usuwany na starcie (tylko bez blokady); `.part` stanu usuwany; blokada zwalniana po
    każdym wyniku importu;
  - emulator, wydanie: **aplikacja zabita w kroku „Zabezpieczam klucz” ponownej konfiguracji** → po starcie odcisk `842266aa2a33dc79`, ostatnia
    udana kopia i zapisana nieudana próba **takie same jak przed**, w Pobranych żaden nowy plik.
- **Zmiana schematu:** nie dotyczy (v1). Odczyt stanu w innej wersji schematu bez migracji — test (`ReadOnlyDatabase`).
- **Kopia odtworzona na drugim urządzeniu:** nie dotyczy tego zadania — odtworzenie w aplikacji to [[ISSUE-007-restore]]. Tu kopia otwarta na
  komputerze oficjalnymi narzędziami, także z prawdziwych danych.
- **Źródło nietknięte:** plik kopii pierwszej wersji (wyżej); migawka i stany tylko czytane przy archiwizacji (test SHA-256).

### Privacy
- W zmianach tylko wymyślone osoby: „Testowa” (rdzeń „Testow-”, zamienione z „Testyna” przy `qa`), „Przykładek”, „Zmyślona”, „Wymyślone
  spotkanie…”. Testy nie zawierają fragmentu prawdziwej kopii.
- Log wydania po przejściu (88 wierszy procesu): **0 trafień** wymyślonych rdzeni, hasła testowego i `AGE-SECRET-KEY`; bufor awarii pusty.
- Narzędzie `backup_check` wypisuje same liczby i odciski (test: żadna wartość wymyślonej kopii w wyjściu).
- **Wektory C2SP nie trafiają do repo:** to pliki binarne, a strażnik odmawia binarnych spoza listy; wyjątek to decyzja autora
  (`personal-data.md`). Do zapisania przez `docs` (niżej).

### Screen review (`ui`, subagent)
Jedna usterka: „ok. 15 s” przy zmierzonych 30,9 s (wydanie) → **„Zabezpieczam klucz hasłem — to potrwa do minuty…”**, poprawione i w specyfikacji.
Uwagi: `on Exception` nie łapał `Error` → poprawione z testem · twarde spacje po jednoliterowych słowach i „dziś” wyrównane pod datą → do
ISSUE-008. Odstępstwa `dev` dopisane do specyfikacji (#8d w praktyce „Trwa kopia w tle…”, D8 ostatni znany stan, zdanie (2) w nowym wierszu,
od nowa kasuje starą próbę, komunikat blokady na konfiguracji). Zgodne: elementy i kolejność, stany, tryb ciemny, kontrast 9 par z tokenów
Fluttera 3.41.1 = tabele specyfikacji, cele dotyku 48 dp, 200 %, długi powód, kolor nigdy sam.

### Author: feel (stop #2)
Autor, 2026-12-15, emulator z wydaniem i wymyśloną kopią w rozmiarze prawdziwej:
1. **Przepływ** (⋮ → „Stan danych” → „Skonfiguruj kopię” → hasło → dwa okna „Zapisz jako” → z powrotem): **ok**.
2. **Tempo** (ok. 30 s do pierwszego okna, tekst „to potrwa do minuty”): **ok**.
3. **Wygląd** (nieudana kopia, jasny i ciemny): **ok**.

### Not checked live
- kopia do prawdziwego Dysku Google (na emulatorze Pobrane) — do sprawdzenia po instalacji (ISSUE-022);
- kopia w tle na telefonie autora (oszczędzanie baterii, Doze) i czas zabezpieczenia klucza na telefonie — ISSUE-022;
- plik klucza otwarty oficjalnym `age` z hasłem wpisanym w terminalu (w skrypcie otwiera go moduł aplikacji);
- stan C „Robię kopię…” na zrzucie (kopia wymyślonych danych trwa poniżej sekundy) — sprawdzony testem widżetu;
- zapis do Dysku przerwany w połowie (niepełny plik w Dysku do następnej kopii) — opisany w [[backup-format]], nie wywołany.

### Package for docs
- **`friendsheet-code`:** `README.md` · `pubspec.yaml` · `pubspec.lock` · `android/app/build.gradle.kts` · `android/app/src/main/AndroidManifest.xml` ·
  `android/app/src/main/res/xml/data_extraction_rules.xml` · `android/app/src/main/kotlin/com/friendsheet/journal/MainActivity.kt`,
  `BackupDocuments.kt`, `BackgroundBackup.kt` · `lib/main.dart` · `lib/app/friendsheet_app.dart`, `data_state_screen.dart`,
  `backup_setup_screen.dart`, `warning_box.dart` · `lib/import/import_from_document.dart` · `lib/backup/age/age.dart`, `age/bech32.dart`,
  `background.dart`, `background_backup.dart`, `backup_archive.dart`, `backup_documents.dart`, `backup_history.dart`, `backup_service.dart`,
  `backup_settings.dart`, `data_stamp.dart`, `tar_reader.dart`, `tar_writer.dart` · `tool/backup_check.dart` · testy: `test/app_start_test.dart`,
  `test/repo_invariants_test.dart`, `test/app/data_state_screen_test.dart`, `test/app/backup_section_test.dart`,
  `test/app/backup_setup_screen_test.dart`, `test/import/import_from_document_test.dart`, `test/backup/age_test.dart`,
  `test/backup/tar_reader_test.dart`, `test/backup/backup_history_test.dart`, `test/backup/backup_archive_test.dart`,
  `test/backup/backup_service_test.dart`, `test/backup/background_backup_test.dart`, `test/support/backup_fakes.dart`,
  `test/support/screen_helpers.dart`, `test/tool/backup_check_test.dart`.
- **`friendsheet-vault`:** `backlog/issues/ISSUE-006-backup.md` · `backlog/BACKLOG.md` · `05_DESIGN/stan-danych.md` · `05_DESIGN/konfiguracja-kopii.md`
  (nowy) · `04_ARCHITECTURE/backup-format.md` (nowy) · `04_ARCHITECTURE/decisions/ADR-004-backup-format-and-history.md` (nowy) · plus pliki
  zamknięcia `docs` (`CURRENT_STATE.md`, `DOC_MAP.md`).
- **`friendsheet-agents`:** nic.
- **Do zapisania przez `docs`:** [[backup-format]] → `history[]`: odcisk stanu liczony z plikami zdjęć tej kopii (Dev report, odstępstwo 2) ·
  *Evidence* w [[backup-format]] (wyżej) · wiersz ISSUE-008: twarde spacje, „dziś” pod datą · sprawa dla autora w *Parked* albo *Waiting*:
  wyjątek w strażniku dla `test/backup/age_testkit/` (publiczne wektory C2SP), żeby szły w `flutter test`, a nie tylko w skrypcie · dopiski
  z *Closing (docs)* planu.

## Closure
> `docs`, 2026-12-15. **Zamknięte.** Każdy warunek ma dowód w *Verification*; bramka „Dotyka danych” kompletna: kopia z prawdziwych danych
> otwarta na komputerze oficjalnymi narzędziami, odcisk `a27902c2d1f15ef1` = ISSUE-004; przerwanie sprawdzone testami i zabiciem aplikacji.
> Autor na stopie #2: przepływ, tempo i wygląd „ok”.

- **Zapisane w vaulcie:** [[ADR-004-backup-format-and-history]] (accepted) · [[backup-format]] (`active`, *Evidence*, odcisk stanu dnia) ·
  [[stan-danych]] i nowa [[konfiguracja-kopii]] · `DOC_MAP.md` (`backup-format.md`, `konfiguracja-kopii.md`).
- **Przeniesione dalej:** [[ISSUE-007-restore]] → *Technical Notes* (odczyt formatu v1 ze stanami dni) · wiersze ISSUE-008, ISSUE-009 (D16),
  ISSUE-022 (to, czego nie sprawdzono na żywo), ISSUE-027 · *Parked*: wektory C2SP w `flutter test` (wyjątek w strażniku — decyzja autora).
