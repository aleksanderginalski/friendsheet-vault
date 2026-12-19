---
title: "ISSUE-016 — Statystyki: rozkład interakcji, podział aktywności, kto przy aktywności"
type: issue
stage: 2
priority: MUST
created: 2026-12-18
updated: 2026-12-19
---

# ISSUE-016 — Statystyki: rozkład interakcji, podział aktywności, kto przy aktywności

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („proste podsumowanie roku”). „Gotowe, gdy” z tabeli: **z kim i co najczęściej, rok do roku**.

**Zakres rośnie — odpowiedź autora na starcie sesji (2026-12-18, `pm`).** ⚠️ OPEN z [[RECON]] („czy autor korzysta ze statystyk
i z których; założenie: proste podsumowanie roku wystarczy na start”) rozstrzygnięte: autor korzysta **ze wszystkich trzech kart** starej
aplikacji — „Podział aktywności”, „Kto przy aktywności”, „Rozkład interakcji” — **najczęściej z „Rozkładu interakcji”, w trybie skumulowanym
i rocznym**. Założenie z RECON nie trzyma się, więc warunek zaparkowanego pomysłu „Pełne wykresy ze starej aplikacji” (*budzi się, gdy
autorowi zabraknie ich przy ISSUE-016*) zaszedł: zadanie przenosi trzy karty starej aplikacji, a „Rozkład interakcji” stoi pierwszy.
Brief → *Could* „pełne wykresy” przechodzi do tego zadania — zmiana `kickoff/` zapisywana przez `docs` z datą i powodem.

Zadanie dokłada:
- **ekran statystyk z wyborem roku** — w starej aplikacji karty leżały na ekranie głównym; tu dostają **własny ekran**, bo autor chce
  ekran główny na coś innego (mapa więzi, *Out of Scope*);
- **rozkład interakcji:** z kim najczęściej — roczny z porównaniem do poprzedniego roku i skumulowany (do końca wybranego roku);
- **podział aktywności:** co najczęściej, z porównaniem do poprzedniego roku;
- **kto przy aktywności:** dla wybranej aktywności — z kim najczęściej w wybranym roku.

**Miara jest ze starej aplikacji, nie wymyślona:** suma wag spotkań (1, 2, 3, 5, 8, 13, 21). Spotkanie z kilkoma osobami liczy się każdej
z nich w całości. To ta sama liczba, którą później pokaże mapa więzi.

**Tylko odczyt.** Zadanie nie zmienia schematu, importu, kopii ani żadnego wiersza bazy — bramka „Dotyka danych” go nie obejmuje. Liczby
sprawdzamy jednak na prawdziwej kopii: stara reguła przeliczona na pliku z Firebase i nowa na bazie po imporcie dają **te same wyniki**
(skrypt wypisuje same liczby i „zgodne / niezgodne”, `personal-data.md`). Ekrany powstają teraz, a na telefon trafiają w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia; układ, wejście, teksty, wykres i filtry ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1.

- [x] **Wejście:** ekran statystyk osiągalny ze startu (miejsce — O1).
- [x] **Rok:** do wyboru lata, w których jest co najmniej jedno spotkanie, od najnowszego; na starcie bieżący rok, jeśli ma spotkania,
      inaczej najnowszy (reguła starej). Rok spotkania = rok jego dnia (`meetings.day`, [[ADR-002-meeting-day-and-instants]]). Zmiana roku
      zmienia wszystkie trzy części naraz.
- [x] **Rozkład interakcji — roczny:** każda osoba ze spotkaniem w wybranym **albo** poprzednim roku; wartość = suma wag spotkań wybranego
      roku, na których była. Obok porównanie z poprzednim rokiem: wzrost / spadek w procentach od poprzedniego roku (zaokrąglone), „nowa”,
      gdy w poprzednim roku 0, „bez zmian”, gdy równe. Kolejność: malejąco po wybranym roku, przy remisie alfabetycznie.
- [x] **Rozkład interakcji — skumulowany:** suma wag wszystkich spotkań **do końca wybranego roku włącznie**; bez porównania. Kolejność jak
      wyżej. Przełączenie trybu bez zmiany roku.
- [x] **Podział aktywności:** każda aktywność ze spotkaniem w wybranym albo poprzednim roku; wartość = suma wag spotkań wybranego roku z tą
      aktywnością (aktywność raz na spotkanie). Nadrzędna liczy się sama, bo spotkanie z podrzędną zapisuje też nadrzędną ([[data-model]] →
      *Wpis z ekranu „Nowe spotkanie”*) — sposób pokazania obu poziomów: O4. Porównanie z poprzednim rokiem jak wyżej; kolejność malejąco
      po wybranym roku, przy remisie malejąco po poprzednim.
- [x] **Kto przy aktywności:** wybór aktywności (na starcie — pierwsza z podziału, reguła starej; wybór zostaje przy zmianie roku); osoby ze
      spotkań wybranego roku z tą aktywnością, suma wag, malejąco; bez porównania.
- [x] **Zgodność ze starą na prawdziwej kopii:** dla każdego roku i każdego trybu ta sama lista (osoba albo aktywność + wartość + porównanie)
      ze starej reguły na pliku z Firebase i z nowej na bazie po imporcie. Skrypt wypisuje liczby lat, wierszy i „zgodne / niezgodne”, nigdy
      nazwy.
- [x] **Stany brzegowe:** pusta baza · rok bez poprzedniego · aktywność bez osób · spotkania bez uczestników (w kopii 17) liczą się
      w aktywnościach, nie w osobach · spotkanie zaplanowane na przyszły rok tworzy ten rok (reguła starej; w kopii jedno) · osoba albo
      aktywność z wartością 0 w wybranym roku (była tylko w poprzednim).
- [x] **Tylko odczyt:** otwarcie statystyk, zmiana roku, trybu, aktywności i filtrów nie zmienia bazy — ten sam odcisk danych przed i po
      (test); następne wczytanie kopii nie odmawia z powodu statystyk.
- [x] **Tempo:** przy dzienniku wielkości prawdziwego (ok. 1000 spotkań, 157 osób, 20 lat) zmiana roku i trybu bez widocznego czekania —
      pomiar na emulatorze na wymyślonej kopii tej wielkości.
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta każdy
      wiersz jednym zdaniem (kto albo co, wartość, porównanie) po polsku · kolor nigdy nie jest jedynym nośnikiem wzrostu i spadku · tekst
      200 % bez ucinania · ruch przy zmianie roku (jeśli jest) wyłączony, gdy system ma wyłączone animacje.

## Out of Scope
- **Mapa więzi — pomysł autora z 2026-12-18:** ekran główny z awatarami chodzącymi wokół autora; odległość = siła więzi (suma wag z tego
  zadania), gromadki według aktywności albo grupy (np. planszówki, sport, plotki), przewijanie lat jak w przyspieszonym filmie. **Decyzja
  autora: czeka na awatary w aplikacji (etap 4), ale ma być zapisana** → `docs` przy zamknięciu dopisuje ją do wiersza ISSUE-025 (zamiast
  „ostatnio widzianych”), z warunkiem: budzi się z ISSUE-033. Ten ekran statystyk zostaje wtedy jako odpowiedź na „kto dokładnie”.
- **Awatary w statystyce** → ISSUE-033 · **wspólna historia** osoby, pary, grupy, „co najmniej N z M” → ISSUE-019.
- **Statystyki na ekranie głównym** — stara je tam miała; tu ekran główny zostaje listą spotkań do ISSUE-025.
- **Zmiana schematu** i jakikolwiek zapis do bazy · **ekran na telefonie autora** → ISSUE-022 · **tryb pokazywania** → ISSUE-020 ·
  **odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).
