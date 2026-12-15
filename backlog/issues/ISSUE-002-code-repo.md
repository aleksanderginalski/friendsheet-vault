---
title: "ISSUE-002 — Repo kodu"
type: issue
stage: 0
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-002 — Repo kodu

## Scope
Świeży projekt Fluttera w `friendsheet-code/`, uruchomiony na emulatorze, w **publicznym** repozytorium.

## Decisions for the author (stop #1)
1. **Identyfikator aplikacji** — nieodwracalny: inny identyfikator to dla Androida inna aplikacja. Musi być różny od `com.friendsheet.app`.
   Propozycja: `com.friendsheet.journal`.
2. **Nazwa pod ikoną**, dopóki obie aplikacje są na telefonie.

## Acceptance Criteria
- [x] Flutter przypięty na 3.41.1, jak w Grobingu; globalny Flutter nietknięty.
- [x] Aplikacja startuje na emulatorze i przechodzi pierwszy test.
- [x] Blokada z [[ISSUE-001-agents-repo]] sprawdzona także tutaj, przed pierwszym commitem kodu.
- [x] README, którym autor może się pochwalić: co to jest, ~~zrzuty na **wymyślonych** osobach~~, odnośnik do pierwszej wersji. *Zrzuty
      przeniesione do* BACKLOG → *Parked* (D3, decyzja autora 2026-12-15).
- [x] Aplikacja nie deklaruje dostępu do internetu (test).

## Out of Scope
- Baza danych → [[ISSUE-003-data-model]]. Wygląd → ISSUE-008.

## Technical Notes
- `friendsheet-code/` już istnieje i ma `.gitignore` z blokiem danych osobowych. `flutter create` ma go uzupełnić, nie zastąpić.
- Zaraz po `git init`: `install-git-hooks.ps1` z repo agentów. Bez hooków strażnik odmawia agentom każdego commita.
- **Zrzuty do README to obrazy, a obrazy są zablokowane** poza ikonami aplikacji. Wyjątek (np. `docs/screenshots/`) to decyzja autora na stopie #1;
  dopisuje się go w strażniku, w `.gitignore` i w testach.
- Po decyzji o identyfikatorze uzupełnić `android_package` w `project-config.example.md`.
- Z Grobinga: `analysis_options` i kształt testów.
- Klucz podpisu poza drzewem projektu, jak w Grobingu.

## Implementation plan
> `planning`, 2026-12-15, auto-flow. **Nie dotyka danych:** nie ma bazy, importu ani kopii, więc bramka „Dotyka danych" tu nie obowiązuje.
> **Bez `ui`:** ekran startowy to zaślepka z nazwą, a wygląd powstaje w ISSUE-008. Wzór: ISSUE-002 Grobinga (`{grobing}/grobing-vault`), README
> i testy niezmienników `{grobing}/grobing-code`.

### Decisions for stop #1
Rozstrzygają sekcję *Decisions for the author* wyżej, a D3 dotyczy warunku o README. **✅ Autor przyjął D1–D3 według rekomendacji, 2026-12-15:**
`com.friendsheet.journal` · „Friendsheet 2" · README bez zrzutów. Repo `friendsheet-code` na GitHubie założone przez autora tego dnia.

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Identyfikator aplikacji.** Nieodwracalny od pierwszego wgrania do Google Play (ISSUE-022): sklep rezerwuje go na zawsze, a telefon z danymi nie przyjmie aktualizacji z innym. Do tego czasu zmiana to poprawka w kodzie i testach | `com.friendsheet.journal` · `com.friendsheet.app2` (numer zostaje na zawsze, także gdy starej już nie będzie) · `io.github.aleksanderginalski.friendsheet` (domena, którą autor kontroluje, więc zero ryzyka kolizji; długa, Grobing jej nie wybrał) | **`com.friendsheet.journal`**: wzór starej (`com.friendsheet.app`) i Grobinga (`com.grobing.app`) i mówi, czym aplikacja jest teraz |
| D2 | **Nazwa pod ikoną.** Stara nazywa się „Friendsheet". Odwracalna: zmienia się z następnym wydaniem | „Friendsheet 2" · „Dziennik" · „Friendsheet" (dwie ikony o tej samej nazwie przez co najmniej trzy miesiące po przejściu, więc odpada) | **„Friendsheet 2"**. Agent sprawdzi na emulatorze, czy na siatce ikon nie ucina się do „Friendshe…"; jeśli tak, pokaże to na stopie #2 |
| D3 | **Zrzuty w README.** Pusta aplikacja nie pokazuje żadnych osób, a obrazy poza ikonami są zablokowane | (a) README dziś bez zrzutów, zrzuty razem z wyjątkiem dla obrazów przy pierwszym ekranie z wymyślonymi osobami · (b) wyjątek teraz (strażnik, `.gitignore`, testy) i zrzut pustego ekranu | **(a)**. Zmienia warunek 4: zrzuty wychodzą z tego zadania, a `docs` zapisuje je w *Parked* z warunkiem obudzenia „pierwszy ekran z wymyślonymi osobami (ISSUE-009)" |

