---
title: "ISSUE-034 — Zrzuty w README z wymyślonymi osobami"
type: issue
stage: 2
priority: SHOULD
created: 2026-12-16
updated: 2026-12-17
---

# ISSUE-034 — Zrzuty w README z wymyślonymi osobami

## Scope
Repozytoria są publiczne, bo aplikacja jest też portfolio ([[PROJECT_BRIEF]] → *Security*). README kodu opisuje aplikację, ale nie pokazuje
żadnego ekranu, bo strażnik danych odrzuca każdy obraz poza ikonami w `android/app/src/main/res/`. To zadanie dodaje **drugi wyjątek**:
jeden folder zrzutów w `friendsheet-code`, wpisany w strażniku, w `.gitignore` kodu i w testach strażnika (`personal-data.md` → *The lock*:
„następny wyjątek dopisuje się po decyzji autora w trzech miejscach”). README dostaje **2–3 zrzuty z emulatora**: dodawanie spotkania
i listę spotkań na wymyślonych osobach.

Decyzja autora: D5 = (b) na stopie #1 [[ISSUE-009-quick-add]] (2026-12-16) — osobne zadanie po ISSUE-010, bo zmiana strażnika idzie
z własnym commitem i przeglądem. Wcześniej D3 w [[ISSUE-002-code-repo]] przeniosło zrzuty do *Parked*.

**Obraz wypchnięty do publicznego repo zostaje w historii na zawsze.** Zawartości obrazu strażnik nie przeczyta, więc autor ogląda zrzuty,
zanim wyjdą.

## Acceptance Criteria
- [x] **README pokazuje dodawanie i listę spotkań** („gotowe, gdy” z tabeli): 2–3 zrzuty (zestaw — D1) w sekcji na początku README,
      z podpisem, że osoby i spotkania są wymyślone. Linia *Stan* w README mówi, co aplikacja dziś umie.
- [x] **Na zrzutach tylko wymyślone osoby:** wszystko, co widać, pochodzi z wymyślonej kopii zapisanej w repo jako tekst, który sprawdził
      strażnik (D2). Zrzuty robi agent na emulatorze `Medium_Phone_API_36.1`, który nigdy nie miał prawdziwych danych ([[ISSUE-006-backup]]
      → *Verification*). Na pasku stanu nie ma ikon powiadomień ani prawdziwej godziny.
- [x] **Strażnik przepuszcza tylko ten folder:** `friendsheet-code/docs/screenshots/<nazwa>.png` według D3. Przy commicie sprawdza plik
      z indeksu, nie z dysku. Wszystko inne strażnik traktuje jak dotąd. **Test strażnika to sprawdza** (lista przypadków w *AC → evidence*).
- [x] **`.gitignore` kodu** ma jedną linię wyjątku pod blokiem danych osobowych. Wspólny blok (`personal-data.gitignore`) się nie zmienia.
      Test: plik w tym folderze widać tylko w `friendsheet-code`, a inne typy plików są tam dalej ukryte.