- **Friends-Questy, Buddy** ([[PROJECT_BRIEF]] → *Won't*).

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-18 — `statistics_repository.dart`,
  `statistics_provider.dart`, `statistics_section.dart`, `interaction_distribution_widget.dart`, `activity_breakdown_widget.dart`,
  `who_per_activity_widget.dart`, `year_stepper.dart`, `statistics_visibility_dialog.dart`, `stats_person_filter_sheet.dart`; testy
  `statistics_repository_*_test.dart`, `statistics_provider_*_test.dart`). Własnymi słowami:
  - **Lata:** z dni wszystkich spotkań, od najnowszego. Start: bieżący rok, jeśli jest na liście, inaczej najnowszy. Przełącznik roku nad
    kartami: strzałki, przesunięcie palcem i przeciąganie; sąsiednie lata widać przygaszone, rok zmienia się po puszczeniu palca.
  - **Podział aktywności:** dla spotkań wybranego roku każda aktywność spotkania (bez powtórzeń) dostaje wagę spotkania; to samo dla
    poprzedniego roku. Wiersz = aktywność z wagą w którymś z dwóch lat; aktywności, której już nie ma, nie pokazuje. Malejąco po wybranym
    roku, przy remisie malejąco po poprzednim. Nadrzędne i podrzędne w **jednej liście** — nadrzędna jest sumą „wiadrem”.
  - **Kto przy aktywności:** spotkania wybranego roku z tą aktywnością; każdy uczestnik dostaje wagę spotkania. Malejąco, bez porównania.
    Aktywność na starcie = pierwsza z podziału.
  - **Rozkład interakcji — roczny:** każdy uczestnik spotkania wybranego roku dostaje jego wagę; to samo dla poprzedniego. Wiersz = osoba
    z wagą w którymś z dwóch lat. Malejąco po wybranym roku, przy remisie po imieniu i nazwisku. **Skumulowany:** wszystkie spotkania przed
    1 stycznia następnego roku, bez porównania.
  - **Porównanie:** `(wybrany − poprzedni) / poprzedni × 100`, zaokrąglone, ze strzałką ▲ (zielony) / ▼ (czerwony); poprzedni = 0 → „NOWY”;
    równe → „—”; w skumulowanym zawsze „—”.
  - **Wygląd starej** (przenosimy reguły, nie ekrany): trzy karty w karuzeli przesuwanej palcem; każda to pionowe słupki w przewijanym
    w bok pasku (56 dp na osobę), nad słupkiem porównanie, pod nim wartość i imię. **Przy zmianie roku słupki rosną i przestawiają się
    z ruchem (1 s)** — to najbliższy kuzyn „przyspieszonego filmu” z mapy więzi. Informacja przy rozkładzie rocznym: spotkanie z wieloma
    osobami liczy się dla każdej z nich.
  - **Filtry starej (O3):** przy rozkładzie i przy „kto przy aktywności” osobna lista widocznych osób (arkusz z szukaniem, grupami jako
    przełącznikami, „zaznacz / odznacz wszystkich”, „pierwsze 10”), zapamiętana między uruchomieniami; przy podziale aktywności lista
    ukrytych aktywności, na pierwszym uruchomieniu widoczne tylko 10 największych **liściastych** (nadrzędna, której podrzędne są na
    liście, nie wchodzi do dziesiątki); ukrywanie całych kart (co najmniej jedna widoczna). **Grupy pojawiają się w statystykach starej
    tylko jako przełączniki w filtrze osób** — to jest „statystyki po grupach”, które [[ISSUE-013-pairs-groups]] odesłało tutaj.
- **Nowa baza:** wszystko jest w schemacie v1 — `meetings.day` i `weight`, `meeting_persons`, `meeting_activities` (nadrzędna zapisana
  razem z podrzędną), `activities.parent_id`, `friend_groups` / `group_members`. Zapytanie albo liczenie w Darcie — decyzja planu.
- **Zapamiętanie filtrów** (jeśli O3 je przyjmie): nowa aplikacja nie ma `shared_preferences`. Wzór: plik obok bazy, jak `backup.json`
  i `import.json` — poza odciskiem, bez migracji; w kopii go nie ma, więc po odtworzeniu filtry wracają do domyślnych. W bazie = zmiana
  schematu, bramka danych — nie w tym zadaniu.
- **Prawdziwa kopia:** [[RECON]] — 1029 spotkań od 2006 do 2027 (jedno zaplanowane), 17 bez uczestników, mediana 3 osoby (najwięcej 80);
  157 osób ([[ISSUE-012-persons]]). Sprawdzenie zgodności: skrypt lokalny liczy starą regułę na `firebase-konto.json`, a nową na bazie po
  imporcie, i wypisuje same liczby (wzór: przejścia na prawdziwej kopii w [[ISSUE-012-persons]]–[[ISSUE-015-topics]]).
- **Przykłady wyłącznie z wymyślonymi** osobami (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-).

### Open — do rozstrzygnięcia przez `ui` i na stopie #1
- **O1 — wejście:** gdzie na starcie (pasek S1 obok „Osoby”, menu ⋮, dolny pasek z zakładkami — [[lista-osob]] → *Stop #1*: „wrócić do tego,
  gdy będą trzy cele”; statystyki są trzecim).
- **O2 — układ:** trzy części na jednym przewijanym ekranie, karuzela jak w starej, czy zakładki; co widać pierwsze (autor: najczęściej
  rozkład interakcji).
- **O3 — filtry:** które z filtrów starej przenosimy (widoczne osoby, grupy jako przełączniki, ukryte aktywności, ukryte karty) i czy
  zapamiętane — czy lista z przewijaniem i „pokaż wszystkich” je zastępuje.
- **O4 — dwa poziomy aktywności w podziale:** jedna lista jak w starej (nadrzędna obok swoich podrzędnych) czy nadrzędne z rozwinięciem.
- **O5 — wykres i ruch:** pionowe słupki w poziomym pasku jak w starej czy wiersze z poziomymi słupkami; ruch przy zmianie roku; jak
  wygląda porównanie.
- **O6 — etykieta osoby:** imię i nazwisko jak w starej czy pierwsza ksywka jak na kafelkach „Nowego spotkania”.

