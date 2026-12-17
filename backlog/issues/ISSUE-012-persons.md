---
title: "ISSUE-012 — Osoby: lista, szczegóły, ksywki, urodziny"
type: issue
stage: 2
priority: MUST
created: 2026-12-17
updated: 2026-12-17
---

# ISSUE-012 — Osoby: lista, szczegóły, ksywki, urodziny

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („osoby, ksywki, pary, grupy, aktywności”) — tutaj **osoby i ksywki**; pary i grupy to ISSUE-013.
„Gotowe, gdy” z tabeli: **wszystko, co dziś da się zapisać o osobie** w starej aplikacji — imię, nazwisko, ksywki, urodziny (miesiąc
i dzień) — da się zobaczyć i zapisać w nowej. Do tego z [[ISSUE-009-quick-add]] (przegląd `ui`): **bliźniacy imienia i nazwiska bez
ksywki** mają dziś na kafelkach „Nowego spotkania” jednakową etykietę, a ekran osób ma prosić o ksywkę (reguła starej aplikacji).

Na drodze z [[PROJECT_BRIEF]] §3a stoi krok 4: widget urodzin ([[PROJECT_BRIEF]] §3b, ISSUE-021) **otwiera osobę** — to jest ten ekran.
Urodziny wpisane tutaj są jego danymi.

Zadanie dokłada:
- **listę osób** z szukaniem i wejściem z istniejących ekranów;
- **szczegóły osoby**: imię, nazwisko, ksywki, urodziny, wspólne spotkania (liczba i przejście do nich);
- **dodawanie osoby** bez spotkania (stara: „+” na liście osób), **poprawianie imienia i nazwiska**, **ksywki** (dopisywanie, usuwanie),
  **urodziny** (ustawienie, zmiana, usunięcie daty);
- prośbę o ksywkę przy bliźniakach.

**Dotyka danych:** usunięcie ksywki (i osoby, jeśli O1 tak rozstrzygnie) jest na liście bramki „Dotyka danych” ([[DEFINITION_OF_DONE]]),
więc obowiązuje przejście na prawdziwej kopii. **Schemat v1 bez zmian:** osoba, ksywki z kolejnością i urodziny bez roku mają już miejsce
([[data-model]] → `persons`, `nicknames`).

**Do ISSUE-023 osoby dalej wpisuje się i poprawia w starej aplikacji.** Każda zmiana osoby zrobiona tutaj zatrzymuje następne wczytanie
kopii (D4 = a z [[ISSUE-010-meeting-list]]; odcisk obejmuje wszystkie tabele, więc także `persons` i `nicknames`). Ekran powstaje teraz,
a na telefon trafia w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia z tabeli; układ, wejścia, teksty i zabezpieczenia ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1
> (D1 = b, D2 = E-b i #P4 → osoba, D3 = K2, D4 = G1, D5 = „wszystko”, D6 = tak). Zamknięte 2026-12-17: każdy warunek ma dowód w
> *Verification*; stop #2 — „ok”.

- [x] **Lista osób:** wszystkie osoby z dziennika, w polskim porządku alfabetycznym (Ł po L, Ś po S). Szukanie po imieniu, nazwisku,
      „imię nazwisko” i ksywce: fragment, bez wielkości liter i polskich znaków — te same reguły co [[nowe-spotkanie]] → *Search rules*.
      Wejście z istniejących ekranów według specyfikacji `ui` (O2). Liczba dotknięć od startu do szczegółów osoby policzona na emulatorze.
- [x] **Szczegóły osoby:** imię, nazwisko, ksywki w kolejności, urodziny po polsku („14 marca”; brak daty czytelnie opisany), liczba
      wspólnych spotkań i przejście do nich ([[lista-spotkan]] z filtrem tej osoby — filtr już jest). Osoba bez spotkań, bez ksywek i bez
      urodzin ma czytelne stany.
- [x] **Dodanie osoby:** imię wymagane, oba pola obcięte ze spacji na brzegach, puste nazwisko = brak nazwiska. Osoba o imieniu i nazwisku
      innej (bez wielkości liter i polskich znaków) wymaga ksywki — ta sama reguła i ten sam kod co „Nowe spotkanie” ([[data-model]] →
      *Rules*). Jedna transakcja; poza nową osobą i jej ksywką nic się nie zmienia.
- [x] **Poprawka imienia i nazwiska:** te same reguły obcinania, imię niepuste. Bez zmiany nic się nie zapisuje. `created_at`, `legacy_id`,
      ksywki, urodziny i łącza osoby zostają nietknięte. Zmiana na imię i nazwisko innej osoby, gdy ta osoba nie ma ksywki → prośba
      o ksywkę (stara ostrzegała, nie blokowała; czy blokuje — `ui`).
- [x] **Ksywki:** dopisanie na koniec listy, tekst obcięty, pusty pominięty, powtórzony w tej samej osobie pominięty. Usunięcie zabiera
      jedną ksywkę, a pozostałe zachowują kolejność (`position` 0, 1, 2… bez dziur). Zabezpieczenie usunięcia według specyfikacji `ui`;
      po „Cofnij” (jeśli jest) **odcisk danych jest ten sam co przed usunięciem**. Pierwsza ksywka jest tą, którą pokazują etykiety
      (`shortName`, `personHint`) — skutek zmiany kolejności sprawdzony testem. Przy K2 (O4): poprawka zmienia tekst jednej ksywki,
      a miejsce zostaje; „Ustaw jako pierwszą” przesuwa ją na początek, pozostałe zachowują kolejność między sobą.
- [x] **Urodziny:** miesiąc i dzień, bez roku; 29 lutego dozwolone, 31 kwietnia nie. Zapis oba albo żaden ([[data-model]] → `persons`).
      Datę da się usunąć (okno i „Cofnij” — [[osoba]] R-f; po „Cofnij” ten sam odcisk). Bez zmiany nic się nie zapisuje.
- [x] **Bliźniacy bez ksywki:** osoba, która ma bliźniaka imienia i nazwiska, a obie nie mają ksywki, jest na liście albo w szczegółach
      wyróżniona i prowadzi do dopisania ksywki (sposób — `ui`). Po dopisaniu kafelki „Nowego spotkania” się różnią (test na `shortName`).
- [x] **Usuwanie osoby** — według rozstrzygnięcia O1 (*Technical Notes*). Jeśli wchodzi: jedna transakcja, zabezpieczenie według `ui`,
      po „Cofnij” odcisk ten sam co przed usunięciem.
- [x] **Ponowny import:** po dodaniu osoby, poprawce imienia lub nazwiska, dopisaniu i usunięciu ksywki oraz zmianie urodzin następne
      wczytanie kopii odmawia i niczego nie zmienia — test dla każdej zmiany. Usunięcie cofnięte „Cofnij” zmianą nie jest.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii: usunięcie ksywki i cofnięcie, usunięcie daty urodzin i cofnięcie (oraz
      osoby, jeśli wchodzi). Liczby kontrolne i odcisk zgodne z oczekiwanymi; skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta
      osoby, pola i przyciski po polsku · tekst 200 % bez ucinania · lista ok. 160 osób przewija się płynnie na emulatorze · pasek
      „Cofnij” (jeśli jest) nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Pary, rozłączenie pary, grupy** — zapis i zmiana → ISSUE-013. Czy szczegóły osoby **pokazują** parę i grupy tylko do odczytu, ustala
  `ui` (O5).
- **Tematy do rozmowy** i ich archiwum na ekranie osoby → ISSUE-015.
- **Zdjęcie osoby** → ISSUE-017 · **awatar** → ISSUE-033 · **wspólna historia** osoby, pary, grupy → ISSUE-019.
- **Widget urodzin** i lista nadchodzących urodzin → ISSUE-021 (tu tylko dane i ekran, który widget otworzy).
- **Siła znajomości** (stara: `RelationshipStrengthWidget` na szczegółach) — nie ma jej w briefie; najbliżej jest *Parked* „własny rytm
  znajomości”.
- **Powiązanie z kontem i wysyłanie spotkań** (stara: sekcja udostępniania) — brief → *Won't*.
- **Scalanie dwóch osób** w jedną · **rok urodzenia** (stara go nie zna, [[data-model]]) · **powiadomienia** o urodzinach.
- **Lista osób pogrupowana po grupach** (stara: sekcje grup i „bez grupy”) — grupy to ISSUE-013.
- **Zmiana schematu bazy** · **ekran na telefonie autora** → ISSUE-022.
- **Odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-17 — `persons_list_screen.dart`,
  `persons_list_provider.dart`, `person_list_tile.dart`, `person_detail_screen.dart`, `person_detail_provider.dart`,
  `nicknames_section.dart`, `person_repository.dart`, `person.dart`, `person_search_helper.dart`, `person_sort.dart`,
  `person_autocomplete.dart` → `AddPersonDialog`). Własnymi słowami; **(→)** znaczy, że nowa aplikacja robi inaczej, z podanym powodem:
  - **Lista osób:** osobna zakładka; wiersz to kółko z inicjałami (imię + nazwisko), etykieta i strzałka. Kolejność alfabetyczna po pełnym
    imieniu i nazwisku. Bez szukania osoby są pogrupowane po grupach (rozwijane sekcje) i „bez grupy”; z szukaniem — płaska lista.
    **(→)** Bez sekcji grup (ISSUE-013); wejście ustala `ui`, bo nowa aplikacja nie ma zakładek.
  - **Etykieta na liście:** „Imię Nazwisko”, a gdy jest bliźniak imienia i nazwiska i osoba ma ksywkę — „Imię Nazwisko · pierwsza ksywka”.
  - **Szukanie:** imię, nazwisko, „imię nazwisko” albo którakolwiek ksywka zawiera wpisany fragment, bez wielkości liter. **(→)** Także
    bez polskich znaków, jak w nowej aplikacji wszędzie.
  - **Dodanie osoby:** okno z imieniem i nazwiskiem; imię wymagane, obcinane. Gdy imię i nazwisko (bez wielkości liter, obcięte) ma już inna
    osoba, okno pokazuje pole ksywki i nie zapisuje bez niej. **(→)** Nowa porównuje też bez polskich znaków — już tak działa „Nowe
    spotkanie” (`personNamed` w `lib/meetings/search.dart`, `meeting_writer.dart`).
  - **Szczegóły (kolejność):** siła znajomości · imię · nazwisko (gdy jest) · urodziny („Not set” albo „14 Mar”, ołówek, dotknięcie otwiera
    wybór) · „Meetings together” z liczbą i lupą do listy spotkań z tą osobą · tematy · archiwum tematów · para · ksywki · grupy
    (pola wyboru) · udostępnianie. W pasku: poprawka imienia i nazwiska, usunięcie.
  - **Poprawka imienia i nazwiska:** okno z dwoma polami; imię niepuste, puste nazwisko zapisuje się jako brak. Gdy bliźniak istnieje,
    a osoba nie ma ksywki, okno pokazuje ostrzeżenie „dodaj ksywkę”, ale zapisuje.
  - **Ksywki:** lista kafelków z „✕” i pole „dodaj ksywkę” pod spodem. Dopisanie na koniec, tekst obcięty, pusty i dokładnie powtórzony
    pominięty. „✕” usuwa od razu, bez pytania i bez cofania. Poprawiania i zmiany kolejności nie ma. **(→)** Usunięcie z zabezpieczeniem,
    bo ksywka bywa jedynym, co odróżnia bliźniaków; jakim — `ui`. Poprawianie i kolejność — O4.
  - **Urodziny:** okno z dwiema listami: miesiąc i dzień; liczba dni zależy od miesiąca, luty ma 29; zmiana miesiąca przycina dzień.
    „Zapisz” działa dopiero przy obu wybranych; „Wyczyść” usuwa datę. Zapis jako `MM-DD`, roku nigdy („RODO” w komentarzu kodu).
  - **Usunięcie osoby:** okno; przy osobie ze spotkaniami mówi, w ilu jest, i że spotkania zostaną. Usuwa osobę ze wszystkich spotkań
    i grup, potem osobę. Bez cofania. **(→)** Patrz O1.
  - **Zapis osoby nie rusza spotkań** — stara nie zmieniała `updatedAt` spotkań przy zmianie osoby. Nowa tak samo.