- [x] **Autor widzi zrzuty przed commitem** (stop #2). Bez jego „ok” nic nie wychodzi.
- [x] **Reguła `personal-data.md`** wymienia dwa wyjątki i mówi, czego nowy nie łapie.

## Out of Scope
- **Zrzuty do sklepu Google Play** → ISSUE-022. Sklep ma własne wymagania co do rozmiaru, więc wyjątek dla nich rozstrzygnie tamto
  zadanie.
- **Zmiany ekranów aplikacji.** Usterka zauważona na zrzucie trafia do `BACKLOG.md`, nie do tego zadania.
- **Automatyczne odświeżanie zrzutów** (test, który sam je robi) i GIF-y albo wideo.
- **README po angielsku**, zrzuty w vaulcie i w repo agentów.
- **Inne wyjątki strażnika** — wektory C2SP modułu `age` zostają w *Parked*.

## Technical Notes
- **Prior art 1 — ikony (ISSUE-002):** `Test-AppImage` w `personal-data-guard.ps1` przepuszcza png/jpg/jpeg/gif/webp pod
  `friendsheet-code/android/app/src/main/res/`. To samo robi `Test-KnownBinary`: binarka w tym miejscu nie jest „nieczytelna”. W `.gitignore`
  kodu są `!`-linie pod blokiem, po jednej na typ, nigdy cały folder, bo wtedy wróciłoby też `*.db`. Testy: `personal-data-guard.tests.ps1`,
  wiersze z `ic_launcher.png`, `UiImageNames` i *.gitignore in the REAL repos*.
- **Prior art 2 — Grobing ISSUE-044 (wieńce):** wyjątek to **jedna nazwa w jednym folderze** (`!/assets/wreaths/wieniec-*.png`), a strażnik
  czyta jeszcze **pierwsze 26 bajtów PNG**: 640 × 640, szary z kanałem alfa, bo „zdjęcie nie jest ani jednym, ani drugim”. Bierzemy wzór.
  **Inaczej:** Grobing czyta nagłówek z dysku. Wtedy zdjęcie dodane do indeksu, a potem podmienione na dysku na plik o dobrym rozmiarze,
  przeszłoby przy commicie. Tu przy commicie liczy się **plik z indeksu** (surowe bajty z `git cat-file`, nie tekst).
- **Emulator:** `Medium_Phone_API_36.1` ma 1080 × 2400 px przy 420 dpi, czyli 411 × 914 dp. Ten sam układ w dp daje ekran 540 × 1200 px
  przy 210 dpi (`adb shell wm size` / `wm density`). Emulator ma jedno konto Google: na dawnych zrzutach pasek stanu pokazywał ikony
  powiadomień. **Tryb demonstracyjny SystemUI** ustawia stałą godzinę i pełną baterię oraz chowa ikony powiadomień.
- **Wymyślona pełna kopia** (`tool/write_fake_copy.dart --full`) ma liczby prawdziwej, ale nazwy z numerami („Wymyślony obiad u znajomych
  1029”, „Zmyślona aktywność 14”) i daty do 2027-04, więc lista zaczyna się od zaplanowanych. Start bez skonfigurowanej kopii pokazuje
  czerwoną uwagę „kopii jeszcze nie było”. To dobre dane do testów, słabe na wizytówkę (D2).

## Implementation plan
> `planning`, 2026-12-16 (auto-flow, bez `ui`: zadanie nie zmienia ekranu, pokazuje gotowe). **Nie dotyka danych autora:** bez schematu,
> importu ani kopii na prawdziwych danych. Emulator ma tylko wymyślone dane. **Dotyka prywatności:** zmienia strażnika.

### Decisions for stop #1
Podgląd ekranów (dawne zrzuty z przeglądów, wymyślona pełna kopia, poza repo):
start z listą `file:///C:/Users/user/AppData/Local/Temp/claude/s/390473335312/scratchpad/review/01-lista-jasny.png` ·
szukanie `…/review/03-filtr-i-slowo.png` · szczegóły `…/review/05-szczegoly-z-notatkami.png` · lista w ciemnym `…/review/11-lista-ciemny.png` ·
„Nowe spotkanie” (ciemny) `file:///C:/Users/user/AppData/Local/Temp/claude/s/170114644238/scratchpad/shots/d2-ready.png`.

| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Zestaw zrzutów** (trzy obok siebie, jasny motyw, chyba że napisano inaczej) | **Z1:** start z listą · „Nowe spotkanie” z trzema osobami · start z listą w ciemnym · **Z2:** start z listą · „Nowe spotkanie” z trzema osobami · szukanie: wybrana osoba i słowo z nazwy, spotkanie sprzed lat · **Z3:** start z listą · „Nowe spotkanie” · szczegóły spotkania z notatkami | **Z2.** To dokładnie zdanie z README: „spotkanie zapisujesz w minutę (2), a po latach szybko wracasz (3)”. Ciemny motyw i notatki to dodatki; notatki dostaną własny ekran w ISSUE-011 |
| D2 | **Dane na zrzutach** | **W1:** wymyślona pełna kopia, która już jest: 1029 spotkań, nazwy z numerami, daty do 2027. Bez nowego kodu; od razu widać, że to dane testowe · **W2:** mała kopia do pokazania, nowy tryb `--showcase` w `tool/write_fake_copy.dart`: ok. 30 spotkań z ostatnich miesięcy, nazwy jak w prawdziwym dzienniku, bez numerów i bez miejsc („Planszówki”, „Kawa po pracy”), osoby dalej tylko z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład-, jedna grupa i jedna para. Koszt: jedna funkcja i test. **Ryzyko:** zwykłe słowo w nazwie może być pierwszym słowem prawdziwego spotkania — wtedy strażnik odmówi commitu generatora i zapytam Cię o wyjątek według *Using the lock* | **W2.** Zrzuty to wizytówka (Twoje słowa przy D5), a nazwy z numerami i daty z 2027 wyglądają jak test. Wszystko, co widać na obrazie, i tak przechodzi przez strażnika jako tekst generatora |
| D3 | **Jak ciasny wyjątek.** *Przed czym się chronimy:* przed tym, że do publicznego repo trafi obraz z prawdziwymi danymi — zdjęcie z galerii albo zrzut z Twojego telefonu — wrzucony przez pomyłkę do folderu zrzutów, przez Ciebie albo przez agenta | **G1:** folder `docs/screenshots/`, tylko PNG — jak przy ikonach. Nie łapie niczego, co jest PNG · **G2:** G1 i nazwa z małych liter, cyfr i łączników, a strażnik czyta nagłówek: **PNG dokładnie 540 × 1200**, czyli połowa ekranu emulatora. Zdjęcie z aparatu i pełny zrzut z każdego telefonu, także Twojego, odpadają. Zrzut do README trzeba zrobić celowo w tym rozmiarze. Koszt: ok. 20 linii w strażniku i 10 przypadków w testach · **G3:** G2 i lista nazw plików w strażniku — każdy nowy zrzut to zmiana strażnika | **G2** — wzór wieńców z Grobinga (ISSUE-044), który zaakceptowałeś. Na GitHubie zrzut 540 px wyświetlony w szerokości ok. 270 px jest ostry. Czego nie łapie: zrzutu z prawdziwymi danymi celowo przeskalowanego do 540 × 1200 — na to jest stop #2 |

**Stop #1 — 2026-12-17, autor: „zatwierdzam rekomendacje”** → D1 = Z2 (start · „Nowe spotkanie” · szukanie), D2 = W2 (mała
wymyślona kopia `--showcase`), D3 = G2 (folder, nazwa, PNG 540 × 1200 z indeksu).