### Author steps — once, right after "tak"
Strażnik blokuje agentom `git init` i `git remote`, a klucza agent nie tworzy, żeby hasła nie przeszły przez sesję (lekcja Grobinga).
1. GitHub: **puste** publiczne repo `friendsheet-code`, bez README, `.gitignore` i licencji. Gdyby repo miało pierwszy commit, pierwszy push zostałby
   odrzucony, a `pull` jest zabroniony.
2. Terminal w `friendsheet-code`: `git init -b main` · `git remote add origin https://github.com/aleksanderginalski/friendsheet-code.git`.
3. Klucz przesyłania do sklepu (Play App Signing, jak w Grobingu: zgubiony da się zresetować w Play Console):
   `mkdir $env:USERPROFILE\.keystores\friendsheet` ·
   `keytool -genkey -v -keystore $env:USERPROFILE\.keystores\friendsheet\upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`.
   Hasła wpisujesz sam. **Pytania o imię, firmę i miasto zostaw puste:** certyfikat jest widoczny w każdym APK.
4. Plik `friendsheet-code/android/key.properties` (ignorowany przez git; strażnik nie pozwala agentowi go zapisać):
   `storePassword=…` · `keyPassword=…` · `keyAlias=upload` · `storeFile=<USERPROFILE ukośnikami />/.keystores/friendsheet/upload-keystore.jks`.

Potem „zrobione" i łańcuch jedzie dalej.

### Steps (dev)
1. `install-git-hooks.ps1` z repo agentów, **zanim** cokolwiek trafi do `git add`. Bez hooków strażnik odmawia agentom commitów we wszystkich trzech repo.
2. `flutter create --org com.friendsheet --project-name friendsheet --platforms android .`. Zmierzone w Grobingu: `create` pomija istniejące
   `.gitignore` i README. Złoży identyfikator `com.friendsheet.friendsheet`, więc `namespace` i `applicationId` w `build.gradle.kts` → D1,
   a `MainActivity.kt` do folderu zgodnego z D1. Pakiet Darta zostaje `friendsheet`.
3. `.gitignore`: domyślny plik Fluttera wygenerowany w scratchpadzie, doklejony **pod** blokiem danych osobowych i wyjątkiem ikon, z nagłówkiem
   `# --- Flutter defaults` zamiast obecnej linii-zapowiedzi. Duplikaty usuwa się z części Fluttera, nigdy z bloku.
4. `pubspec.yaml`: opis, `environment.flutter: 3.41.1`, żadnych zależności poza szablonem.
5. `analysis_options.yaml` według wzoru Grobinga: `flutter_lints`, `strict-casts`, `strict-raw-types`, wykluczenia plików generowanych, reguły
   cudzysłowów, `final`/`const`, kolejności importów, typów zwracanych, zamykania strumieni.
6. `lib/main.dart`: `FriendsheetApp`, motyw jasny i ciemny według ustawienia telefonu (domyślne Fluttera), ekran z samą nazwą aplikacji. Bez
   projektowania.
7. Android: `android:label` → D2; podpis wydania z `key.properties` jak w Grobingu, z głośnym błędem buildu `release` bez tego pliku (nigdy klucz
   debug); komentarz, dlaczego identyfikatora nie wolno zmienić.
8. Testy (szablonowy `widget_test.dart` wypada): `test/app_start_test.dart`, `test/repo_invariants_test.dart`, `test/no_cloud_sdk_test.dart`.
9. `README.md` (po polsku): co to jest · dlaczego nowa wersja i odnośnik do pierwszej (`Friendsheet-App`) · zasady: tylko telefon, bez internetu, dane
   nigdy w repo · przypięty Flutter · uruchomienie i testy · podpis wydania i „na telefon tylko z Google Play" · tożsamość aplikacji. Jak powstaje: odnośniki do
   repo agentów i vaulta.