- **Ponowny import:** odcisk w `import.json` liczy wszystkie tabele z `sqlite_master` (`lib/data/data_state.dart`), więc każda zmiana
  osoby i ksywki zatrzyma import bez zmiany w importerze; brakuje tylko testów (jak w [[ISSUE-011-notes]]).
- **Etykiety osób już są:** `shortName` (kafelki, pierwsza wolna etykieta: imię → „Testyna W.” → „Testyna Wymyślińska” → „Testyna ·
  ksywka”), `personHint` i `hasNameTwin` w `lib/meetings/search.dart`. Ekran osób z nich korzysta, zamiast pisać własne.
- **Kolejność ksywek:** `nicknames` ma klucz osoba + miejsce. Usunięcie ze środka przenumerowuje dalsze w tej samej transakcji, rosnąco,
  jak notatki ([[data-model]] → *Notatki dopisywane później*); wzór „Cofnij” — `lib/meetings/notes.dart` i `lib/meetings/deletion.dart`.
- **Klucze obce bez kaskady** ([[data-model]] → *Stack*): osoby, która ma spotkania, grupy, parę albo tematy, nie da się usunąć samym
  `DELETE` — baza odmówi. Usunięcie (O1) musi najpierw zdjąć łącza, a „Cofnij” je przywrócić.
- **Ile osób** — liczby z kopii w [[RECON]] (osoby, z datą urodzin, z ksywką). Lista ma rząd 160 wierszy.
- **Przykłady wyłącznie z wymyślonymi osobami** (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-), jak w [[nowe-spotkanie]].

### Rozstrzygnięte na stopie #1 (2026-12-17) — było `⚠️ OPEN`
- **O1 — usuwanie osoby.** Stara usuwała osobę razem z jej miejscem w spotkaniach i grupach, bez cofania. Opcje: (a) nie w tym zadaniu ·
  (b) tylko osoba bez spotkań, par, grup i tematów (np. pomyłka przy dodawaniu) · (c) jak stara, z oknem i „Cofnij”. Wpływ: (b) i (c)
  to bramka danych; (c) zmienia uczestników starych spotkań.
- **O2 — wejście do listy osób** z ekranu startowego (dziś tylko menu ⋮) i czy dotknięcie osoby na szczegółach spotkania (#P4 [[spotkanie]],
  dziś → lista spotkań z filtrem, P-d) prowadzi teraz do osoby — `ui`.
- **O3 — liczba bliźniaków bez ksywki w prawdziwym dzienniku.** Pokaże ją tylko skrypt na kopii, który wypisuje same liczby; za zgodą autora.
  Bez niej `ui` projektuje prośbę o ksywkę na każdą liczbę.
- **O4 — poprawianie i kolejność ksywek.** Stara miała tylko dopisanie i usunięcie. Pierwsza ksywka jest etykietą na kafelkach, więc
  kolejność ma skutek — `ui` i autor.
- **O5 — para i grupy na szczegółach** tylko do odczytu teraz, czy razem z ich zmianą w ISSUE-013 — `ui`.
- **O6 — przypomnienie S5 na starcie** ([[ekran-startowy]]) mówi „wpisuj i poprawiaj spotkania w starej aplikacji”. Czy ma objąć osoby —
  `ui`.