### What you will see after this task
Przy Z2, W2 i G2: README `friendsheet-code` zaczyna się od zdania o dzienniku, a pod nim stoją trzy wąskie zrzuty obok siebie. Pierwszy:
start „Friendsheet” z liczbą spotkań (ok. 30) i listą ostatnich spotkań. Drugi: „Nowe spotkanie” z trzema wybranymi osobami (np.
„Testowa W.”) i aktywnością. Trzeci: szukanie, które po wybraniu osoby i słowie „plan” znajduje planszówki sprzed dwóch lat. Pod spodem
linia „Zrzuty z emulatora; osoby i spotkania są wymyślone”. Pasek stanu ma godzinę 12:00 i nie ma ikon. W `docs/screenshots/` leżą trzy
pliki PNG; inny obraz w tym folderze strażnik odrzuca z komunikatem.

### Technical choices (not for decision)
- **Strażnik** (`friendsheet-agents/.claude/hooks/personal-data-guard.ps1`): obok `Test-AppImage` drugi wyjątek, tylko w `friendsheet-code`,
  tylko `docs/screenshots/<[a-z0-9-]+>.png` (bez podfolderów). Plik przechodzi, gdy **pierwsze 24 bajty** to sygnatura PNG i nagłówek IHDR
  z szerokością 540 i wysokością 1200. Źródło bajtów: przy `git add` (hook Claude'a) — plik z dysku; przy `pre-commit` i w zmianach
  w indeksie — **blob z indeksu**; przy `-ScanTracked` — blob z `HEAD`. Zły nagłówek → odmowa „zdjecie albo film” z dopiskiem „zrzut do
  README: PNG 540 x 1200”. Wyjątek liczy się też jako znana binarka (`Test-KnownBinary`), żeby nie było odmowy „plik binarny”. `Write`
  narzędziem do tego folderu dalej odmawia: pliku jeszcze nie ma, a zrzuty przychodzą z `adb pull`, nie z `Write`. W komentarzu na
  górze: wpis w *THE LIST* i w *WHAT IT DOES NOT CATCH* (treść zrzutu w dobrym rozmiarze).
- **`.gitignore` kodu:** pod wyjątkiem ikon jedna linia `!/docs/screenshots/*.png` z komentarzem (ISSUE-034, decyzja D3, strażnik sprawdza
  rozmiar). Bez `**`, czyli bez podfolderów.
- **Wymyślona kopia do pokazania (W2):** `showcaseFakeCopy()` w `tool/write_fake_copy.dart` i flaga `--showcase`. Format jak w `--full`
  (kopia pierwszej wersji, którą import przyjmuje). Stałe daty od 2026-09 do 2026-12-14 i kilka starszych, w tym planszówki sprzed dwóch lat
  dla trzeciego zrzutu. Ok. 8 osób z czterech rdzeni, jedna grupa trzech osób, jedna para, kilka aktywności i kilka notatek, żeby licznik
  notatek w wierszu był widoczny. Generator jest deterministyczny: ten sam plik za każdym razem.
- **Zrzuty:** emulator przełączony na 540 × 1200 i 210 dpi, tryb demonstracyjny (12:00, pełna bateria, bez powiadomień), `pm clear`,
  wymyślona kopia wczytana przez „Stan danych”. Potem **kopia skonfigurowana testowym hasłem do Pobranych**, żeby start pokazywał
  zwykły stan bez czerwonej uwagi — to prawdziwy stan aplikacji ze skonfigurowaną kopią. Pliki: `01-lista.png`,
  `02-nowe-spotkanie.png`, `03-szukanie.png`. Tekst wpisywany przez `adb input text` tylko w ASCII; osoby wybierane dotknięciem
  podpowiedzi. Po zrzutach `wm size reset`, `wm density reset`, wyjście z trybu demonstracyjnego.
- **README:** sekcja z trzema `<img src="docs/screenshots/…" width="260" alt="…">` zaraz pod wstępem; nowa linia *Stan*; w *Zasady* krótki
  punkt „Zrzuty w README”: folder, rozmiar, emulator, tryb demonstracyjny i komendy powrotu. Następne odświeżenie zrzutów idzie tą samą drogą.
- **Bez nowych bibliotek, narzędzi i uprawnień aplikacji.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą): na `Medium_Phone_API_36.1` przełącz rozmiar i gęstość, włącz tryb demonstracyjny, uruchom
   aplikację i zrób jeden zrzut startu. Sprawdź: (1) nagłówek ma 540 × 1200; (2) układ jest ten sam co na
   `…/review/01-lista-jasny.png`, z tymi samymi łamaniami linii; (3) tekst jest ostry w skali 1:1; (4) pasek nie ma ikon powiadomień.
   Jeśli (3) nie przechodzi, zrzuty powstają w 1080 × 2400 i są zmniejszane o połowę w PowerShellu (`System.Drawing`, bez nowych narzędzi).
   Warunek strażnika się nie zmienia. Jeśli (1), (2) albo (4) nie przechodzi, stop przed resztą.