10. Repo agentów: `android_package` → D1 w `project-config.example.md`; `release_keystore_dir` w lokalnym `project-config.md`.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 Flutter 3.41.1, globalny nietknięty | `flutter --version` przed i po: 3.41.1 · test: pin w `pubspec.yaml` · test: jedyna platforma to `android/` |
| 2 Start na emulatorze, pierwszy test | test widżetu: `FriendsheetApp` startuje z nazwą, ma motyw jasny i ciemny · `flutter install --release` na `Medium_Phone_API_36.1`, zrzut aplikacji i siatki ikon (D2) |
| 3 Blokada także tutaj | hooki `pre-commit` i `commit-msg` w `friendsheet-code` mają znacznik strażnika · `git add` próbnego pliku z nagłówkiem klucza prywatnego odrzucony, plik usunięty · pierwszy commit przechodzi przez strażnika z prawdziwą listą |
| 4 README | autor na stopie #2 (D3: bez zrzutów) |
| 5 Bez internetu | test: główny manifest nie prosi o **żadne** uprawnienie · test: `pubspec.lock` bez Firebase, analityki, raportowania błędów i reklam · `aapt dump permissions` na APK release: pusto (INTERNET mają tylko manifesty debug i profile z szablonu, dla narzędzi Fluttera) |
| (identyfikator) | test: `namespace` i `applicationId` = D1, różne od `com.friendsheet.app` · test: blok danych osobowych na górze `.gitignore`, wpisy Fluttera pod nim · test: brak `*.jks`/`*.keystore` w drzewie · `apksigner`: podpis kluczem autora, nie `CN=Android Debug` |

### Verification steps
**Agent na emulatorze:** `dart format` → `flutter analyze` → `flutter test` → build release, `apksigner`, `aapt` → instalacja, start, zrzuty →
próba strażnika z tabeli. Build release bez `key.properties` sprawdzany w kopii repo w scratchpadzie (pliku autora się nie rusza).
**Bez przeglądu `ui`:** nie ma zaprojektowanego ekranu.
**Autor: odczucie (1):** README w podglądzie VS Code (`Ctrl+Shift+V`): czy możesz się nim pochwalić i czy odnośnik do pierwszej wersji się otwiera
(działa tylko, jeśli `Friendsheet-App` jest publiczne).

### Closing (docs)
- Trzy repo: kod (pierwszy commit), vault (ten plik, `BACKLOG.md`, `CURRENT_STATE.md`), agenci (`project-config.example.md`).
- **Pierwszy push `friendsheet-code`:** przegląd każdego pliku, lista i wątpliwości, potem „go" (`git-autonomy-boundary.md`).
- D3 przyjęte → wiersz w *Parked*.

### What this plan does not give
- Test czyta tylko główny manifest. Wtyczka dodana później może wnieść INTERNET przez scalanie manifestów; sprawdzenie APK release (`aapt`)
  trzeba powtarzać przy każdym wydaniu (ISSUE-022).
- Białe mignięcie przy starcie w trybie ciemnym jest możliwe: ekran startu → ISSUE-026, wygląd → ISSUE-008.
- **Zauważone poza zadaniem:** kopia systemowa Androida wysyła dane aplikacji na Dysk Google także bez uprawnienia internetu. Trzeba ją wyłączyć,
  zanim prawdziwe dane trafią do aplikacji na telefonie, a dziś nie ma tego w żadnym zadaniu. Wzór: Grobing, `allowBackup="false"` i reguły
  `dataExtractionRules`. Propozycja: `docs` dopisuje to do *Technical Notes* [[ISSUE-006-backup]].

## Dev report
> `dev`, 2026-12-15. Flutter 3.41.1 przed i po; globalny SDK nietknięty.

### What was built
| Plik | Co |
|---|---|
| `friendsheet-code/` (z `flutter create --org com.friendsheet --project-name friendsheet --platforms android .`) | szkielet Androida; `.gitignore` i blok danych osobowych nietknięte przez `create` |
| `.gitignore` | domyślne wpisy Fluttera pod nagłówkiem `# --- Flutter defaults`, **pod** blokiem danych i wyjątkiem ikon; blok bez zmian |
| `pubspec.yaml` | opis, `environment.flutter: 3.41.1`, zależności tylko z szablonu |
| `analysis_options.yaml` | wzór Grobinga |
| `lib/main.dart` · `lib/app/friendsheet_app.dart` | `FriendsheetApp`: motyw jasny i ciemny Fluttera według ustawienia telefonu, ekran z nazwą |
| `android/app/build.gradle.kts` | `namespace` i `applicationId` = `com.friendsheet.journal`; podpis wydania z `key.properties`; build release bez tego pliku → `GradleException` |
| `android/app/src/main/kotlin/com/friendsheet/journal/MainActivity.kt` | przeniesiony z `com/friendsheet/friendsheet/` |
| `android/app/src/main/AndroidManifest.xml` | `android:label="Friendsheet 2"`; komentarz: żadnego `<uses-permission>` |
| `README.md` | według planu, bez zrzutów (D3) |
| `friendsheet-agents/.claude/rules/project-config.example.md` | `android_package: "com.friendsheet.journal"` |
| `project-config.md` (lokalny, ignorowany) | `release_keystore_dir` |

