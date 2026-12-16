---
title: "ISSUE-009 — Szybkie dodawanie spotkania"
type: issue
stage: 2
priority: MUST
created: 2026-12-16
updated: 2026-12-16
---

# ISSUE-009 — Szybkie dodawanie spotkania

## Scope
Pierwszy ekran, który zapisuje dane w nowej aplikacji: **„Nowe spotkanie”**, otwierany z ekranu startowego. Autor wpisuje typowe spotkanie
(trzy osoby, dwie aktywności, nazwa, kilka słów notatki — [[PROJECT_BRIEF]] §3a, kroki 1–2) na jednym ekranie i szybciej niż w starej
aplikacji (H2, [[PROJECT_BRIEF]] §4).

**Droga autora** (D-014, stop #1 [[ISSUE-008-style]]): osoby i aktywności wpisuje z palca, bo ostatnio widziani i częste rzadko pasują.
Pole wpisywania z podpowiedziami jest więc **główną drogą** w „Kto” i „Co robiliście”, a ostatnio widziani, para i grupa jednym dotknięciem —
skrótem obok niego. Wygląd: styl D ([[style]]), układ z [[kierunki]] → *Version 9* jako propozycja do specyfikacji `ui`; do etapu 4
inicjał na kółku w miejscu popiersia.

Z innych zadań przychodzą tu trzy decyzje autora: co ponowny import robi ze spotkaniami wpisanymi w nowej aplikacji ([[ISSUE-004-import]]),
czy uwaga o kopii ma być też na ekranie startowym (D16 w [[stan-danych]], [[ISSUE-006-backup]]) oraz zrzuty w README (*Parked*, D3
z [[ISSUE-002-code-repo]] — budzi się przy pierwszym ekranie z wymyślonymi osobami).

**Do ISSUE-023 autor dalej wpisuje spotkania tylko w starej aplikacji.** Ekran powstaje teraz, na telefon trafia w ISSUE-022, a prawdziwe
wpisy przyjmuje po przejściu.

## Acceptance Criteria
- [x] **Szybciej niż w starej (H2):** typowe spotkanie wpisane z palca na zbudowanym ekranie kosztuje mniej dotknięć niż w starej aplikacji
      (15 · 7 — [[kierunki]] → *H2*; makieta wersji 9: 11 · 7). Policzone na emulatorze według definicji z [[kierunki]] → *H2*.
- [x] **Wpisywanie z palca:** w „Kto” i „Co robiliście” pole z podpowiedziami jest główną drogą i zostaje aktywne po wyborze. Podpowiedzi
      według reguł starej aplikacji (*Technical Notes*), z polskimi znakami.
- [x] **Jednym dotknięciem:** osoba z ostatnio widzianych i para (oboje) — jednym dotknięciem, bez powtórzeń; **grupa — jedno dotknięcie
      pokazuje jej ludzi, a drugie dodaje wybraną osobę albo „Wszystkich”** (D2 = G3, stop #1 2026-12-16; było: „grupa dodaje wszystkich”).
      Skróty widać pod aktywnym, pustym polem „Kto” (D1 = W2).
- [x] **Zapis według reguł modelu** ([[data-model]] → *Rules that are not tables*): nazwa niepusta, najwyżej 50 znaków · waga z ciągu
      1, 2, 3, 5, 8, 13, 21 · dzień jako data kalendarzowa · osoby i aktywności w kolejności wyboru, `position` bez dziur · notatka
      (opcjonalna) jako pierwsza notatka spotkania. Zapis to jedna transakcja: przerwany nie zostawia połowy spotkania.
- [x] **Po zapisie:** potwierdzenie „Zapisane!” ([[style]]) · spotkanie jest w bazie i w następnej kopii w tle · „Stan danych” pokazuje
      o jedno spotkanie więcej · dane sprzed zapisu bez zmian.
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kafelek wyboru z wargą i rola „wybrane” z [[style]] ·
      fokus z klawiatury widoczny na kafelkach i polach (SC 2.4.7) · komunikat pod polem nie chowa się za klawiaturą · kontrast ≥ 4,5 / 3
      w obu trybach · cele ≥ 48 dp · czytnik czyta osoby, stan wyboru i przyciski po polsku.
- [x] **Ponowny import przy spotkaniach z nowej aplikacji (D4 = odmowa, stop #1 2026-12-16):** po zapisie na tym ekranie import odmawia
      i nic nie zmienia (test); start przypomina, że do przejścia wpisuje się w starej aplikacji.
- [x] **Uwaga o kopii na ekranie startowym (D16 = tak, stop #1 2026-12-16):** przy nieudanej, starszej niż 7 dni albo brakującej kopii start
      pokazuje tę samą uwagę co „Stan danych”; decyzja zapisana w [[stan-danych]].

## Out of Scope
- **Lista spotkań, szukanie, poprawianie i usuwanie** → ISSUE-010. Zapisanego spotkania nie poprawia się na tym ekranie.
- **Dopisywanie notatek później** → ISSUE-011; tu tylko notatka przy zapisie.
- **Osoby** (lista, szczegóły, ksywki, urodziny) → ISSUE-012 · **zakładanie i zmiana par i grup** → ISSUE-013; tu tylko wybór istniejących ·
  **drzewo aktywności, ikony, kolory, scalanie** → ISSUE-014.
- **Pytanie o tematy po spotkaniu** → ISSUE-015 · **zdjęcie przy spotkaniu** → ISSUE-017.
- **Popiersia i ludek** → etap 4 (ISSUE-033, ISSUE-024–026); tu inicjał na kółku i panel bez ludka ([[kierunki]] → *Version 9*, „Przed
  etapem 4”).
- **Zmiana schematu bazy:** schemat v1 ma wszystkie pola spotkania.
- **Ekran na telefonie autora** → ISSUE-022.

## Technical Notes
- **Schemat v1 bez zmian:** spotkanie to wiersz `meetings` + `meeting_persons` + `meeting_activities` + `notes` ([[data-model]]). Reguły
  spoza SQL (waga, nazwa, dwa poziomy aktywności, `position` bez dziur) pilnuje ścieżka zapisu i jej testy — [[data-model]] wskazuje
  „ISSUE-009 i dalej”. Rekordy z tej aplikacji nie mają `legacy_id` ([[ADR-001-record-identity]]).
- **Dzień i chwile** ([[ADR-002-meeting-day-and-instants]]): „dziś” to data kalendarzowa telefonu; `created_at` i `updated_at` w UTC
  z mikrosekundami. Import liczy dzień w polskim kalendarzu, ekran — w strefie telefonu; u autora to to samo.
- **Kopia w tle:** każdy zapis przez drift już ją zamawia (`tableUpdates`, [[ISSUE-006-backup]] → *Technical choices*, „gotowe na ISSUE-009”).
- **Strażnik ponownego importu** (`recordsMadeInThisApp`, `lib/import/importer.dart`): liczy rekordy bez `legacy_id` w spotkaniach,
  osobach, aktywnościach, grupach i tematach oraz każde zdjęcie. Spotkanie z tego ekranu nie ma `legacy_id`, więc **dziś import odmówi**
  („w aplikacji są wpisy, których nie ma w żadnej kopii — import by je skasował”). Luka z [[ISSUE-004-import]] → *Dev report*: strażnik
  nie widzi notatek ani łączy dopisanych do rekordów **z importu**. To zadanie tworzy tylko nowe spotkania (ich notatki i łącza wiszą na
  spotkaniu bez `legacy_id`), więc luki nie otwiera; otworzą ją poprawianie (ISSUE-010) i notatki później (ISSUE-011).
- **Ekran startowy dziś:** nazwa i menu ⋮ („Stan danych”, „Odtwórz z kopii” — `lib/app/start_screen.dart`). Menu zostaje (D1
  [[ISSUE-005-data-state-screen]]); D16 w [[stan-danych]] zakładało, że ISSUE-009 da startowi spotkania — co start pokazuje po tym zadaniu,
  rozstrzyga specyfikacja `ui` bez wchodzenia w listę z ISSUE-010.
- **Z przeglądów [[ISSUE-008-style]]:** fokus z klawiatury ma dziś ramkę tylko na przycisku z wargą ([[style]] → *Known gaps*: „wraca przy
  ISSUE-009”) · komunikat pod polem chowa się za klawiaturą (zachowanie z ISSUE-006) · kafelek wyboru z wargą jest opisany w [[style]],
  w kodzie go nie ma.
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; kod i testy przeczytane 2026-12-16 — `add_meeting_provider.dart`,
  `person_autocomplete.dart`, `activity_autocomplete.dart`, `person_search_helper.dart`, `activity_category_repository.dart`). Własnymi
  słowami; **(→)** znaczy, że nowa aplikacja robi inaczej, i mówi dlaczego:
  - **Szukanie osoby:** fragment w dowolnym miejscu (nie tylko początek) imienia, nazwiska, „imię nazwisko” albo którejś ksywki; wielkość
    liter bez znaczenia, spacje na brzegach obcięte; puste pole nic nie podpowiada; wybrani nie wracają w podpowiedziach. „Nazwisko imię”
    nie pasuje. Bez zwijania polskich znaków („l” nie znajduje „ł”). Bez limitu i bez kolejności (przypadkowa kolejność chmury).
    **(→)** Kolejność podpowiedzi i zwijanie znaków — decyzja `ui` w specyfikacji: od kolejności zależy, ile liter trzeba wpisać (H2).
  - **Nowa osoba z pola:** wiersz „Dodaj »…« jako nową osobę” zawsze na końcu podpowiedzi. Okno z imieniem (wymagane) i nazwiskiem
    (puste = brak), wypełnione z wpisanego tekstu: pierwsze słowo → imię, reszta → nazwisko. **To samo imię i nazwisko co u kogoś
    (bez wielkości liter) wymaga ksywki**, która je odróżni; innej drogi nie ma. **(→)** Stara zapisywała osobę od razu, więc porzucone
    spotkanie zostawiało osobę; nowa zapisuje ją razem ze spotkaniem, w tej samej transakcji.
  - **Aktywności:** podpowiada tylko te „do wyboru przy spotkaniu” (`is_selectable`); szuka fragmentu samej nazwy (bez nazwy rodzica),
    przy podpowiedzi stoi nazwa rodzica. **Wybór aktywności z drugiego poziomu zapisuje też jej rodzica**, zaraz po niej i bez powtórzeń
    (dwie aktywności tego samego rodzica → dziecko 1, rodzic, dziecko 2). Tak wyglądają zaimportowane spotkania, a statystyki starej
    aplikacji liczą każdą zapisaną aktywność — nowa zachowuje regułę, żeby historia i nowe wpisy liczyły się tak samo (ISSUE-016).
    Usunięcie wyboru zdejmuje tylko tę aktywność.
  - **Nowa aktywność z pola:** wiersz „Dodaj »…« jako nową aktywność”, gdy żadna podpowiedź nie ma dokładnie tej nazwy; powstaje bez pytania,
    na pierwszym poziomie, do wyboru, z ikoną `category`. Odmowa, gdy nazwa (bez wielkości liter i spacji na brzegach) już jest wśród
    aktywności do wyboru. **(→)** Zapis razem ze spotkaniem, jak przy osobie.
  - **Po wyborze:** pole osoby zostaje aktywne, pole aktywności traci fokus i chowa klawiaturę. **(→)** Oba zostają aktywne (D-014, H2 11 · 7).
  - **Nazwa:** wymagana, bez podpowiedzi, najwyżej 50 znaków z licznikiem; błąd po wyjściu z pola i przy zapisie. **(→)** Stara nie obcina
    spacji, więc przechodzi nazwa z samych spacji; nowa obcina brzegi przed sprawdzeniem i zapisem ([[data-model]]: „nazwa niepusta”).
  - **Kiedy:** domyślnie dziś; wybór z kalendarza od 2000 do 2100, przyszłość dozwolona bez ostrzeżenia (jedno zaplanowane spotkanie jest
    w danych, [[RECON]]).
  - **Waga:** domyślnie 3, przyciski −/+ po ciągu 1, 2, 3, 5, 8, 13, 21.
  - **Co blokuje zapis:** brak nazwy, **brak osób, brak aktywności** — wszystkie błędy naraz. Spotkanie bez osób z importu zostaje ważne
    ([[data-model]]); reguła dotyczy wpisu z ekranu. **(→)** Stara nie czyściła błędu aktywności po jej dodaniu — nowa czyści.
  - **Notatka przy dodawaniu:** w starej niemożliwa (dopiero na ekranie spotkania, po zapisie; puste pomijane, spacje na brzegach obcięte).
    **(→)** Nowa ma pole na tym samym ekranie (−3 dotknięcia w H2); pusta = brak notatki.
  - **Kolejność zapisu:** osoby i aktywności w kolejności wyboru.
  - **Nie ma w starej:** ostatnio widzianych, par i grup przy dodawaniu (para żyje tylko przy tematach, grupa — na liście znajomych),
    wykrywania zdublowanego spotkania, pytania „odrzucić zmiany?” przy wyjściu. Pary i grupy jednym dotknięciem to **nowa reguła** —
    kolejność i powtórzenia ustala ta specyfikacja. Grupy są duże (10 grup, 117 przypisań — [[RECON]]) i rzadko w komplecie
    ([[PROJECT_BRIEF]] §3c).
- **Czas w starej aplikacji:** H2 mówi „dotknięcia i czas”. Autor może zmierzyć stoperem typowe spotkanie w starej aplikacji — przyda się
  na stopie #2 (opcjonalnie, bez blokady).
- **Dane osobowe:** makiety, testy i zrzuty wyłącznie z wymyślonymi osobami z jawnie zmyślonych rdzeni (`personal-data.md`). Zrzuty do README
  wymagają wyjątku dla obrazów w strażniku, `.gitignore` i testach strażnika — decyzja autora na stopie #1.

## Implementation plan
> `planning`, 2026-12-16 (auto-flow, po `ui`). Specyfikacje: [[nowe-spotkanie]] i [[ekran-startowy]]; zmiana [[style]] (v1.5: kafelek
> wyboru, ramka fokusu odsunięta o 2 dp). Makieta (trwała kopia poza repo, przeniesiona przy zamknięciu):
> `file:///C:/Programowanie/Friendsheet/_prototypy/nowe-spotkanie/makieta-nowe-spotkanie.html`.
> **Schemat v1 bez zmian.** Zadanie dodaje pierwszą ścieżkę zapisu; przy rekomendowanym D4 (a) nie zmienia importu, kopii, odtworzenia ani
> usuwania, więc bramka „Dotyka danych” nie obowiązuje (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Gdzie stoją skróty** (ostatnio widziani, pary i grupy) — O1 w [[nowe-spotkanie]] | **W2:** widać je dopiero po dotknięciu pustego pola „Kto”; ekran bez klawiatury jest krótki · **W1:** zawsze pod polem, także bez dotykania; ekran dłuższy o ok. 120 dp, notatka i „Więcej” schodzą niżej | **W2.** I tak zaczynasz od dotknięcia pola, bo wpisujesz z palca; skrót kosztuje wtedy tyle samo, a ekran jest krótszy |
| D2 | **Co robi grupa** — O2 | **G3:** dotknięcie grupy pokazuje jej ludzi, dotykasz tych, którzy byli, albo „Wszyscy” — 3 osoby z 12 to 4 dotknięcia, cała grupa 2 · **G1:** dotknięcie dodaje wszystkich, nieobecnych usuwasz po jednym — 3 z 12 to 10 dotknięć, cała grupa 1 | **G3.** Grupy mają średnio 12 osób i rzadko są w komplecie. Zmienia warunek 3: „grupa: jedno dotknięcie pokazuje jej ludzi” zamiast „dodaje wszystkich” |
| D3 | **Uwaga o kopii także na starcie** (D16 w [[stan-danych]]) | **tak:** ten sam kontener co na „Stanie danych”, tylko przy nieudanej, starej albo brakującej kopii, z przyciskiem „Stan danych” · **nie:** uwaga tylko na „Stanie danych”, jak dziś | **Tak.** Start staje się ekranem codziennym, „Stan danych” otwierasz rzadko — nieudaną kopię w tle zobaczyłbyś po tygodniach |
| D4 | **Co następne wczytanie kopii robi ze spotkaniem dodanym w nowej aplikacji** ([[ISSUE-004-import]]). Chronimy się przed tym, że import po cichu skasuje wpis, którego nie ma w żadnej kopii | **(a) odmowa, jak dziś:** wczytanie się nie zaczyna i mówi „w aplikacji są wpisy, których nie ma w żadnej kopii — import by je skasował”; na starcie przypomnienie „Do przejścia wpisuj spotkania w starej aplikacji…”. Wyjście z blokady: odtworzenie stanu sprzed wpisu ([[ISSUE-007-restore]]) albo usunięcie wpisu (ISSUE-010). Koszt: test i jedno zdanie · **(b) import przenosi wpisy:** wczytuje kopię i dokłada spotkania z nowej aplikacji, przypięte do osób po starym identyfikatorze. Koszt: duży — nowa logika importu, konflikty (osoba usunięta w starej), bramka „Dotyka danych” na prawdziwej kopii; spotkanie wpisane w obu aplikacjach będzie podwójne · **(c) pytanie i kasowanie:** „W aplikacji jest 1 wpis spoza kopii. Wczytanie go usunie” → najpierw kopia zapasowa, potem import. Koszt: średni; wpis przepada, zostaje tylko w kopii zapasowej | **(a).** Do przejścia jedynym miejscem wpisywania jest stara aplikacja, nowa trafi na telefon dopiero w ISSUE-022, a ISSUE-023 to ostatni import. Odmowa niczego nie kasuje. (b) to dużo pracy na okres, w którym nie powinno być czego przenosić |
| D5 | **Zrzuty w README** (*Parked*, D3 z [[ISSUE-002-code-repo]] — budzi się przy tym zadaniu) | **(a) teraz:** wyjątek dla obrazów w jednym folderze `friendsheet-code` w strażniku danych, `.gitignore` i testach strażnika (repo agentów) + 2–3 zrzuty z emulatora z wymyślonymi osobami w README · **(b) osobne małe zadanie po ISSUE-010:** lista i dodawanie razem to lepsza wizytówka; zmiana strażnika idzie osobno, z własnymi testami · **(c) przy ISSUE-022:** razem ze zrzutami do sklepu, jeden wyjątek dla obu | **(b).** To zadanie i tak jest duże, a zmiana strażnika danych zasługuje na własny commit i przegląd. `docs` zapisze nowe zadanie i przesunie warunek obudzenia |

**Stop #1 — 2026-12-16, autor: „tak, plan z rekomendacjami”** → D1 = W2, D2 = G3 (warunek 3 przepisany), D3 = tak, D4 = (a) odmowa,
D5 = (b) zrzuty w README jako osobne zadanie po ISSUE-010 (zapisuje `docs` przy zamknięciu).

Bez decyzji, do wiadomości: obudzone pomysły z *Parked* (twarde spacje w komunikatach kopii, etykieta nieaktywnej strzałki) dotyczą innych
ekranów — nie wchodzą tu i czekają na Twoją decyzję poza tym zadaniem.

### What you will see after this task
Na ekranie startowym liczba spotkań w dzienniku, przypomnienie, że do przejścia wpisujesz w starej aplikacji, i duży zielony przycisk „Nowe
spotkanie” (przy D3 = tak — także uwaga, gdy z kopią jest problem). Przycisk otwiera „Nowe spotkanie”: wpisujesz kilka liter osoby i dotykasz
podpowiedzi — pole zostaje aktywne na następną osobę; tak samo aktywności; potem nazwa i notatka, „Zapisz spotkanie”, zielony panel
„Zapisane!”. Osoby i aktywności spoza dziennika dodajesz z tego samego pola. Zielony „Zapisz” chowa się, gdy wpisujesz osoby i aktywności,
żeby podpowiedzi miały miejsce nad klawiaturą. **Do etapu 4 osoby mają inicjały na kółkach.** Listy spotkań jeszcze nie ma (ISSUE-010).

### Technical choices (not for decision)
- **Ścieżka zapisu** — `lib/meetings/meeting_writer.dart`: `saveNewMeeting(MeetingDraft)` w **jednej transakcji drift**: nowe osoby (z ksywką
  przy duplikacie), nowe aktywności (pierwszy poziom, do wyboru, ikona `category`), wiersz `meetings` (`legacy_id` pusty, `created_at` =
  `updated_at` = teraz w UTC), `meeting_persons` w kolejności wyboru od 0, `meeting_activities` z rozwinięciem rodzica (dziecko, rodzic,
  bez powtórzeń — reguła starej), notatka jako `position` 0, gdy niepusta po obcięciu. Walidacja **przed** pierwszym zapisem: nazwa po
  obcięciu niepusta i ≤ `meetingNameMaxLength` (50, liczone jak import: jednostki UTF-16), waga z `meetingWeights`, dzień jako prawdziwa
  data, co najmniej jedna osoba i aktywność, aktywność do wyboru, imię nowej osoby niepuste, duplikat tylko z ksywką. Stałe wag i długości
  przenoszą się z `lib/import/firebase_copy.dart` w jedno miejsce, z którego czytają import i zapis.
- **Podpowiedzi** — `lib/meetings/suggestions.dart` (zapytania, raz przy otwarciu ekranu: osoby z dniem ostatniego spotkania, pary, grupy
  z ludźmi, aktywności do wyboru z liczbą spotkań w ostatnich 365 dniach) i `lib/meetings/search.dart` (czyste funkcje: zwijanie polskich
  znaków, dopasowanie, kolejność, skróty). Dziennik ma ok. 160 osób i 70 aktywności — szukanie w pamięci, bez zapytania na każdą literę.
  **Znane ograniczenie:** „Częste” liczą każde zapisane łącze, a rodzic zapisuje się z każdym dzieckiem — rodzic, który jest też do wyboru,
  wypada wyżej, niż był wybierany. Danych nie da się rozdzielić (stara aplikacja zapisywała tak samo); poprawka, gdy to przeszkodzi.
- **Ekran** — `lib/app/new_meeting_screen.dart` plus widżety w `lib/app/`: kafelek wyboru z wargą (`choice_tile.dart`, ten sam dla „Kiedy”,
  osób, aktywności, par i grup), wiersz podpowiedzi, arkusz „Nowa osoba”, panel „Zapisane!”. Fokus pól osób i aktywności zostaje po wyborze;
  przewinięcie nagłówka sekcji na górę przy wejściu w pole; „Zapisz” i „Brakuje” chowają się przy tych dwóch polach. Wyjście przez
  `PopScope` z oknem „Odrzucić spotkanie?”. Kalendarz: systemowy `showDatePicker` po polsku (`flutter_localizations` już jest).
- **Motyw** — `lib/app/theme.dart`: role *wybrane / na wybranym / obrys wybranego*, panel „Zapisane!” i osiem kolorów osób i aktywności,
  wartości z [[kierunki]] → *Proposed values* (pomiar w [[nowe-spotkanie]]). Kolor kółka według `id` po kolei.
- **Start** — `lib/app/start_screen.dart` dostaje bazę (liczba spotkań, czytana od nowa po powrocie i po wyjściu aplikacji z tła), uwagę
  o kopii i przypomnienie. Zdania uwagi (`backupWarningSentences`) przechodzą z `data_state_screen.dart` do wspólnego pliku, żeby oba
  ekrany mówiły to samo. Przypomnienie znika w ISSUE-023 razem z „Wczytaj kopię” — `docs` dopisze to do wiersza ISSUE-023.
- **Kopia w tle** bez zmian: zapis przez drift ją zamawia (`tableUpdates`). **Import** bez zmian przy D4 (a).
- **Bez nowych bibliotek i uprawnień.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą): na emulatorze pole osoby z trzema podpowiedziami i kafelkiem z wargą — (1) po dotknięciu
   podpowiedzi pole zostaje aktywne, a klawiatura otwarta; (2) nad klawiaturą widać co najmniej 4 podpowiedzi przy schowanym „Zapisz”;
   (3) ramka fokusu z klawiatury (Tab) na kafelku wybranym i niewybranym. Zrzuty. Któreś nie działa → stop, zanim reszta.
1. **`dev`:** `lib/meetings/` — zapis, zapytania, szukanie; stałe wag i długości w jednym miejscu.
2. **`dev`:** motyw (nowe role) i kafelek wyboru z ramką fokusu.
3. **`dev`:** „Nowe spotkanie” według [[nowe-spotkanie]] (wariant z D1 i D2).
4. **`dev`:** start według [[ekran-startowy]] (D3) i przejście start → ekran → start.
5. **`qa`:** testy i emulator (niżej), przegląd `ui` jako subagent, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 H2 | `qa` wpisuje typowe spotkanie na emulatorze drogą z palca i liczy: ≤ 11 dotknięć · 7 wpisywań (stara: 15 · 7); wynik w *Verification* |
| 2 wpisywanie z palca | testy `search`: zwijanie „ł”→„l” i odwrotnie, fragment, kilka słów, ksywka z dopiskiem, kolejność (początek słowa → najświeżej widziani), wybrani wykluczeni · test widżetu: pole zostaje aktywne po wyborze osoby i aktywności |
| 3 jednym dotknięciem | testy widżetu: osoba z „Ostatnio widzianych”, para (oboje, bez powtórzeń, gdy jedno już wybrane), grupa według D2 |
| 4 zapis według reguł | testy `meeting_writer`: obcięta nazwa, 50 / 51 jednostek, wagi, dzień, kolejność i `position` bez dziur, rozwinięcie rodzica (dziecko, rodzic, dziecko 2), notatka 0 albo brak, nowa osoba z ksywką, nowa aktywność; **błąd wstrzyknięty w połowie transakcji zostawia bazę bez zmian** (te same liczby i odcisk) · każdy odrzucony szkic niczego nie zapisuje |
| 5 po zapisie | test widżetu panelu i powrotu na start z liczbą o 1 większą · test: rekordy sprzed zapisu bez zmian (porównanie tabel wymyślonej kopii przed i po, poza nowymi wierszami) · test: zapis zamawia kopię w tle (atrapa tła, jak w testach ISSUE-006) |
| 6 wygląd i dostępność | `theme_test`: nowe pary z pomiaru [[nowe-spotkanie]] w obu trybach · test kafelka: warga, wciśnięcie, bez ruchu przy wyłączonych animacjach, ramka fokusu odsunięta, ✓ i etykieta czytnika · `expectTouchAndContrast` na obu ekranach w obu trybach · emulator: komunikat pod nazwą nad klawiaturą, ramka fokusu z klawiatury, tekst 200 % |
| 7 ponowny import | test: po `saveNewMeeting` (także z samą nową osobą albo aktywnością) import odmawia i zostawia bazę bez zmian — przy D4 (a) |
| 8 uwaga o kopii na starcie | testy widżetu startu: uwaga przy kopii starszej niż 7 dni, nieudanej i braku kopii; brak uwagi przy świeżej — przy D3 = tak |

### When the task touches data
- **Przerwanie w połowie zapisu** (zabicie aplikacji, błąd bazy): cały zapis to jedna transakcja SQLite — albo jest całe spotkanie z osobami,
  aktywnościami, notatką i nowymi osobami, albo nic. Zapis tylko **dodaje** wiersze; nie zmienia ani nie usuwa żadnego istniejącego rekordu,
  więc dane z importu zostają nietknięte (test z błędem wstrzykniętym w połowie i test porównania tabel).
- **Schemat:** bez zmian — bez migracji i bez migawki.
- **Prawdziwa kopia:** przy D4 (a) zadanie nie zmienia importu, kopii, odtworzenia ani usuwania, więc przejście na prawdziwej kopii nie
  jest warunkiem zamknięcia (`DEFINITION_OF_DONE.md`). Testy i emulator — na wymyślonej kopii z `tool/write_fake_copy.dart`. **D4 (b) albo
  (c) zmienia to:** bramka „Dotyka danych” wchodzi do zadania, a plan wraca na stop z przejściem na prawdziwej kopii.
- **Do ISSUE-023** prawdziwe spotkania wpisujesz tylko w starej aplikacji; ten ekran na Twój telefon trafi w ISSUE-022.

### Verification steps
**Agent na emulatorze** (wymyślona kopia wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` · typowe spotkanie
z palca z licznikiem dotknięć · para, grupa, nowa osoba (też duplikat bez ogonków), nowa aktywność · „Odrzucić?” · panel i powrót na start
z liczbą o 1 większą · „Stan danych”: spotkań o 1 więcej, kopia w tle zamówiona · import tej samej kopii po zapisie: odmowa, liczby bez zmian ·
zrzuty stanów z [[nowe-spotkanie]] i [[ekran-startowy]] w jasnym i ciemnym · komunikat pod nazwą nad klawiaturą · ramka fokusu (klawisz Tab) ·
tekst 200 % · drzewo dostępności (etykiety po polsku, stan wyboru, „Brakuje” w przycisku) · `aapt` na wydaniu: bez `INTERNET` · `logcat`:
bez danych · przegląd `ui` jako subagent.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** wpisz na emulatorze typowe spotkanie z wymyślonymi osobami tak, jak wpisujesz w starej — czy idzie bez zastanawiania się?
2. **Tempo:** czy to szybciej niż w starej? (opcjonalnie: stoper na najbliższym spotkaniu w starej aplikacji)
3. **Wygląd:** zrzuty w jasnym i ciemnym — czy to D, który wybrałeś?

### Closing (docs)
- **Kod:** `lib/meetings/` (zapis, zapytania, szukanie), `lib/app/new_meeting_screen.dart` i widżety, `lib/app/start_screen.dart`,
  `lib/app/friendsheet_app.dart`, `lib/app/theme.dart`, `lib/app/data_state_screen.dart` i wspólny plik uwagi o kopii,
  `lib/import/firebase_copy.dart` (stałe), testy.
- **Vault:** ten plik · `BACKLOG.md` (status; wiersz ISSUE-023: przypomnienie S5 znika z „Wczytaj kopię”; *Parked*: zrzuty w README według
  D5) · `CURRENT_STATE.md` · `DOC_MAP.md` (wiersz `05_DESIGN/`: `nowe-spotkanie.md`, `ekran-startowy.md`) · [[nowe-spotkanie]],
  [[ekran-startowy]] (warianty po stopie #1) · [[stan-danych]] (D16 rozstrzygnięte) · [[style]] (pomiar z `theme.dart` po kodzie) ·
  [[data-model]] (*Rules that are not tables*: wpis z ekranu ma co najmniej jedną osobę i aktywność; dziecko zapisuje rodzica).
- **Poza gitem:** makieta → `_prototypy/nowe-spotkanie/`.
- **`friendsheet-agents`:** nic (przy D5 = a — strażnik i jego testy).

### What this plan does not give
Listy, szukania, poprawiania i usuwania spotkań (ISSUE-010) · notatek dopisywanych później (ISSUE-011) · zakładania par i grup (ISSUE-013) ·
ikon aktywności (ISSUE-014) · pytania o tematy (ISSUE-015) · zdjęć (ISSUE-017) · popiersi i ludka (etap 4) · szkicu wpisu po zabiciu
aplikacji (N2 w [[nowe-spotkanie]]) · ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-16. Flutter 3.41.1 (przypięty). `flutter analyze` czyste, `dart format` zrobione, **istniejące testy: 405 zielonych**
> (testów nie ruszałem). Schemat v1 bez zmian, bez nowych bibliotek i uprawnień.

### What was built
- **`lib/meetings/`** — `meeting_rules.dart` (wagi, waga domyślna, 50 znaków — jedno miejsce dla importu i zapisu; `firebase_copy.dart`
  je importuje i eksportuje dalej, więc stare importy działają) · `search.dart` (czyste funkcje: zwijanie polskich znaków, dopasowanie
  osób z ksywką, kilka słów, kolejność „początek słowa → najświeżej widziani”, grupy, aktywności „najczęstsze w 365 dniach”, skróty,
  nazwa na kafelku, bliźniaki imienia) · `suggestions.dart` (odczyt raz przy otwarciu ekranu; „widziani” tylko do dziś, więc spotkanie
  zaplanowane nikogo nie podbija) · `meeting_writer.dart` (`saveNewMeeting`: walidacja przed pierwszym zapisem, potem **jedna transakcja**
  — nowe osoby z ksywką, nowe aktywności, spotkanie, łącza w kolejności wyboru, rodzic zaraz po dziecku bez powtórzeń, notatka 0;
  `afterStep` pozwala testowi przerwać transakcję w połowie).
- **`lib/app/new_meeting_screen.dart`** — ekran według [[nowe-spotkanie]] w wariantach W2 i G3: kafelki wybranych, pole zostające
  aktywne, podpowiedzi z parą i grupą, skróty pod pustym aktywnym polem, rozwinięta grupa z „Wszyscy (N)”, arkusz „Nowa osoba” z „Wybierz
  ją” i ksywką, nowa aktywność z pola, „Brakuje” i wyłączony „Zapisz” (chowany przy polach osób i aktywności), panel „Zapisane!” (4 s albo
  „Dalej”), „Odrzucić spotkanie?” (`PopScope`), kalendarz po polsku, waga w „Więcej”.
- **`lib/app/choice_tile.dart`** — kafelek wyboru z wargą (ramka fokusu odsunięta o 2 dp), kółka z inicjałem i ikoną, nakładające się kółka.
- **`lib/app/start_screen.dart`** — liczba spotkań, uwaga o kopii (D16), przypomnienie do przejścia, „Nowe spotkanie”; czyta się od nowa
  po powrocie z każdego ekranu i z tła.
- **`lib/app/backup_warning.dart`** — zdania uwagi przeniesione z `data_state_screen.dart` (ten je eksportuje dalej — testy bez zmian).
- **`lib/app/theme.dart`** — role *wybrane / na wybranym / obrys wybranego*, panel „Zapisane!”, osiem kolorów kółek (wartości z [[kierunki]]
  → *Proposed values*) · **`lib/app/lip_button.dart`** — opcjonalna ikona i etykieta czytnika · **`lib/app/polish.dart`** — odmiana liczb
  i twarda spacja w tysiącach · **`lib/app/friendsheet_app.dart`** — start dostaje bazę, kopię i ekran dodawania.

### Falsifier (step 0)
1. Po dotknięciu podpowiedzi pole zostaje aktywne, klawiatura otwarta (`mInputShown=true`, pole `focused`), pod pustym polem wracają skróty. ✅
2. Nad klawiaturą widać **7** podpowiedzi przy schowanym „Zapisz” (próg: 4). ✅
3. Ramka fokusu z klawiatury (Tab, Shift+Tab) na kafelku wybranym i niewybranym oraz na wierszu podpowiedzi. ✅

### Deviations from the plan and the specification
1. **Pole na górze przy wielu wybranych** (poza specyfikacją, z emulatora): po dodaniu całej grupy (25 osób) pole schodziło w dół
   i podpowiedzi lądowały pod klawiaturą. Teraz przy wpisywaniu i otwarciu grupy pole przewija się na górę, jeśli stoi niżej niż w 1/3
   widoku. Przy typowym wpisie nic się nie zmienia (nagłówek „Kto” zostaje widoczny).
2. **Podpowiedź pola łamie się na dwie linie** przy tekście 200 % (wcześniej ucinała się wielokropkiem — sprzeczne ze specyfikacją).
3. **Liczba spotkań z twardą spacją od pięciu cyfr** („1029”, „10 000”) — polska norma zostawia czterocyfrowe liczby w całości; specyfikacja
   w *States* → skrajny podaje „9 999”. Do potwierdzenia przez `ui`.
4. **„„Kawa” jest już wybrana”** zamiast „Taka aktywność już jest” — tylko gdy dokładna nazwa jest już wybrana; gdy jest, a niewybrana,
   po prostu stoi na górze podpowiedzi, więc „Dodaj” się nie pokazuje.
5. **Nowa aktywność z wielką pierwszą literą** (jak imię i nazwisko w arkuszu); stara zapisywała tak, jak wpisano.
6. **Grupa ma ikonę grupy** na kółku; klucz ikony ze starej aplikacji czeka na ISSUE-014.
7. **Twarda spacja w „Odtwórz z kopii”** w menu ⋮ — zgubiona przy przepisaniu startu, przywrócona (złapał ją test twardych spacji).

### Checked on the emulator
`Medium_Phone_API_36.1`, build debug, wymyślone dane już na emulatorze (1012 spotkań na starcie; wymyślona pełna kopia z
`tool/write_fake_copy.dart --full` do próby importu). Zrzuty (nietrwałe, poza repo):
`file:///C:/Users/user/AppData/Local/Temp/claude/s/170114644238/scratchpad/shots/`.
- **H2:** typowe spotkanie z palca — **11 dotknięć · 7 wpisywań** (wejście 1, pole osób 1, 3 podpowiedzi, „Dalej” na klawiaturze 1,
  2 podpowiedzi, „Dalej” 1, nazwa, „Dalej” 1, notatka, „Zapisz” 1). Stara: 15 · 7.
- Panel „3 osoby · 2 aktywności · dziś”, sam znika po 4 s; start pokazuje liczbę o 1 większą; „Stan danych”: spotkania +1, notatki +1.
- Grupa G3 (12 osób, „Wszyscy”), nowa osoba z wpisanego bez ogonków — arkusz „Taka osoba już jest” i „Wybierz ją”; nowa osoba
  i nowa aktywność z dopiskiem „· nowa”; panel „14 osób · 1 aktywność · dziś · 1 nowa osoba”; „Stan danych”: osoby 158, aktywności 68.
- Błąd pustej nazwy widoczny nad klawiaturą; „Odrzucić spotkanie?” przy ✕ i przy systemowym „wstecz”; pusty ekran zamyka się bez pytania.
- Inny dzień z kalendarza (po polsku): 2026-12-24 → tytuł „Kto był?”, zapis spotkania z przyszłą datą.
- **Kopia w tle po zapisie:** „Ostatnia udana kopia … (w tle)” kilka minut po pierwszym zapisie.
- **Import po zapisie (D4 = odmowa):** „Nie wczytano — dane w aplikacji bez zmian … w aplikacji są wpisy, których nie ma w żadnej kopii —
  import by je skasował — 7 razy”; liczby w aplikacji bez zmian.
- **Uwaga o kopii na starcie (D16):** data ostatniej kopii cofnięta o 10 dni w ustawieniach kopii emulatora → „Uwaga: ostatnia kopia ma
  10 dni…” i „Stan danych”; plik ustawień przywrócony.
- Tryb ciemny (start, wpisywanie, gotowy wpis, panel); tekst 200 % (start, ekran, panel; po poprawce 2 podpowiedź łamie się); wyłączone
  animacje (panel od razu); 34 osoby w jednym spotkaniu (kafelki w wielu liniach).
- Drzewo dostępności: nagłówki osobno od pól (opakowanie fokusu bez semantyki), wiersz grupy klikalny dla czytnika, bez litery z kółka
  w etykiecie, „Zapisz spotkanie. Brakuje: …”, panel „Zapisane. 3 osoby…”, kafelki z „wybrana” (`selected`).
- **Znaleziony i poprawiony błąd:** start nie odświeżał liczby po powrocie — `setState(() => _state = _read())` oddawał `Future`, Flutter
  rzucał wyjątek, który ginął w `unawaited`. Teraz blok `{ … }`.

### Not checked by `dev`
- **80 osób** — sprawdzone 34; wygląd rośnie liniowo (kafelki w `Wrap`).
- **Czas klatki w buildzie profile** — ekran nie ma długiej listy; szukanie idzie w pamięci po ok. 160 osobach.
- Notatka z emoji i polskimi znakami (`adb input text` ich nie wpisze) — do testu widżetu i zapisu.
- `aapt` na wydaniu (bez `INTERNET`), TalkBack na głos, klawiatura fizyczna na telefonie.

### For qa
- **Stan emulatora:** w bazie jest 9 spotkań, 1 osoba i 1 aktywność z nowej aplikacji, więc **import odmawia** (to dowód warunku 7). Ponowne
  wczytanie wymyślonej kopii wymaga `pm clear` (kasuje też konfigurację kopii emulatora) albo odtworzenia.
- **Nowe testy z planu** (*AC → evidence*): `search` (zwijanie, kolejność, kilka słów, ksywka, wykluczenie, bliźniaki, skróty), `meeting_writer`
  (reguły, rodzic po dziecku, notatka, nowa osoba z ksywką, duplikaty, błąd wstrzyknięty przez `afterStep` → baza bez zmian, odrzucony
  szkic niczego nie zapisuje), `suggestions` (dzień ostatniego spotkania do dziś, para razem, grupa ≥ 2, 365 dni), widżety ekranu (pole
  zostaje aktywne, G3, arkusz, „Brakuje”, panel, „Odrzucić?”, chowanie „Zapisz”), start (liczba, odmiana, uwaga D16, przypomnienie),
  `theme_test` (nowe pary z pomiaru [[nowe-spotkanie]]), kafelek (warga, wciśnięcie, bez ruchu, ramka fokusu, ✓, `selected`), import
  po `saveNewMeeting` odmawia.
- **Do przeglądu `ui`:** (a) po wyborze osób pole aktywności jest pod klawiaturą, bo pod polem „Kto” stoją skróty — droga to klawisz
  „Dalej” (tyle samo dotknięć); (b) bliźniaki imienia i nazwiska bez ksywki (są w wymyślonej kopii) wyglądają w podpowiedziach tak samo —
  propozycja: dopisek z dniem ostatniego spotkania; (c) odstępstwa 3–5 wyżej.

## Verification
> `qa`, 2026-12-16. Flutter 3.41.1. **`flutter test`: 490 zielonych** (405 wcześniejszych + 85 nowych) · `flutter analyze` czyste ·
> `dart format` bez zmian. **Bramka „Dotyka danych” nie dotyczy** (D4 = odmowa): schemat, import, kopia, odtworzenie i usuwanie bez zmian.
> Mimo to sprawdzone testami: przerwanie zapisu w połowie, nietknięte dane sprzed wpisu i odmowa importu po wpisie.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 H2 | emulator, droga z palca: **11 dotknięć · 7 wpisywań** (stara 15 · 7) — *Dev report* → *Checked on the emulator* |
| 2 wpisywanie z palca | `search_test` (14): zwijanie wszystkich polskich znaków, „lzy” → Łżyna, fragment w środku po początkach słów, kilka słów także „nazwisko imię”, ksywka z dopiskiem, wybrani pominięci, limit · `new_meeting_screen_test`: pole zostaje aktywne i puste po wyborze osoby i aktywności (fokus `kto` / `co`), akcja klawiatury wybiera pierwszą podpowiedź, a z pustego pola przechodzi dalej |
| 3 jednym dotknięciem (G3) | `new_meeting_screen_test`: para dodaje oboje bez powtórzeń; skróty dopiero pod aktywnym pustym polem (W2); grupa otwiera ludzi, jedna osoba i „Wszyscy (2)”, kolejność wyboru · `suggestions_test` (5): dzień ostatniego spotkania tylko do dziś, para razem, grupa ≥ 2 na jednym spotkaniu, 365 dni, tylko aktywności do wyboru · `search_test`: kolejność skrótów, etykiety bez powtórzeń (przegląd `ui`) |
| 4 zapis według reguł | `meeting_writer_test` (19): nazwa obcięta, 50/51 jednostek (25 emoji = 50), wagi, dzień jako data, kolejność i `position` od 0, rodzic zaraz po dziecku bez powtórzeń, notatka z emoji i polskimi znakami albo brak, nowa osoba z ksywką, nowa aktywność na 1. poziomie z ikoną `category`, każde złamanie reguły → nic nie zapisane (ten sam odcisk); **błąd po każdym z 5 kroków transakcji → baza bez zmian** |
| 5 po zapisie | `new_meeting_screen_test`: zapis w bazie (dzień wczoraj, waga 5, osoby, Kawa i jej rodzic, notatka), panel z podsumowaniem, „Dalej” i samoczynne zamknięcie zwracają `true` · `start_screen_test`: liczba po powrocie o 1 większa (ten test łapie błąd `setState` z *Dev report*) · `meeting_writer_test`: **każdy wiersz sprzed wpisu jest i nie zmienił się** (wymyślona kopia z importu, 12 tabel) · emulator: kopia w tle po zapisie |
| 6 wygląd i dostępność | `theme_test`: pary z [[nowe-spotkanie]] w obu trybach (napis na wybranym, obrys wybranego, ramka fokusu na wybranym, ✓ na licu, panel, biały inicjał na 8 kółkach) i kalendarz w rolach *wybrane* · `choice_tile_test` (10): warga, wciśnięcie, bez ruchu przy wyłączonych animacjach, ✓ po prawej, ramka 4 dp od krawędzi, treść nie drgnie przy fokusie, ramka nie dotyka kółka, lico 44 dp, czytnik (etykieta, „wybrana”, przycisk, podpowiedź „usunąć”), 48 dp i kontrast w obu trybach · `new_meeting_screen_test`: dotyk, etykiety, kontrast i akcje w obu trybach (wypełniony, z podpowiedziami), 200 % bez przepełnienia i z łamaną podpowiedzią, wiersz grupy klikalny dla czytnika, „Zapisz spotkanie. Brakuje: …” · emulator: błąd nazwy nad klawiaturą, fokus z klawiatury (Tab) w jasnym i w ciemnym przy 200 % |
| 7 ponowny import (D4 = odmowa) | `meeting_writer_test`: po spotkaniu, po samej nowej osobie i po samej nowej aktywności import odmawia i nic nie zmienia · `start_screen_test`: przypomnienie · emulator: „…import by je skasował — 7 razy”, liczby bez zmian |
| 8 uwaga o kopii na starcie (D16 = tak) | `start_screen_test`: brak kopii, kopia sprzed 10 dni, nieudana próba → uwaga i „Stan danych”; świeża → nic · emulator: kopia cofnięta o 10 dni → „Uwaga: ostatnia kopia ma 10 dni…” (plik ustawień przywrócony) |

### ui review (subagent, two rounds, 2026-12-16)
- **Runda 1 — dwie usterki blokujące, poprawione:**
  1. ramka fokusu na kafelku — treść podjeżdżała, a ramka przecinała kółko → lico 44 dp, wnętrze 8 dp, ramka nakładką 4 dp od krawędzi;
  2. jednakowe etykiety różnych osób na kafelkach → `shortName` stopniuje do pierwszej etykiety, której nikt inny nie ma.
- **Runda 1 — drobiazgi, poprawione:**
  - dopisek bliźniaka bez ksywki: „ostatnio …” / „jeszcze bez spotkań”, także w arkuszu;
  - pierścień pary nad kółkiem, para na wysokość 28 dp;
  - zdanie arkusza bez niebieskiej roli wyboru;
  - „jest już wśród wybranych”;
  - panel do dolnej krawędzi;
  - pusty pasek przy 0/3;
  - grupa „· 25”;
  - kalendarz w rolach *wybrane*.
- **Runda 1 — poza zadaniem:** komunikat importu „— 7 razy” zamiast liczby w zdaniu → `docs`: do *Parked* obok komunikatów `lib/import/`.
- **Runda 2: nic nie blokuje.**
  - Bliźniacy imienia i nazwiska bez ksywki mają jednakowe kafelki — przyjęte. Podpowiedź ich rozróżnia; trwałe rozwiązanie to ksywka nadana na ekranie osób.
  - `docs` → ISSUE-012: „bliźniacy bez ksywki — ekran osób prosi o ksywkę”.
- `ui` zapisał zmiany w [[nowe-spotkanie]] (reguła 7, kafelek 44 dp, N9–N12, dwie nowe pary pomiaru), [[ekran-startowy]] (S-c: liczba z twardą spacją od pięciu cyfr) i [[style]] (v1.5–1.6).
- **Poprawka kodu w trakcie `qa`** (rola `dev`, jedna linia, złapana przez `choice_tile_test`): `DecoratedBox` nie odsuwa dziecka o ramkę, więc ramka fokusu leżała 2 dp od krawędzi i stykała się z niebieskim obrysem — potem zastąpiona geometrią z rundy 1.

### Privacy and release
- Tylko wymyślone osoby w testach, na makiecie i na zrzutach (rdzenie Testow-, Przykład-, Wymyśl-, Zmyśl- oraz Testyna, Łżyna, Żartomir).
- `logcat` po przejściu: 3 linie aplikacji, same wiersze silnika, bez imion i notatek.
- `aapt` na wydaniu: **bez `INTERNET`**, cztery uprawnienia WorkManagera jak od ISSUE-006. APK 57,5 MB (ISSUE-008: 55,5 MB).

### Not checked live
- 80 osób w jednym spotkaniu — sprawdzone 34 (`Wrap` rośnie liniowo).
- Czas klatki w buildzie profile — na tym ekranie nie ma długiej listy, szukanie idzie w pamięci.
- TalkBack na głos — sprawdzone drzewo dostępności i testy semantyki, nie mowa.
- Klawiatura fizyczna na telefonie autora; wygląd na telefonie autora; panel przy oszczędzaniu baterii → ISSUE-022.
- Nieudany zapis (błąd bazy) — tylko kod; ścieżkę `MeetingDraftRejected` sprawdzają testy zapisu.
- Pusta baza na ekranie dodawania — tylko kod (skróty znikają, zostaje „Dodaj…”).

### Stop #2 — author
**„ok”** (autor, 2026-12-16) — trzy kroki: przepływ (typowe spotkanie z palca na emulatorze, „Dalej” z osób do aktywności), tempo
(wobec starej aplikacji), wygląd (jasny i ciemny, kafelki z inicjałami, panel „Zapisane!”).

### Package files (for `docs`)
- **`friendsheet-code`:**
  - `lib/meetings/meeting_rules.dart`, `search.dart`, `suggestions.dart`, `meeting_writer.dart` (nowe)
  - `lib/app/new_meeting_screen.dart`, `choice_tile.dart`, `backup_warning.dart`, `polish.dart` (nowe)
  - `lib/app/start_screen.dart`, `data_state_screen.dart`, `theme.dart`, `lip_button.dart`, `friendsheet_app.dart`, `lib/import/firebase_copy.dart`
  - `test/meetings/search_test.dart`, `meeting_writer_test.dart`, `suggestions_test.dart` (nowe)
  - `test/app/new_meeting_screen_test.dart`, `start_screen_test.dart`, `choice_tile_test.dart` (nowe), `test/app/theme_test.dart`
- **`friendsheet-vault`:**
  - `backlog/issues/ISSUE-009-quick-add.md` (nowy), `backlog/BACKLOG.md`
  - `05_DESIGN/nowe-spotkanie.md`, `05_DESIGN/ekran-startowy.md` (nowe)
  - `05_DESIGN/brand/style.md`, `05_DESIGN/stan-danych.md`
  - przy zamknięciu `docs`: `00_START_HERE/CURRENT_STATE.md`, `00_START_HERE/DOC_MAP.md`, `04_ARCHITECTURE/data-model.md`
- **`friendsheet-agents`:** nic.
- **Poza gitem:** makieta → `_prototypy/nowe-spotkanie/`.
- **Do zapisu przez `docs`:**
  - *Parked*: zrzuty w README jako zadanie po ISSUE-010 (D5); komunikat importu z liczbą w zdaniu;
  - ISSUE-012: bliźniacy bez ksywki;
  - ISSUE-023: znika przypomnienie S5;
  - [[data-model]]: wpis z ekranu ma co najmniej jedną osobę i aktywność, dziecko zapisuje rodzica.
