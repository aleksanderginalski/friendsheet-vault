---
title: "ISSUE-013 — Pary i grupy, także rozłączenie pary"
type: issue
stage: 2
priority: MUST
created: 2026-12-17
updated: 2026-12-17
---

# ISSUE-013 — Pary i grupy, także rozłączenie pary

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („osoby, ksywki, pary, grupy, aktywności”) — tutaj **pary i grupy**. „Gotowe, gdy” z tabeli: **reguły
ze starej aplikacji zachowane i przetestowane**. Dziś para i grupy są na ekranie osoby tylko do odczytu (D4 = G1 w [[ISSUE-012-persons]],
[[osoba]] #R7, #R8, R-g), a „Nowe spotkanie” wybiera istniejącą parę i grupę jednym dotknięciem ([[ISSUE-009-quick-add]]).

Na drodze z [[PROJECT_BRIEF]] §3a stoi krok 5: **przed świętami autor wybiera osobę, parę albo grupę** i widzi wspólny rok (ISSUE-019).
Pary i grupy założone i poprawione tutaj są danymi tego wyboru.

Zadanie dokłada:
- **łączenie dwóch osób w parę i rozłączenie pary**;
- **grupy:** zakładanie, poprawka nazwy, dodawanie i zabieranie osób, usunięcie grupy;
- miejsce, w którym grupę widać i zmienia się ją (ekran, wejście — `ui`, O2).

**Dotyka danych:** rozłączenie pary, zabranie osoby z grupy i usunięcie grupy są na liście bramki „Dotyka danych”
([[DEFINITION_OF_DONE]]) — obowiązuje przejście na prawdziwej kopii. **Schemat v1 bez zmian:** para i grupa z członkami w kolejności mają
już miejsce ([[data-model]] → `pairs`, `friend_groups`, `group_members`), a falsyfikator [[ADR-003-pair-as-one-record]] się nie spełnił
(*Technical Notes*).

**Do ISSUE-023 pary i grupy dalej zmienia się w starej aplikacji.** Każda zmiana zrobiona tutaj zatrzymuje następne wczytanie kopii (D4 = a
z [[ISSUE-010-meeting-list]]; odcisk obejmuje wszystkie tabele). Ekrany powstają teraz, a na telefon trafiają w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia z tabeli; układ, wejścia, teksty i zabezpieczenia ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1
> (D1 = a, D2 = GR-a, D3 = S-a, D4 jak rekomendacja, D5 = odmowa, D6 = płaska). Zamknięte 2026-12-17: każdy warunek ma dowód
> w *Verification*; stop #2 — „ok”.

- [x] **Łączenie pary:** z ekranu osoby. Do wyboru każda osoba poza nią samą i poza osobami, które już są w parze (reguła starej), z szukaniem
      według reguł listy osób ([[lista-osob]]). Zapis: jeden wiersz `pairs` (mniejsze `id` jako `person_a_id`), `linked_at` = teraz, jedna
      transakcja. Osoba w parze nie dostaje drugiej — odmowa bez zapisu, niezależnie od kolumny ([[data-model]] → *Rules that are not
      tables*). Spotkania i ich `updated_at` nietknięte.
- [x] **Rozłączenie pary:** zabezpieczenie według specyfikacji `ui` (stara: okno). Usuwa wiersz pary i nic poza nim — tematy według
      rozstrzygnięcia O1. Po „Cofnij” (jeśli jest) para wraca z tym samym `id` i `linked_at` — **odcisk danych ten sam co przed
      rozłączeniem**.
- [x] **Grupa — zakładanie i poprawka:** nazwa wymagana, obcięta ze spacji na brzegach, najwyżej 50 znaków (stara: pole z limitem 50);
      `created_at` = teraz, bez `legacy_id`, bez ikony (wybór ikony — *Out of Scope*). Poprawka nazwy: bez zmiany nic się nie zapisuje, pole
      nietknięte zostaje co do znaku; `created_at`, `legacy_id`, ikona i członkowie nietknięci. Powtórzona nazwa — według O5.
- [x] **Członkowie grupy:** dodanie osób spośród tych, których w grupie nie ma, z szukaniem; dochodzą na koniec listy. Zabranie osoby
      z grupy przenumerowuje pozostałe (`position` 0, 1, 2… bez dziur); zabezpieczenie według `ui`, po „Cofnij” ten sam odcisk. Skąd się
      dodaje i zabiera (ekran grupy, ekran osoby, oba) — O3.
- [x] **Usunięcie grupy:** osoby i spotkania zostają, członkostwa znikają razem z grupą, jedna transakcja. Zabezpieczenie według `ui`; po
      „Cofnij” grupa wraca z tym samym `id`, członkami i kolejnością — ten sam odcisk.
- [x] **Gdzie to widać:** para i grupy na ekranie osoby przestają być tylko do odczytu ([[osoba]] #R7, #R8); grupy mają swoje miejsce według
      `ui` (O2, O6). „Nowe spotkanie” pokazuje nową parę i grupę jako skrót, a rozłączonej pary i usuniętej grupy już nie — test.
- [x] **Ponowny import:** po połączeniu i rozłączeniu pary, założeniu, poprawce i usunięciu grupy, dodaniu i zabraniu osoby następne wczytanie
      kopii odmawia i niczego nie zmienia — test dla każdej zmiany. Usunięcie cofnięte „Cofnij” zmianą nie jest.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii: każda para rozłączona i przywrócona, każde członkostwo zabrane
      i przywrócone, każda grupa usunięta i przywrócona — za każdym razem ten sam odcisk; łączenie, zakładanie, poprawka i dodawanie zmieniają
      tylko swoje wiersze. Skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta osoby,
      grupy, pola i przyciski po polsku · tekst 200 % bez ucinania · pasek „Cofnij” (jeśli jest) nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Tematy przy łączeniu i rozłączeniu pary** (stara: scalanie przy łączeniu, podział przy rozłączeniu, lustrzane dopisywanie i archiwizacja
  u drugiej osoby) — według O1; rekomendacja: ISSUE-015, razem z ekranem tematów. [[ISSUE-003-data-model]] → *Technical Notes* już
  przeniosło tam scalanie tematów jako „osobną, widoczną decyzję”.
- **Wybór ikony grupy** — stara bierze ikony grup z zestawu ikon aktywności, a ikony to ISSUE-014. Do tego czasu każda grupa ma jedną ikonę
  grupy ([[nowe-spotkanie]] N12), a ikona z importu zostaje w bazie nietknięta.
- **Wspólna historia** pary i grupy, „co najmniej N z M” → ISSUE-019 · **statystyki po grupach** → ISSUE-016.
- **Ręczna kolejność grup i członków** (stara jej nie miała) · **historia dawnych par** (stara jej nie trzyma).
- **Usuwanie osoby z łączami** — D1 = b z [[ISSUE-012-persons]] zostaje: najpierw rozłączenie i wyjście z grup, potem usunięcie.
- **Tryb pokazywania** → ISSUE-020 · **zmiana schematu bazy** · **ekran na telefonie autora** → ISSUE-022.
- **Odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-17 — `person_repository.dart`,
  `catch_up_topic_repository.dart`, `friend_group_repository.dart`, `friend_group.dart`, `friend_groups_provider.dart`,
  `person_detail_screen.dart`, `couple_link_section.dart`, `couple_separation_dialog.dart`, `add_edit_group_dialog.dart`,
  `assign_persons_bottom_sheet.dart`, `group_section_widgets.dart`, `persons_list_screen.dart`). Własnymi słowami:
  - **Para na ekranie osoby:** wiersz „Połącz w parę”; po połączeniu imię i nazwisko drugiej osoby i przycisk „Rozłącz”.
  - **Łączenie:** okno z szukaniem wśród osób bez pary, poza tą osobą; potem pytanie „scalić tematy?” (tak · nie · wróć do wyboru). Zapis:
    obie osoby dostają `partnerId` drugiej i tę samą chwilę `partnerLinkedAt`, jednym zapisem wsadowym. Przy „tak” brakujące aktywne tematy
    są kopiowane w obie strony (bez powtórzeń po tekście, bez wielkości liter).
  - **Rozłączenie:** okno „Rozłączyć? Możesz połączyć ich znowu w każdej chwili.” Potem tematy: te z czasu bycia parą (utworzone od
    `partnerLinkedAt` i niebędące kopią sprzed połączenia) dostają wybór dla każdego — osoba A · wspólny · osoba B · usuń (domyślnie
    wspólny); kopie tematów sprzed połączenia znikają same. Na końcu `partnerId` i `partnerLinkedAt` usunięte u obu. **Bez cofania.**
  - **W czasie bycia parą** temat dopisany, usunięty albo zarchiwizowany u jednej osoby jest powtarzany u drugiej (po tekście). To reguła
    tematów — ISSUE-015.
  - **Grupy:** nazwa wymagana (obcięta, pole do 50 znaków), ikona opcjonalna z zestawu ikon aktywności (brak = ikona grupy), `createdAt`.
    Poprawka nazwy i ikony w tym samym oknie. Usunięcie z oknem „Usunąć „…”? Osoby nie zostaną usunięte.”, bez cofania. Kolejność grup —
    od najstarszej.
  - **Członkowie:** z listy osób — przy grupie „dodaj osobę”: arkusz z szukaniem i polami wyboru wśród osób spoza grupy, „Gotowe” dopisuje
    zaznaczone na koniec (bez powtórzeń); gdy wszyscy już są — „Wszyscy znajomi są już w tej grupie”. Z ekranu osoby — wszystkie grupy
    z polami wyboru: zaznaczenie dodaje, odznaczenie zabiera od razu, bez pytania i cofania. Powtórzona nazwa grupy dozwolona.
  - **Lista osób** bez szukania była pogrupowana: rozwijana sekcja na grupę (ikona, nazwa, liczba osób, „dodaj osobę”, przytrzymanie →
    popraw albo usuń grupę), na końcu „bez grupy”. Osoba w kilku grupach była w kilku sekcjach.
  - **Usunięcie osoby** zabierało ją ze spotkań i grup, ale nie z pary. W nowej (D1 = b) osoby w parze albo w grupie nie da się usunąć.
- **Falsyfikator [[ADR-003-pair-as-one-record]] sprawdzony 2026-12-17 — nie spełnił się.** Stara przy rozłączeniu kasuje `partnerId`
  i `partnerLinkedAt` po obu stronach, więc historii dawnych par nie trzyma; `partnerLinkedAt` jest potrzebne tylko **przed** rozłączeniem
  (do podziału tematów), a wtedy wiersz jeszcze jest. Grupa trzyma same osoby — „pary w grupie” stara nie zna. Jeden wiersz na parę
  wystarcza; ADR i schemat bez zmian.
- **Tematy pary w nowej bazie:** import dał każdemu tematowi jedną osobę i niczego nie scalił ([[ISSUE-003-data-model]] → *Technical
  Notes*), więc tematy pary z czasu starej aplikacji są **dwiema kopiami**, po jednej u każdej osoby. Nowy model pozwala na jeden temat dla
  kilku osób (`topic_persons`) — który kształt wybrać dla par, rozstrzyga ISSUE-015, bo tam powstaje ekran tematów. Tematów nowa aplikacja
  dziś nigdzie nie pokazuje.
- **Baza:** `pairs` ma `CHECK (person_a_id < person_b_id)` i `UNIQUE` na każdej kolumnie osobno; „osoba w najwyżej jednej parze” między
  kolumnami pilnuje ścieżka zapisu. `group_members` ma klucz grupa + osoba i `position`. **Klucze obce bez kaskady** ([[data-model]] →
  *Stack*): usunięcie grupy musi najpierw zabrać jej członków. Zabranie członka przenumerowuje dalszych wiersz po wierszu, jak ksywki
  ([[data-model]] → *Osoby, ksywki i urodziny*) — klucz nie zawiera `position`, więc zderzeń po drodze nie ma, ale kolejność bez dziur tak.
- **Ponowny import:** odcisk w `import.json` liczy wszystkie tabele (`lib/data/data_state.dart`), więc każda zmiana pary i grupy zatrzyma
  import bez zmiany w importerze; para i grupa założone tutaj nie mają `legacy_id` — import zgłosi je jako wpisy spoza kopii. Brakuje tylko
  testów (jak w [[ISSUE-012-persons]]).
- **Skróty „Nowego spotkania”** czytają pary i grupy z bazy przy każdym otwarciu (`lib/meetings/suggestions.dart`), więc nowa para i grupa
  pojawią się tam bez zmian w tym ekranie.
- **Ile:** liczby z [[RECON]] — 18 par, 10 grup, 117 przypisań. Przejście bramki na prawdziwej kopii to rząd 150 cykli zmiana–„Cofnij”.
- **Przykłady wyłącznie z wymyślonymi osobami i grupami** (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-).

### Rozstrzygnięte na stopie #1 (2026-12-17) — było `⚠️ OPEN` (O1 → D1 = a, O2 → D2 = GR-a, O3 → D3 = S-a, O4 → D4, O5 → D5 = odmowa, O6 → D6 = płaska)
- **O1 — tematy przy łączeniu i rozłączeniu pary** (decyzja autora: zakres). (a) **nie tutaj, w ISSUE-015:** para łączy się i rozłącza bez
  ruszania tematów; ISSUE-015 dokłada scalanie i podział razem z ekranem tematów · (b) **tutaj:** okno podziału tematów przy rozłączeniu jak
  w starej — wymaga rozstrzygnięcia kształtu tematów pary (kopie czy jeden wspólny) przed ekranem tematów.
- **O2 — gdzie żyją grupy:** ekran grupy (nazwa, członkowie, poprawka, usunięcie)? lista grup — osobno, na liście osób, z ekranu osoby?
  Wejście i liczba dotknięć.
- **O3 — skąd dodaje się i zabiera osoby z grupy:** z ekranu grupy (wybór wielu naraz, jak stara), z ekranu osoby (grupy do zaznaczenia, jak
  stara), czy z obu.
- **O4 — zabezpieczenia:** rozłączenie pary, zabranie osoby z grupy, usunięcie grupy — wzór aplikacji to okno i „Cofnij” 4 s; zabranie
  z grupy w starej było jednym odznaczeniem bez pytania.
- **O5 — powtórzona nazwa grupy:** stara pozwalała; na „Nowym spotkaniu” dwie grupy o tej samej nazwie wyglądałyby tak samo (jak bliźniacy
  osób). Pozwolić, ostrzec czy odmówić?
- **O6 — lista osób po grupach** (stara: sekcje grup i „bez grupy”) — wraca, zostaje płaska, czy grupy mają osobną listę (O2)?

## Implementation plan
> `planning`, 2026-12-17 (auto-flow, po `ui`). Specyfikacje: [[grupa]] (#G1–#G11, G-a–G-g) i [[lista-grup]] (#GL1–#GL3, GL-a, GL-b) —
> nowe; zmiany w [[osoba]] (#R7, #R8, #R13, #R14, nowe #R15, #R16; R-h–R-j) i [[lista-osob]] (#LO2a, LO-f). Makieta (katalog sesji; przy
> zamknięciu do `_prototypy/pary-grupy/`):
> `file:///C:/Programowanie/Friendsheet/_prototypy/pary-grupy/makieta-pary-grupy.html` (przeniesiona przy zamknięciu).
> **Schemat v1 bez zmian.** Zadanie **dotyka danych** (rozłączenie pary, zabranie z grupy, usunięcie grupy; zmiana rekordów z importu) —
> obowiązuje bramka „Dotyka danych” (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Tematy przy łączeniu i rozłączeniu pary** (O1) — zakres | **(a) w ISSUE-015:** łączysz i rozłączasz parę bez pytania o tematy; tematy zostają, jak są · **(b) tutaj:** po „Rozłącz” drugie okno z tematami z czasu pary — przy każdym osoba A · wspólny · osoba B · usuń, jak w starej | **(a).** Tematów nowa aplikacja jeszcze nigdzie nie pokazuje, więc okno pytałoby o rzeczy, których nie widzisz. Do ISSUE-023 pary i tak zmieniasz w starej, a ISSUE-015 przyjdzie przed przejściem — pierwszy raz rozłączysz prawdziwą parę tutaj dopiero wtedy, gdy podział już będzie. (b) wymaga też rozstrzygnięcia teraz, czy temat pary to dwie kopie (jak dziś po imporcie), czy jeden wspólny — a to [[ISSUE-003-data-model]] odłożyło do ISSUE-015 jako „widoczną decyzję” |
| D2 | **Gdzie żyją grupy** (O2) | **GR-a:** na liście osób, pod „157 osób w dzienniku”, wiersz „Grupy · 10 grup” → lista grup → grupa · **GR-b:** przełącznik „Osoby \| Grupy” na górze listy osób · **GR-c:** bez listy grup — grupę otwierasz tylko z ekranu kogoś, kto w niej jest | **GR-a.** Do grupy 3 dotknięcia ze startu, jak w GR-b, ale wiersz odjeżdża przy przewijaniu i nie zabiera miejsca liście osób. W GR-c pustej grupy nie znajdziesz wcale |
| D3 | **Skąd zmieniasz skład** (O3) | **S-a:** z obu stron — na grupie „Zmień skład” (wiele osób naraz, z szukaniem), na osobie „Zmień grupy” (wiele grup naraz); oba z podsumowaniem „dołączy · odejdzie”, „Zapisz” i „Cofnij” · **S-b:** tylko z grupy · **S-c:** jak stara — na osobie kafelki grup zapisują się od razu | **S-a.** Stara zmieniała członkostwa głównie z ekranu osoby, więc to miejsce zostaje; grupa dostaje dodawanie kilku osób naraz. S-c daje 1 dotknięcie zamiast 3, ale przypadkowe dotknięcie od razu zabiera kogoś z grupy. S-b oszczędza jeden arkusz (ok. 1/6 kodu ekranów) |
| D4 | **Zabezpieczenia** (O4). *Przed czym się chronimy:* przed zniknięciem pary albo grupy jednym ruchem — w starej usunięcie grupy i rozłączenie były bez cofania | **Rekomendowane:** rozłączenie pary i usunięcie grupy — okno, potem „Cofnij” 4 s (jak spotkania, notatki, ksywki); zapis składu i połączenie w parę — bez okna, z „Cofnij” · **druga:** okno także przy zapisie składu, który kogoś zabiera | **Rekomendowane.** Arkusz składu ma już podsumowanie „odejdzie 1” — to jest krok potwierdzenia; okno nad nim byłoby trzecim |
| D5 | **Powtórzona nazwa grupy** (O5) | **odmowa:** pod polem „Taka grupa już jest.”, „Załóż grupę” wyłączone (bez wielkości liter i polskich znaków — jak ksywka) · **ostrzeżenie:** zdanie, zapis dozwolony · **jak stara:** bez sprawdzania | **Odmowa.** Na „Nowym spotkaniu” dwie grupy o tej samej nazwie wyglądałyby tak samo. Grupy z importu zostają nietknięte; skrypt bramki policzy, czy w kopii jakaś nazwa się powtarza (sama liczba) |
| D6 | **Lista osób po grupach** (O6) | **płaska:** jak dziś, alfabet z suwakiem; grupy mają własną listę (D2) · **sekcje:** grupy nad alfabetem, jak stara | **Płaska.** Sekcje powtarzały osobę w każdej jej grupie i spychały alfabet w dół |

**Stop #1 — 2026-12-17, autor: „Róbmy jak rekomendujesz”** → D1 = (a) (tematy pary w ISSUE-015; łączenie i rozłączenie bez pytania
o tematy), D2 = GR-a (wiersz „Grupy” na liście osób → lista grup), D3 = S-a (skład z grupy i z osoby, z „Zapisz” i „Cofnij”), D4 = okno
i „Cofnij” przy rozłączeniu pary i usunięciu grupy, bez okna z „Cofnij” przy składzie i łączeniu, D5 = odmowa powtórzonej nazwy grupy,
D6 = lista osób płaska.

Bez decyzji, do wiadomości:
- **Do ISSUE-023 pary i grupy dalej zmieniasz w starej aplikacji.** Każda zmiana tutaj zatrzyma następne wczytanie kopii — dlatego zdanie
  o przejściu stoi też na ekranie grupy ([[grupa]] #G3).
- **„Najczęściej razem”** w arkuszu pary: do 5 osób bez pary, z którymi ta osoba ma najwięcej wspólnych spotkań — połączenie to wtedy
  2 dotknięcia. Osoba, która ma już parę, stoi w wynikach szukania bez działania, z dopiskiem, z kim jest ([[osoba]] R-i, R-j).
- **Osoby w grupie w kolejności grupy** (nowi na końcu), tak samo jak rząd grupy na „Nowym spotkaniu” ([[grupa]] G-a).
- **Bez spotkań grupy** na jej ekranie — co jest spotkaniem grupy („co najmniej N z M”), rozstrzyga ISSUE-019 ([[grupa]] G-e).
- **Ikony grupy nie wybierasz** — każda grupa ma jedną ikonę do ISSUE-014; ikona z importu zostaje w bazie.
- **Nowej osoby nie dodasz w arkuszu składu** — tylko przy spotkaniu albo na liście osób ([[grupa]] G-f).
- **Imiona i nazwy w komunikatach tylko w mianowniku** („Połączono w parę: Przykładek Wymyślny.”) — aplikacja nie odmienia imion
  ([[grupa]] G-g).

### What you will see after this task
Przy rekomendacjach: na liście osób, pod „157 osób w dzienniku”, stoi wiersz „Grupy · 10 grup”. Dotykasz — grupy alfabetycznie z liczbą osób
i „Nowa grupa” w pasku. Grupa pokazuje swoich ludzi w kolejności grupy, a „Zmień skład” otwiera arkusz: kafelki osób grupy z ✓, pole do
dopisania kolejnych, „Dołączy 1 osoba · odejdzie 1” i „Zapisz skład” — potem „Cofnij”. Na ekranie osoby „Para” i „Grupy” są zawsze: „Połącz
w parę” proponuje najpierw tych, z którymi ta osoba najczęściej bywa; „Rozłącz parę” pyta i daje „Cofnij”; wiersz grupy otwiera grupę,
a „Zmień grupy” — kafelki wszystkich grup. Nowa para i grupa od razu są skrótem na „Nowym spotkaniu”, rozłączonej pary tam już nie ma.
**Do ISSUE-023 prawdziwe pary i grupy dalej zmieniasz w starej aplikacji;** te ekrany trafią na Twój telefon w ISSUE-022.

### Technical choices (not for decision)
- **Odczyt** — bez Fluttera (używa go skrypt bramki):
  - `lib/groups/group_list.dart` → `readGroupList(db)`: grupa (`id`, nazwa), liczba członków; kolejność — `polishSortKey` nazwy, przy remisie
    `id`. Liczba grup dla #LO2a z tego samego odczytu.
  - `lib/groups/group_details.dart` → `readGroup(db, id, today)`: nazwa, członkowie w `position` jako te same wiersze co lista osób
    (`readPersonList` — liczba spotkań, „ostatnio”, ksywki, bliźniacy), bez nowego zapytania na osobę.
  - `lib/persons/person_details.dart`: grupy osoby alfabetycznie (było: kolejność zapytania); `pairCandidates(db, personId, today)` →
    do 5 osób bez pary (w żadnej kolumnie `pairs`), poza nią, z co najmniej jednym wspólnym spotkaniem do dziś, malejąco po liczbie
    wspólnych spotkań, przy remisie świeższe; jedno zapytanie po `meeting_persons` (indeks po osobie jest).
- **Zapis** — każda operacja to **jedna transakcja**, z `now` i `afterStep` do testów, jak `person_writer.dart`:
  - `lib/persons/pair_writer.dart`: `linkPair(db, personId, otherId)` → `id` (odmowa bez zapisu: ta sama osoba, któraś z dwojga
    w parze — w **dowolnej** kolumnie; mniejsze `id` jako `person_a_id`; `linked_at` = teraz) · `unlinkPair(db, pairId) → PairSnapshot`
    (cały wiersz) · `restorePair(snapshot)` (ten sam `id` i `linked_at`; odmowa, gdy w międzyczasie któraś osoba weszła w inną parę) ·
    „Cofnij” połączenia = usunięcie wiersza o tym `id`, jeśli wciąż jest ten sam.
  - `lib/groups/group_writer.dart`: `createGroup(db, name)` → `id` (obcięta, niepusta, ≤ 50 znaków jak nazwa spotkania, D5: bez nazwy innej
    grupy po `foldPolish` bez wielkości liter; `created_at` = teraz; `icon` i `legacy_id` puste) · `renameGroup(db, id, text)` (tekst równy
    zapisanemu co do znaku → nic się nie zapisuje; inaczej obcięty i te same reguły z wyłączeniem tej grupy; `created_at`, `legacy_id`,
    `icon` i członkowie nietknięci) · **`setMembers(db, {groupId: [personId…]})` → `MembersSnapshot`** — jedna ścieżka dla #G9 (jedna
    grupa) i #R16 (jedna osoba w wielu grupach): zabrani znikają, zostający zachowują kolejność między sobą, nowi dochodzą na koniec;
    `position` 0, 1, 2… bez dziur. Klucz `group_members` to grupa + osoba, bez `UNIQUE` na miejscu, więc przenumerowanie nie zderza się po
    drodze. Migawka = poprzednie wiersze dotkniętych grup; `restoreMembers(snapshot)` przywraca je dokładnie · `deleteGroup(db, id) →
    GroupSnapshot` (wiersz grupy z `legacy_id`, ikoną i `created_at` + członkowie; klucze obce bez kaskady → najpierw członkowie) ·
    `restoreGroup(snapshot)` (ten sam `id`).
  - **Odcisk po każdym „Cofnij” = odcisk przed zmianą** (wzór `deletion.dart`, `notes.dart`, `person_writer.dart`; ADR-022 Grobinga).
    Odcisk pomija `sqlite_%`, więc licznik `AUTOINCREMENT` go nie rusza.
  - `meetings.updated_at` nietknięte przy każdej operacji (stara nie ruszała spotkań przy zmianie osoby, pary ani grupy).
- **Ekrany** — `lib/app/groups_screen.dart` ([[lista-grup]]), `lib/app/group_screen.dart` ([[grupa]]), `lib/app/group_sheets.dart`
  (#G8 nazwa, #G9 skład, #R16 grupy osoby — kafelki z `choice_tile.dart`, kółko `IconDisc`), `lib/app/pair_sheet.dart` (#R15);
  `person_screen.dart` (#R7, #R8, okno #R13, paski #R14), `persons_screen.dart` (#LO2a), `friendsheet_app.dart` (wejścia `groupScreen`,
  `groupsScreen` jak dziś `personScreen`). Okna, pasek „Cofnij” i przypomnienie — istniejące `undo_bar.dart` i `switch_reminder.dart`.
  Szukanie w #G9 i #R15 — wspólna funkcja dopasowania osoby z `lib/persons/person_rules.dart` (`findPeople`), nie kopia. Po powrocie
  z grupy albo osoby ekran pod spodem czyta dane od nowa.
- **„Nowe spotkanie” bez zmian w kodzie** — skróty czytają pary i grupy z bazy przy otwarciu (`suggestions.dart`); pusta grupa i tak tam nie
  staje (grupa „w komplecie wybrana” znika). Dochodzą testy.
- **Strażnik importu** — kod bez zmian: odcisk w `import.json` liczy wszystkie tabele; dochodzą testy.
- **Wymyślona kopia** (`tool/write_fake_copy.dart --showcase`) ma już parę i grupę; dochodzi druga grupa i osoba z kilkoma wspólnymi
  spotkaniami bez pary — dla „Najczęściej razem” i zrzutów. Nazwy tylko z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład-.
- **Bez nowych bibliotek, uprawnień i zmiany schematu.** D1 = (b) dołożyłoby `topic_persons` do zapisu rozłączenia i decyzję o kształcie
  tematów pary — wtedy plan wraca na stop z tą częścią.

### Steps
0. **Falsyfikator** (`dev`, przed resztą): (1) test `setMembers` na grupie z pięcioma osobami — zabranie drugiej i dopisanie dwóch nowych,
   potem „Cofnij” → miejsca 0–5 bez dziur, po „Cofnij” ten sam odcisk; to samo dla osoby w trzech grupach naraz (#R16); (2) test
   `linkPair`: osoba w parze jako `person_b_id` nie dostaje drugiej pary, choć `UNIQUE` pilnuje tylko kolumny; (3) emulator: arkusz #G9
   z 25 kafelkami na ekranie 360 dp przy tekście 100 % i 200 % — pole i „Zapisz skład” widoczne, kafelki przewijają się w środku.
   Któreś nie działa → stop, zanim reszta.
1. **`dev`:** `lib/groups/` (odczyt, zapis), `pair_writer.dart`, `pairCandidates`, grupy osoby alfabetycznie.
2. **`dev`:** ekrany: lista grup, grupa, arkusze #G8, #G9, #R15, #R16; zmiany w osobie (#R7, #R8, #R13, #R14) i liście osób (#LO2a);
   wejścia w `friendsheet_app.dart`; `--showcase`.
3. **`dev`:** `tool/pair_group_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
4. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 łączenie pary | testy `linkPair`: kolejność `person_a_id` < `person_b_id`, `linked_at` = teraz, odmowa przy tej samej osobie i przy osobie w parze w każdej kolumnie — bez zapisu; **każdy inny wiersz bazy bez zmian**; błąd w połowie → ten sam odcisk · testy `pairCandidates` (bez osób w parze i bez siebie, kolejność, limit 5, tylko ze wspólnymi spotkaniami, zaplanowane się nie liczą) · test widżetu #R15: kandydat łączy, osoba w parze bez działania, pole aktywne przy pustym „Najczęściej razem” |
| 2 rozłączenie pary | testy `unlinkPair`/`restorePair`: zabiera tylko wiersz pary (tematy, spotkania, `updated_at` nietknięte — D1 = a), „Cofnij” → ten sam `id`, `linked_at` i **ten sam odcisk**; odmowa przywrócenia, gdy osoba weszła w inną parę · test widżetu: okno #R13, pasek z „Cofnij” |
| 3 grupa — zakładanie i poprawka | testy `createGroup`/`renameGroup`: obcięcie, pusta i 51 znaków odrzucone, powtórzona (wielkość liter, ogonki) odrzucona (D5), poprawka bez zmiany nic nie pisze, nietknięta nazwa z importu (spacje) zostaje, ikona i członkowie nietknięci · test widżetu #G8: „Taka grupa już jest.”, przycisk wyłączony |
| 4 członkowie grupy | testy `setMembers`/`restoreMembers` (krok 0 i: pusta grupa, wszyscy zabrani, ta sama lista → nic się nie zapisuje) · testy widżetu #G9 i #R16: odznaczony zostaje na miejscu, zdanie „Dołączą 2 osoby · odejdzie 1” z odmianą, „Zapisz” wyłączone bez zmiany, podpowiedzi bez wybranych |
| 5 usunięcie grupy | testy `deleteGroup`/`restoreGroup`: osoby i spotkania zostają, grupa z importu wraca z `legacy_id`, ikoną, `created_at` i kolejnością członków — **ten sam odcisk** · test widżetu: okno #G10, powrót na listę z paskiem |
| 6 gdzie to widać | test widżetu: #LO2a → lista grup → grupa → osoba → wstecz; #R8 → grupa · test `pairsAndGroups`/odczytu skrótów: nowa para i grupa są, rozłączonej pary i usuniętej grupy nie ma |
| 7 ponowny import | testy: po połączeniu, rozłączeniu, założeniu, poprawce, zmianie składu (z grupy i z osoby) i usunięciu grupy import odmawia i nic nie zmienia; po „Cofnij” rozłączenia, składu i usunięcia przechodzi |
| 8 bramka „Dotyka danych” | `tool/pair_group_check.dart` na prawdziwej kopii — niżej |
| 9 wygląd i dostępność | `expectTouchAndContrast` na liście grup, grupie, osobie (#R7, #R8) i czterech arkuszach w obu trybach · emulator: tekst 200 %, drzewo dostępności (wiersz grupy jako jeden przycisk, „Zmyślan, niezaznaczone, odejdzie po zapisie”, osoba w parze bez działania), pasek „Cofnij” przy TalkBacku |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): każda operacja i każde „Cofnij” to **jedna transakcja SQLite** — albo całość
  (np. grupa razem z członkami, skład kilku grup naraz), albo nic. **Zabicie aplikacji w czasie paska „Cofnij”** gubi migawkę (jest
  w pamięci) — zmiana zostaje; odzysk przez „Odtwórz z kopii” (30 dni, [[ISSUE-007-restore]]). **Zaznaczenia w arkuszu przed „Zapisz”**
  nie przeżywają zabicia aplikacji — nic się nie zapisało.
- **Schemat:** bez zmian — bez migracji i migawki.
- **Prawdziwa kopia** (bramka): `tool/pair_group_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/person_check.dart`) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym · **każda para (18)
  rozłączona i przywrócona → za każdym razem ten sam odcisk**, a po rozłączeniu reszta tabel bez zmian · **każde członkostwo (117)
  zabrane i przywrócone → ten sam odcisk**, a po zabraniu miejsca w grupie bez dziur · **każda grupa (10) usunięta i przywrócona → ten sam
  odcisk** · na próbce: połączenie dwóch osób bez pary, założenie grupy, poprawka nazwy, dopisanie osoby — zmieniają tylko swoje wiersze;
  osoba w parze odrzucona bez zmian · strażnik: po każdym rodzaju zmiany import tej samej kopii odmawia, a baza zostaje bez zmian; po
  „Cofnij” przechodzi · **liczba nazw grup, które w kopii się powtarzają** (D5; sama liczba). **Wypisuje tylko liczby, odciski
  i „OK / NIEZGODNE”** (`personal-data.md`) — wynik trafia do *Verification*. Bez emulatora z prawdziwymi danymi.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` ·
krok 0 · start → „Osoby” → „Grupy” → grupa, z licznikiem dotknięć · nowa grupa z trzema osobami, zabranie jednej, „Cofnij” · poprawka
nazwy, powtórzona nazwa · usunięcie grupy z „Cofnij” · osoba: „Połącz w parę” z „Najczęściej razem” i przez szukanie (osoba w parze bez
działania), „Rozłącz parę” z „Cofnij”, „Zmień grupy” · „Nowe spotkanie”: nowa para i grupa jako skrót, rozłączonej nie ma · import po
zmianie: odmowa, liczby bez zmian · zrzuty: lista grup, grupa (typowa i pusta), arkusze #G8, #G9, #R15, #R16, okna, pasek „Cofnij”, osoba
z parą i bez — w jasnym i ciemnym · tekst 200 % · drzewo dostępności · `aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych ·
przegląd `ui` jako subagent · **`tool/pair_group_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze załóż wymyśloną grupę z trzema osobami, potem zabierz jedną i cofnij.
2. **Tempo:** połącz Testowita w parę z „Najczęściej razem” i rozłącz — czy coś każe Ci szukać?
3. **Wygląd:** zrzuty grupy, arkusza składu i ekranu osoby w jasnym i ciemnym — czy to dalej D?

### Closing (docs)
- **Kod:** `lib/groups/`, `lib/persons/` (`pair_writer.dart`, `person_details.dart`), `lib/app/` (`groups_screen.dart`,
  `group_screen.dart`, `group_sheets.dart`, `pair_sheet.dart`, `person_screen.dart`, `persons_screen.dart`, `friendsheet_app.dart`),
  `tool/pair_group_check.dart`, `tool/write_fake_copy.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status; przy D1 = a do wiersza ISSUE-015: „z ISSUE-013: scalanie tematów przy łączeniu pary i podział
  przy rozłączeniu — reguły starej w [[ISSUE-013-pairs-groups]] → *Technical Notes*”) · `CURRENT_STATE.md` (*Until the switch*: pary
  i grupy też zatrzymują wczytanie kopii) · [[grupa]], [[lista-grup]] (nowe), [[osoba]], [[lista-osob]] (warianty po stopie #1,
  odrzucone jako zapis) · [[data-model]] (*Rules that are not tables*: ścieżka zapisu pary i grup, „Cofnij”) · [[ADR-003-pair-as-one-record]]
  (dopisek: falsyfikator sprawdzony przy ISSUE-013, nie spełnił się) · `DOC_MAP.md` (nowe pliki w `05_DESIGN/`).
- **Poza gitem:** makieta → `_prototypy/pary-grupy/`.
- **`friendsheet-agents`:** skill `pm` — w zdaniu o odmowie wczytania kopii dopisać parę i grupę (wzór R3 z retro 1).

### What this plan does not give
Tematów przy łączeniu i rozłączeniu pary (D1 = a → ISSUE-015) · ikony grupy (ISSUE-014) · spotkań i wspólnej historii pary i grupy
(ISSUE-019) · statystyk po grupach (ISSUE-016) · ręcznej kolejności grup i członków · historii dawnych par · dodania nowej osoby z arkusza
składu · usuwania osoby, która jest w parze albo grupie (najpierw rozłączenie i wyjście z grup) · odświeżenia zrzutów w README · ekranu
na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-17. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` czyste, `dart format` na `lib/` i `tool/`. Bez nowych bibliotek,
> uprawnień i zmiany schematu. Testów nie ruszałem (`qa`).

### What was built
- **`lib/groups/`** (nowy, bez Fluttera — używa go skrypt bramki):
  - `group_writer.dart` — `createGroup`, `renameGroup` (pole nietknięte co do znaku nic nie zapisuje), `setMembers` (grupa → lista
    osób) i `setPersonGroups` (osoba → zbiór grup) — **jedna ścieżka** `_setMembers` w jednej transakcji: zabrani znikają, zostający
    w swojej kolejności, nowi na końcu, miejsca 0, 1, 2… bez dziur; grupa bez zmiany nie jest pisana, nic do zmiany → `null` ·
    `restoreMembers` · `deleteGroup` (najpierw członkostwa, potem grupa) / `restoreGroup` (ten sam `id`, `legacy_id`, ikona, data,
    kolejność) · `groupNameTaken` (D5: bez wielkości liter, polskich znaków i spacji na brzegach) · `GroupRejected` bez nazw w powodzie.
  - `group_list.dart` — `readGroupList` (grupy z liczbą osób, polski porządek, remis po `id`).
  - `group_details.dart` — `readGroup`: nazwa i osoby w kolejności grupy jako wiersze listy osób (jeden odczyt `readPersonList`).
- **`lib/persons/pair_writer.dart`** — `linkPair` (odmowa: ta sama osoba, osoby nie ma, któraś w parze w **dowolnej** kolumnie; mniejszy
  `id` jako `person_a_id`), `undoLinkPair` („Cofnij” połączenia — tylko ten sam wiersz), `unlinkPair` / `restorePair` (odmowa, gdy
  w międzyczasie któraś weszła w inną parę). `person_details.dart`: `pairCandidates` (jedno zapytanie po `meeting_persons`, zaplanowane
  się nie liczą, osoby w parze w obu kolumnach pominięte), `readPartners`, `PersonDetails.pairId`.
- **Ekrany:** `groups_screen.dart` (lista grup #GL1–#GL3, stan pusty, pasek po usunięciu z „Cofnij”), `group_screen.dart` (grupa
  #G1–#G6, okno #G10, paski #G11; wiersze osób budowane w miarę przewijania), `group_sheets.dart` (#G8 nazwa z licznikiem od 40 i „Taka
  grupa już jest.”, #G9 skład, #R16 grupy osoby — zdanie „Dołączą 2 osoby · odejdzie 1” / „Dołączy do 1 grupy · odejdzie z 1”, czytnik:
  „…, odejdzie po zapisie” / „…, dołączy po zapisie”), `pair_sheet.dart` (#R15: „Najczęściej razem”, szukanie, osoba w parze bez
  działania z „w parze: …”). `person_screen.dart`: #R7 i #R8 zawsze widoczne z akcjami, okno #R13 „Rozłączyć parę?” z „Rozłącz”, paski
  #R14; wiersz grupy prowadzi do grupy. `persons_screen.dart`: wiersz #LO2a (znika przy szukaniu i filtrze). `friendsheet_app.dart`:
  ekrany grupy i listy grup budowane metodami, jak osoby.
- **Wydzielone, bez zmiany działania:** `person_row.dart` (wiersz #LO6 z listy osób — ten sam na grupie i w #R15), `suggestion_row.dart`
  (wiersz podpowiedzi z „Nowego spotkania” — ten sam w #G9), `utf16_limit.dart` (limit nazwy spotkania — ten sam dla nazwy grupy),
  `SheetFrame` i `askSure` w `person_sheets.dart` publiczne (ramka arkusza z nieruchomym polem `top`, przycisk okna podawany —
  „Rozłącz”). `IconDisc`: ikona rośnie z kółkiem (16 dp przy 28 dp, jak dotąd).
- **`tool/pair_group_check.dart`** (nowy) — bramka na prawdziwej kopii (*When the task touches data*), z liczbą powtórzonych nazw grup (D5)
  i liczbą osób w dwóch parach. **`tool/write_fake_copy.dart --showcase`** — druga grupa „Zmyślona drużyna” (osoby 6, 4, 8).

### Falsifier (step 0)
1. **`setMembers` i „Cofnij”** — test jednorazowy (w `test/`, skasowany po przebiegu, nie w repo): grupa z pięcioma osobami, druga
   zabrana i dwie dopisane → miejsca 0–5 bez dziur, „Cofnij” → **ten sam odcisk**; ta sama lista → nic się nie zapisuje; przerwanie po
   zabraniu → ten sam odcisk. Osoba w trzech grupach: wyjście ze wszystkich, potem do nowej na koniec i z jednej — kolejność reszty
   zachowana, „Cofnij” → ten sam odcisk. Usunięcie grupy i „Cofnij” → ten sam odcisk. **Przeszło.**
2. **`linkPair`** — osoba będąca `person_b_id` nie dostaje drugiej pary, choć `UNIQUE` pilnuje tylko kolumny; tak samo `person_a_id`
   i ta sama osoba dwa razy; odcisk bez zmian; „Cofnij” połączenia i rozłączenia → ten sam odcisk; przywrócenie odrzucone, gdy osoba
   weszła w inną parę. **Przeszło.**
3. **#G9 z 25 kafelkami przy 360 dp** (`wm density 480`, wymyślona kopia `--full`): przy 100 % i 200 % pole, zdanie „Odejdzie 1 osoba”
   i „Zapisz skład” widoczne, kafelki przewijają się w środku. **Przeszło** — z jedną poprawką: przy 200 % **z klawiaturą** dół arkusza
   przelewał się o 46 px i nie było miejsca na podpowiedzi. Teraz w czasie wpisywania zdanie i „Zapisz skład” stoją pod podpowiedziami
   (przewijają się z nimi); przy pustym polu dalej są przyklejone do dołu. Sprawdzone ponownie: bez przelania.

`tool/pair_group_check.dart` na **wymyślonej** pełnej kopii (18 par, 10 grup, 117 członkostw): wszystkie warunki „OK”, 34 s. Na prawdziwej
kopii uruchamia `qa`.

### Deviations from the plan and the specification
1. **#G9 — pole nad kafelkami, nie pod nimi;** w czasie wpisywania podpowiedzi zajmują miejsce kafelków. Przy 25 kafelkach pole pod nimi
   uciekało za ekran (warunek kroku 0). Po dodaniu osoby pole się czyści, kafelki wracają, lista przewija się do nowego kafelka.
2. **#G9 przy wpisywaniu:** zdanie i „Zapisz skład” w przewijanej części pod podpowiedziami (krok 0, punkt 3).
3. **#R15 w czasie wpisywania** pole idzie na górę (pod nazwę osoby), wyniki pod nim — jak w makiecie; bez wpisywania pole stoi pod
   „Najczęściej razem”. Klawiatura zostaje przy przejściu.
4. **#G5 bez ›** — wiersz osoby jest tym samym widżetem co #LO6 (G-a), a #LO6 strzałki nie ma.
5. **#R15 — wiersze 64 dp** (wiersz #LO6), nie 56 dp.
6. **Czytnik w #G9 i #R16 mówi też „…, dołączy po zapisie”** przy kafelku dodanym w arkuszu (specyfikacja podała tylko „odejdzie”).
7. **„Popraw grupę” ma pod tytułem nazwę grupy,** „Nowa grupa” — nic (specyfikacja #G8 nie mówi o kontekście).
8. **Nieudane „Cofnij” połączenia pary:** „Nie udało się cofnąć połączenia. Parę rozłączysz przyciskiem „Rozłącz parę”.” — nie wskazuje
   kopii, bo para po nieudanym cofnięciu po prostu jest i da się ją rozłączyć.
9. **`linkPair` zwraca wiersz pary** (nie samo `id`) — „Cofnij” porównuje cały wiersz, zanim usunie.
10. **Wymyślona kopia `--showcase` nie dostała nowej osoby:** „Najczęściej razem” pokazuje już „Testowy Zmyślak” (bez pary, 10 spotkań,
    wspólne z czterema osobami). Krok autora „Tempo” — z tą osobą zamiast Testowita (ten nie ma spotkań; zostaje osobą „nigdzie”
    z ISSUE-012).

### Checked on the emulator
`Medium_Phone_API_36.1` (411 dp; krok 0 przy 360 dp), wymyślona kopia `--showcase` wczytana przez „Stan danych”: 17 z 17 liczb zgodnych.
- **Start → „Osoby” → „Grupy · 2 grupy” → grupa:** 3 dotknięcia. Lista grup alfabetycznie z liczbą osób.
- **Nowa grupa:** „Wymyslona paczka” → „Taka grupa już jest.”, przycisk wyłączony (bez polskich znaków też); „Wymyslona trojka” →
  „Założono grupę.”, ekran pustej grupy („jeszcze nikogo”, „Jeszcze nikogo tu nie ma.”, „Dodaj osoby”) → arkusz z aktywnym polem →
  trzy osoby przez szukanie → „Dołączą 3 osoby” → „Zapisano skład grupy.” → grupa: 3 osoby w kolejności dodania.
- **Zabranie:** odznaczony kafelek zostaje bez ✓, „Odejdzie 1 osoba” → zapis → 2 osoby → „Cofnij” → 3 osoby, ta sama kolejność.
- **Poprawka nazwy** → „Zapisano zmiany.”, nowa nazwa w nagłówku i na liście. **Usunięcie:** ⋮ → „Usuń grupę” → „Usunąć grupę „…”?” /
  „Grupa zniknie z dziennika. 3 osoby i ich spotkania zostają.” → lista z „Usunięto grupę „…”.” → „Cofnij” → grupa wraca z 3 osobami.
- **Osoba bez pary:** „Bez pary. · Połącz w parę”, grupa jako wiersz z ›, „Zmień grupy”. **„Połącz w parę”:** „Najczęściej razem” — 5 osób
  z liczbą wspólnych spotkań, remis 6 : 6 rozstrzygnięty świeższym spotkaniem; szukanie „przyk” → alfabetycznie, osoba w parze bez
  działania z „w parze: …”. Dotknięcie kandydata → „Połączono w parę: …” → „Cofnij” → „Bez pary.”; ponownie → „Rozłącz parę” → okno
  „Rozłączyć parę?” z „Zostaw” / „Rozłącz” → „Rozłączono parę.” → „Cofnij” → para wraca.
- **„Zmień grupy”:** kafelki trzech grup alfabetycznie, „Dołączy do 1 grupy · odejdzie z 1” → „Zapisano grupy.” → „Cofnij” → osoba wraca
  na swoje miejsce w grupie (pierwsza). Wiersz grupy → ekran grupy.
- **„Nowe spotkanie”:** nowa para i nowa grupa są w „Pary i grupy”.
- **Ponowne wczytanie kopii po zmianach:** „Nie wczytano — dane w aplikacji bez zmian · w aplikacji jest 1 wpis, którego nie ma
  w żadnej kopii” (założona grupa).
- **Tryb ciemny:** lista grup, grupa, arkusz składu, osoba z parą i grupą.
- `flutter test`: wszystkie zielone poza **trzema zamierzonymi** — `person_screen_test.dart` („bez pary i grup: sekcji nie ma” — od R-h
  są zawsze) i dwa w `write_fake_copy_test.dart` (kopia `--showcase` ma 2 grupy i 26 nazw zamiast 25).

### Not checked by `dev`
TalkBack na głos · tekst 200 % na ekranie osoby i grupy przy 411 dp (sprawdzony tylko arkusz #G9 przy 360 dp) · klawiatura fizyczna
(fokus kafelków i wierszy) · czas pasków bez usługi dostępności · zrzuty: #G8 w ciemnym, #R15 i #R16 w ciemnym · test skryptu bramki
w `test/tool/` (`qa`) · prawdziwa kopia.

## Verification
> `qa`, 2026-12-17. Flutter 3.41.1. `flutter test --timeout 120s`: **798 zielone**, 0 pominiętych · `flutter analyze` czyste ·
> `dart format` bez zmian. Testy wyłącznie na wymyślonych osobach (`test/support/person_fixtures.dart`, `fake_copy.dart`).
> Przegląd `ui` (subagent) przed stopem #2: nic blokującego, 7 drobnych usterek — wszystkie poprawione niżej.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 łączenie pary | `pair_writer_test`: jeden wiersz, mniejszy `id` jako `person_a_id`, `linked_at` = teraz, reszta bazy bez zmian; odmowa bez zapisu dla osoby w parze jako `person_a_id` i `person_b_id`, z każdej strony wywołania, tej samej osoby i osoby, której nie ma; przerwanie po zapisie → ten sam odcisk; „Cofnij” połączenia → ten sam odcisk, a cofnięcie cudzego wiersza odrzucone · „Najczęściej razem”: osoby w parze pominięte, kolejność po liczbie wspólnych spotkań, przy remisie świeższe, zaplanowane się nie liczą, limit · `person_screen_test`: #R15 z kandydatami → dotknięcie łączy, pasek „Połączono w parę: …”, „Cofnij” → ten sam odcisk; bez kandydatów pole aktywne, szukanie alfabetyczne, osoba w parze bez akcji dotknięcia („…, jest już w parze: …”), dotknięcie jej nic nie zapisuje · emulator: kandydaci 6 · 6 · 2 · 2 · 1, remis rozstrzygnięty świeższym spotkaniem |
| 2 rozłączenie pary | `pair_writer_test`: znika tylko wiersz pary — osoby, spotkania i **tematy pary zostają** (D1 = a); „Cofnij” → ten sam `id`, `linked_at` i **odcisk**; przerwanie → ten sam odcisk; przywrócenie odrzucone, gdy osoba weszła w inną parę · `person_screen_test`: okno #R13 („Zostaw” nic nie zmienia), „Rozłączono parę.”, „Cofnij” → ten sam odcisk |
| 3 grupa — zakładanie i poprawka | `group_writer_test`: obcięcie, `created_at` = teraz, bez `legacy_id`, ikony i osób, tylko nowy wiersz; puste, 51 jednostek (emoji = 2) i nazwa innej grupy bez wielkości liter, ogonków i spacji (D5) odrzucone bez zapisu; poprawka zmienia tylko nazwę (`id`, `legacy_id`, ikona, `created_at`, członkowie zostają), pole nietknięte co do znaku nic nie zapisuje, własna nazwa inną wielkością liter przechodzi · `group_screens_test`: „Taka grupa już jest.” i wyłączony przycisk, licznik od 40, 51. znak nie wchodzi, po „Załóż grupę” ekran pustej grupy z „Założono grupę.”; **dwie grupy z importu o jednej nazwie — nietknięte pole nie jest powtórzeniem** (przegląd `ui`, punkt 2), wpisana cudza nazwa jest |
| 4 członkowie grupy | `group_writer_test`: druga osoba zabrana i dwie dopisane → reszta w swojej kolejności, nowi na końcu, miejsca 0–5, tylko ta grupa, „Cofnij” → ten sam odcisk; wszyscy zabrani → pusta grupa zostaje; ta sama lista (także z powtórzeniem) nic nie pisze; przerwanie po zabraniu i po przenumerowaniu → ten sam odcisk; kilka grup naraz — całość albo nic; **z ekranu osoby** (`setPersonGroups`): z trzech grup, do nowej na koniec, „Cofnij” → ten sam odcisk · `group_screens_test` (#G9): odznaczony kafelek zostaje bez ✓ i bez stanu „zaznaczone”, czytnik „…, odejdzie po zapisie” / „…, dołączy po zapisie”, zdanie „Odejdzie 1 osoba” / „Dołączy 1 osoba · odejdzie 1” (czytnik z przecinkiem), „Zapisz” wyłączony bez zmiany, podpowiedzi bez wybranych, „Nikt nie pasuje…”, zapis → „Zapisano skład grupy.” → „Cofnij” → ten sam odcisk; #G6 „Dodaj osoby” z aktywnym polem · `person_screen_test` (#R16): kafelki alfabetycznie, „Dołączy do 1 grupy · odejdzie z 1”, osoba na końcu nowej grupy, „Cofnij” → ten sam odcisk; bez grup — zdanie, bez przycisku |
| 5 usunięcie grupy | `group_writer_test`: znika grupa i jej członkostwa, osoby i spotkania zostają; „Cofnij” → ten sam `id`, `legacy_id`, ikona, data, kolejność — **ten sam odcisk**; przerwanie po członkostwach → ten sam odcisk; „Cofnij” na zajęte `id` odrzucone bez zapisu · `group_screens_test`: okno #G10 („2 osoby i ich spotkania zostają”; pusta grupa — samo „Grupa zniknie z dziennika.”), „Zostaw” nic nie zmienia, lista z „Usunięto grupę „…”.” → „Cofnij” → ten sam odcisk |
| 6 gdzie to widać | `group_read_test`: **„Nowe spotkanie” pokazuje nową parę i nową grupę, a rozłączonej pary i usuniętej grupy już nie**; pusta grupa nie staje jako skrót; lista grup w polskim porządku (L < Ł, S < Ś, równe nazwy po `id`) z liczbą osób; grupa w kolejności grupy; grupy osoby alfabetycznie · `persons_screen_test`: wiersz „Grupy, 1 grupa” pod liczbą osób, prowadzi do listy grup, znika przy szukaniu i filtrze; lista płaska (D6) · `group_screens_test`: wiersz grupy → grupa → osoba; po powrocie lista czytana od nowa · `person_screen_test`: #R7 i #R8 zawsze („Bez pary.”, „W żadnej grupie.” z akcjami), wiersz grupy → grupa · emulator: start → „Osoby” → „Grupy” → grupa: **3 dotknięcia** |
| 7 ponowny import | `group_writer_test` i `pair_writer_test` na zaimportowanej wymyślonej kopii: odmowa i nic się nie zmienia po założeniu grupy (komunikat o wpisie spoza kopii), poprawce nazwy, dopisaniu osoby, zabraniu z grupy, zmianie grup osoby, usunięciu grupy, rozłączeniu i połączeniu pary; po „Cofnij” zabrania, grup osoby, usunięcia, rozłączenia i połączenia import przechodzi · emulator: „Nie wczytano — dane w aplikacji bez zmian · w aplikacji jest 1 wpis…” |
| 8 bramka „Dotyka danych” | `tool/pair_group_check.dart` na prawdziwej kopii — niżej; test skryptu na dwóch wymyślonych kopiach: wszystkie „OK” i **w wyniku nie ma ani jednego tekstu kopii** (`test/tool/pair_group_check_test.dart`) |
| 9 wygląd i dostępność | `expectTouchAndContrast` (cele ≥ 48 dp, etykiety, kontrast, każdy przycisk ma akcję) na liście grup i grupie, `androidTapTarget` / `labeledTapTarget` / `textContrast` na #G8, #G9 (także z podpowiedziami), #R15 (także z wynikami) i #R16 — w jasnym i ciemnym; ekran osoby z #R7 i #R8 w istniejących testach dostępności · 200 % przy 360 dp: grupa i #G9 z 25 osobami bez przelania, pole i „Zapisz skład” na ekranie, kafelki w dwóch liniach, **klawiatura 367 dp po zmianie kafelka bez przelania** (test łapie dawny układ: przelanie o 149 px) · przegląd `ui`: kontrast liczony z tokenów — bez nowych par ról (najciaśniej akcent z nakładką 4,58 · 7,08, ✓ 3,07 · 5,75) · pasek „Cofnij” przy usłudze dostępności nie znika sam (emulator) |

### Data gate — real copy
`dart run tool/pair_group_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, wynik **exit 0**; skrypt wypisuje same liczby:
- odcisk po imporcie **`a27902c2d1f15ef1`** — zgodny z odciskiem tej kopii; pary **18**, grupy **10**, członkostwa **117** (jak RECON),
  pustych grup **0**; miejsca w grupach bez dziur; nikt w dwóch parach;
- **każda para (18) rozłączona i przywrócona** — zabiera tylko swój wiersz, „Cofnij” → ten sam odcisk: 18 z 18 (2,5 s);
- **każde członkostwo (117) zabrane i przywrócone — z grupy i z ekranu osoby**: reszta w tej samej kolejności, bez dziur, nic poza tą
  grupą, „Cofnij” → ten sam odcisk: 117 z 117 dla obu dróg (25,4 s);
- **każda grupa (10) usunięta i przywrócona** — tylko ona i jej członkostwa, „Cofnij” → ten sam odcisk (`id`, `legacy_id`, ikona, data,
  kolejność): 10 z 10;
- na próbkach: połączenie 10 par osób bez pary dopisuje tylko wiersz pary, „Cofnij” → ten sam odcisk; osoba w parze w każdej kolumnie
  odrzucona bez zmiany: 36 z 36; dopisanie osoby do grupy — na końcu, nic poza tą grupą; poprawka nazwy bez zmian niczego nie zapisuje,
  a ze zmianą zmienia tylko nazwę: 10 z 10; nazwa innej grupy inną wielkością liter odrzucona; założenie grupy dopisuje tylko jej wiersz;
- strażnik importu: odmawia i nic nie zmienia po rozłączeniu, zmianie składu, usunięciu, połączeniu, dopisaniu, poprawce i założeniu;
  po „Cofnij” przechodzi z odciskiem jak po imporcie;
- **plik kopii nietknięty**;
- **D5: nazwy grup powtórzone w prawdziwym dzienniku: 0** — odmowa powtórzonej nazwy nie trafi na nic z importu.

Przerwanie w połowie: każda operacja i każde „Cofnij” to jedna transakcja — testy z przerwaniem po każdym kroku (`afterStep`) zostawiają
odcisk sprzed zmiany. Schemat bez zmian — migracja i migawka nie dotyczą. Kopia zapasowa i odtworzenie bez zmian w tym zadaniu — nie dotyczą.

### Privacy
- Manifest wydania (`aapt dump permissions`): bez `INTERNET` — `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`,
  `FOREGROUND_SERVICE`, jak dotąd. Bez nowych bibliotek.
- `adb logcat -d` po całym przejściu na emulatorze (111 tys. linii): z aplikacji tylko linie silnika Fluttera; żadnego imienia, nazwy
  grupy ani notatki (wymyślone rdzenie szukane wprost — trafienia tylko w systemowym `MediaProvider` z nazwą wymyślonego pliku kopii).
  Log skasowany.
- Testy, zrzuty i skrypt: wyłącznie wymyślone osoby i grupy.

### Fixes after the `ui` review (`dev` → `qa`, 2026-12-17)
1. Kafelki w #G9 i #R16 mieszczą nazwę w **dwóch liniach** (`ChoiceTile.maxLines`; „Nowe spotkanie” bez zmian).
2. #G8: nietknięte pole nie pokazuje „Taka grupa już jest.” (dwie grupy o jednej nazwie z importu).
3. Zdanie nad „Zapisz skład” / „Zapisz grupy” czytane z przecinkiem zamiast „·”.
4. #R15: czytnik „…, jest już w parze: …” (bez powtórzenia „w parze”).
5. Nazwy obcięte ze spacji przy wyświetlaniu (kafelki #R16, kontekst #G8, #G9, #R15, #R16, wiersz pary #R7).
6. **#G9 przy otwartej klawiaturze** zdanie i „Zapisz skład” stoją na końcu kafelków i przewijają się z nimi (nie tylko w czasie
   wpisywania). Emulator, najgorszy przypadek — 360 dp, 200 %, klawiatura z paskiem, po odznaczeniu kafelka: bez przelania.
7. Zrzuty z paskiem schowka klawiatury emulatora (tekst spoza aplikacji) nie idą do autora.
`ui` przyjął wszystkie 10 odstępstw `dev` (wpisy w [[grupa]] i [[osoba]]); `qa` dopisało w [[grupa]] #G9 punkty 1 i 6.

### Stop #2 — author
Emulator z wymyśloną kopią `--showcase`. Krok „Tempo” z **Testowym Zmyślakiem** zamiast Testowita (odstępstwo `dev` 10: Testowit nie ma
spotkań, więc „Najczęściej razem” byłoby u niego puste).
- **2026-12-17, autor: „ok”** — przepływ, tempo i wygląd przyjęte.

### Not checked live
- TalkBack na głos (drzewo dostępności sprawdzone `uiautomator` i testami; czytnik na żywo — na telefonie autora).
- Ekran na telefonie autora (360 dp, prawdziwy TalkBack) — do sprawdzenia po instalacji (ISSUE-022).
- Klawiatura fizyczna (fokus kafelków i wierszy).
- Czas pasków „Cofnij” bez usługi dostępności (usługa była włączona dla `uiautomator`; reguła i czas bez zmian od ISSUE-010).
- Lista grup przy 360 dp i 200 % („Nowa grupa” w pasku) — bez zrzutu; ten sam wzór co „Dodaj” na liście osób.