1. **`dev`** — strażnik (`friendsheet-agents`): wyjątek, źródło bajtów, komentarz.
2. **`dev`** — `.gitignore` kodu.
3. **`dev`** — `--showcase` w `tool/write_fake_copy.dart` (przy W2).
4. **`dev`** — zrzuty według zestawu z D1, potem przywrócenie ustawień emulatora.
5. **`dev`** — README.
6. **`qa`** — testy strażnika i generatora, pełne sprawdzenie, obejrzenie każdego zrzutu, stop #2.
7. **`docs`** — `personal-data.md`, zamknięcie, commity w trzech repo i push.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 README | trzy pliki w `docs/screenshots/` · README w podglądzie VS Code (ścieżki względne) pokazuje je obok siebie, z podpisem · linia *Stan* zgodna z `BACKLOG.md` |
| 2 tylko wymyślone | test `write_fake_copy_test` (W2): każda osoba w `--showcase` ma imię i nazwisko z czterech rdzeni; kopia wczytuje się bez odmowy, a liczby kontrolne się zgadzają · commit generatora przechodzi strażnika · `qa` ogląda każdy zrzut: nic spoza wymyślonej kopii, pasek bez ikon, godzina 12:00 · emulator `Medium_Phone_API_36.1` (bez prawdziwych danych, ISSUE-006) |
| 3 strażnik | `personal-data-guard.tests.ps1`, nowa sekcja **[ISSUE-034]**, prawdziwy `git commit` w jednorazowych repo: **przechodzi** PNG 540 × 1200 w `docs/screenshots/01-lista.png` · **odmowa:** PNG 1080 × 2400 w tym folderze · JPG 540 × 1200 w tym folderze · plik `.png` bez sygnatury PNG · nazwa `Zrzut 1.png` · podfolder `docs/screenshots/a/x.png` · `docs/x.png` · ten sam PNG 540 × 1200 w vaulcie i w repo agentów · **w indeksie 1080 × 2400, na dysku podmieniony na 540 × 1200 → commit odmówiony** · `docs/screenshots/x.db` → „baza danych” · `Write` do tego folderu → odmowa · `-ScanTracked` ze śledzonym zrzutem: 0 trafień · hook `git add` (PreToolUse) daje ten sam wynik co `pre-commit`. Wszystkie dotychczasowe testy zielone |
| 4 `.gitignore` | ta sama sekcja testów, *.gitignore in the REAL repos*: `docs/screenshots/x.png` widoczny tylko w `friendsheet-code`; `docs/screenshots/x.jpg`, `x.db` i `a/x.png` ukryte we wszystkich trzech; blok wspólny bez zmian |
| 5 stop #2 | zapis „ok” autora w *Verification* przed commitem |
| 6 reguła | `personal-data.md` → *The lock* i jedyny wyjątek → dwa wyjątki, w tabeli *Czego NIE łapie* zrzut z prawdziwymi danymi w rozmiarze 540 × 1200 |