**Nowe biblioteki:** żadnych. `cupertino_icons` zostaje z szablonu, na razie nieużywane.

### Deviations from the plan
1. **Testów z kroku 8 nie pisałem:** testy należą do `qa`. Usunąłem szablonowy `test/widget_test.dart`, bo sprawdzał licznik z szablonu, którego już
   nie ma, i psułby analizę. Folder `test/` jest pusty.
2. **Krok 1 (`install-git-hooks.ps1`) czeka:** `friendsheet-code` nie ma jeszcze `.git`. Robi się go zaraz po `git init` autora, przed jakimkolwiek
   `git add`.
3. **Build release bez `key.properties` zmierzony na prawdziwym repo, a nie w kopii.** Klucza jeszcze nie ma, więc kopia była zbędna. Wynik:
   `FAILURE … Missing android/key.properties — release builds of Friendsheet must be signed…`, kod wyjścia 1.
4. **Uprawnienia w APK nie będą „puste”.** `aapt` na APK debug: `INTERNET` (z manifestu debug, dla narzędzi Fluttera) oraz
   `com.friendsheet.journal.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. To drugie dokłada AndroidX core: własne uprawnienie aplikacji na poziomie
   podpisu, niewidoczne dla użytkownika i bez dostępu do sieci. Będzie także w release. Dowód do warunku 5: **w release nie ma `INTERNET` ani
   żadnego uprawnienia widocznego dla użytkownika**; jedyny wpis to ten z AndroidX. Test na głównym manifeście („żadnego `<uses-permission>`”)
   pozostaje prawdziwy.
5. IDE (Sonar) ostrzega w manifeście przed ruchem w otwartym tekście (bez znaczenia, bo nie ma internetu) i przed kopią systemową Androida
   (luka spisana wyżej, dla ISSUE-006).

### For qa
- **Już zmierzone:** `flutter analyze`: *No issues found*; `dart format`: 0 zmian; `flutter build apk --debug`: OK; `aapt` na debug:
  `package: name='com.friendsheet.journal'`, `application-label:'Friendsheet 2'`.
- **Testy do napisania** (wzór: Grobing `test/app_start_test.dart`, `repo_invariants_test.dart`, `no_cloud_sdk_test.dart`):
  start `FriendsheetApp` z nazwą oraz motywem jasnym i ciemnym · tylko platforma `android/` · pin 3.41.1 · identyfikator w `namespace`,
  `applicationId` i ścieżce `MainActivity.kt`, różny od `com.friendsheet.app` · blok danych na początku `.gitignore`, `# --- Flutter defaults`
  pod nim, jedyne wyjątki `!` w `android/app/src/main/res/` · brak `*.jks`/`*.keystore` w drzewie · główny manifest bez `<uses-permission>` ·
  `pubspec.lock` bez Firebase, analityki, raportowania błędów i reklam.
- **Czeka na autora:** `git init` i `remote add` w `friendsheet-code` (potem hooki i próba blokady) · klucz i `key.properties` (potem build
  release, `apksigner`, `aapt`, instalacja na `Medium_Phone_API_36.1`, zrzuty, w tym siatka ikon dla D2).

## Verification
> `qa`, 2026-12-15. Kroki autora zrobione tego dnia: `git init`, `remote add`, klucz przesyłania, `key.properties` (ignorowany, nieczytany).
> **Bramka danych:** nie dotyczy, bo nie ma bazy, importu ani kopii. **Przegląd `ui`:** nie dotyczy, bo nie ma zaprojektowanego ekranu.
> **`logcat`:** nie dotyczy, bo aplikacja nie ma żadnych danych.