## Implementation plan
> `planning`, 2026-12-17 (auto-flow, po `ui`). Specyfikacje: [[lista-osob]] (#LO1–#LO10, LO-a–LO-e), [[osoba]] (#R1–#R14, R-a–R-g),
> zmiany w [[ekran-startowy]] (S1, S5) i [[spotkanie]] (#P4) — po decyzjach. Makieta (katalog sesji; przy zamknięciu do `_prototypy/osoby/`):
> `file:///C:/Programowanie/Friendsheet/_prototypy/osoby/makieta-osoby.html` (przeniesiona przy zamknięciu).
> **Schemat v1 bez zmian.** Zadanie **dotyka danych** (usuwanie ksywki, daty urodzin, przy O1 = b/c osoby; zmiana rekordów z importu) —
> obowiązuje bramka „Dotyka danych” (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Usuwanie osoby** (O1). *Przed czym się chronimy:* przed zniknięciem kogoś ze starych spotkań jednym ruchem — w starej usunięcie zdejmowało osobę ze wszystkich spotkań i grup, bez cofnięcia | **(a) nie teraz:** na ekranie osoby nie ma ⋮; osobę usuwasz w starej, import przeniesie · **(b) tylko pomyłka:** ⋮ → „Usuń osobę” działa dla osoby, której nie ma w żadnym spotkaniu, parze, grupie ani temacie; przy innej okno „Tej osoby nie da się usunąć” z liczbą spotkań · **(c) jak stara:** okno „zniknie z 34 spotkań, z pary i z 2 grup; spotkania zostają — bez niej”. W (b) i (c) potem pasek „Cofnij” 4 s, a po nim odtworzenie z kopii | **(b).** Daje to, czego naprawdę brakuje — usunięcie kogoś dodanego przez pomyłkę — i nie rusza historii. (c) zmienia uczestników spotkań sprzed lat, a do ISSUE-023 i tak poprawiasz w starej. (c) można dołożyć później bez zmiany ekranu |
| D2 | **Jak wejść do osób** (O2) | **E-b:** w górnym pasku startu, obok ⋮, przycisk „Osoby” — jedno dotknięcie · **E-a:** „Osoby” w menu ⋮, obok „Stanu danych” — dwa dotknięcia, start bez zmian. **I osobno:** dotknięcie osoby na szczegółach spotkania otwiera **ekran osoby** (stamtąd jej spotkania jednym dotknięciem) albo, jak dziś, od razu listę jej spotkań | **E-b i ekran osoby.** Osoby to codzienny dziennik, nie sprawa techniczna; a ekran osoby przy spotkaniu to droga, którą P-d zostawiło na to zadanie |
| D3 | **Ksywki** (O4) | **K2:** ksywki jako wiersze; dotknięcie otwiera arkusz, w którym poprawiasz literówkę, ustawiasz ksywkę jako pierwszą albo ją usuwasz · **K1:** jak stara — kafelki z ✕, tylko dopisanie i usunięcie; literówka = usuń i dopisz (ląduje na końcu) | **K2.** Pierwsza ksywka jest etykietą na kafelkach „Nowego spotkania” („Testyna · Zmyślka”), więc to, która jest pierwsza, ma skutek |
| D4 | **Para i grupy na ekranie osoby** (O5) | **G1:** widać je teraz, tylko do odczytu; para prowadzi do drugiej osoby · **G2:** nic do ISSUE-013 | **G1.** „Wszystko, co dziś da się zapisać o osobie” — widać od razu, a zmiana przyjdzie w ISSUE-013 |
| D5 | **Zdanie o przejściu** na starcie (O6), powtórzone na ekranie osoby | **„wszystko”:** „Do przejścia wpisuj i poprawiaj wszystko w starej aplikacji. Zmiana zrobiona tutaj zatrzyma następne wczytanie kopii.” · **wyliczenie:** „…spotkania, notatki i osoby…” | **„wszystko”.** Dziś zdanie mówi o samych spotkaniach, choć od ISSUE-011 dotyczy też notatek; wyliczenie rosłoby z każdym ekranem |
| D6 | **Liczba bliźniaków bez ksywki w prawdziwym dzienniku** (O3) — skrypt bramki i tak przejdzie przez kopię na tym komputerze | **tak:** ten sam skrypt wypisze też, ile imion i nazwisk powtarza się bez ksywki (sama liczba, bez nazw) · **nie:** nie liczy | **tak** — panel na liście działa przy każdej liczbie, ale liczba powie, czy panel w ogóle się pokaże. Same liczby, jak przy każdej bramce |

**Stop #1 — 2026-12-17, autor: „Róbmy jak rekomendujesz”** → D1 = (b) (usuwanie tylko osoby, której nigdzie nie ma), D2 = E-b
(„Osoby” w pasku startu) i #P4 → ekran osoby, D3 = K2 (poprawianie i „Ustaw jako pierwszą”), D4 = G1 (para i grupy tylko do odczytu),
D5 = „wszystko”, D6 = tak (skrypt bramki liczy bliźniaków bez ksywki — same liczby).

Bez decyzji, do wiadomości:
- **Do ISSUE-023 osoby i ich urodziny dalej poprawiasz w starej aplikacji** (*Non-code — author*: daty urodzin uzupełniasz tam, import je
  przeniesie). Każda zmiana osoby tutaj zatrzyma następne wczytanie kopii — dlatego zdanie z D5 stoi też na ekranie osoby (R-b).
- **Usunięcie ksywki i daty urodzin** — okno, potem „Cofnij” 4 s, jak notatki i spotkania (R-f; ten sam wzór, który wybrałeś dwa razy).
- **Arkusze ksywki, urodzin i poprawki zamykają się bez pytania** (R-d) — w środku jest kilka liter.
- **Poprawka imienia na imię i nazwisko kogoś bez ksywki wymaga ksywki** (R-c) — stara tylko ostrzegała, ale nowa osoba już dziś jej wymaga.

### What you will see after this task
Przy rekomendacjach: na starcie obok ⋮ stoi „Osoby”. Dotykasz — „157 osób w dzienniku”, pole szukania i wszyscy alfabetycznie, z literami
i suwakiem; jeśli dwie osoby o tym samym imieniu i nazwisku nie mają ksywki, nad szukaniem stoi panel z „Pokaż”. Wpisujesz „zmy” — wyniki
po imieniu, nazwisku i ksywce, a na końcu „Dodaj „zmy” jako nową osobę”. Wiersz otwiera osobę: duże kółko z inicjałem, imię i nazwisko,
„12 spotkań · od 2011 / ostatnio … · miesiąc temu” (dotknięcie → jej spotkania), „Urodziny · 14 marca · za 87 dni” (dotknięcie → arkusz
z miesiącami i dniami do wybrania), ksywki z „Dopisz ksywkę”, para i grupy. Na szczegółach spotkania dotknięcie osoby otwiera ten ekran.
**Do ISSUE-023 prawdziwe osoby dalej poprawiasz w starej aplikacji;** ten ekran trafi na Twój telefon w ISSUE-022.

### Technical choices (not for decision)
- **Odczyt** — nowy folder `lib/persons/`:
  - `person_list.dart` → `readPersonList(db, today)`: osoba (`id`, imię, nazwisko, ksywki po kolei), liczba spotkań, ostatni dzień do dziś;
    jedno przejście po `persons`, `nicknames` i `meeting_persons` + `meetings` (indeks `meeting_persons(person_id)` jest). Kolejność, litery,
    szukanie i panel bliźniaków to **czyste funkcje** na tych danych (bez nowego zapytania przy każdej literze).
  - `person_details.dart` → `readPerson(db, id, today)`: to samo dla jednej osoby + urodziny, pierwszy rok spotkań, para (druga osoba), grupy
    z liczbą członków, bliźniacy bez ksywki.
  - **Polski porządek** — funkcja klucza w `lib/app/polish.dart` (albo obok `foldPolish`): litery z ogonkiem po swojej literze bazowej
    (a < ą < b … l < ł < m … s < ś < t … z < ź < ż), bez wielkości liter. Stara mapowała „ł” → „lz” (`person_sort.dart`); tu porządek alfabetu,
    z testem „Łucja po Lucynie, przed M”.
  - **Szukanie** — reguły z `lib/meetings/search.dart` (*Search rules* 1–3) przez wspólną funkcję dopasowania osoby, nie kopię.
  - **Bliźniacy** — `personNamed`/`_nameKey` z `search.dart`: osoba bez ksywki, której klucz imienia i nazwiska ma ktoś inny bez ksywki.
  - **„za N dni”** — czysta funkcja: następne urodziny od dziś; 29 lutego w roku nieprzestępnym → 1 marca (jak stara; [[osoba]] *States*).
    „miesiąc temu” — istniejąca funkcja odległości z `polish.dart` ([[spotkanie]] #P3).
- **Zapis** — `lib/persons/person_writer.dart`; każda operacja to **jedna transakcja**, z `now` i `afterStep` do testów, jak `notes.dart`:
  - `addPerson(db, first, last, nickname?)` — **ta sama ścieżka co nowa osoba z „Nowego spotkania”**: reguła bliźniaka (wymaga ksywki)
    wydzielona z `meeting_writer.dart` do jednej funkcji używanej w obu miejscach; `created_at` = teraz; bez `legacy_id`.
  - `renamePerson(db, id, first, last, nickname?)` — obcięcie, puste nazwisko = `null`; bez zmiany nic się nie zapisuje; **nowy** bliźniak
    (klucz po zmianie ≠ klucz przed i ktoś go ma bez ksywki, a ta osoba nie ma ksywki) wymaga ksywki, zapisywanej w tej samej transakcji.
    Nie rusza `created_at`, `legacy_id`, urodzin, łączy ani `updated_at` spotkań (stara też nie).
  - Ksywki: `addNickname` (na koniec; pusta i powtórzona w tej osobie — bez wielkości liter i ogonków — odrzucone) · `updateNickname`
    (tekst, miejsce zostaje; bez zmiany nic) · `moveNicknameFirst` · `deleteNickname → NicknameSnapshot` / `restoreNickname`. Klucz
    `nicknames` to **osoba + miejsce** (nie ma `id`), więc przenumerowanie idzie wiersz po wierszu jak w `notes.dart` (usunięcie: rosnąco;
    „Cofnij”: malejąco), a „na pierwszą” przez miejsce tymczasowe (np. −1), żeby klucz nie zderzył się po drodze.
  - Urodziny: `setBirthday(db, id, month, day)` (walidacja kalendarza z rokiem przestępnym, luty 29; bez zmiany nic) ·
    `deleteBirthday → BirthdaySnapshot` / `restoreBirthday`.
  - **D1 = b:** `deletePerson` tylko dla osoby bez wierszy w `meeting_persons`, `group_members`, `pairs`, `topic_persons`, `person_media` —
    inaczej wyjątek bez zapisu; migawka: osoba z `id` + ksywki; `restorePerson` wstawia z tym samym `id` (`insertOrAbort`). **D1 = c:**
    dodatkowo zdjęcie z `meeting_persons` i `group_members` z przenumerowaniem pozostałych, wiersz `pairs`, `topic_persons` (temat, który
    zostałby bez osoby — z nim) — wszystko w migawce i z powrotem przy „Cofnij”; ten wariant dokłada ok. połowę kodu zapisu i testów.
  - **Odcisk po każdym „Cofnij” = odcisk przed usunięciem** (wzór `deletion.dart` i `notes.dart`, ADR-022 Grobinga).
- **Ekrany** — `lib/app/persons_screen.dart` ([[lista-osob]]) i `lib/app/person_screen.dart` ([[osoba]]) z arkuszami (`person_sheets.dart`:
  ksywka, urodziny, poprawka; arkusz „Nowa osoba” — ten sam widżet co [[nowe-spotkanie]] #15, z „Otwórz ją” zamiast „Wybierz ją”).
  Kafelki miesiąca i dnia — istniejący `choice_tile.dart`. Pasek „Cofnij” — `undo_bar.dart` w ogólnej postaci z ISSUE-011.
- **Nawigacja** — `start_screen.dart`: „Osoby” w pasku (D2 = E-b) albo w menu (E-a); zdanie S5 według D5 (jedna stała, użyta też w #R2a,
  widoczna przy tym samym warunku co S5). `meeting_screen.dart` #P4: przy D2 → `push` ekranu osoby zamiast `pop(ShowPersonMeetings)`.
  **„Spotkania razem”** → osobny ekran z tym samym `MeetingList` (pusty nagłówek, filtr osoby od startu — nowy parametr) — wstecz wraca do
  osoby. Po powrocie z osoby lista osób i start czytają dane od nowa.
- **Strażnik importu** — kod bez zmian: odcisk w `import.json` liczy wszystkie tabele; dochodzą testy.
- **Wymyślona kopia `--showcase`** (`tool/write_fake_copy.dart`) dostaje parę bliźniaków bez ksywki, urodziny i parę z grupą — dla zrzutów
  i emulatora. Nazwy tylko z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład-.
- **Bez nowych bibliotek, uprawnień i zmiany schematu.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą): (1) test `person_writer`: osoba z pięcioma ksywkami — usunięcie drugiej i „Cofnij”, „na pierwszą”
   czwartej → miejsca 0–4 bez błędu klucza, po „Cofnij” ten sam odcisk; (2) `MeetingList` na osobnym ekranie z filtrem od startu — działa
   szukanie, wiersz otwiera spotkanie, wstecz wraca; (3) emulator: arkusz urodzin na ekranie 360 dp przy tekście 100 % i 200 % — „Zapisz
   urodziny” widoczny bez zasłaniania dni. Któreś nie działa → stop, zanim reszta.
1. **`dev`:** `lib/persons/` — odczyt, porządek, szukanie, bliźniacy, „za N dni”; wspólna reguła bliźniaka z `meeting_writer.dart`.
2. **`dev`:** `person_writer.dart` — osoba, ksywki, urodziny, usuwanie osoby według D1.
3. **`dev`:** ekrany: lista osób, osoba, arkusze; start (D2, D5), #P4 (D2); `--showcase`.
4. **`dev`:** `tool/person_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
5. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 lista osób | testy porządku (Ł po L, Ś po S, „#” na końcu), szukania (imię, nazwisko, „imię nazwisko”, ksywka, bez ogonków, kilka słów), liczby „N osób” z odmianą · test widżetu: litery, wyniki bez liter, ostatni wiersz „Dodaj „…”” · emulator: dotknięcia start → osoba przez szukanie (cel E-b 3 · 1; stara 3 · 1) i płynność przy wymyślonej kopii `--full` (157 osób) |
| 2 szczegóły | testy `readPerson`: liczba, „od RRRR”, „ostatnio” bez zaplanowanych, urodziny po polsku, para, grupy · test widżetu: stany pustej osoby, przejście „Spotkania razem” → lista z filtrem |
| 3 dodanie osoby | testy `addPerson`: obcięcie, puste nazwisko = `null`, bliźniak bez ksywki odrzucony, z ksywką przyjęty, **każdy inny wiersz bazy bez zmian**, błąd w połowie → ten sam odcisk; ta sama reguła co „Nowe spotkanie” (testy ISSUE-009 zielone) |
| 4 poprawka imienia i nazwiska | testy `renamePerson`: zmienia tylko swój wiersz (i nową ksywkę), bez zmiany nic nie pisze, puste imię odrzucone, nowy bliźniak wymaga ksywki, stary bliźniak nie blokuje · test widżetu: „Zapisz zmiany” wyłączony bez zmiany |
| 5 ksywki | testy dopisania, poprawki, „na pierwszą”, usunięcia i „Cofnij” (pierwsza, środkowa, ostatnia; **ten sam odcisk**), powtórzenie odrzucone · test na `shortName`: po „na pierwszą” kafelek pokazuje nową pierwszą ksywkę |
| 6 urodziny | testy `setBirthday`: 29 lutego tak, 31 kwietnia i 30 lutego nie, oba albo żaden; usunięcie i „Cofnij” → ten sam odcisk · test „za N dni” (dziś, jutro, przełom roku, 29 lutego) · test widżetu: zmiana na krótszy miesiąc odznacza dzień ze zdaniem |
| 7 bliźniacy bez ksywki | testy funkcji bliźniaków (2 i 3 osoby, jedna z ksywką — nie jest bliźniakiem bez ksywki) · test widżetu: panel z liczbą, filtr, panel na osobie z „Dopisz ksywkę” · po dopisaniu kafelki „Nowego spotkania” się różnią |
| 8 usuwanie osoby | według D1: (b) odmowa przy każdym rodzaju łącza bez zapisu, usunięcie i „Cofnij” → ten sam odcisk; (a) brak ⋮ w teście widżetu |
| 9 ponowny import | testy: po dodaniu osoby, poprawce imienia, dopisaniu, poprawce, „na pierwszą” i usunięciu ksywki, ustawieniu i usunięciu urodzin (i osoby przy D1 = b) import odmawia i nic nie zmienia; po „Cofnij” usunięcia przechodzi |
| 10 bramka „Dotyka danych” | `tool/person_check.dart` na prawdziwej kopii — niżej |
| 11 wygląd i dostępność | `expectTouchAndContrast` na liście, osobie i trzech arkuszach w obu trybach · emulator: tekst 200 %, drzewo dostępności (wiersz osoby jako jeden przycisk, „Urodziny: 14 marca, za 87 dni”), pasek „Cofnij” przy TalkBacku |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): każda operacja zapisu i każde „Cofnij” to **jedna transakcja SQLite** — albo
  całość (np. ksywka i przenumerowanie pozostałych), albo nic. Każda dotyka tylko wierszy jednej osoby (przy D1 = c — także jej łączy).
  **Zabicie aplikacji w czasie paska „Cofnij”** gubi migawkę (jest w pamięci) — usunięcie zostaje; odzysk przez „Odtwórz z kopii” (30 dni,
  [[ISSUE-007-restore]]). **Tekst w arkuszu przed zapisem** nie przeżywa zabicia aplikacji — jak w „Nowym spotkaniu”.
- **Schemat:** bez zmian — bez migracji i migawki.
- **Prawdziwa kopia** (bramka): `tool/person_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/note_check.dart`) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym · **każda ksywka po kolei
  usunięta i przywrócona → za każdym razem ten sam odcisk**, a po usunięciu miejsca bez dziur i reszta tabel bez zmian · **każda data urodzin
  usunięta i przywrócona → ten sam odcisk** · „na pierwszą” i poprawka na próbce ksywek, poprawka imienia na próbce osób, dodanie osoby
  i ksywki — zmieniają tylko swoje wiersze · przy D1 = b: każda osoba bez łączy usunięta i przywrócona (ten sam odcisk), każda z łączami
  odrzucona bez zmian · strażnik: po każdym rodzaju zmiany import tej samej kopii odmawia, a baza zostaje bez zmian; po „Cofnij” przechodzi
  · przy D6 = tak: liczba imion i nazwisk, które powtarzają się bez ksywki, i liczba takich osób. **Wypisuje tylko liczby, odciski
  i „OK / NIEZGODNE”** (`personal-data.md`) — wynik trafia do *Verification*. Bez emulatora z prawdziwymi danymi.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` ·
krok 0 · start → „Osoby” → szukanie → osoba, z licznikiem dotknięć · bliźniacy: panel, „Pokaż”, ksywka dopisana, panel znika, kafelki
„Nowego spotkania” się różnią · urodziny: ustawienie, zmiana na krótszy miesiąc, usunięcie z „Cofnij” · ksywki: dopisanie, poprawka, „na
pierwszą”, usunięcie z „Cofnij” · nowa osoba z listy (z bliźniakiem i bez) · poprawka imienia · #P4 → osoba → „Spotkania razem” → wstecz ·
import po zmianie osoby: odmowa, liczby bez zmian · zrzuty: lista, szukanie, osoba, bliźniak, trzy arkusze, pasek „Cofnij” — w jasnym
i ciemnym · tekst 200 % · drzewo dostępności · `aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych · przegląd `ui` jako subagent ·
**`tool/person_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze znajdź wymyśloną Testynę ze startu, dopisz jej ksywkę z panelu i ustaw urodziny.
2. **Tempo:** czy od startu do osoby i od osoby do jej spotkań nic nie każe Ci szukać?
3. **Wygląd:** zrzuty listy, osoby i arkusza urodzin w jasnym i ciemnym — czy to dalej D?

### Closing (docs)
- **Kod:** `lib/persons/` (odczyt, zapis), `lib/app/` (`persons_screen.dart`, `person_screen.dart`, `person_sheets.dart`, `start_screen.dart`,
  `meeting_screen.dart`, `meeting_list_view.dart`, `polish.dart`), wspólna reguła bliźniaka w `lib/meetings/`, `tool/person_check.dart`,
  `tool/write_fake_copy.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status) · `CURRENT_STATE.md` (*Until the switch*: zmiana osoby też zatrzymuje wczytanie kopii) ·
  [[lista-osob]], [[osoba]] (warianty po stopie #1, odrzucone jako zapis), [[ekran-startowy]] (S1, S5), [[spotkanie]] (#P4, P-d) ·
  [[data-model]] (*Rules that are not tables*: ścieżka zapisu osoby, ksywek i urodzin, przenumerowanie, „Cofnij”) · `DOC_MAP.md`, jeśli
  wymienia specyfikacje ekranów.
- **Poza gitem:** makieta → `_prototypy/osoby/`.
- **`friendsheet-agents`:** skill `pm` — w zdaniu o odmowie wczytania kopii dopisać osoby (wzór R3 z retro 1).

### What this plan does not give
Zmiany pary i grup (ISSUE-013) · tematów na ekranie osoby (ISSUE-015) · zdjęcia i awatara osoby (ISSUE-017, ISSUE-033) · wspólnej historii
(ISSUE-019) · widgetu i listy nadchodzących urodzin (ISSUE-021) · scalania dwóch osób · roku urodzenia · usuwania osoby ze spotkań przy D1 =
a albo b · odświeżenia zrzutów w README · ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-17. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` czyste, `dart format` na `lib/` i `tool/`. Bez nowych bibliotek,
> uprawnień i zmiany schematu. Testów nie ruszałem (`qa`).

### What was built
- **`lib/persons/`** (nowy, bez Fluttera — używa go też skrypt bramki):
  - `person_rules.dart` — polski porządek (`polishSortKey`: a < ą < b, l < ł < m, z < ź < ż; imię nie od litery → „#” na końcu),
    `letterOf`, `alphabetical`, `findPeople` (reguły szukania „Nowego spotkania”, wyniki alfabetycznie), `nicknameNeeded` (reguła
    bliźniaka — **jedna dla „Nowego spotkania” i listy osób**, `meeting_writer.dart` z niej korzysta), `twinsWithoutNickname`, urodziny:
    `isBirthday` (luty 29), `birthdayText` („14 marca”), `daysUntilBirthday` (29 lutego w roku nieprzestępnym → 1 marca), `untilText`.
  - `person_list.dart` — `readPersonList`: osoby z ksywkami i „ostatnio” (istniejące `readPeople`) + liczba spotkań jednym zapytaniem;
    bliźniacy bez ksywki policzeni raz.
  - `person_details.dart` — `readPerson` (imię, nazwisko, ksywki, urodziny, pierwszy dzień i „ostatnio”, para, grupy z liczbą członków,
    bliźniacy bez ksywki, liczba osób o tym samym imieniu) i `readPersonLinks` (spotkania, grupy, para, tematy, zdjęcia).
  - `person_writer.dart` — `addPerson`, `renamePerson`, `addNickname`, `updateNickname`, `moveNicknameFirst`, `deleteNickname` /
    `restoreNickname`, `setBirthday`, `deleteBirthday` / `restoreBirthday`, `deletePerson` / `restorePerson` (D1 = b: osoba z jakimkolwiek
    łączem → `PersonHasLinks`, nic nie zapisane). Każda operacja to jedna transakcja z `afterStep` do testów; przenumerowanie ksywek wiersz
    po wierszu (usunięcie rosnąco, „Cofnij” malejąco, „na pierwszą” przez miejsce −1).
- **`lib/app/persons_screen.dart`** — lista osób #LO1–#LO10: liczba, panel bliźniaków z „Pokaż” i filtrem „Bez ksywki · N”, pole szukania
  przypięte, litery, wiersz 64 dp (trzecia linia przy bliźniaku), suwak z literą (`FastScroller`, od 41 osób), „Dodaj „…” jako nową osobę”,
  pasek po usunięciu osoby.
- **`lib/app/person_screen.dart`** — ekran osoby #R1–#R8, #R13, #R14 (K2, G1); `person_sheets.dart` — arkusze ksywki, urodzin
  (kafelki w siatce: 6 kolumn, przy dużym tekście 4 i 3) i poprawki osoby; `person_meetings_screen.dart` — „Spotkania razem”: ta sama
  `MeetingList` z filtrem osoby od startu (`initialPersonId`).
- **`lib/app/new_person_sheet.dart`** — arkusz „Nowa osoba” wydzielony z `new_meeting_screen.dart` (tam bez zmian w działaniu); na liście
  osób z „Otwórz ją” i własnym zapisem (błąd zostaje w arkuszu z tym, co wpisane).
- **`lib/app/switch_reminder.dart`** — zdanie D5 („…wpisuj i poprawiaj wszystko…”) i widżet: start (S5) i ekran osoby (R2a).
- **Zmiany:** `start_screen.dart` („Osoby” w pasku, D2 = E-b; S5 ze wspólnego widżetu) · `meeting_screen.dart` (#P4 → ekran osoby, gdy
  podany; bez niego jak dotąd — testy ISSUE-010 zostają) · `meeting_list_view.dart` (`initialPersonId`; suwak publiczny z `labelAt`) ·
  `choice_tile.dart` (`compact` do siatki; inicjał rośnie z kółkiem) · `undo_bar.dart` (`showRestoreBar`) · `friendsheet_app.dart`
  (ekrany spotkania, osoby i listy budowane metodami, bo prowadzą do siebie nawzajem) · `search.dart` (`personNameKey` publiczne).
- **`tool/person_check.dart`** (nowy) — bramka na prawdziwej kopii (*When the task touches data*), z liczbą bliźniaków (D6).
- **`tool/write_fake_copy.dart --showcase`** — dwie osoby „Testowina Wymyślińska” bez ksywki (jedna na jednym spotkaniu), osoba bez
  powiązań, druga ksywka, urodziny trzem osobom (w tym 29 lutego).

### Falsifier (step 0)
1. **Ksywki i „Cofnij”** — test jednorazowy (w `test/`, skasowany po przebiegu, nie w repo): pięć ksywek, każda po kolei usunięta
   i przywrócona → miejsca 0–3 i **ten sam odcisk**; „na pierwszą” czwartej → kolejność 3, 0, 1, 2, 4 bez błędu klucza; przerwanie
   w połowie „na pierwszą” i usunięcia → ten sam odcisk; urodziny 29 lutego usunięte i przywrócone → ten sam odcisk; 31 kwietnia
   odrzucone; osoba bez powiązań usunięta i przywrócona → ten sam odcisk; polski porządek (Lucyna, Łucja, Marek, Zenon, Ź…, Ż…, „3D”).
   **Przeszło.**
2. **„Spotkania razem” na osobnym ekranie** (emulator): filtr od startu, wiersz otwiera spotkanie, „wstecz” wraca do osoby. **Przeszło.**
3. **Arkusz urodzin przy 360 dp i tekście 200 %** (`wm density 480`, `font_scale 2.0`): 3 kolumny, dni przewijają się w środku, „Zapisz
   urodziny” widoczny na dole. **Przeszło.**

`tool/person_check.dart` na **wymyślonej** pełnej kopii (157 osób, 57 ksywek, 47 z urodzinami): wszystkie warunki „OK”, 57 s. Na prawdziwej
kopii uruchamia `qa`.

### Deviations from the plan and the specification
1. **✎ przy wierszu ksywki** (#R6, K2) — jak przy panelu notatki (P-g): znak, że wiersz się dotyka. Do przeglądu `ui`.
2. **Pole nietknięte zostaje co do znaku** przy poprawce imienia i nazwiska (`renamePerson`, arkusz #R12) — jak nazwa spotkania
   ([[data-model]] → poprawka spotkania): bez tego obcięcie spacji z importu przepisałoby rekord, którego autor nie ruszał.
3. **Tytuł „Spotkania”** na ekranie „Spotkania razem” — specyfikacja nie mówi; bez tytułu pasek był pusty.
4. **Panel bliźniaków na liście znika, gdy filtr jest włączony** — filtr mówi to samo.
5. **Okno usuwania osoby** mówi tylko o tym, co jest: „… zniknie z dziennika razem z ksywkami i urodzinami” / „… zniknie z dziennika.”
6. **Panel na osobie przy dwóch i więcej bliźniakach**: „Są jeszcze N osoby „…”, też bez ksywki. … wszystkie wyglądają tak samo.” + „Pokaż
   wszystkie” (lista z filtrem) — specyfikacja podała tylko przycisk.
7. **Import po dodaniu osoby** odmawia komunikatem o wpisie spoza kopii („w aplikacji jest 1 wpis…”), a nie „są zmiany…” — tak działa
   importer od ISSUE-009; skrypt bramki sprawdza właściwy komunikat.
8. **Zdanie przy usuwaniu ostatniej ksywki** („Bez niej „…” będzie wyglądać tak samo jak druga osoba o tym imieniu.”) pokazuje się, gdy
   ktoś inny ma to samo imię i nazwisko — z ksywką czy bez.
9. **R2a widać zawsze** — jak S5 w kodzie dziś (znika razem z „Wczytaj kopię” w ISSUE-023).

### Checked on the emulator
`Medium_Phone_API_36.1` (411 dp), wymyślona kopia `--showcase` (wersja z tej sesji, przed zmianą imion bliźniaków na „Testowina”)
wczytana przez „Stan danych”: 25 z 25 liczb zgodnych.
- **Start:** „Osoby” w pasku obok ⋮; nowe zdanie S5. **Lista:** „11 osób w dzienniku”, panel bliźniaków, litery P, T, W, Z, porządek
  Testowa → Testowit → Testowy → Testyna; trzecia linia przy obu bliźniakach. „Pokaż” → filtr „Bez ksywki · 2”.
- **Bliźniak:** panel R3 z „Dopisz ksywkę” i „Pokaż drugą”; ksywka dopisana z panelu → panel znika, pasek „Zapisano ksywkę.”, na liście
  znika panel i filtr, wiersz bliźniaka: „ksywka: …”.
- **Szczegóły spotkania → osoba** (#P4): ekran osoby; „15 spotkań · od 2024 / ostatnio 2026-12-13 · 4 dni temu”, „14 marca · za 87 dni”,
  para ze strzałką, grupa „· 4 osoby” bez dotyku.
- **Urodziny:** 31 → kwiecień: dzień odznaczony, „Ten miesiąc nie ma 31. dnia — wybierz dzień.”, zapis wyłączony; 30 → „30 kwietnia, za
  134 dni”, „Zapisano urodziny.”; „Usuń datę” → okno → „Usunięto urodziny.” + „Cofnij” → data wraca.
- **Ksywki (K2):** szukanie „wymyslak” znajduje osobę po ksywce (dopisek „ksywka: …”); „Ustaw jako pierwszą” (brak przy pierwszej) →
  „Ksywka jest teraz pierwsza.”; usunięcie z oknem → „Cofnij” → ksywka na swoim miejscu.
- **„Spotkania razem”** → lista z filtrem („Tylko spotkania: …, 9 spotkań”) → „wstecz” → osoba.
- **Poprawka na imię bliźniaka:** zdanie „Taka osoba już jest: …”, pole ksywki, „Zapisz zmiany” wyłączony.
- **Usuwanie (D1 = b):** osoba bez powiązań → „Usunąć osobę?” → lista z „Usunięto osobę „…”.” + „Cofnij” → wraca; osoba z powiązaniami →
  „Tej osoby nie da się usunąć · Jest w 15 spotkaniach, w parze i w grupie…”.
- **Nowa osoba z listy:** bliźniak → zdanie, „Otwórz ją”, pole ksywki; po „Dodaj” ekran nowej osoby i „Dodano osobę.”.
- **Ponowne wczytanie kopii po zmianach:** „Nie wczytano — dane w aplikacji bez zmian · w aplikacji jest 1 wpis, którego nie ma w żadnej
  kopii”.
- **Tekst 200 % przy 360 dp:** lista, osoba, arkusz urodzin bez ucinania (podpowiedź pola szukania w dwóch liniach z wielokropkiem, jak
  na starcie). **Tryb ciemny:** lista, osoba, arkusz urodzin.
- `flutter test`: wszystkie zielone poza **trzema zamierzonymi** — `start_screen_test.dart` (stare zdanie S5) i dwa
  w `write_fake_copy_test.dart` (kopia `--showcase` ma 11 osób zamiast 8 i 25 nazw zamiast 18).

### Not checked by `dev`
TalkBack na głos · płynność listy osób w buildzie profile na kopii `--full` (157 osób; lista budowana w miarę przewijania) · klawiatura
fizyczna (fokus na wierszach i kafelkach siatki) · kafelki „Nowego spotkania” po dopisaniu ksywki bliźniakowi (reguła `shortName` bez
zmian — do testu) · czas pasków bez usługi dostępności · prawdziwa kopia.

### For qa
- **Testy:** `person_rules` (porządek, litery, szukanie, bliźniacy, urodziny i „za N dni” z przełomem roku i 29 lutego), `person_writer`
  (każda funkcja, przerwanie w połowie, odcisk po każdym „Cofnij”, pole nietknięte co do znaku, nowy i stary bliźniak, `PersonHasLinks`
  przy każdym rodzaju łącza), `readPerson` / `readPersonList`, widżety listy, osoby i trzech arkuszy, #P4 → osoba, strażnik importu po
  każdym rodzaju zmiany, test `tool/person_check.dart` na wymyślonej kopii; poprawić trzy zamierzone testy (wyżej).
- **Bramka:** `dart run tool/person_check.dart <kopia>` na prawdziwej kopii — same liczby (z D6: bliźniacy bez ksywki).
- **Przegląd `ui`:** odstępstwa 1–9.
- **Emulator** zostawiony włączony, z wymyśloną kopią i zmianami zrobionymi w tej aplikacji (wczytanie kopii odmawia). Do czystego stanu:
  odinstalować aplikację i wczytać nową kopię `--showcase` (w niej bliźniacy nazywają się już „Testowina Wymyślińska”).

## Verification
> `qa`, 2026-12-17. Flutter 3.41.1. `flutter test --timeout 120s`: **732 zielone**, 0 pominiętych · `flutter analyze` czyste ·
> `dart format` bez zmian. Testy wyłącznie na wymyślonych osobach (`test/support/person_fixtures.dart` na `smallJournal`).

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 lista osób | `person_rules_test`: polski porządek (Abel < ąbel < … Lucyna < Łucja < Marek … Zenon < Ź < Ż), „#” na końcu, litery, szukanie po imieniu, nazwisku, „imię nazwisko”, ksywce i bez ogonków, wyniki alfabetycznie, zapytanie bez słowa („-”) · `person_read_test`: wszyscy w porządku, liczba spotkań, „ostatnio” bez zaplanowanych · `persons_screen_test`: liczba „8 osób w dzienniku”, litery Ł < P < T, Ż na końcu, wiersze z dopiskami, szukanie „zmy” (5 osób alfabetycznie, bez liter, „Dodaj „…”” na końcu), brak wyników, „wstecz” czyści szukanie, suwak przy > 40 osobach i jego brak przy szukaniu · emulator: start → „Osoby” → szukanie → osoba **3 · 1** (stara 3 · 1) |
| 2 szczegóły osoby | `person_read_test` (ksywki w kolejności, urodziny, pierwszy rok z zaplanowanym, „ostatnio” bez zaplanowanego, para z obu stron, grupy z liczbą, powiązania) · `person_screen_test`: pełna osoba w kolejności sekcji, osoba pusta („Jeszcze bez spotkań.” bez akcji dotknięcia, „nie wpisane”, „Dodaj”, „Bez ksywki.”, bez pary i grup), przejście do spotkań i do pary · „Spotkania razem”: tylko jej spotkania z filtrem, „wstecz” czyści tekst, potem wraca |
| 3 dodanie osoby | `person_writer_test`: obcięcie, puste nazwisko = brak, `created_at` = teraz, bez `legacy_id`, tylko nowe wiersze, puste imię odrzucone, bliźniak (bez wielkości liter i ogonków) wymaga ksywki, przerwanie w połowie → ten sam odcisk · `persons_screen_test`: arkusz z aktywnym imieniem, zdanie o bliźniaku, „Otwórz ją” (nic nie zapisane), „Dodaj” wyłączone do ksywki, po zapisie ekran nowej osoby i „Dodano osobę.” · testy ISSUE-009 „Nowego spotkania” zielone (ta sama reguła `nicknameNeeded`) |
| 4 poprawka imienia i nazwiska | `person_writer_test`: bez zmiany nic, zmienia tylko imię i nazwisko (`legacy_id`, `created_at`, urodziny, ksywki, łącza bez zmian), **pole nietknięte zostaje co do znaku** (spacje z importu), puste imię odrzucone, nowy bliźniak bez ksywki odrzucony / z ksywką zapisany w tej samej transakcji, przerwanie → ten sam odcisk, stary bliźniak i osoba z ksywką nie blokują · `person_screen_test`: „Zapisz zmiany” wyłączony bez zmiany, zdanie o bliźniaku i pole ksywki |
| 5 ksywki | `person_writer_test`: dopisanie na koniec, puste / powtórzone (bez wielkości liter i ogonków) / brak osoby odrzucone, poprawka w miejscu, „na pierwszą” (kolejność reszty zachowana, pierwsza → nic), przerwanie „na pierwszą” i usunięcia w połowie → ten sam odcisk, usunięcie pierwszej, środkowej i ostatniej → bez dziur i **„Cofnij” → ten sam odcisk**, „Cofnij” po innym usunięciu → na koniec, po ponownym dopisaniu tej samej → odmowa bez zapisu; po „na pierwszą” `personHint` i etykieta biorą nową pierwszą · `person_screen_test`: dopisanie, „Ta ksywka już jest.”, poprawka, „Ustaw jako pierwszą” (brak przy pierwszej), usunięcie z oknem i „Cofnij” → ten sam odcisk, okno ostatniej ksywki bliźniaka |
| 6 urodziny | `person_rules_test`: 29 lutego tak; 30 lutego, 31 kwietnia, miesiąc 13, dzień 0 nie; „14 marca”; „za N dni” (dziś, jutro, przełom roku, 29 lutego w roku zwykłym → 1 marca, w przestępnym → 29) · `person_writer_test`: zapis tylko tego wiersza, bez zmiany nic, usunięcie i „Cofnij” → ten sam odcisk, data ustawiona w międzyczasie zostaje · `person_screen_test`: arkusz z wybraną datą, 31 → kwiecień (zdanie R-e, dzień odznaczony, zapis wyłączony), 30 kwietnia zapisany, luty 29 dni, brak „Usuń datę” bez daty, usunięcie z oknem i „Cofnij” |
| 7 bliźniacy bez ksywki | `person_rules_test` (grupy, osoba z ksywką nie jest bliźniakiem bez ksywki, **`shortName` różni bliźniaków po ksywce**) · `person_read_test` · `persons_screen_test`: panel z „Pokaż”, filtr „Bez ksywki · 2”, zdjęcie filtra ✕ i „wstecz”, kilka imion („2 imiona i nazwiska powtarzają się… (5 osób)”), bez bliźniaków bez panelu · `person_screen_test`: panel „Jest druga osoba…”, „Pokaż drugą”, „Pokaż wszystkie”, dopisanie ksywki z panelu → panel znika |
| 8 usuwanie osoby (D1 = b) | `person_writer_test`: odmowa przy **każdym** rodzaju łącza (spotkanie, grupa, para, temat, zdjęcie) bez zapisu, osoba bez łączy usunięta z ksywkami i **„Cofnij” → ten sam odcisk**, przerwanie → bez zmian, „Cofnij” na zajęte `id` → odmowa bez zapisu · `person_screen_test`: okno „Tej osoby nie da się usunąć · Jest w 3 spotkaniach, w parze i w grupie…”, okno „Usunąć osobę?” i wynik `PersonDeleted`, `whereWritten` po polsku · `persons_screen_test`: pasek „Usunięto osobę „…”.” z „Cofnij” → osoba wraca |
| 9 ponowny import | `person_writer_test` na zaimportowanej wymyślonej kopii: odmowa i nic się nie zmienia po dodaniu osoby (komunikat o wpisie spoza kopii), poprawce imienia, dopisaniu, poprawce, „na pierwszą” i usunięciu ksywki, ustawieniu i usunięciu urodzin, usunięciu osoby; po „Cofnij” każdego usunięcia import przechodzi · emulator: „Nie wczytano — dane w aplikacji bez zmian” |
| 10 bramka „Dotyka danych” | `tool/person_check.dart` na prawdziwej kopii — niżej |
| 11 wygląd i dostępność | `expectTouchAndContrast` (cele ≥ 48 dp, etykiety, kontrast tekstu, każdy przycisk z akcją dotknięcia) na liście (też z filtrem), osobie, bliźniaku i arkuszu urodzin — **jasny i ciemny** · tekst 200 % przy 360 dp: lista i szukanie, osoba, arkusz urodzin w 3 kolumnach z „Zapisz urodziny” na ekranie — bez przepełnień (po poprawce niżej) · emulator: zrzuty jasne, ciemne i 200 % · czytnik: wiersz osoby jako jeden przycisk, „Urodziny: 14 marca, za 88 dni” (drzewo semantyki w testach) |

### Data gate
`dart run tool/person_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, wynik **exit 0**; skrypt wypisuje same liczby:
- odcisk po imporcie **`a27902c2d1f15ef1`** — zgodny z odciskiem tej kopii; osoby **157**, z ksywką **43**, ksywki **57**, z urodzinami **47**
  (zgodne z [[RECON]]); kolejność ksywek bez dziur;
- **ksywki usunięte i przywrócone: 57 z 57** (3 ze środka listy) — każda zabiera jedną, reszta osoby bez dziur, nic poza ksywkami tej osoby
  się nie zmienia, „Cofnij” → ten sam odcisk;
- **urodziny usunięte i przywrócone: 47 z 47** — zmienia się tylko data tej osoby, „Cofnij” → ten sam odcisk;
- **osoby: 3 bez powiązań** (usunięte i przywrócone, ten sam odcisk), **154 z powiązaniami** (odmowa, nic się nie zmienia);
- import po usunięciu ksywki i urodzin odmawia i nic nie zmienia; po „Cofnij” przechodzi z odciskiem jak po imporcie;
- „Ustaw jako pierwszą” **11 z 11**, poprawka ksywki **20 z 20** (bez zmiany nic), poprawka imienia i nazwiska **20 z 20** (bez zmiany nic),
  dodanie osoby i ksywki — tylko nowe wiersze; import po każdej z tych zmian odmawia i nic nie zmienia;
- **plik kopii nietknięty**;
- **D6: bliźniacy bez ksywki w prawdziwym dzienniku: 0 imion i nazwisk, 0 osób** — panel #LO3 na danych z 2026-12-14 się nie pokaże.

Przerwanie w połowie: testy `afterStep` każdej operacji (odcisk sprzed). Schemat bez zmian — migracja i migawka nie dotyczą. Kopia
i odtworzenie nie zmienione — nie dotyczy.

### Privacy and release
- `aapt dump permissions` na wydaniu: **bez `INTERNET`**; `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`,
  `FOREGROUND_SERVICE` (WorkManager, jak dotąd). Rozmiar wydania **59,0 MB** (przy ISSUE-010: 58,4 MB).
- `adb logcat -d` po całym przejściu na emulatorze (13 569 linii): **0** trafień wymyślonych imion, nazwisk i ksywek.
- W zmianach tylko wymyślone osoby z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład- (kopia `--showcase`: „Testowina”, „Testowiec” zamiast
  „Testyna”, „Testek” użytych najpierw przez `dev` — test rdzeni kopii by ich nie przepuścił); fixtures testów dziedziczą dawne imiona
  `smallJournal` („Testyna”, „Łżyna”, „Żartomir”).

### Fixes during qa (role `dev`)
1. **`findPeople` przy zapytaniu bez słowa** („-”, sam łącznik): szukanie zwracało stałą pustą listę, a sortowanie jej rzucało — lista osób
   wywróciłaby się przy wpisaniu „-”. Teraz kopia listy przed sortowaniem (`lib/persons/person_rules.dart`); test w `person_rules_test`
   i `persons_screen_test`.
2. **Wiersz pierwszej ksywki przy 200 % i 360 dp** przepełniał się o 263 px — dopisek „pierwsza · na kafelkach” nie mógł się zawinąć.
   Teraz ksywka i dopisek w `Wrap` (dopisek schodzi pod ksywkę), `lib/app/person_screen.dart`; test w `person_screen_test` (200 %)
   i zrzut `30-200-osoba`.

### ui review (subagent, 2026-12-17)
Dwie rundy. **Pierwsza:** wszystkie 9 odstępstw `dev` przyjęte i dopisane do [[lista-osob]] i [[osoba]] (7. — komunikat importera — bez
wpisu); według zbudowanego ekranu przepisane S1 i S5 w [[ekran-startowy]] oraz #P4 w [[spotkanie]]; **7 usterek** wróciło do `dev`:
1. przyciski w panelach #LO3 i #R3 pod nakładką 6 % — **4,26** w jasnym (próg 4,5) → lico tła na panelu (`panelButton`);
2. zielone „Dodaj” w wierszu #R5 bez daty i #LO8 pod nakładką wiersza — **4,45** (z rozbłyskiem 4,02) → nakładka akcentu (`accentInk`);
3. arkusz „Nowa osoba” bez ✕ „Zamknij” → tytuł i ✕ w jednym rzędzie (także #15 „Nowego spotkania”);
4. „razem z ksywkami” przy jednej ksywce → „z ksywką”;
5. „Są jeszcze 5 osób” → „Jest jeszcze 5 osób”;
6. etykieta czytnika wiersza osoby z „·” → przecinki;
7. nazwa grupy 12 dp na lewo od imienia pary → kółko w kolumnie 40 dp.
**Druga (po poprawkach):** 0 usterek; akcent na licu tła / z nakładką akcentu **4,56 · 7,08**, pod kursorem 4,68 · 7,33, tekst pomocniczy
w #R5 5,19 · 7,70; tabele pomiaru wpisane w *Style rules applied* obu specyfikacji; ✕ dopisany w [[nowe-spotkanie]] #15. Testy każdej
poprawki w `persons_screen_test` i `person_screen_test`. **Propozycja `ui` na później (niezrobiona):** dwa wzorce do `style.md` — przycisk
tekstowy na powierzchni stoi na licu tła; wiersz z zielonym napisem ma nakładkę akcentu (po dwa przypadki każdy).

### Screenshots (made-up data, outside the repo)
`C:/Users/user/AppData/Local/Temp/claude/s/765900669303/scratchpad/z012/` — 01–17 stany jasne (start, lista, filtr, szukanie, osoba,
ksywki, bliźniak, osoba pusta, urodziny i zdanie o 31. dniu, ksywka, poprawka na bliźniaka, oba okna usuwania, „Cofnij”, nowa osoba,
„Spotkania razem”), 20–23 ciemne, 30–32 przy 360 dp i 200 %, 40–44 po poprawkach. Katalog sesji — nie trafia nigdzie.

### Not checked live
- TalkBack na głos (sprawdzone drzewo semantyki w testach i `uiautomator`, nie mowa).
- Płynność listy osób w buildzie profile na kopii `--full` (lista budowana w miarę przewijania; suwak przetestowany przy 48 osobach).
- Klawiatura fizyczna: fokus na wierszach, kafelkach siatki urodzin i przyciskach w panelach (kontrast nakładki fokusu policzony).
- Czas pasków „Cofnij” bez usługi dostępności (włączona dla `uiautomator`, pasek czeka).
- Stany bez zrzutu (przegląd `ui`): lista pusta i z błędem odczytu, urodziny „dziś”/„jutro”, osoba z 10 ksywkami, zapis w toku i błędy
  zapisu — w testach widżetów albo z kodu.
- Ekran na telefonie autora (360 dp, prawdziwy TalkBack) — do sprawdzenia po instalacji (ISSUE-022).

### Stop #2 — author
**2026-12-17, autor: „ok”** — przepływ, tempo i wygląd przyjęte na emulatorze (wymyślony dziennik).

### Package files (for `docs`)
- **friendsheet-code:** `lib/app/choice_tile.dart`, `lib/app/friendsheet_app.dart`, `lib/app/meeting_list_view.dart`,
  `lib/app/meeting_screen.dart`, `lib/app/new_meeting_screen.dart`, `lib/app/new_person_sheet.dart`, `lib/app/person_meetings_screen.dart`,
  `lib/app/person_screen.dart`, `lib/app/person_sheets.dart`, `lib/app/persons_screen.dart`, `lib/app/start_screen.dart`,
  `lib/app/switch_reminder.dart`, `lib/app/undo_bar.dart`, `lib/meetings/meeting_writer.dart`, `lib/meetings/search.dart`,
  `lib/persons/person_details.dart`, `lib/persons/person_list.dart`, `lib/persons/person_rules.dart`, `lib/persons/person_writer.dart`,
  `tool/person_check.dart`, `tool/write_fake_copy.dart`, `test/app/person_screen_test.dart`, `test/app/persons_screen_test.dart`,
  `test/app/start_screen_test.dart`, `test/persons/person_read_test.dart`, `test/persons/person_rules_test.dart`,
  `test/persons/person_writer_test.dart`, `test/support/person_fixtures.dart`, `test/tool/person_check_test.dart`,
  `test/tool/write_fake_copy_test.dart`.
- **friendsheet-vault:** `backlog/BACKLOG.md`, `backlog/issues/ISSUE-012-persons.md`, `05_DESIGN/lista-osob.md`, `05_DESIGN/osoba.md`,
  `05_DESIGN/ekran-startowy.md`, `05_DESIGN/spotkanie.md`, `05_DESIGN/nowe-spotkanie.md`; przy zamknięciu `docs`: `CURRENT_STATE.md`,
  `04_ARCHITECTURE/data-model.md`, `DOC_MAP.md` (jeśli wymienia specyfikacje ekranów).
- **friendsheet-agents:** przy zamknięciu `docs` — `.claude/skills/pm/SKILL.md` (zdanie o odmowie wczytania kopii także po zmianie osoby).
- **Poza gitem:** makieta → `_prototypy/osoby/`.