### When the task touches data
Nie dotyka danych autora: schemat, import, kopia i odtworzenie bez zmian, a na emulatorze są tylko wymyślone dane. **Prywatność:**
odpowiedź na „przed czym się chronimy?” jest w D3. **Przerwanie w połowie:** zostaje emulator w 540 × 1200 albo w trybie
demonstracyjnym; komendy powrotu są w README → *Zrzuty w README*. Zrzuty bez commitu leżą w `docs/screenshots/`; przed decyzją
strażnik ich nie przepuści, a po niej zobaczysz je na stopie #2.

### Verification steps
**Agent:** `powershell -File .claude/hooks/tests/personal-data-guard.tests.ps1` i `command-guard.tests.ps1` — zielone ·
`flutter test`, `flutter analyze`, `dart format` · `personal-data-guard.ps1 -ScanTracked` — 0 trafień · nagłówki trzech plików = 540 × 1200 ·
wymyślona kopia `--showcase` wczytana na emulatorze bez odmowy · obejrzenie każdego zrzutu · README w podglądzie.

**Autor: odczucie** (stop #2, jeden krok):
1. **Wygląd:** obejrzyj trzy zrzuty i README w podglądzie. Czy to chcesz pokazać publicznie? „Ok” → commit i push; opis → poprawka
   i nowe zrzuty.

### Closing (docs)
- **`friendsheet-agents`:** `.claude/hooks/personal-data-guard.ps1`, `.claude/hooks/tests/personal-data-guard.tests.ps1`,
  `.claude/rules/personal-data.md` (`docs`).
- **`friendsheet-code`:** `.gitignore`, `README.md`, `docs/screenshots/01-lista.png`, `02-nowe-spotkanie.png`, `03-szukanie.png`,
  `tool/write_fake_copy.dart`, `test/tool/write_fake_copy_test.dart`.
- **`friendsheet-vault`:** ten plik, `backlog/BACKLOG.md`, `00_START_HERE/CURRENT_STATE.md`.
- **Kolejność commitów:** strażnik działa z dysku, więc hook kodu używa nowej wersji od razu. Commit `friendsheet-agents` idzie
  pierwszy, żeby zmiana strażnika była w historii przed obrazami, które przepuszcza.

### What this plan does not give
Zrzutów do sklepu (ISSUE-022) · odświeżania zrzutów po zmianie ekranu — po ISSUE-011 i dalszych README pokaże starszy wygląd, dopóki ktoś
nie powtórzy kroków z README · ochrony przed zrzutem z prawdziwymi danymi celowo przeskalowanym do 540 × 1200 · angielskiego README.

## Dev report
> `dev`, 2026-12-17. Flutter 3.41.1 (przypięty). `flutter analyze` czyste, `dart format` bez zmian (110 plików). **Testy aplikacji:
> 572 zielone, 1 czerwony — zamierzony:** `test/repo_invariants_test.dart` pilnuje, że jedyny wyjątek w `.gitignore` to ikony, a to zadanie
> dokłada drugi (*For qa*). **Testy strażnika: 293 z 293 zielone** po zmianie (bez nowych przypadków — te pisze `qa`). Testów nie pisałem.
> Bez nowych bibliotek, narzędzi i uprawnień aplikacji.

### What was built
- **Strażnik** (`friendsheet-agents/.claude/hooks/personal-data-guard.ps1`): `Test-ShotPath` (tylko `friendsheet-code`,
  `^docs/screenshots/[a-z0-9-]+\.png$`, z rozróżnianiem wielkości liter) · `Test-ShotHeader` (sygnatura PNG, długość IHDR 13, „IHDR”,
  szerokość 540 i wysokość 1200 — 24 bajty) · `Get-IndexHead` (blob z indeksu przez `ls-files --stage` i `cat-file blob`, **surowe bajty**,
  reszta strumienia czytana i odrzucana; dziedziczy `GIT_INDEX_FILE`) · `Get-DiskHead` · `Test-ShotFile`. `Get-PersonalCategory` dostał
  korzeń repo i źródło bajtów; `Get-FileFindings` przekazuje **`index`** w hooku `pre-commit` i **`all`** (indeks **i** dysk, każda wersja,
  która istnieje, musi przejść) przy `git add` i `-ScanTracked`. `Test-KnownBinary` zna zrzut. Zły zrzut → „zdjecie albo film -- zrzut do
  README: tylko PNG 540 x 1200 w docs/screenshots/, nazwa z malych liter, cyfr i lacznikow (ISSUE-034)”; tę samą podpowiedź dostaje inny
  plik obrazu w tym folderze. `Write` do folderu dalej odmawia (nie ma czego przeczytać). Komentarz na górze: *THE LIST*, *WHAT IT DOES NOT
  CATCH*, *DIFFERENT FROM GROBING*. Plik w czystym ASCII.
- **`friendsheet-code/.gitignore`:** `!/docs/screenshots/*.png` pod wyjątkiem ikon, z komentarzem. Wspólny blok bez zmian.
- **`tool/write_fake_copy.dart`:** `showcaseFakeCopy()` i `--showcase` — 29 spotkań od 2024-11-23 do 2026-12-14 (planszówki u Testowej
  cztery razy w trzech latach), 8 osób z czterech rdzeni, para (1–2), grupa „Wymyślona paczka” (4 osoby), jedna ksywka, 10 aktywności
  („Sport” z dwiema podrzędnymi), 13 notatek z rdzeniem „Wymyślona notatka”, 81 uczestnictw. Nazwy spotkań: najwyżej dwa słowa albo
  krótsze niż 12 liter, a dłuższe z wymyśloną osobą („Kolacja u Wymyślińskich”) — fraza z listy rdzeni ma co najmniej 3 słowa i 12 liter
  (`build-stems.ps1`). `tool/import_check.dart` na tym pliku: **17 z 17 liczb zgodnych, 0 różnic pole po polu, ten sam odcisk po dwóch
  importach** (`2a89cb3b…`).
- **README:** trzy zrzuty pod wstępem (`width="260"`, polskie `alt`), podpis „Zrzuty z emulatora; osoby i spotkania są wymyślone”, nowa linia
  *Stan*, w *Zasady* zdanie o jedynych obrazach poza ikonami, na końcu sekcja **„Zrzuty w README”**: reguła blokady i pięć kroków
  odświeżenia z komendami powrotu.
- **`docs/screenshots/`:** `01-lista.png` (119 KB), `02-nowe-spotkanie.png` (74 KB), `03-szukanie.png` (107 KB) — każdy 540 × 1200.

### Falsifier (step 0)
`Medium_Phone_API_36.1`, `wm size 540x1200`, `wm density 210`: (1) nagłówek 540 × 1200 ✅ · (2) ten sam układ co w 1080 × 2400, te same
łamania linii (porównane na tym samym ekranie z tymi samymi danymi) ✅ · (3) tekst ostry w skali 1:1 — zmniejszanie w PowerShellu
niepotrzebne ✅ · (4) **pasek stanu ❌ za pierwszym razem:** tryb demonstracyjny na Androidzie 16 nie chowa ikon powiadomień (usługi Google
Play i systemu), a jego komendy nakładają się (dwa Wi-Fi, „3G”). **Naprawa:** powiadomienia odłożone na 2 h przez
`cmd notification snooze` (nazwy pakietów sprawdzone, treści nie czytane), tryb demonstracyjny od zera z czterema komendami. Pasek: 12:00,
Wi-Fi, bateria. Sekwencja zapisana w README.

### Deviations from the plan
- **`-ScanTracked` czyta indeks i dysk**, nie blob z `HEAD`: `ls-files` wypisuje pozycje indeksu, a dysk to, co trafi do następnego commita.
  Ostrzej niż w planie.
- **Nazwa na zrzucie 2 bez polskich liter** („Kolacja u Testowej”): `adb shell input text` nie przyjmuje polskich znaków. Osoby i aktywność
  wybrane dotknięciem, więc tam polskie litery są.
- **Kafelki osób pokazują same imiona** („Testowa”, „Zmyślony”), nie „Testowa W.” jak w *What you will see*: aplikacja skraca do imienia,
  gdy jest jednoznaczne (`shortName`, ISSUE-009).
- **Na zrzucie 1 jest „29 spotkań”** (w planie „ok. 30”).
- **Sekcja „Zrzuty w README” na końcu README**, a w *Zasady* jedno zdanie z odsyłaczem — kroki są za długie na punkt listy.

### Checked on the emulator
Build profile z `HEAD` (podpis debug) zainstalowany na miejsce debug z ISSUE-010 · `pm clear` · wymyślona kopia `friendsheet-pokaz-34.json`
w Pobranych → „Stan danych” → „Wczytaj kopię”: **„Kopia wczytana — 17 z 17 liczb zgodnych”, 1,2 s**, odcisk `2a89cb3bcfcdcbbf` = komputer ·
kopia skonfigurowana testowym hasłem do Pobranych (`friendsheet-klucz-034.age`, `friendsheet-kopia-034.age`): „Ostatnia udana kopia
2026-12-17 08:07”, start bez czerwonej uwagi · zrzut 2: „tes” → „Para: Testowa Wymyślińska i Zmyślony Przykładowski” jednym dotknięciem,
„Zmyślona” z „Ostatnio widzianych”, „kol” → „Kolacja”, nazwa; zamknięte przez „Odrzuć” (nic nie zapisane) · zrzut 3: „tes” → Testowa
Wymyślińska (15 spotkań) → „plan” → **„4 spotkania”** z lat 2024–2026; Enter chowa klawiaturę, „Wstecz” czyści pole szukania.
**Strażnik jako hook `git add`** na prawdziwych repo: trzy zrzuty przechodzą (kod 0), a README, generator i `.gitignore` nie mają trafień
z listy rdzeni · ten sam hook z dołożonym na chwilę zrzutem 1080 × 2400 (wymyślone dane) w `docs/screenshots/` → **odmowa** z podpowiedzią
(kod 2); plik usunięty. **Emulator przywrócony:** 1080 × 2400 przy 420 dpi, bez trybu demonstracyjnego, usługa dostępności wyłączona.
W aplikacji zostaje wymyślony dziennik do pokazania; powiadomienia wrócą same po 2 h.

### For qa
- **`test/repo_invariants_test.dart`** (test „only exceptions are app images”) — czerwony z zamiaru: powinien dopuszczać dokładnie dwa wyjątki,
  `!/android/app/src/main/res/**/…` i `!/docs/screenshots/*.png`.
- **Testy strażnika** — sekcja [ISSUE-034] według *AC → evidence*. Do przypadków potrzebny pomocnik, który pisze nagłówek PNG o zadanych
  wymiarach (wzór: `New-PngHeader` w testach strażnika Grobinga). Najważniejszy przypadek: **w indeksie 1080 × 2400, na dysku 540 × 1200 →
  commit odmówiony** (i odwrotnie przy `git add`: dysk zły, indeks dobry → odmowa).
- **`test/tool/write_fake_copy_test.dart` dla `--showcase`:** import bez problemów i bez różnic, ten sam plik za każdym razem, osoby i grupa
  z rdzeni, plik z `--showcase` = `showcaseFakeCopy()`. Reguła z komentarza da się sprawdzić testem: każda nazwa spotkania z co najmniej 3
  słowami i 12 literami zawiera wymyślony rdzeń.
- **Do obejrzenia:** `friendsheet-code/docs/screenshots/` — trzy pliki; README w podglądzie VS Code.
- Pliki zadania w trzech repo — *Closing (docs)* w planie bez zmian.

## Verification
> `qa`, 2026-12-17. Flutter 3.41.1. **`flutter test --timeout 120s`: 579 z 579 zielonych**, `flutter analyze` czyste, `dart format` bez
> zmian. **Testy strażnika: 333 z 333** (było 293; +40 w sekcji [ISSUE-034] i w sprawdzeniu prawdziwych `.gitignore`), **`command-guard`:
> 369 z 369**. Testy dopisane przez `qa`: `personal-data-guard.tests.ps1`, `test/tool/write_fake_copy_test.dart`, zmieniony
> `test/repo_invariants_test.dart`.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 README pokazuje dodawanie i listę | trzy pliki w `docs/screenshots/` (Z2: start z listą · „Nowe spotkanie” z parą jednym dotknięciem, trzecią osobą, „Kolacja” i nazwą · szukanie: osoba + „plan” → 4 spotkania z lat 2024–2026) · README: `<img>` ze ścieżkami względnymi do tych plików, podpis o wymyślonych osobach, linia *Stan* zgodna z `BACKLOG.md` (zrobione: 001–010, 030, 031; bez notatek i osób) · wygląd w podglądzie — stop #2 |
| 2 tylko wymyślone | `write_fake_copy_test` → *the showcase copy*: import bez problemów i bez różnic (29 spotkań, 8 osób, para, grupa), ta sama kopia przy każdym wywołaniu, `--showcase` zapisuje dokładnie ją, **imiona, nazwiska, ksywka i grupa z czterech rdzeni**, **każda nazwa spotkania z ≥ 3 słowami i ≥ 12 literami ma wymyślony rdzeń** (reguła fraz z `build-stems.ps1`), notatki z rdzenia · strażnik (hook `git add`) na wszystkich zmianach zadania w trzech repo: **0 trafień z listy rdzeni** · `qa` obejrzał każdy zrzut (sumy SHA-256 plików w repo = obejrzane): na ekranach tylko osoby, grupa i spotkania z kopii do pokazania; pasek stanu: 12:00, Wi-Fi, bateria, bez ikon powiadomień · PNG bez fragmentów `tEXt`, `iTXt`, `zTXt`, `eXIf`, `tIME` · emulator `Medium_Phone_API_36.1` (nigdy nie miał prawdziwych danych, ISSUE-006) |
| 3 strażnik przepuszcza tylko ten folder | sekcja **[ISSUE-034]**, prawdziwe `git commit` w jednorazowych repo: **przechodzi** PNG 540 × 1200 w `docs/screenshots/01-lista.png` · **odmowa:** 1080 × 2400 · zdjęcie 4000 × 3000 jako PNG · 1200 × 540 (odwrócone) · `.jpg` 540 × 1200 · `Zrzut-1.png` · `zrzut 1.png` · podfolder `a/x.png` · `docs/x.png` · `.png` bez sygnatury · pusty `.png` · ten sam PNG w vaulcie i w repo agentów · **1080 × 2400 w indeksie, 540 × 1200 na dysku → commit odmówiony** · hook `git add`: zły indeks + dobry dysk → odmowa, dobry indeks + zły dysk → odmowa, oba dobre → przechodzi; nieśledzony 540 × 1200 → przechodzi, 1080 × 2400 → odmowa z regułą w komunikacie · `Write` do folderu → odmowa, `x.db` → „baza danych” · `-ScanTracked` ze śledzonym zrzutem → 0 trafień · każdy komunikat bez nazwy i linii (sprawdzenie wycieku) · plik strażnika i testów w czystym ASCII |
| 4 `.gitignore` | `repo_invariants_test`: poza ikonami jedynym wyjątkiem jest `!/docs/screenshots/*.png`, każdy wyjątek pod blokiem · testy strażnika na **prawdziwych** repo (`check-ignore`, tylko odczyt): `docs/screenshots/01-lista.png` widoczny tylko w `friendsheet-code`; `x.jpg`, `x.webp`, `x.db`, `a/x.png`, `docs/x.png` ukryte we wszystkich trzech; wspólny blok bez zmian |
| 5 autor widzi zrzuty przed commitem | stop #2 niżej |
| 6 reguła `personal-data.md` | przy zamknięciu — `docs` (*Closing*) |

### Data gate
**Nie dotyczy:** bez zmian schematu, importu, kopii, odtworzenia i usuwania w aplikacji. Nowy kod to generator wymyślonych danych testowych
(`tool/`) i strażnik w repo agentów. Kopia do pokazania wczytana tylko na emulatorze; `tool/import_check.dart` na niej (komputer, baza
w pamięci): 17 z 17 liczb, 0 różnic, ten sam odcisk po dwóch importach.

### Privacy and release
Bez nowych uprawnień i bibliotek; test manifestu (bez `INTERNET`) zielony w `repo_invariants_test` · `logcat` nie sprawdzany: aplikacja się
nie zmieniła, a emulator miał tylko wymyślone dane · przegląd `ui` nie dotyczy (żaden ekran się nie zmienia; zrzuty pokazują ekrany
przejrzane w ISSUE-009 i ISSUE-010).

### Not checked live
- Wygląd README na GitHubie — po pushu (podgląd VS Code na stopie #2 używa tych samych ścieżek względnych).
- Strażnik przy commicie autora z VS Code — ten sam hook `pre-commit`, sprawdzony prawdziwym `git commit` w jednorazowych repo.

### Stop #2 — author
**„Ok”** (autor, 2026-12-17) — jeden krok, wygląd: trzy zrzuty (`01-lista.png`, `02-nowe-spotkanie.png`, `03-szukanie.png`) i README
w podglądzie; zgoda na publikację w publicznym repo.

### Package files (for `docs`)
- **`friendsheet-agents`:** `.claude/hooks/personal-data-guard.ps1`, `.claude/hooks/tests/personal-data-guard.tests.ps1` · przy zamknięciu
  `docs`: `.claude/rules/personal-data.md`.
- **`friendsheet-code`:** `.gitignore`, `README.md`, `tool/write_fake_copy.dart`, `test/tool/write_fake_copy_test.dart`,
  `test/repo_invariants_test.dart`, `docs/screenshots/01-lista.png`, `docs/screenshots/02-nowe-spotkanie.png`,
  `docs/screenshots/03-szukanie.png`.
- **`friendsheet-vault`:** `backlog/issues/ISSUE-034-readme-screenshots.md` (nowy), `backlog/BACKLOG.md` · przy zamknięciu `docs`:
  `00_START_HERE/CURRENT_STATE.md`.
- **Poza gitem:** zrzuty robocze i `pokaz.json` w katalogu sesji; na emulatorze wymyślony dziennik i pliki `friendsheet-klucz-034.age`,
  `friendsheet-kopia-034.age`, `friendsheet-pokaz-34.json` w Pobranych (testowe hasło, wymyślone dane).
- **Kolejność commitów:** `friendsheet-agents` pierwszy (strażnik w historii przed obrazami).

## Closing
`docs`, 2026-12-17. Wszystkie warunki spełnione; stop #2 „ok”. `personal-data.md` → *The lock* wymienia dwa wyjątki i czego drugi nie łapie.
Do wiersza ISSUE-022: wyjątek dla zrzutów do sklepu rozstrzyga tamto zadanie. Wygląd README na GitHubie — po pushu.