### Automated
| Warunek | Dowód | Wynik |
|---|---|---|
| 1 Flutter 3.41.1, globalny nietknięty | `flutter --version` 3.41.1 przed i po · `repo_invariants_test`: pin w `pubspec.yaml`, jedyna platforma `android/` | ✅ |
| 2 Start, pierwszy test | `app_start_test`: nazwa na ekranie; motyw jasny, a przy ciemnym trybie telefonu ciemny; wytyczne dotyku, etykiet i kontrastu w obu trybach · APK release na `Medium_Phone_API_36.1` (Android 16): `install` *Success*, `am start` *Status: ok* w trybie jasnym i ciemnym, zrzuty obu | ✅ |
| 3 Blokada tutaj | `install-git-hooks.ps1`: `pre-commit` i `commit-msg` w `friendsheet-code` ze znacznikiem strażnika · `git add` pliku próbnego z nagłówkiem klucza prywatnego: **odmowa** z plikiem i numerem linii, bez treści; plik usunięty, indeks pusty · warstwa gita: ten sam skrypt co w pozostałych repo, sprawdzony prawdziwym `git commit` w testach strażnika z ISSUE-001; pierwszy commit przejdzie przez nią z prawdziwą listą | ✅ |
| 4 README | autor na stopie #2, w podglądzie: **„ok"** (2026-12-15) | ✅ |
| 5 Bez internetu | `repo_invariants_test`: główny manifest bez `<uses-permission>` (komentarze pomijane) · `no_cloud_sdk_test`: `pubspec.lock` bez Firebase, analityki, raportowania błędów i reklam · `aapt` na APK release: brak `INTERNET`; jedyny wpis to `com.friendsheet.journal.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` z AndroidX (`prot=signature` w `dumpsys`), niewidoczny dla użytkownika | ✅ |
| D1 · D2 na urządzeniu | `aapt`: `package: name='com.friendsheet.journal'`, `application-label:'Friendsheet 2'` · szuflada aplikacji (4 kolumny): „Friendsheet 2" mieści się w całości | ✅ |
| podpis wydania | `apksigner verify`: zweryfikowany, podpis kluczem przesyłania autora, nie `CN=Android Debug` · build release bez `key.properties` → `GradleException` (zmierzone przed utworzeniem klucza) | ✅ |
| identyfikator i sekrety | `repo_invariants_test`: `com.friendsheet.journal` w `namespace`, `applicationId` i `package` w `MainActivity.kt`, bez `com.friendsheet.app` · blok danych na początku `.gitignore`, wpisy Fluttera pod nim, wyjątki `!` tylko w `android/app/src/main/res/` · brak `*.jks`/`*.keystore` w drzewie | ✅ |

`flutter test --timeout 120s`: **11/11** · `flutter analyze`: *No issues found* · `dart format`: 0 zmian.
**Czy testy łapią błąd:** chwilowo dopisane `INTERNET` do głównego manifestu i `applicationId = "com.friendsheet.app"` → oba testy czerwone;
pliki przywrócone bajt w bajt, znowu 6/6.

### Not checked live
- Nazwa pod ikoną na siatce pięciu kolumn: może się uciąć do „Friendshe…". Do sprawdzenia po instalacji na telefonie autora (ISSUE-022).
- Białe mignięcie przy starcie w trybie ciemnym: nie oceniano (ekran startu → ISSUE-026).
- Wyjście release przy wtyczce dodanej później: test czyta tylko główny manifest, więc `aapt` trzeba powtarzać przy każdym wydaniu.

**Czego szukałem w plikach paczki i nie znalazłem:** lokalnych ścieżek (`C:\`, `Users\`, `AppData`), haseł, danych z certyfikatu klucza,
plików kopii, baz, zdjęć poza `res/`. Jedyne trafienie to wzór `key.properties` w README z `…` i `<użytkownik>`. PNG w `res/mipmap-*` to domyślne
ikony szablonu Fluttera. `key.properties` jest ignorowany (`git check-ignore`) i nie był czytany.

### Author at stop #2
- README: **„ok"**.
- Klucz przesyłania: **„zostaw"**. Pola certyfikatu wypełnił autor; aplikacje ze sklepu ich nie pokazują (Play App Signing). Decyzja 2026-12-15.

### Fix after the check
- README → *Podpis wydania*: zdanie „certyfikat widać w każdym APK" było za mocne. Przy Play App Signing certyfikat klucza przesyłania widzi
  Google i pliki zbudowane tym kluczem, a aplikacje ze sklepu niosą certyfikat klucza Google. Poprawione.

## Closure
`docs`, 2026-12-15. Commity: `friendsheet-code` d3b43c2 (pierwszy commit repo; wypchnięty po przeglądzie 30 plików i „go" autora) ·
`friendsheet-agents` 96aa902 (wypchnięty) · `friendsheet-vault` — ten commit.
Poza zadaniem, zapisane: zrzuty w README → BACKLOG *Parked*; kopia systemowa Androida → [[ISSUE-006-backup]]; kopia klucza przesyłania →
BACKLOG *Non-code — author*; sprawdzenia na telefonie → wiersz ISSUE-022.