## Implementation plan
> `planning`, 2026-12-18 (auto-flow, po `ui`). Specyfikacja: [[statystyki]] (nowa, #ST1–#ST11, decyzje ST-a–ST-i); [[ekran-startowy]] —
> S1 „Statystyki”; [[aktywnosci]] — tylko dopisek, że ten ekran się nie zmienia. Makieta (od razu w trwałym miejscu poza gitem):
> `file:///C:/Programowanie/Friendsheet/_prototypy/statystyki/makieta-statystyki.html` — telefon 2 w sekcji A jest klikalny (rok, tryb, ruch).
> **Tylko odczyt: schemat, import, porównanie i format kopii bez zmian; żaden zapis do bazy.**

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Wejście** (O1) — makieta A1, B „E-b” | **E-a:** na starcie w pasku obok „Osoby” przycisk „Statystyki” — 1 dotknięcie · **E-b:** pierwsza pozycja menu ⋮ — start bez zmian, 2 dotknięcia · **E-c:** dolny pasek z zakładkami „Spotkania · Osoby · Statystyki” — dziś nie, bo dół zajmuje „Nowe spotkanie” | **E-a.** Statystyki to część dziennika, nie sprawa porządkowa z menu; w starej były na ekranie głównym (0 dotknięć), tu 1. E-c wraca przy ISSUE-025, gdy ekran główny się zmieni |
| D2 | **Układ** (O2) — makieta A2–A5, B „U-b”, „U-c” | **U-a:** dwa kafelki „Z kim” · „Co”; dotknięcie aktywności w „Co” otwiera „Kto przy: …” z osobami · **U-b:** jeden długi ekran z trzema częściami po 5 wierszy i „Wszystkie (N)” · **U-c:** karuzela trzech kart jak w starej | **U-a.** Otwierasz od razu na rozkładzie interakcji (Twój najczęstszy), każda lista ma cały ekran, a „kto przy” pada tam, gdzie widzisz aktywność — bez wybierania z 52 |
| D3 | **Filtry** (O3) — makieta A7, B „F-b”, „F-c”. **Pytanie: czy w starej ukrywałeś konkretne osoby** (np. kogoś, kto jest prawie na każdym spotkaniu i zawsze stoi pierwszy)? | **F-a:** „Wszystkie osoby ⌄” → wybór grupy zawęża ranking do jej członków; nie zapamiętany · **F-b:** filtr starej — arkusz z szukaniem, grupami, „Wszyscy / Nikt / Pierwsze 10”, osobno dla każdej listy, plus ukrywanie aktywności; zapamiętany w pliku obok bazy · **F-c:** bez filtrów | **F-a**, a jeśli ukrywałeś osoby — **F-a + „Ukryj w statystykach”** przy osobie, zapamiętane w pliku obok bazy (nie w bazie: bez migracji, poza odciskiem). Stara potrzebowała pełnego filtra, bo słupki mieściły 6 osób na ekranie; lista mieści 8 i się przewija |
| D4 | **Dwa poziomy aktywności** (O4) — makieta A4, B „P-b”, „P-c” | **P-a:** rodziny (Sport, Gry…) w kolejności wartości, ich podrzędne pod spodem z wcięciem jak na ekranie aktywności · **P-b:** jedna płaska lista jak w starej — suma „Gry” stoi obok swojej części „Planszówki” · **P-c:** tylko liście, jak domyślna dziesiątka starej | **P-a.** Od razu widać „więcej sportu czy gier”, a pod spodem — czego dokładnie; suma nie udaje osobnej aktywności |
| D5 | **Wykres, kolor, ruch** (O5) — makieta A2 (klikalny), B „K-b”, „W-b” | Wiersz: **W-a** kółko, imię, cienki słupek, porównanie tekstem, wartość z prawej · **W-b** pionowe słupki w poziomym pasku jak w starej (6 osób na ekranie, imię ucięte). Kolor słupka: **K-a** jeden, szaro-zielony · **K-b** kolor osoby. Ruch przy zmianie roku: **R-a** wiersze jadą na nowe miejsca · **R-b** rosną i maleją tylko słupki · **R-c** bez ruchu | **W-a + K-a + R-b.** Imiona czytelne, a przy ISSUE-033 popiersie wejdzie na miejsce inicjału bez zmiany układu. K-b w ciemnym trybie ma 6 z 20 kolorów poniżej 3:1. R-a jest droższe (wiersze o różnej wysokości), a pełny „film” lat to mapa więzi w ISSUE-025 |
| D6 | **Etykieta osoby** (O6) — makieta B „L-b” | **L-a:** imię i nazwisko jak na liście osób; bliźniak dostaje ksywkę w linii pod słupkiem · **L-b:** pierwsza ksywka, inaczej imię | **L-a.** Tak jak w starej i na liście osób; ranking nie czyta się jak lista przezwisk |

**Stop #1 — 2026-12-19, autor: „Działaj”** → rekomendacje: D1 = E-a („Statystyki” w pasku startu), D2 = U-a, D3 = **F-a bez „Ukryj
w statystykach”** (pytanie o ukrywanie osób w starej zostało bez odpowiedzi; dodatek budzi się, gdy autorowi zabraknie ukrywania), D4 = P-a,
D5 = W-a + K-a + R-b, D6 = L-a. Zgoda obejmuje krok 0 na prawdziwej kopii (same liczby).

Bez decyzji, do wiadomości:
- **Zakres = trzy karty starej** (Twoja odpowiedź na starcie sesji). Ekran główny zostaje listą spotkań — **mapa więzi zapisana jako przyszły
  ekran główny w ISSUE-025** (`docs` przy zamknięciu), budzi się z awatarami (ISSUE-033).
- **Porównanie rok do roku tekstem, bez zieleni i czerwieni** (ST-e): „▲ 18 % wobec 2025”, „nowa w 2026”, „bez zmian”. W stylu D zieleń znaczy
  działanie, a czerwień błąd — mniej spotkań z kimś błędem nie jest.
- **Pod rokiem „205 spotkań · 87 osób”** (ST-a) i **arkusz lat** po dotknięciu roku (ST-b) — decyzje projektowe spoza starej.
- **Krok 0 czyta prawdziwą kopię** z 2026-12-14 skryptem na tym komputerze i wypisuje **same liczby**. Zgoda na plan = zgoda na ten przebieg.

### What you will see after this task
Przy rekomendacjach: na starcie obok „Osoby” stoi „Statystyki”. Ekran otwiera się na bieżącym roku: u góry „‹ 2026 ›” i „205 spotkań ·
87 osób”, pod spodem „Z kim” i ranking osób — kółko, imię i nazwisko, cienki słupek, „▲ 18 % wobec 2025” i suma wag z prawej. „Łącznie do
2026” pokazuje całą historię do końca roku; strzałkami przewijasz lata i słupki rosną albo maleją. „Wszystkie osoby ⌄” zawęża ranking do
grupy. „Co” pokazuje rodziny aktywności z podrzędnymi; dotknięcie aktywności — kto przy niej był w tym roku. Dotknięcie osoby otwiera jej
ekran. Nic na tym ekranie niczego nie zapisuje. Na Twój telefon trafi w ISSUE-022.

### Technical choices (not for decision)
- **Reguły** — `lib/stats/stats_rules.dart` (bez Fluttera; używa go skrypt sprawdzenia): `change(cur, prev)` → wzrost / spadek o N % / nowa /
  bez zmian, procent jak w starej (`(cur − prev) / prev × 100`, zaokrąglony, wartość bezwzględna) · `defaultYear(lata, dziś)` · kolejność:
  osoby — wartość malejąco, przy remisie `comparePeople` (kolejność listy osób; stara: porównanie kodów znaków — różnica tylko w remisach
  z polskimi literami, skrypt ją policzy) · aktywności — wartość malejąco, poprzedni rok malejąco, potem nazwa.
- **Odczyt** — `lib/stats/stats_data.dart`, **trzy zapytania z `GROUP BY` na całe otwarcie ekranu**, nie na rok: lata z liczbą spotkań
  (`substr(day, 1, 4)`) · suma wag osoba × rok (`meeting_persons` ⨝ `meetings`) · suma wag aktywność × rok (`meeting_activities` ⨝
  `meetings`). Rok, tryb i filtr liczą się potem w pamięci (157 osób × 21 lat to ok. 3 tys. liczb), więc zmiana roku nie czeka na bazę.
  „Kto przy” — jedno zapytanie osoba × rok dla wybranej aktywności, przy wejściu na #ST11. Osoby, ksywki i bliźniaki — z `readPersonList`,
  drzewo — z `readActivityTree`, grupy — z `readGroupList` i ich członków (istniejące odczyty). **Moduł nie ma żadnej funkcji zapisu.**
- **Ekrany** — `lib/app/stats_screen.dart` (#ST1–#ST10, arkusze #ST3 i #ST7), `lib/app/stats_activity_screen.dart` (#ST11), wspólny wiersz
  `lib/app/stats_row.dart` (#ST8/#ST9, jeden węzeł czytnika z etykietą ze specyfikacji), kafelki z `choice_tile.dart`, S1 w `start_screen.dart`.
  Słupek: `TweenAnimationBuilder` szerokości, 0,6 s, czas 0 przy `MediaQuery.disableAnimationsOf` (R-b). Liczby z twardą spacją i odmiana —
  `polish.dart`.
- **Przy D3 z ukrywaniem osób:** `stats.json` obok bazy (wzór `backup.json`): lista `id` ukrytych osób, zapis atomowy; brak pliku albo błąd
  odczytu = nikt nie ukryty. Poza odciskiem i poza kopią — po odtworzeniu lista znika (osoby nie).
- **Wymyślona kopia** (`tool/write_fake_copy.dart`): pełna kopia już ma lata i wagi; `--showcase` dostaje rozkład, który pokazuje każdy
  stan wiersza — wzrost, spadek, „nowa”, 0 w tym roku, „bez zmian”, bliźniak — i rodzinę z podrzędnymi. Nazwy tylko z rdzeni Wymyśl-,
  Zmyśl-, Testow-, Przykład-.
- **Bez nowych bibliotek, uprawnień, zmiany schematu, importu, porównania i formatu kopii.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą): `tool/stats_check.dart --counts <kopia z 2026-12-14>` na tym komputerze, **same liczby**:
   lata i spotkania w roku · osoby i aktywności z wagą w roku (najwięcej) · najwyższa suma łączna i najwyższy procent (cyfry na ekranie) ·
   **powtórzona osoba w `participantIds` jednego spotkania** (stara liczy ją dwa razy, nowa baza ma osobę raz na spotkaniu) · powtórzona
   aktywność w `categoryIds` (stara liczy raz) · uczestnik albo aktywność spoza kopii (stara pomija) · waga poza zbiorem albo jej brak ·
   spotkania z podrzędną bez nadrzędnej (wartość rodziny w P-a) · remisy, w których kolejność starej i `comparePeople` się różni.
   **Stop**, gdy powtórzeń albo odwołań spoza kopii jest więcej niż 0 — wtedy „te same liczby co stara” jest niemożliwe z założenia, a różnica
   idzie do autora jako decyzja (które liczby są prawdą), zanim reszta.
1. **`dev`:** `lib/stats/` (reguły, odczyt) z testami reguł przeniesionymi z `statistics_repository_*_test.dart` starej (przypadki, nie kod).
2. **`dev`:** ekrany #ST1–#ST11, S1 na starcie, `write_fake_copy.dart --showcase`.
3. **`dev`:** `tool/stats_check.dart` — pełne sprawdzenie na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
4. **`qa`:** testy, emulator, przegląd `ui` jako subagent, sprawdzenie na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 wejście | test widżetu startu: „Statystyki” w pasku otwiera ekran; przy 200 % słowa zostają (bez ikon, jeśli się nie mieszczą) |
| 2 rok | testy `defaultYear` (bieżący z listy, bez spotkań w bieżącym — najnowszy, pusta lista) i lat z bazy (rok zaplanowanego spotkania jest); test widżetu: ‹ › na końcach nieaktywne, arkusz lat zmienia rok, zmiana roku zmienia obie listy i „Kto przy” |
| 3 rozkład roczny | testy na wymyślonej bazie: suma wag, spotkanie z 3 osobami liczy się każdej, osoba tylko z poprzedniego roku — 0 na końcu, kolejność i remis; `change`: wzrost, spadek, „nowa”, „bez zmian”, 0 → „▼ 100 %”, zaokrąglenie jak w starej (przypadki z jej testów) |
| 4 rozkład łączny | testy: suma do 31 grudnia wybranego roku włącznie (spotkanie 1 stycznia następnego roku poza), bez porównania; przełączenie trybu nie zmienia roku |
| 5 podział aktywności | testy: aktywność raz na spotkanie, nadrzędna jako suma zapisanych spotkań, układ P-a (rodziny, podrzędne pod spodem, aktywność bez podrzędnych jak rodzina), rodzina z 0 i podrzędną z wagą |
| 6 kto przy | testy `readWhoAt`: osoby ze spotkań roku z aktywnością, malejąco; dla nadrzędnej — spotkania z nią zapisane; zmiana roku zostawia aktywność; stany „bez osób” i „bez spotkań w tym roku” |
| 7 zgodność ze starą | `tool/stats_check.dart` na prawdziwej kopii — niżej; test skryptu na wymyślonej kopii: wszystko „OK” i **w wyniku nie ma ani jednej nazwy z kopii** |
| 8 stany brzegowe | testy widżetu: pusta baza (jedno zdanie), spotkania bez osób, filtr grupy bez spotkań w roku, błąd odczytu (zdanie ze startu) |
| 9 tylko odczyt | test: odcisk danych przed otwarciem ekranu i po przejściu wszystkich lat, trybów, filtrów i każdej aktywności — **ten sam**; import po tym nie odmawia · test w `repo_invariants_test.dart`: `lib/stats/` nie ma `insert`, `update`, `delete` ani `customStatement` |
| 10 tempo | pomiar odczytu (trzy zapytania) na pełnej wymyślonej kopii (1029 spotkań, 157 osób) w teście i na emulatorze; zmiana roku bez zapytania do bazy (test: licznik zapytań) |
| 11 wygląd i dostępność | `expectTouchAndContrast` na ekranie w obu trybach, z arkuszami · test etykiet czytnika wiersza (każdy wariant porównania, bliźniak, „Łącznie”) · test: przy wyłączonych animacjach słupek bez ruchu · emulator: tekst 200 % (360 dp), drzewo dostępności |

### When the task touches data
Nie dotyka — **tylko odczyt**, więc bramka „Dotyka danych” go nie obejmuje: przerwanie w połowie niczego nie zostawia, bo nic się nie
zapisuje; schemat bez zmian, bez migracji i migawki. Przy D3 z ukrywaniem osób plik `stats.json` jest poza bazą, odciskiem i kopią,
zapisywany atomowo (zepsuty = nikt nie ukryty). **Prawdziwa kopia** mimo to, bo warunek 7 mówi „te same liczby co stara”:
`tool/stats_check.dart <kopia>` na tym komputerze, z bazą **w pamięci** (jak `tool/topic_check.dart`) — żaden plik z danymi nie powstaje.
**Stara reguła przepisana w skrypcie wprost na pliku z Firebase** (rok z daty spotkania w polskiej strefie, jak liczył telefon), nowa — kodem
aplikacji na bazie po imporcie. Dla **każdego roku**: rozkład roczny (osoba, wartość, poprzedni rok, porównanie), łączny, podział aktywności
i „kto przy” dla **każdej aktywności** — „zgodne / niezgodne” i liczby wierszy; kolejność — po wartości, remisy liczone osobno. Na końcu
odcisk bazy = odcisk zaraz po imporcie (żaden odczyt niczego nie zmienił). **Wypisuje tylko liczby, odciski i „OK / NIEZGODNE”**
(`personal-data.md`) — wynik trafia do *Verification*.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` ·
start → „Statystyki” · lata strzałkami i arkuszem, „W 2026” / „Łącznie do 2026”, filtr grupy, „Co” → aktywność → „Kto przy” → osoba → wstecz
(stan zostaje) · pusta baza · pełna wymyślona kopia: czas otwarcia i zmiany roku · zrzuty: start z „Statystyki”, „Z kim” rocznie i łącznie,
„Co”, „Kto przy”, arkusz roku i grup — jasny i ciemny · tekst 200 % · drzewo dostępności · animacje wyłączone · `aapt` na wydaniu: bez
`INTERNET` · `logcat`: bez danych · przegląd `ui` jako subagent · **`tool/stats_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze otwórz „Statystyki”, przełącz na „Łącznie” i przewiń strzałkami kilka lat wstecz — czy tak chcesz to oglądać?
2. **Tempo:** znajdź, kto był najczęściej przy wymyślonych planszówkach w 2024 — czy coś każe Ci szukać?
3. **Wygląd:** zrzuty rankingu i „Co” w jasnym i ciemnym — czy to dalej D i czy słupki są czytelne?

### Closing (docs)
- **Kod:** `lib/stats/`, `lib/app/` (`stats_screen.dart`, `stats_activity_screen.dart`, `stats_row.dart`, `start_screen.dart`, `polish.dart`,
  przy D3 z ukrywaniem — `person_screen.dart`), `tool/stats_check.dart`, `tool/write_fake_copy.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status; wiersz ISSUE-016 — nazwa i „Gotowe, gdy” na trzy karty; *Parked* „Pełne wykresy ze starej
  aplikacji” — obudzone i zrobione w ISSUE-016; **wiersz ISSUE-025 — mapa więzi** (*Out of Scope* wyżej) z warunkiem: budzi się z ISSUE-033;
  wiersz ISSUE-020 — czy ranking widać w trybie pokazywania) · [[RECON]] (⚠️ OPEN o statystykach rozstrzygnięte 2026-12-18) · [[PROJECT_BRIEF]]
  §3 (*Could* „pełne wykresy” → w ISSUE-016, decyzja autora 2026-12-18 z powodem) · [[SESSION_STATE]] (*Open questions*: „z których
  statystyk autor korzysta” — odpowiedź) · `CURRENT_STATE.md` · [[statystyki]], [[ekran-startowy]] (warianty po stopie #1 jako zapis) ·
  `DOC_MAP.md`, jeśli wylicza specyfikacje.
- **Poza gitem:** makieta jest już w `_prototypy/statystyki/`.

### What this plan does not give
Mapy więzi i przewijania lat jak filmu (ISSUE-025) · awatarów w rankingu (ISSUE-033) · wykresu jednej osoby przez lata i statystyk na
ekranie osoby · porównania dwóch dowolnych lat (tylko z poprzednim) · zapamiętanego roku, trybu i filtra grupy · eksportu · trybu
pokazywania (ISSUE-020) · ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-19. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` czyste, `dart format` na `lib/` i `tool/`. Bez nowych bibliotek,
> uprawnień, zmiany schematu, importu i formatu kopii. Testów nie pisałem (`qa`).

### Step 0 — falsifier
`dart run tool/stats_check.dart --counts <kopia z 2026-12-14>` (na tym komputerze, same liczby), **exit 0, stop nie zaszedł**:
- lata ze spotkaniami: **22** (2006–2027); spotkań w roku od 1 do 197;
- wierszy w roku: osób najwięcej **135**, aktywności **53**; najwyższa wartość roczna **343**, łączna **1076** (4 cyfry — bez twardej
  spacji w liczbie); porównań z procentem 980, najwyższy procent **2200** („▲ 2200 % wobec …”);
- remisy osób w rankingu rocznym: 168, w tym 16 o innej kolejności niż w starej (polski alfabet zamiast kodów znaków);
- spotkania: z osobą dwa razy **0**, z aktywnością dwa razy **0**, z osobą spoza kopii **0**, z aktywnością spoza kopii **0** (import i tak
  by takiej kopii nie przyjął), bez osób 17, **z podrzędną bez nadrzędnej 4** (te 4 nie wchodzą do sumy rodziny — jak w starej).

### What was built
- **`lib/stats/stats_rules.dart`** (nowy, bez Fluttera): `change` (procent starej, „nowa”, „bez zmian”), `defaultYear`, `ranking` (roczny
  z poprzednim rokiem / łączny do końca roku, filtr `only`, remis: poprzedni rok dla aktywności, potem `tie`), `activityFamilies` (P-a:
  rodzina w miejscu swojej wartości, podrzędne pod nią; rodzina bez własnej sumy z podrzędną z wagą — wiersz 0 na końcu).
- **`lib/stats/stats_data.dart`** (nowy): `readStats` — lata z liczbą spotkań, sumy wag osoba × rok i aktywność × rok (po jednym
  `GROUP BY`), osoby (`readPeople`), drzewo (`readActivityTree`), grupy (`readGroupList`) i ich członkowie; `StatsData.interactions`,
  `activityRows`, `peopleIn`, porównania osób (`comparePeople`) i aktywności; `readWhoAt` — osoby × rok i spotkania × rok jednej
  aktywności. Żadnej funkcji zapisu.
- **`lib/app/stats_screen.dart`** (nowy): #ST1–#ST10 — rok przypięty (od 150 % jedzie z listą, ST-h), kafelki „Z kim” · „Co”, „W {rok}” ·
  „Łącznie do {rok}”, filtr grupy z arkuszem #ST7, stany pusty / błąd / „Liczę statystyki…” / brak osób; po powrocie z osoby albo „Kto
  przy” czyta od nowa, wybory zostają.
- **`lib/app/stats_activity_screen.dart`** (nowy): #ST11 „Kto przy: …” — własny rok i filtr grupy (start: te z „Co”), linia „w: … ·
  N spotkań w {rok}”, stany „bez osób” i „bez spotkań w tym roku”.
- **`lib/app/stats_row.dart`** (nowy): wiersz #ST8/#ST9 (jeden węzeł czytnika, zdanie ze specyfikacji), słupek R-b (0,6 s, bez ruchu przy
  wyłączonych animacjach), `YearBar` #ST2 (strzałki z rokiem dla czytnika, nieaktywna w roli *nieaktywne*), arkusz lat #ST3, wspólne
  `PickerSheet` / `PickerRow` (wybrany w roli *wybrane* z ✓), teksty porównania dla ekranu i czytnika.
- **`start_screen.dart`**: „Statystyki” z `bar_chart_rounded` z lewej od „Osoby” (S1, D1 = E-a); **`friendsheet_app.dart`**: podpięcie;
  **`activities_screen.dart`**: `_TreeLine` → `TreeLine` (publiczny, ta sama linia drzewa w „Co”; bez zmiany zachowania).
- **`tool/stats_check.dart`** (nowy): `--counts` (krok 0) i pełne sprawdzenie — reguły starej przepisane wprost na rekordach kopii,
  nowe na bazie w pamięci; wypisuje same liczby i „OK / NIEZGODNE”.

**Prawdziwa kopia — sprawdzone już przez `dev`** (`qa` powtarza): `dart run tool/stats_check.dart <kopia z 2026-12-14>`, **exit 0**: lata
22 i liczba spotkań w każdym roku zgodne; porównanych list: rocznych 22, łącznych 22, aktywności 22, „kto przy” 1474 (67 aktywności ×
22 lata), wierszy **7284** — rozkład roczny, łączny, podział aktywności, „kto przy” i liczba spotkań aktywności: **0 niezgodnych**;
kolejność po wartości 0 niezgodnych; rodziny P-a: każda aktywność roku raz; list z remisem ułożonym inaczej niż w starej: 20; **odcisk po
odczycie `a27902c2d1f15ef1` = odcisk po imporcie**. Wymyślona pełna kopia: wszystko „OK”, 17 089 wierszy.

### Deviations from the plan and the specification
1. **Błąd złapany przez sprawdzenie na prawdziwej kopii:** pierwsza wersja grupowała `GROUP BY id, y` po aliasach — SQLite wziął `id` za
   `meetings.id` i sumował po spotkaniu, nie po osobie (wszystkie listy „NIEZGODNE”, lata zgodne). Teraz grupowanie po wyrażeniach
   (`GROUP BY l.person_id, substr(m.day, 1, 4)`). Test na wymyślonej bazie z jednym spotkaniem na osobę tego by nie pokazał — **`qa`:
   test z osobą na dwóch spotkaniach w jednym roku**.
2. **`--showcase` bez zmian** (plan: rozkład ze wszystkimi stanami wiersza). Testy `test/tool/activity_check_test.dart`
   i `pair_group_check_test.dart` sprawdzają jego liczby, a testy to `qa`. Pokrycie stanów: showcase ma wzrost, „nowa”, „bez zmian” (2025),
   rodzinę z podrzędnymi i rodzinę z zerem; pełna wymyślona kopia — spadki, zera („▼ 100 %”), remisy i 115 osób w roku.
3. **Obie wymyślone kopie zapisują podrzędną bez nadrzędnej** (pełna: 1029 z 1029; prawdziwa: 4 z 1029), więc na ich zrzutach rodziny mają
   małe sumy: „Jedzenie i picie 4” nad „Kolacja 37”. Reguła jest dobra (stara liczy tak samo, sprawdzone na prawdziwej kopii), ale zrzuty
   dla autora wyglądają dziwnie — **`qa`: dopisać nadrzędne w `--showcase` razem z liczbami w testach skryptów** albo powiedzieć to przy
   stopie #2.
4. **Stopka „Kto przy”:** „Suma wag spotkań z tą aktywnością, na których ta osoba była.” — specyfikacja: „z {aktywnością}”; nazwy
   aktywności nie da się odmienić.
5. **Bliźniacy bez ksywki** (ta sama osoba z imienia i nazwiska, żadne nie ma ksywki) stoją jako dwa identyczne wiersze — specyfikacja
   mówi tylko o bliźniaku z ksywką (#LO6). W prawdziwym dzienniku takich par jest 0 (krok 0 [[ISSUE-012-persons]]); w pełnej wymyślonej
   kopii są. **Do przeglądu `ui`**: dopisek jak `twinLine` z listy osób albo nic.
6. **Filtr grupy #ST6:** pierwsza wersja miała `Semantics` z dotknięciem nad przyciskiem — węzeł czytnika na całą szerokość, przycisk
   ok. 470 px, dotknięcie w środek węzła trafiało obok (emulator). Teraz etykieta czytnika w środku `TextButton`; granice = przycisk.

### Checked on the emulator
`Medium_Phone_API_36.1`, build debug, kopie wymyślone (`--showcase`, potem `--full`) wczytane przez „Stan danych” (17 z 17 liczb):
- pusta baza: „Statystyki pojawią się po pierwszym spotkaniu.” · start: „Statystyki” w pasku, 1 dotknięcie;
- „Z kim” 2026: wiersze z porównaniem („▲ 314 % wobec 2025”, „nowa w 2026”), remis 38 / 38 alfabetycznie; „Łącznie do 2026”: bez linii
  porównania; 2025: „bez zmian” („tyle samo co w 2024” dla czytnika), 2024: ‹ nieaktywna; › nieaktywna na 2026;
- „Co” 2025 i 2026: rodziny, podrzędne z linią drzewa i kółkiem 28 dp, rodzina z zerem;
- „Kto przy: Planszówki”: „2 spotkania w 2026”, bez porównania; ‹ zmienia rok, aktywność zostaje; wiersz → ekran osoby, wstecz → ten sam
  rok; arkusz lat (rok w środku widoku, wybrany z ✓) → 2024;
- arkusz grup („Testowa grupa 4, 12 osób”) → ranking członków, przycisk „Pokaż w rankingu: Testowa grupa 4, zmień”; powrót do „Wszystkie
  osoby”; koniec pełnej listy: zera szare, bez słupka, „▼ 100 % wobec 2025”;
- **tempo** (pełna wymyślona, 1029 spotkań, 157 osób, build debug): po 0,3 s od dotknięcia „Liczę statystyki…”, **po 1 s lista gotowa**
  (z przejściem ekranu); zmiana roku i trybu bez zapytania do bazy;
- 360 dp (gęstość 480) w jasnym i ciemnym; **tekst 200 % przy 360 dp**: rok jedzie z listą (ST-h), linia porównania łamie się, wartość
  z prawej, linia drzewa przy wcięciu; na starcie „Statystyki” i „Osoby” mieszczą się z ikonami;
- drzewo dostępności: wiersz jednym węzłem („Testowa Wymyślińska, 58, więcej o 314 % niż w 2025”), strzałki „Poprzedni rok, 2025”,
  rok „Rok 2026, 25 spotkań, 9 osób, wybierz rok”.

### Not checked by `dev`
Testy (`qa`; w tym test „tylko odczyt” i reguła z `repo_invariants_test.dart`) · płynność długiej listy w buildzie profile (jak przy
[[ISSUE-012-persons]] — nie mierzona) · wyłączone animacje na żywo · stan błędu odczytu bazy · TalkBack na głos · klawiatura fizyczna ·
zrzuty dla autora · przegląd `ui`. **Stan emulatora:** aplikacja zainstalowana od nowa (na `/data` brakowało miejsca na nadpisanie wersji
debug), wczytana pełna wymyślona kopia; gęstość, tekst i tryb ciemny przywrócone; w Pobranych `statystyki-showcase-1.json`
i `statystyki-full-1.json`.

### Round 2 — after stop #2 (2026-12-19)
Według odpowiedzi autora (*Verification* → *Stop #2*) i [[statystyki]] → *Runda 2*:
- **Jeden rząd kafelków** (`stats_screen.dart`): „Z kim” · „Co” szerokości napisu i 16 dp dalej przełącznik „Łącznie” (zamiast dwóch
  rzędów po dwa kafelki); filtr grupy — przycisk „Grupa” w pasku, wybrana grupa — kafelek z ✕ (`GroupBarButton`, `GroupChosenTile`;
  dawny `GroupFilterButton` usunięty). Kafelki jadą z listą (`SingleChildScrollView`).
- **Rok na dole** (`YearDock` w `bottomNavigationBar`, przy każdej wielkości tekstu) i **przeciąganie palcem** po pasku roku: co 48 dp rok
  dalej, od razu (ST-k). „Kto przy” — tak samo; linia „w: Gry · N spotkań w RRRR” na górze listy.
- **Ruch R-a** (`stats_race.dart`, nowy): `RaceColumn` układa wiersze z kluczem (id osoby albo aktywności) jeden pod drugim i przy zmianie
  roku, trybu albo grupy przesuwa je z miejsca, w którym są, na nowe — 1 s, `easeInOut`, jak `chartAnimationDuration` starej. Wartość
  liczy (`RaceNumber`), słupek rośnie — na jednym zegarze. Nowy wiersz wyjeżdża spod końca listy, znikający znika od razu. Wiersz ma
  własne, nieprzezroczyste tło (`Material` w kolorze tła), więc mijające się wiersze zasłaniają się zamiast mieszać napisy.
- **Czytnik ekranu w kolejności rankingu:** wiersze dostają węzeł z `OrdinalSortKey` — bez tego po przejeździe kolejność czytania zostawała
  z miejsc sprzed ruchu (emulator: „Wycieczka” przed „Jedzenie i picie”).
- **Tempo** (pełna wymyślona kopia, 143 osoby w roku, build profile na emulatorze, tymczasowy test `integration_test` poza paczką): pierwsza
  wersja ruchu budowała i układała każdy wiersz w każdej klatce — **średnio 36 ms na klatkę, ok. 8 klatek na sekundę**. Teraz ruch tylko
  rysuje: pozycje, słupki i liczby idą z jednego zegara w rysowaniu, wiersze poza ekranem (± jeden ekran) się nie rysują, liczby mają
  wspólną szerokość (największa liczba listy — przy okazji słupek znaczy to samo w każdym wierszu; wcześniej wiersz z „2” miał dłuższy tor
  niż wiersz z „58”), kolejność osób i aktywności oraz bliźniacy liczeni raz na odczyt. Wynik bez usługi ułatwień dostępu (jak telefon bez
  TalkBacka): klatki w ruchu **śr. 3,5–6,7 ms, 90 % ≤ 5,3 ms**; przewijanie ≤ 7 ms; **pierwsza klatka po zmianie roku 70–140 ms**
  (budują się wiersze osób, których rok wcześniej nie było), po zmianie trybu ≤ 26 ms — przed startem ruchu, więc to opóźnienie po
  dotknięciu, nie szarpnięcie w ruchu. Z włączoną usługą ułatwień dostępu pierwsza klatka dostaje ok. 100 ms na drzewo czytnika.
- **Odstępstwo od specyfikacji:** filtr w pasku to przycisk ze słowem „Grupa”, nie sama ikona — jak „Nowa” i „Dodaj” na innych ekranach
  (słowa zostają); [[statystyki]] poprawione.

## Verification
> `qa`, 2026-12-19. Flutter 3.41.1. `flutter test --timeout 120s` — **981 zielonych** (nowe: `test/stats/stats_rules_test.dart`,
> `test/stats/stats_data_test.dart`, `test/app/stats_screen_test.dart`, `test/tool/stats_check_test.dart`; dopisane:
> `test/app/start_screen_test.dart`, `test/repo_invariants_test.dart`; fixture `test/support/stats_fixtures.dart` z sumami policzonymi
> ręcznie) · `flutter analyze` czyste · `dart format` bez zmian. Bramka „Dotyka danych” **nie dotyczy** (tylko odczyt), ale warunek 7
> sprawdzony na prawdziwej kopii — niżej.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 wejście | `start_screen_test`: „Statystyki” z lewej od „Osoby” otwiera ekran; przy 200 % słowa w pasku mają skalę ekranu (nie 134 % tytułu), bez ikon, gdy się nie mieszczą, i dalej otwierają ekran · emulator: a01, b04 (360 dp, 200 %: słowa pełnej wielkości, ikony zniknęły) |
| 2 rok | `stats_rules_test` `defaultYear` (bieżący, najnowszy — także zaplanowany, brak) · `stats_data_test`: lata od najnowszego z liczbą spotkań, rok zaplanowanego spotkania, osoby w roku · `stats_screen_test`: start na 2026, przy zegarze 2030 na 2027; ‹ › po latach ze spotkaniami, nieaktywne na końcach; arkusz lat → 2024 jednym dotknięciem |
| 3 rozkład roczny | `stats_rules_test` `change` (10 przypadków: zaokrąglenie 37,5 → 38 i −62,5 → 63 jak w starej, „nowa”, „bez zmian”, 0 → ▼ 100 %, 2200 %) i `ranking` · `stats_data_test`: **osoba na dwóch spotkaniach jednego roku liczona dwa razy** (regresja `GROUP BY` z *Dev report*), spotkanie z trzema osobami każdej w całości, 1 stycznia w swoim roku, osoba tylko z poprzedniego roku na końcu z 0, bliźniacy po `id` · `stats_screen_test`: zdania czytnika, „▲ 38 % wobec 2025”, „ksywka: Testek · nowa w 2026”, kolejność wierszy |
| 4 rozkład łączny | `stats_data_test`: do 31 grudnia włącznie, 1 stycznia następnego roku nie, bez poprzedniego roku · `stats_screen_test`: „Łącznie do 2026” bez linii porównania, rok bez zmiany |
| 5 podział aktywności | `stats_rules_test` `activityFamilies` · `stats_data_test`: nadrzędna liczy własne łącza (spotkanie bez osób też), podrzędne pod nią, rodzina nigdy nie zapisana — 0 na końcu, remis po poprzednim roku i nazwie · `stats_screen_test`: wiersze „Co” z „w: Gry”, wcięcie · emulator: a06, a07 |
| 6 kto przy | `stats_data_test` `readWhoAt`: rok, malejąco, remis w kolejności listy osób (Ł przed P), bez porównania, filtr grupy, spotkania aktywności w roku, spotkanie bez osób · `stats_screen_test`: z wiersza „Co”, zmiana roku zostawia aktywność, osoba → jej ekran i powrót na ten sam rok, „W 2024 nie było spotkań z tą aktywnością.”, „Na spotkaniach z tą aktywnością w 2026 nie zapisano osób.” · emulator: a08, a11 |
| 7 zgodność ze starą | `tool/stats_check.dart` na prawdziwej kopii — niżej · `test/tool/stats_check_test.dart`: kopie wymyślone — wszystko „OK” i **w wyniku nie ma ani jednego tekstu kopii**; `--counts` — same liczby; kopia nie do wczytania → `false` |
| 8 stany brzegowe | `stats_screen_test`: pusta baza (jedno zdanie, bez roku i kafelków), błąd odczytu (zdanie startu w kolorze błędu), grupa bez nikogo w roku, „Kto przy” bez osób i bez spotkań · `stats_data_test`: pusty dziennik, spotkanie bez osób, rok zaplanowany · emulator `--full`: zera na końcu (zrzut `dev` 20) |
| 9 tylko odczyt | `stats_data_test`: każdy rok, tryb, grupa i aktywność przeczytane — **ten sam odcisk**; po odczycie statystyk zaimportowanej kopii **następny import przechodzi** · `repo_invariants_test`: `lib/stats/` bez zapisu (`into`, `update`, `delete`, `customStatement`, transakcji, poleceń SQL zapisu) · prawdziwa kopia: odcisk po odczycie = po imporcie |
| 10 tempo | emulator, pełna wymyślona kopia (1029 spotkań, 157 osób), build debug: po 0,3 s „Liczę statystyki…”, **po 1 s lista gotowa** (z przejściem ekranu) · zmiana roku, trybu i grupy bez zapytania do bazy: `StatsData.interactions` i `activityRows` są synchroniczne — liczą w pamięci |
| 11 wygląd i dostępność | `expectTouchAndContrast` (cele 48 dp, etykiety, kontrast tekstu, akcja dotknięcia każdego przycisku) na „Z kim”, „Co” i „Kto przy” w **jasnym i ciemnym**; arkusze roku i grup — cele i kontrast · 200 %: nic się nie przelewa, rok jedzie z listą (ST-h), przy 100 % przypięty · R-b: słupek w połowie ruchu po 0,3 s, po 0,6 s na miejscu; **przy wyłączonych animacjach od razu** · przegląd `ui` niżej (kontrast z tokenów) · emulator: 360 dp jasny i ciemny, 200 %, drzewo dostępności |

### Real copy — warunek 7
`dart run tool/stats_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, **exit 0**; skrypt wypisuje same liczby:
lata **22** i liczba spotkań w każdym roku zgodne; porównanych list: rocznych 22, łącznych 22, aktywności 22, „kto przy” 1474 — wierszy
**7284**; rozkład roczny, łączny, podział aktywności, „kto przy” i liczba spotkań aktywności — **0 niezgodnych**; kolejność po wartości —
0 niezgodnych; rodziny P-a — każda aktywność roku raz; listy z remisem ułożonym polskim alfabetem inaczej niż w starej: 20 (zamierzone);
**odcisk po odczycie `a27902c2d1f15ef1` = odcisk po imporcie**; plik kopii przed i po: ta sama suma SHA-256 (`0a2263a576cdbc3c…`).
Krok 0 (`--counts`): w *Dev report*. Wymyślona pełna kopia: wszystko „OK”, 17 089 wierszy.

### Privacy
Testy, fixture, makieta i zrzuty — wyłącznie osoby z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład- · `adb logcat -d` po całym przejściu
(8005 linii): rdzenie osób i nazwy aktywności z kopii — **0 trafień** · `aapt` na wydaniu: **bez `INTERNET`**, cztery uprawnienia
WorkManagera jak dotąd; rozmiar wydania **60,4 MB** (ISSUE-015: 60,2 MB) · nowa biblioteka: żadna.

### Fixes during qa
1. **Pasek startu przy 200 % przelewał się** (test: „Statystyki” i „Osoby” z ikonami szersze niż pasek). `dev` nie zrobił reguły S1 „ikony
   znikają, słowa zostają”. Teraz przyciski stoją w miejscu tytułu (`_BarButtons` w `start_screen.dart`): mierzą słowa, z ikonami tylko gdy
   się mieszczą, a gdy nie mieszczą się nawet słowa — rząd się zmniejsza zamiast przelać.
2. **Przegląd `ui`: tytuł paska ogranicza skalę tekstu do 134 %** (Flutter 3.41.1, `_kMaxTitleTextScaleFactor`), więc po poprawce 1 słowa
   przestały rosnąć z telefonem. Teraz skala czytana nad paskiem i nałożona z powrotem; test sprawdza skalę napisu = skala ekranu.
   Emulator b04: słowa pełnej wielkości, bez ikon.
3. Test błędu odczytu: zamknięta baza w pamięci otwiera się pusta — test usuwa tabelę `meeting_persons` (tylko test).

### UI review (subagent, 2026-12-19)
Jedna usterka — punkt 2 wyżej, naprawiona. Zgodne: elementy i kolejność #ST1–#ST11, każdy stan, tryb ciemny; kontrast z tokenów (jasny /
ciemny): tekst 11,84 / 15,42, pomocniczy 5,63 / 8,50 (pod dotykiem 4,58 / 6,17), słupek 3,33 / 4,33, akcent 4,94 / 7,80 (pod nakładką
4,57 / 7,08), wybrane 7,69 / 11,37; cele dotyku; skrajne dane; zdania czytnika; ruch. Odstępstwa `dev` 4 (stopka „Kto przy”) i 5
(bliźniacy bez ksywki — **ST-j: zostają bez dopisku**, w prawdziwym dzienniku 0 par) przyjęte i wpisane do [[statystyki]] razem
z rzeczami według zbudowanego ekranu. **Poza zakresem, do `docs` (*Parked*):** tytuł paska na wszystkich ekranach ma ok. 14 sp zamiast
22 sp (`titleLarge`) — przy naprawie dwuliniowy „Kto przy: …” musi zmieścić się w 56 dp.

### Screenshots for the author
Wymyślona kopia `--showcase` z dopisanymi nadrzędnymi aktywnościami (kopia robocza poza repo — w obu kopiach z `tool/write_fake_copy.dart`
podrzędne są zapisane bez nadrzędnej, więc rodziny wyglądały inaczej niż w prawdziwym dzienniku; *Dev report* → odstępstwo 3). Zrzuty
w katalogu sesji, poza repo: `shots/qa/a01`–`a11` (411 dp, jasny), `b01`–`b05` (360 dp: ciemny, 200 %).

### Stop #2 — author
**Runda 1 — 2026-12-19, opis błędu** (autor, własnymi słowami w skrócie):
1. Kafelki „Z kim / Co / W 2025 / Łącznie do” zajmują za dużo miejsca względem tego, co najważniejsze — samych statystyk.
2. Lata do zmiany **na dole**: zmienia je palcem i patrzy na ranking, nie zasłaniając wyników.
3. Brakuje przejścia jak w starej: **liczby się zmieniają, a ludzie się mijają** — czyli wariant ruchu **R-a** zamiast R-b z rekomendacji
   stopu #1 (decyzja autora; R-a był na makiecie, więc to nie jest nowy zakres).

→ `ui` (specyfikacja: [[statystyki]] → *Runda 2*), `dev`, `qa`, stop #2 runda 2.

**Runda 2 — dowody `qa` (2026-12-19):** `flutter test --timeout 120s` — **983 zielone**, `flutter analyze` czyste, `dart format` bez zmian.
`stats_screen_test` (16 testów): jeden rząd „Z kim · Co · Łącznie” przy 360 dp; rok w `YearDock` poza przewijaną listą, dół paska = dół
ekranu, także przy 200 %; „Łącznie” z rolą *wybrane* i powrót do roku; „Grupa” → arkusz → kafelek „Tylko grupa: …” z ✕, ✕ zdejmuje filtr,
„Wszystkie osoby” w arkuszu też, w „Co” bez przycisku; **przeciąganie** — rok od razu, co 48 dp, staje na końcach; **R-a** — w połowie ruchu
wiersz między swoimi miejscami, liczba między 2 a 8, słupek między 2/8 a 8/11, nowy wiersz spod końca (bliźniak wyprzedza Żartomira),
zmiana roku w trakcie rusza z miejsca bez skoku, na końcu dokładne miejsca; przy wyłączonych animacjach od razu; **czytnik w kolejności
rankingu po przejeździe**; dotyk i kontrast w jasnym i ciemnym także z wybraną grupą i „Łącznie”. **Prawdziwa kopia ponownie**
(zmienione porównywanie kolejności): 7284 wiersze, **0 niezgodnych**, 20 list z remisem po polsku, odcisk `a27902c2d1f15ef1` bez zmian, plik
kopii ta sama suma przed i po. Emulator (wymyślona kopia z rodzinami): zrzuty `shots/r2/d01`–`d06` (411 dp), `e01`–`e02` (360 dp, ciemny,
200 %: kafelki dalej w jednym rzędzie, pasek roku ok. 12 % wysokości).
**Przegląd `ui` rundy 2 (subagent):** jedna usterka — przy 200 % na 360 dp włączenie „Łącznie” dokładało ✓ i kafelek przeskakiwał do
drugiego rzędu spod palca. Naprawione pustym kółkiem w wyłączonym kafelku (stała szerokość); test: granice kafelka te same po włączeniu
i wyłączeniu przy 100 % i 200 %; emulator 360 dp: 100 % — jeden rząd, 200 % — „Łącznie” w drugim rzędzie, w obu stanach w tym samym
miejscu (`shots/r2/f01`–`f04`). Zgodne: elementy i kolejność, każdy stan, ruch i jego zatrzymanie, czytnik, cele 48 dp, kontrast nowych
par z tokenów (jasny / ciemny): „Grupa” 4,94 / 7,80 (wciśnięta 4,56 / 7,08), kafelek grupy 7,69 / 11,37, ✕ 3,07 / 5,75, krawędź 3,57 / 7,30.
Uwaga przeglądu sprawdzona na emulatorze (nawigacja gestami): **przeciągnięcie od samej lewej krawędzi zamyka ekran** (systemowe
„wstecz”), od roku działa — zapisane w [[statystyki]] ST-k.

**Runda 2 — autor (2026-12-19): „ok”** — przepływ, tempo i wygląd przyjęte. Emulator na stop: build **profile** (debug jest kilka razy wolniejszy), pełna wymyślona kopia
(1029 spotkań, 157 osób), 411 dp, jasny, **bez usługi ułatwień dostępu** (z nią każda zmiana roku dostaje ok. 100 ms na drzewo czytnika).

### Not checked live
- Ekran na telefonie autora (360 dp, prawdziwy TalkBack na głos, nieliniowa skala tekstu jego Androida) — do sprawdzenia po instalacji (ISSUE-022).
- Klawiatura fizyczna: fokus na wierszach rankingu, kafelkach i strzałkach roku.
- Płynność na telefonie: na emulatorze (build profile) ruch i przewijanie mieszczą się w 16 ms, ale **pierwsza klatka po zmianie roku
  trwa 70–140 ms** — do sprawdzenia na telefonie autora, zwłaszcza przeciąganie przez wiele lat (ISSUE-022).
- Pasek startu przy 200 % na telefonie 411 dp z liniową skalą tekstu (emulator ma nieliniową Androida 14+; logika sprawdzona testem).
