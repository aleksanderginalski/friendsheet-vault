---
title: "ISSUE-015 — Tematy do rozmowy i pytanie po spotkaniu"
type: issue
stage: 2
priority: MUST
created: 2026-12-18
updated: 2026-12-18
---

# ISSUE-015 — Tematy do rozmowy i pytanie po spotkaniu

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („tematy do rozmowy z pytaniem po spotkaniu”) i krok 3 drogi z §3a: **„Aplikacja pyta, co z otwartych
tematów omówiono.”** „Gotowe, gdy” z tabeli: **po zapisie aplikacja pyta, co omówiono** · z [[ISSUE-013-pairs-groups]] (D1 = a): **scalanie
tematów przy łączeniu pary i podział przy rozłączeniu**. Dziś tematy są w bazie z importu ([[RECON]]: 141, w tym 18 w archiwum), ale nowa
aplikacja nigdzie ich nie pokazuje — liczy je tylko „Stan danych” i odmowa usunięcia osoby ([[osoba]] #R13 „w 3 tematach do rozmowy”).
Para łączy się i rozłącza bez ruszania tematów ([[data-model]] → *Pary i grupy*).

Zadanie dokłada:
- **tematy na ekranie osoby:** otwarte i omówione; dopisywanie, poprawka, „omówione”, usuwanie (układ — `ui`, O3);
- **pytanie po spotkaniu:** po zapisie spotkania otwarte tematy osób z tego spotkania do odhaczenia jako omówione (O2). **Stara aplikacja go
  nie ma** — to nowy krok z briefu, nie przeniesiona reguła;
- **tematy pary:** w czasie bycia parą, przy łączeniu i przy rozłączeniu — według kształtu tematu pary (O1) i reguł starej (O5).

**Dotyka danych:** usuwanie tematów, zmiana rekordów z importu i rozłączenie pary, które przenosi albo usuwa tematy — obowiązuje bramka
„Dotyka danych” ([[DEFINITION_OF_DONE]]) z przejściem na prawdziwej kopii. **Schemat v1 bez zmian** przy O1 = a albo b: tekst, „kiedy wrócić”,
chwila utworzenia i omówienia oraz temat kilku osób mają już miejsce (`topics`, `topic_persons`); O1 = c wymaga migracji.

**Do ISSUE-023 tematy dalej zmienia się w starej aplikacji.** Odcisk w `import.json` liczy wszystkie tabele, więc każda zmiana tematu zrobiona
tutaj — także odhaczenie w pytaniu po spotkaniu — zatrzyma następne wczytanie kopii (D4 = a z [[ISSUE-010-meeting-list]]) bez zmiany
w importerze. Lista *Until the switch* w [[CURRENT_STATE]] i ograniczenie w `pm` dostają tematy (`docs` przy zamknięciu). Ekrany powstają
teraz, a na telefon trafiają w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia z tabeli; układ, wejścia, teksty i zabezpieczenia ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1
> (D1 = a, D2 = Q-a, D3 = T-1, D4 = K-a, D5 = P-a + U-a). Zamknięte 2026-12-18: każdy warunek ma dowód w *Verification*; stop #2 — „ok”
> (pytanie po spotkaniu zostaje, choć padłoby po 95 % spotkań).

- [x] **Tematy osoby:** na ekranie osoby otwarte tematy z „kiedy wrócić” (jeśli jest) i — osobno — omówione (kolejność według O3; stara: oba
      od najnowszego). Osoba bez tematów ma krótkie zdanie i wejście do dopisania.
- [x] **Dopisanie i poprawka:** tekst wymagany, obcięty ze spacji na brzegach; „kiedy wrócić” opcjonalne, według O4. Dopisany: `created_at`
      = teraz, bez `legacy_id`, jedna osoba w `topic_persons` (para — według O1). Poprawka: pole nietknięte zostaje co do znaku, bez zmiany
      nic się nie zapisuje; `created_at`, `legacy_id`, osoby tematu i omówienie nietknięte.
- [x] **Omówione:** odhaczenie ustawia `archived_at` = teraz — z ekranu osoby i z pytania po spotkaniu tą samą ścieżką zapisu; temat
      przechodzi do omówionych. Po „Cofnij” (jeśli jest) **ten sam odcisk danych**. Powrót z omówionych do otwartych — według O3.
- [x] **Usuwanie:** temat otwarty i omówiony; jedna transakcja (łącza `topic_persons`, potem temat — klucze obce bez kaskady). Zabezpieczenie
      według `ui`; po „Cofnij” temat wraca z tym samym `id`, `legacy_id`, datami i osobami — **ten sam odcisk**.
- [x] **Pytanie po spotkaniu:** po zapisie nowego spotkania, gdy któraś z jego osób ma otwarte tematy, aplikacja pyta, które omówiono
      (miejsce, chwila i układ — O2). Zaznaczone stają się omówione jedną transakcją. **Spotkanie jest zapisane, zanim padnie pytanie** —
      pominięcie, zamknięcie albo zabicie aplikacji niczego w nim nie zmienia. Osoby bez otwartych tematów — bez pytania. Temat pary
      pokazany raz (O1).
- [x] **Para w czasie bycia parą:** temat dopisany, poprawiony, omówiony albo usunięty u jednej osoby dotyczy też drugiej — według O1,
      w tej samej transakcji (stara: osobny zapis „w tle”, błąd po cichu, poprawka niepowtarzana).
- [x] **Łączenie pary:** tematy według O5 (stara: pytanie „scalić?”, brakujące otwarte tematy kopiowane w obie strony bez powtórzeń po
      tekście). Wiersz pary i tematy w jednej transakcji; „Cofnij” połączenia → **ten sam odcisk**.
- [x] **Rozłączenie pary:** tematy według O5 (stara: tematy sprzed połączenia wracają same, tematy z czasu pary — wybór dla każdego).
      Jedna transakcja; „Cofnij” rozłączenia przywraca parę razem z tematami — **ten sam odcisk**.
- [x] **Ponowny import:** po dopisaniu, poprawce, omówieniu, usunięciu tematu i po łączeniu i rozłączeniu pary z tematami następne wczytanie
      kopii odmawia i niczego nie zmienia — test dla każdej zmiany. Zmiana cofnięta „Cofnij” zmianą nie jest.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii — każdy temat usunięty i przywrócony, każdy otwarty omówiony i cofnięty,
      każda para rozłączona z podziałem tematów i przywrócona — za każdym razem ten sam odcisk; dopisanie i poprawka zmieniają tylko swoje
      wiersze. Skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta temat,
      „kiedy wrócić”, stan (otwarty, omówiony, zaznaczony do omówienia) i przyciski po polsku · tekst 200 % bez ucinania · pasek „Cofnij”
      (jeśli jest) nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Temat grupy albo spotkania** i **łącze „omówione na tym spotkaniu”** — schemat nie ma łącza temat–spotkanie; omówienie zapisuje samą
  chwilę, jak stara. **Omówiony temat jako notatka spotkania** — robiły to Friends-Questy starej (*Won't*).
- **Friends-Questy, Buddy, przygotowanie spotkania przez AI** ([[PROJECT_BRIEF]] → *Won't*) · **powiadomienia** o „kiedy wrócić” (brief:
  bez powiadomień, dopóki autor nie poprosi).
- **Lista wszystkich otwartych tematów** poza ekranem osoby — pytanie po spotkaniu i ekran osoby wystarczają do kroku 3; budzi się, gdy autor
  jej zabraknie.
- **Tryb pokazywania** → ISSUE-020 (tematy, jak notatki, bywają prywatne) · **zmiana schematu** (chyba że O1 = c) · **ekran na telefonie
  autora** → ISSUE-022 · **odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-18 — `catch_up_topic.dart`,
  `catch_up_topic_repository.dart`, `person_detail_screen.dart` (dopisywanie, poprawka, omówienie, usuwanie, łączenie i rozłączenie pary),
  `catch_up_list_section.dart`, `history_section.dart`, `couple_separation_dialog.dart`, `docs/BACKLOG.md` → US-120–US-123). Własnymi słowami:
  - **Temat:** tekst (wymagany, obcięty, bez limitu długości) · „kiedy” opcjonalne: miesiąc i rok z dwóch list (rok od zeszłego do +3),
    zapisane tylko oba naraz jako tekst **„July 2026”** (angielska nazwa miesiąca, spacja, rok); poprawka rozbiera ten format z powrotem ·
    chwila utworzenia · omówiony = flaga i chwila omówienia.
  - **Ekran osoby:** sekcja tematów rozwijana (domyślnie zwinięta), „+” w nagłówku; otwarte od najnowszego; przy każdym ✓ „omówione”, ✎
    poprawka (to samo okno co dopisanie) i kosz z oknem „nie można cofnąć”, a także przesunięcie w bok = usunięcie. Niżej rozwijana
    „Historia”: omówione od najnowszego omówienia, tylko do odczytu, usuwanie z oknem; **bez powrotu do otwartych**.
  - **Para, w czasie bycia parą:** dopisanie, omówienie i usunięcie u jednej osoby powtarzane u drugiej — temat szukany po tekście (bez
    wielkości liter, po obcięciu), osobnym zapisem „w tle”, błąd po cichu. **Poprawka nie jest powtarzana:** po niej kopie się rozjeżdżają
    i dalsze omówienie u drugiej osoby już nie zachodzi.
  - **Łączenie:** po wyborze osoby pytanie „Scalić tematy?” — **tak:** otwarte tematy, których po tekście brakuje drugiej osobie, kopiowane
    w obie strony (kopia dostaje chwilę połączenia) · **nie:** każdy zostaje ze swoimi, wspólne są tylko nowe · **wróć** do wyboru osoby.
  - **Rozłączenie:** okno potwierdzenia, potem tematy **„z czasu pary”** tej osoby — otwarte, utworzone od chwili połączenia i niebędące kopią
    tematu drugiej osoby sprzed połączenia. Dla każdego wybór **osoba A · wspólny · osoba B · usuń** (domyślnie wspólny; „wspólny” = kopie
    zostają u obojga). „Anuluj” przerywa całe rozłączenie. **Kopie tematów sprzed połączenia znikają same** po obu stronach; omówione
    nietknięte. Bez cofania.
  - **Pytania po spotkaniu stara nie ma.** Temat odhaczało się tylko na ekranie osoby albo w Friends-Queście (*Won't*).
- **Nowa baza** (`lib/data/database.dart`): `topics` (`content`, `context_label`, `created_at`, `archived_at`, `legacy_id`), `topic_persons`
  z kluczem temat + osoba. Klucze obce bez kaskady: usunięcie tematu najpierw zabiera jego łącza. **Import dał każdemu tematowi jedną osobę
  i niczego nie scalił** ([[ISSUE-003-data-model]] → *Technical Notes*), więc temat pary z czasu starej aplikacji to **dwie kopie** — po
  jednej u każdej osoby; `lib/import/compare.dart` sprawdza „osobę tematu” pole po polu.
- **Ponowny import:** odcisk liczy wszystkie tabele (`lib/data/data_state.dart`), więc wystarczą testy (jak w [[ISSUE-012-persons]]–
  [[ISSUE-014-activities]]); temat dopisany tutaj nie ma `legacy_id` — import zgłosi go jako wpis spoza kopii.
- **Odmowa usunięcia osoby** już liczy tematy (D1 = b z [[ISSUE-012-persons]], `person_screen.dart`) — bez zmian.
- **Ile:** [[RECON]] — 141 tematów, 18 w archiwum; 120 dodanych kwiecień–lipiec 2026, 19 od września; 18 par. Ile tematów ma kopię u drugiej
  osoby pary, ile tematów z czasu pary kopii nie ma (rozjechane poprawką), ile etykiet „kiedy” ma format starej — policzy skrypt z samymi
  liczbami (`personal-data.md`).
- **Przykłady wyłącznie z wymyślonymi** osobami i tematami (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-).

### Rozstrzygnięte na stopie #1 (2026-12-18) — było `⚠️ OPEN` (O1 → D1 = a, O2 → D2 = Q-a, O3 → D3 = T-1, O4 → D4 = K-a, O5 → D5 = P-a + U-a; warianty: [[osoba]] → *Open*, [[nowe-spotkanie]] → *Open*, [[ADR-004-pair-topic-as-copies]])
- **O1 — kształt tematu pary** (dane; `planning` zapisuje ADR z co najmniej trzema opcjami; decyzja autora, bo widać ją przy poprawce
  i rozłączeniu). (a) **dwie kopie, jak stara i jak import:** temat zawsze jednej osoby, a w parze każda zmiana powtarzana u drugiej
  w tej samej transakcji (także poprawka) · (b) **jeden wspólny temat:** `topic_persons` z dwiema osobami, kopie z importu scalone w jeden —
  ale schemat nie pamięta, czyj był temat przed połączeniem, więc przy rozłączeniu nie wróci sam · (c) **temat przy parze:** nowa tabela —
  zmiana schematu. **Robocze założenie dla `ui`: (a)** — dla autora (a) i (b) różnią się tylko oknem rozłączenia.
- **O2 — pytanie po spotkaniu** (`ui`): kiedy (po zapisie „Nowego spotkania”; czy też po poprawce, po „Dopisz” notatki, na szczegółach
  spotkania), co pokazuje (otwarte tematy osób ze spotkania, temat pary raz), jak się odpowiada (zaznaczenie = omówione, „Pomiń”), ile
  dotknięć dokłada do typowego wpisu (H2: 11 · 7 w [[kierunki]]) i co z panelem „Zapisane!” ([[nowe-spotkanie]] #13). Spotkanie zaplanowane
  (dzień w przyszłości) — bez pytania?
- **O3 — tematy na ekranie osoby** (`ui`): miejsce sekcji (stara: pod spotkaniami, nad ksywkami), dopisywanie i poprawka w arkuszu,
  odhaczenie jednym dotknięciem z „Cofnij”, omówione — rozwijane czy osobny ekran, powrót z omówionych do otwartych (stara: nie), usuwanie
  (wzór aplikacji: okno i „Cofnij” 4 s; stara: okno bez cofania i przesunięcie), kolejność.
- **O4 — „kiedy wrócić”** (`ui`): miesiąc i rok jak stara czy wolny tekst; etykieta z importu („July 2026”) pokazana po polsku; czy temat,
  którego miesiąc nadszedł, stoi wyżej.
- **O5 — łączenie i rozłączenie pary** (`ui`): pytanie o scalenie jak stara (tak · nie · wróć) czy zawsze; okno podziału tematów z czasu pary
  (A · wspólny · B · usuń) jak stara; „Cofnij” razem z tematami; ile dotknięć przy parze bez tematów z czasu pary (bez okna, jak dziś).

## Implementation plan
> `planning`, 2026-12-18 (auto-flow, po `ui`). Specyfikacje: [[osoba]] — nowe #R17–#R19a, #R21, #R22, zmiany w #R13–#R15, *Taps*, T-a–T-h;
> [[nowe-spotkanie]] — nowe #13a, zmiana #13, N13, N14; [[ekran-startowy]] — pasek po pytaniu. Makieta (od razu w trwałym miejscu poza
> gitem): `file:///C:/Programowanie/Friendsheet/_prototypy/tematy/makieta-tematy.html`. Kształt tematu pary: [[ADR-004-pair-topic-as-copies]]
> (proposed). **Schemat v1 bez zmian; import, porównanie i format kopii bez zmian.** Zadanie **dotyka danych** (usuwanie tematów, zmiana
> rekordów z importu, rozłączenie pary, które usuwa i przenosi tematy) — obowiązuje bramka „Dotyka danych” (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Temat pary** (O1, [[ADR-004-pair-topic-as-copies]]). *Przed czym się chronimy:* przed rozłączeniem, które nie umie oddać tematów ich osobom, i przed przepisaniem tematów z importu, zanim przejście się odbędzie | **(a) dwie kopie, jak stara:** temat pary ma dopisek „wspólny z parą”, a dopisanie, poprawka, odhaczenie i usunięcie dotyczą obojga · **(b) jeden wspólny temat:** wygląda tak samo, ale przy rozłączeniu każdy temat pary rozstrzygasz sam (kopie sprzed połączenia nie wrócą same), a tematy 18 par z importu zostają scalone · **(c) temat przy parze:** zmiana bazy z migracją | **(a).** Łączenie i rozłączenie działają jak w starej, rekordy z importu zostają nietknięte, a import, kopia i baza bez zmian. Cena: ten sam tekst dwa razy w bazie — wspólna historia i MCP zwiną go po tekście. Krok 0 sprawdzi, czy kopie w starej się nie rozjechały |
| D2 | **Pytanie po spotkaniu** (O2) — makieta, sekcja 3 | **Q-a:** po „Zapisz spotkanie” panel „Zapisane!” rośnie w pytanie „Omówiliście któryś temat?” z otwartymi tematami osób z tego spotkania; nic nie omówione — „Dalej” (+1 dotknięcie), dwa tematy — +3. Bez otwartych tematów i przy spotkaniu w przyszłości — panel jak dziś · **Q-b:** bez pytania; szczegóły spotkania dostają sekcję „Tematy tych osób” z „Omówione” · **Q-c:** oba | **Q-a.** Tylko w nim aplikacja pyta — krok 3 briefu. Pyta wtedy, gdy rozmowa jest świeża, a bez tematów nic nie kosztuje. Q-b to krok, o którym trzeba pamiętać. Jak często pytanie padnie, policzy krok 0 |
| D3 | **Odhaczanie na ekranie osoby** (O3) — makieta, sekcja 1 | **T-1:** wiersz tematu → arkusz z „Omówione” (2 dotknięcia) · **T-2:** przy każdym temacie przycisk „Omówione”, jak stara (1 dotknięcie, temat węższy o ok. 120 dp) | **T-1.** Główną drogą jest pytanie po spotkaniu; wiersz bez przycisku zostawia miejsce na tekst i nie odhacza przez przypadek |
| D4 | **„Kiedy wrócić”** (O4) — makieta, sekcja 2 | **K-a:** miesiąc i rok kafelkami, jak urodziny; miesiąc sam wybiera najbliższy rok · **K-b:** wolny tekst („po wakacjach”) · **K-c:** bez „kiedy” przy nowych | **K-a.** Tak działała stara (dwie listy), więc etykiety z importu i nowe mają jeden format; 2 dotknięcia zamiast 4. Wszędzie po polsku: „w lipcu 2027” |
| D5 | **Para: łączenie i rozłączenie** (O5) — makieta, sekcja 4 | **P-a + U-a, jak stara:** przy łączeniu okno „Połączyć tematy?” tylko wtedy, gdy któraś osoba ma tematy, których druga nie ma („Osobno” · „Połącz tematy”); przy rozłączeniu, gdy są tematy z czasu pary, arkusz „Komu zostają?” (osoba · Oboje · osoba · Usuń, domyślnie Oboje) zamiast okna, a kopie sprzed połączenia znikają same; „Cofnij” przywraca wszystko · **P-b:** zawsze kopiuje · **P-c:** nigdy · **U-b:** bez arkusza, tematy z czasu pary zostają u obojga · **U-c:** jak dziś, tematy bez zmian | **P-a + U-a.** To reguły starej, które [[ISSUE-013-pairs-groups]] odłożyło tutaj (D1 = a). Pytanie pada tylko wtedy, gdy jest o co pytać, więc łączenie bez tematów zostaje na 2 dotknięciach |

**Stop #1 — 2026-12-18, autor: „tak, bierzemy rekomendacje”** → D1 = (a) (dwie kopie, [[ADR-004-pair-topic-as-copies]] przyjęty),
D2 = Q-a (pytanie po zapisie), D3 = T-1 (odhaczanie przez arkusz), D4 = K-a (miesiąc i rok kafelkami), D5 = P-a + U-a (łączenie i rozłączenie
jak stara). Zgoda obejmuje krok 0 na prawdziwej kopii (same liczby).

Bez decyzji, do wiadomości:
- **Do ISSUE-023 tematy dalej wpisujesz i odhaczasz w starej aplikacji.** Każda zmiana tutaj — także odhaczenie w pytaniu po spotkaniu —
  zatrzyma następne wczytanie kopii. Pytanie i tak padnie tylko po spotkaniu wpisanym w nowej aplikacji, a tych do przejścia nie wpisujesz.
- **Krok 0 czyta prawdziwą kopię** z 2026-12-14 skryptem na tym komputerze. Skrypt wypisuje **same liczby** (bez imion i treści tematów).
  Zgoda na plan = zgoda na ten przebieg. Liczby rozstrzygają falsyfikator D1 i to, jak często padnie pytanie z D2.
- **Powrót z omówionych do otwartych** (T-d; stara go nie miała), **okno przed porzuceniem wpisanego tematu** (T-e, jak przy notatce),
  **etykiety z importu po polsku** (T-c): „July 2026” → „w lipcu 2026”.
- **Tematy w trybie pokazywania** — propozycja: ukryte, jak notatki; decyzja w ISSUE-020 (dopisek w jego wierszu przy zamknięciu).

### What you will see after this task
Przy rekomendacjach: na ekranie osoby pod urodzinami stoi „Tematy do rozmowy”. Otwarte tematy od najnowszego, pod tekstem „w lipcu 2027”
i przy temacie pary „wspólny z parą”. Niżej „+ Dopisz temat” i zwinięte „Omówione · 4”. Wiersz otwiera arkusz: poprawiasz tekst i „kiedy”,
odhaczasz („Omówione”) albo usuwasz, z „Cofnij”. Po zapisie spotkania z kimś, kto ma otwarte tematy, zielony panel „Zapisane!” rośnie
w pytanie „Omówiliście któryś temat?”. Dotykasz omówionych, „Odhacz omówione” — i na starcie widzisz „Odhaczono 2 tematy.” z „Cofnij”.
„Dalej” nic nie zmienia. Łączenie pary pyta o tematy tylko wtedy, gdy jest co skopiować, a rozłączenie pokazuje tematy z czasu pary
z wyborem, komu zostają. **Do ISSUE-023 prawdziwe tematy dalej zmieniasz w starej aplikacji;** te ekrany trafią na Twój telefon w ISSUE-022.

### Technical choices (not for decision)
- **Reguły** — `lib/topics/topic_rules.dart` (bez Fluttera; używa go skrypt bramki): `topicKey(text)` = obcięcie i małe litery (reguła
  starej, bez zwijania ogonków — tak rozpoznawała kopie) · „kiedy”: `parseWhen("July 2026")` → miesiąc i rok, `whenLabel(m, r)` → „July 2026”,
  `whenPolish(label)` → „w lipcu 2027”, a etykieta spoza formatu wraca bez zmian · `nearestYear(miesiąc, dziś)` (T-f). **Zapis „kiedy” w formacie
  starej** („July 2026”): jeden format w bazie dla tematów z importu i nowych, czytelny bez aplikacji, bez zmiany importu i porównania. Na ekranie
  zawsze po polsku (T-c).
- **Kopia tematu pary** (ADR-004): temat drugiej osoby pary o tym samym `topicKey` i w tym samym stanie (otwarty albo omówiony); przy kilku —
  najstarszy (`created_at`, potem `id`). Bez pary albo bez kopii zmiana dotyczy tylko tego tematu.
- **Odczyt** — `lib/topics/topic_list.dart`: `readPersonTopics(db, personId)` → otwarte (`created_at` malejąco, przy remisie `id`; „kiedy”;
  czy ma kopię u pary) i omówione (`archived_at` malejąco) · `readTopicQuestion(db, personIds, day)` → nic, gdy `day` > dziś; inaczej grupy
  do #13a: para obecna w całości — jej kopie raz, potem tematy każdej osoby w kolejności osób ze spotkania. Po dwa zapytania na ekran, bez
  zapytania na osobę.
- **Zapis** — `lib/topics/topic_writer.dart`. Każda operacja i każde „Cofnij” to **jedna transakcja**, z `now` i `afterStep` do testów, jak
  `pair_writer.dart`; odmowa = `TopicRejected` bez tekstu tematu w powodzie, nic nie zapisane:
  - `addTopic(db, personId, text, when)` — tekst obcięty, niepusty, bez limitu długości; `created_at` = teraz, `legacy_id` pusty, jedna osoba
    w `topic_persons`; u osoby w parze także kopia u drugiej osoby z tym samym `created_at`.
  - `updateTopic(db, topicId, text, when)` → czy coś zapisano: pole nietknięte co do znaku nic nie zapisuje; kopia znaleziona po **dawnym**
    tekście i poprawiona tak samo; `created_at`, `legacy_id`, osoby i `archived_at` nigdy.
  - `archiveTopics(db, topicIds)` → migawka (`archived_at` = teraz, z kopiami pary) · `undoArchive(migawka)` — `archived_at` wraca do pustego,
    jeśli od odhaczenia nikt go nie zmienił · `reopenTopic(db, topicId)` → migawka (#R19a, z kopią) · `undoReopen`.
  - `deleteTopic(db, topicId)` → migawka (wiersze tematu i jego kopii, z `topic_persons`; najpierw łącza — klucze obce bez kaskady) ·
    `restoreTopics(migawka)` — te same `id`, `legacy_id`, daty i osoby.
- **Para** — `lib/persons/pair_writer.dart`, w tych samych transakcjach co dziś:
  - `topicsToCopy(db, osobaA, osobaB)` → ile otwartych tematów każdej z dwojga brakuje drugiej (po `topicKey`) — dla okna #R21.
  - `linkPair(…, copyTopics: bool)` → wiersz pary i `id` dopisanych kopii; kopia ma `created_at` = `linked_at` i „kiedy” oryginału.
    `undoLinkPair` usuwa też kopie (tylko póki nietknięte, jak dziś wiersz pary).
  - `coupleEraTopics(db, pairId, personId)` — reguła starej: otwarte tematy tej osoby z `created_at` ≥ `linked_at`, których `topicKey` nie
    jest tematem drugiej osoby sprzed połączenia.
  - `unlinkPair(db, pairId, {personId, decisions})`: dla każdego tematu z czasu pary — tylko ta osoba (usuwa kopię u drugiej) · oboje (nic) ·
    druga osoba (usuwa ten temat) · usuń (oba); potem **kopie sprzed połączenia znikają po obu stronach** (otwarte tematy o `topicKey` z tematów
    drugiej osoby sprzed połączenia, których ta osoba przed połączeniem nie miała); omówione nietknięte; na końcu wiersz pary. Migawka =
    wiersz pary i wszystkie usunięte tematy z łączami; `restorePair` wstawia je z tymi samymi `id` (odmowa jak dziś, gdy osoba weszła w inną parę).
- **Ekrany** — `person_screen.dart` (#R17, #R19, przycisk „Rozłącz parę” → #R13 albo #R22), nowy `lib/app/topic_sheets.dart` (#R18 z „kiedy”
  na kafelkach `choice_tile.dart` jak #R11, #R19a, #R22), `pair_sheet.dart` (okno #R21 po dotknięciu kandydata), `new_meeting_screen.dart`
  (#13 → #13a; nowy `lib/app/topic_question.dart`), pasek po pytaniu na starcie — ekran „Nowe spotkanie” oddaje migawkę odhaczenia zamiast
  `true`, a start pokazuje pasek z „Cofnij” jak po notatce (`undo_bar.dart`). Nazwy miesięcy w miejscowniku — `polish.dart`. Okna, pasek
  i przypomnienie — istniejące widżety.
- **Wymyślona kopia** (`tool/write_fake_copy.dart`): pełna — etykiety w formacie starej („July 2026”) i część tematów jako kopie u par
  (z czasu pary i z chwili połączenia, także kopia z `created_at` sprzed `linked_at`), liczby bez zmian (141, 18 w archiwum); `--showcase` —
  tematy osób ze spotkań do zrzutów, w tym para z kopiami i tematy z „kiedy”. Nazwy i tematy tylko z rdzeni Wymyśl-, Zmyśl-, Testow-, Przykład-.
- **Bez nowych bibliotek, uprawnień, zmiany schematu, importu, porównania i formatu kopii.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą):
   1. `tool/topic_check.dart --counts <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, **same liczby**: tematy otwarte i omówione ·
      osoby z otwartymi tematami, najwięcej otwartych u jednej osoby · etykiety „kiedy” w formacie starej, inne, brak · powtórzony `topicKey`
      u jednej osoby · dla 18 par: otwarte tematy osób w parach, z kopią u drugiej osoby, z czasu pary, **z czasu pary bez kopii**, kopie sprzed
      połączenia do sprzątnięcia, **tematy z `created_at` do 60 s przed `linked_at`** · spotkania z ostatnich 365 dni, po których padłoby
      pytanie (choć jedna osoba z otwartym tematem dziś). **Falsyfikator ADR-004:** więcej niż 1 na 10 tematów z czasu pary bez kopii albo
      kopie sprzed `linked_at` → stop, zanim reszta. **D2:** pytanie po ponad połowie spotkań → wynik na stop #2 jako pytanie, czy Q-a zostaje.
   2. Test na wymyślonej parze z kopiami jak w starej (sprzed połączenia, z czasu pary, z kopią, bez kopii, omówione): `unlinkPair` z każdą
      decyzją daje ten sam podział co algorytm starej (przepisany w teście krok po kroku), a `restorePair` → **ten sam odcisk**.
   3. Emulator: #13a z 12 tematami przy 360 dp i tekście 200 % — pas „Zapisane!” z „Dalej” i „Odhacz omówione” widoczne, kafelki przewijają
      się w środku.
   Któreś nie wyjdzie → stop.
1. **`dev`:** `lib/topics/` (reguły, odczyt, zapis), tematy w `pair_writer.dart`.
2. **`dev`:** ekrany: #R17, #R18, #R19, #R19a, #R21, #R22, #13a, pasek na starcie; `write_fake_copy.dart`.
3. **`dev`:** `tool/topic_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
4. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 tematy osoby | testy `readPersonTopics`: kolejność otwartych i omówionych, remis po `id`, „wspólny z parą” tylko przy kopii w tym samym stanie · test widżetu #R17: wiersze, „Bez tematów.” / „Bez otwartych tematów.”, „Omówione · N” rozwija i zwija |
| 2 dopisanie i poprawka | testy `addTopic`/`updateTopic`: obcięcie, pusty odrzucony bez zapisu, `created_at` = teraz, bez `legacy_id`, jedna osoba; poprawka bez zmiany nic nie pisze, nietknięty tekst z importu (spacje) zostaje, `created_at`, `legacy_id`, osoby, `archived_at` nietknięte; „kiedy” w formacie starej, miesiąc i rok oba albo żaden · testy `topic_rules`: każda etykieta „Month RRRR” → polska, obca bez zmian, `nearestYear` w grudniu i w bieżącym miesiącu · test widżetu #R18: zapis wyłączony bez zmiany, okno porzucenia tylko przy wpisanym tekście |
| 3 omówione | testy `archiveTopics`/`undoArchive`/`reopenTopic`: `archived_at` = teraz, „Cofnij” → **ten sam odcisk**; ta sama ścieżka z #R18 i #13a · test widżetu: pasek „Odhaczono temat.” z „Cofnij”, #R19a „Przywróć do otwartych” |
| 4 usuwanie | testy `deleteTopic`/`restoreTopics`: temat otwarty i omówiony, z importu i nowy — łącza przed tematem, „Cofnij” → te same `id` i **ten sam odcisk**; przerwanie po łączach → ten sam odcisk · test widżetu: okno #R13 (z parą „u obojga z pary”), pasek |
| 5 pytanie po spotkaniu | test `readTopicQuestion`: osoby bez tematów → nic; spotkanie w przyszłości → nic; para obecna w całości → jej kopie raz; jedna osoba z pary → jej tematy · test widżetu „Nowe spotkanie”: bez tematów panel znika sam po 4 s; z tematami #13a nie znika, „Dalej” i „wstecz” → start bez zmian w tematach; „Odhacz omówione” → start z paskiem i „Cofnij”; **spotkanie jest w bazie, zanim pytanie się pokaże** (odczyt bazy w chwili pytania); po poprawce spotkania (E10) pytania nie ma |
| 6 para w czasie bycia parą | testy zapisu u osoby w parze: dopisanie tworzy dwie kopie z jednym `created_at`; poprawka, odhaczenie, powrót i usunięcie zmieniają też kopię (znalezioną po dawnym tekście); bez kopii — tylko ten temat; po rozłączeniu nic się już nie powtarza; błąd w połowie → ten sam odcisk |
| 7 łączenie pary | testy `topicsToCopy` i `linkPair(copyTopics)`: brakujące otwarte kopiowane w obie strony bez powtórzeń po `topicKey`, omówione nie; „Osobno” — tylko wiersz pary; `undoLinkPair` → **ten sam odcisk** · test widżetu #R15/#R21: okno tylko, gdy jest co skopiować; „wstecz” → nic nie zapisane |
| 8 rozłączenie pary | krok 0 (2) · testy `coupleEraTopics` i `unlinkPair`: każda decyzja, kopie sprzed połączenia znikają po obu stronach, omówione nietknięte, `restorePair` → te same `id` i **ten sam odcisk** · test widżetu: bez tematów z czasu pary — okno #R13 (drugie zdanie tylko przy kopiach), z nimi — arkusz #R22, ✕ nic nie zmienia |
| 9 ponowny import | testy: po dopisaniu, poprawce, odhaczeniu, powrocie, usunięciu tematu, łączeniu z kopiami i rozłączeniu z podziałem import odmawia i nic nie zmienia; po „Cofnij” każdej z tych zmian przechodzi |
| 10 bramka „Dotyka danych” | `tool/topic_check.dart` na prawdziwej kopii — niżej; test skryptu na wymyślonych kopiach: wszystkie „OK” i **w wyniku nie ma ani jednego tekstu kopii** |
| 11 wygląd i dostępność | `expectTouchAndContrast` na ekranie osoby z tematami, #R18, #R19a, #R22, #13a w obu trybach · emulator: tekst 200 % (360 dp) na #R17, #R18 z kafelkami, #R22, #13a; drzewo dostępności (wiersz tematu jako jeden przycisk, kafelek #13a „…, niezaznaczone”, kafelki #R22); pasek „Cofnij” przy usłudze dostępności nie znika sam |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): każda operacja i każde „Cofnij” to **jedna transakcja SQLite** — temat razem
  z kopią u pary, rozłączenie razem z podziałem i sprzątaniem kopii, łączenie razem z kopiami: albo całość, albo nic. **Spotkanie zapisuje
  się przed pytaniem** w swojej transakcji (jak dziś); zabicie aplikacji w czasie pytania zostawia spotkanie, a tematy otwarte. **Zabicie
  w czasie paska „Cofnij”** gubi migawkę (jest w pamięci), więc zmiana zostaje; odzysk przez „Odtwórz z kopii” (30 dni, [[ISSUE-007-restore]]).
  Wpisany, niezapisany temat nie przeżywa zabicia aplikacji — nic się nie zapisało.
- **Schemat:** bez zmian, więc bez migracji i migawki. **Import, porównanie i format kopii:** bez zmian (ADR-004).
- **Prawdziwa kopia** (bramka): `tool/topic_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/pair_group_check.dart`) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym (`a27902c2d1f15ef1`) ·
  liczby z kroku 0 · **każdy temat (141) usunięty i przywrócony → za każdym razem ten sam odcisk** · **każdy otwarty odhaczony i cofnięty,
  każdy omówiony przywrócony do otwartych i cofnięty → ten sam odcisk** · **każda para (18) rozłączona z domyślnym podziałem (Oboje)
  i przywrócona → ten sam odcisk**, a na próbkach z każdą inną decyzją · **każda para: rozłączenie, połączenie z kopiowaniem, cofnięcie
  połączenia, przywrócenie → ten sam odcisk** · pytanie po spotkaniu na próbce spotkań: odhaczenie i „Cofnij” → ten sam odcisk · dopisanie
  i poprawka zmieniają tylko swoje wiersze (i kopię u pary) · strażnik importu odmawia po każdym rodzaju zmiany, a po „Cofnij” przechodzi ·
  plik kopii nietknięty. **Wypisuje tylko liczby, odciski i „OK / NIEZGODNE”** (`personal-data.md`) — wynik trafia do *Verification*. Bez
  emulatora z prawdziwymi danymi.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` ·
krok 0 (3) · osoba z parą: sekcja tematów, dopisanie z „kiedy” (rok sam), poprawka tematu wspólnego (kopia u drugiej osoby też), odhaczenie
z „Cofnij”, „Omówione · N”, powrót do otwartych, usunięcie z „Cofnij” · nowe spotkanie z parą i osobą z tematami → #13a → odhaczenie → pasek
na starcie → „Cofnij”; drugie spotkanie → „Dalej”; spotkanie bez osób z tematami → panel znika sam; spotkanie jutro → bez pytania · łączenie
pary z oknem #R21 („Osobno” i „Połącz tematy”) i bez niego · rozłączenie z #R22 i z oknem #R13 · import po zmianie: odmowa, liczby bez zmian ·
zrzuty: sekcja tematów, #R18 (z „kiedy”), #R19a, #R21, #R22, #13a, pasek na starcie — w jasnym i ciemnym · tekst 200 % · drzewo dostępności ·
`aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych · przegląd `ui` jako subagent · **`tool/topic_check.dart` na prawdziwej kopii** —
same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze zapisz wymyślone spotkanie z Testyną i Przykładkiem, odhacz jeden temat w pytaniu i cofnij go na starcie.
2. **Tempo:** dopisz Testynie temat z „kiedy wrócić” — czy coś każe Ci szukać?
3. **Wygląd:** zrzuty sekcji tematów, pytania po spotkaniu i arkusza rozłączenia w jasnym i ciemnym — czy to dalej D?

### Closing (docs)
- **Kod:** `lib/topics/`, `lib/persons/pair_writer.dart`, `lib/app/` (`person_screen.dart`, `topic_sheets.dart`, `pair_sheet.dart`,
  `new_meeting_screen.dart`, `topic_question.dart`, start i `friendsheet_app.dart`, `polish.dart`), `tool/topic_check.dart`,
  `tool/write_fake_copy.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status; do wiersza ISSUE-020: tematy w trybie pokazywania — propozycja ukryte; do ISSUE-019 i ISSUE-028:
  kopie tematu pary zwijane po tekście, ADR-004) · `CURRENT_STATE.md` (*Until the switch*: tematy i odhaczenie w pytaniu też zatrzymują
  wczytanie kopii) · [[data-model]] (*Rules that are not tables*: tematy, kopie pary, łączenie i rozłączenie) · [[ADR-004-pair-topic-as-copies]]
  (status po stopie #1, dopisek z liczbami kroku 0) · [[osoba]], [[nowe-spotkanie]], [[ekran-startowy]] (warianty po stopie #1 jako zapis).
- **Poza gitem:** makieta jest już w `_prototypy/tematy/`.
- **`friendsheet-agents`:** skill `pm` — w zdaniu o odmowie wczytania kopii dopisać tematy (wzór R3 z retro 1).

### What this plan does not give
Tematów grup i spotkań · łącza „omówione na tym spotkaniu” i notatki z tematu · listy wszystkich otwartych tematów · tematów przy spotkaniu
w przyszłości (przygotowanie) · powiadomień o „kiedy wrócić” · trybu pokazywania (ISSUE-020) · naprawy kopii rozjechanych w starej aplikacji
(jeśli krok 0 je znajdzie — stop i osobna decyzja) · odświeżenia zrzutów w README · ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-18. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` czyste, `dart format` na `lib/` i `tool/`. Bez nowych bibliotek,
> uprawnień i zmiany schematu; import, porównanie i format kopii bez zmian. Testów nie ruszałem (`qa`) — poza jednorazowym testem kroku 0,
> skasowanym po przebiegu.

### Step 0 — falsifier
1. **Prawdziwa kopia z 2026-12-14** (`dart run tool/topic_check.dart --counts <kopia>`, baza w pamięci, same liczby):
   - tematy **141** (otwarte 123, omówione 18), żaden z więcej niż jedną osobą; osoby z otwartymi tematami **52** (najwięcej 7, mediana 2);
   - etykiety „kiedy”: **72 w formacie starej, 0 innych**, 69 bez; powtórzony tekst u jednej osoby: 0;
   - 18 par: otwarte tematy osób w parach **88**, z kopią u drugiej osoby **86**; tematy z czasu pary **48**, **bez kopii 2 (4,2 %)**;
     omówione z czasu pary 11; kopie sprzed połączenia, które rozłączenie usunie: **20**;
   - tematy do 60 s przed połączeniem: 11, **z nich kopii z chwili łączenia: 0** — to oryginały, ich kopie u drugiej osoby są nowsze; do 60 s
     po połączeniu: 34;
   - pytanie po spotkaniu padłoby po **195 z 205** spotkań z ostatnich 365 dni (95 %).
   **Falsyfikator ADR-004 się nie spełnił** (4,2 % < 1 na 10; kopii sprzed `linked_at`: 0). **D2:** ponad połowa — według planu wynik idzie
   na stop #2 jako pytanie, czy Q-a zostaje.
2. **Rozłączenie a algorytm starej** — test jednorazowy (para z kopią sprzed połączenia w obie strony, tematami z czasu pary z kopią,
   rozjechanym po poprawce, tematem tylko drugiej osoby i omówionym): `unlinkPair` z każdą decyzją, z ekranu każdej z dwóch osób, usuwa
   dokładnie to, co algorytm starej przepisany krok po kroku; decyzje mieszane też; `restorePair` → **ten sam odcisk**; połączenie
   z kopiowaniem i „Cofnij” → ten sam odcisk. **10 z 10.**
3. **Emulator, #13a przy 360 dp i tekście 200 %** (wymyślona kopia `--showcase`, spotkanie z 6 osobami → **12 kafelków**): pas „Zapisane!”
   z „Dalej” i „Odhacz omówione” widoczne, kafelki przewijają się w środku. **Przeszło** — przy 200 % pas zajmuje trzy linie, a na kafelki
   zostaje ok. 190 dp (półtora kafelka; tytuł przewija się razem z nimi).

### What was built
- **`lib/topics/`** (nowy, bez Fluttera — używa go skrypt bramki):
  - `topic_rules.dart` — `topicKey` (obcięcie i małe litery, reguła starej), „kiedy”: `parseWhen` / `whenLabel` („July 2026”) /
    `whenPolish` („w lipcu 2026” z twardą spacją; inny format — bez zmian), `nearestYear` (T-f).
  - `topic_list.dart` — `topicsOf`, `partnerOf`, `twinIn` (kopia: ten sam `topicKey`, ten sam stan, najstarsza), `readPersonTopics`
    (otwarte od najnowszego, omówione od ostatniego omówienia, znacznik kopii u pary), `readTopicQuestion` (nic dla spotkania w przyszłości;
    para obecna w całości — jej kopie raz, przed tematami każdej osoby).
  - `topic_writer.dart` — `addTopic` (z kopią u pary, ten sam `created_at`), `updateTopic` (pole nietknięte co do znaku nic nie pisze; kopia
    znaleziona po dawnym tekście), `archiveTopics` / `undoArchive`, `reopenTopic` / `undoReopen`, `deleteTopic` / `restoreTopics`
    (najpierw łącza, potem tematy), `deleteTopicRows` / `restoreTopicRows` / `insertTopicCopy` dla pary. Każda operacja i „Cofnij” — jedna
    transakcja; `TopicRejected` bez tekstu tematu.
- **`lib/persons/pair_writer.dart`** — `topicsToCopy` (#R21), `linkPairWithTopics` → `LinkedPair` (wiersz pary i kopie z `created_at` =
  `linked_at`), `undoLinkPair(copies:)` (tylko póki kopie nietknięte), `coupleEraTopics`, `linkCopiesOf`, `unlinkPair(personId:, shares:)`
  z `TopicShare` (mine · both · theirs · delete) i sprzątaniem kopii sprzed połączenia po obu stronach; `PairSnapshot` niesie usunięte
  tematy, `restorePair` je przywraca. `linkPair` bez zmian w działaniu (bez kopiowania).
- **Ekrany:**
  - `topic_question.dart` (#13a) — arkusz nad zapisanym spotkaniem: pas „Zapisane!” z „Dalej”, „Omówiliście któryś temat?”, grupy (para
    z dwoma kółkami), kafelki na całą szerokość z „kiedy”, „Odhaczysz 2 tematy”, „Odhacz omówione”; nie znika sam; błąd zapisu pod przyciskiem.
    `new_meeting_screen.dart` czyta pytanie po zapisie (nieudany odczyt → panel #13 jak dotąd) i oddaje `TopicsDiscussed`; `start_screen.dart`
    pokazuje „Odhaczono 2 tematy.” z „Cofnij”.
  - `topic_sheets.dart` — #R18 „Nowy temat” / „Popraw temat” (pole do 4 linii, „Kiedy wrócić” rozwijane z kafelkami miesiąca i roku, „Bez
    daty”, zdanie o parze, „Omówione”, „Usuń temat”, okno „Odrzucić temat?” / „Odrzucić zmiany?”), #R19a „Omówiony temat” („Przywróć do
    otwartych”, „Usuń temat”), okno usunięcia (#R13, „u obojga z pary”), #R22 „Rozłączyć parę?” (kafelki 2 × 2, przy 200 % w jednej kolumnie,
    zdanie o kopiach, „Rozłącz parę”).
  - `person_screen.dart` — #R17 między #R5 a #R6 (wiersze z „kiedy” i „wspólny z parą”, ✎; „Bez tematów.” / „Bez otwartych tematów.”;
    „Dopisz temat”; „Omówione · N” rozwijane w miejscu, zwinięte przy każdym wejściu), #R19, paski #R14 dla tematów; „Rozłącz parę” → #R22
    przy tematach z czasu pary, inaczej okno #R13 z drugim zdaniem o kopiach. `pair_sheet.dart` — okno #R21 i `PairLinked.copies` do „Cofnij”.
  - **Wspólne, bez zmiany działania:** `ChoiceTile` dostaje `expanded` (kafelek na całą szerokość, tekst od lewej, bez ucinania) i `subtitle`
    (druga linia, czytana raz); `DragToClose` i `SheetHandle` z `note_sheet.dart` publiczne (ten sam uchwyt w arkuszu tematu).
- **`tool/topic_check.dart`** (nowy) — `--counts` (krok 0) i pełna bramka (*When the task touches data*). Na wymyślonych kopiach wszystkie
  „OK”: pełna (141 tematów, 144 rozłączenia, 44 pytania) ok. 45 s, `--showcase` (18 tematów, 8 rozłączeń, 21 pytań).
- **`tool/write_fake_copy.dart`** — pełna: etykiety w formacie starej (część celowo w innym), 10 tematów pary jako kopie z czasu pary i jedna
  kopia z chwili łączenia; liczby bez zmian (141, 18 w archiwum). `--showcase`: 18 tematów (para 1 i 2 z kopiami, 4, 6, 7, 8), każdy tekst od
  wymyślonego rdzenia — lista blokady łapie pierwsze słowa prawdziwych tematów.
- **`tool/pair_group_check.dart`** (ISSUE-013) — sprawdzenie „rozłączenie zabiera tylko wiersz pary” pomija tematy, bo od teraz rozłączenie
  sprząta kopie sprzed połączenia; tematy sprawdza `topic_check.dart`. Na pełnej wymyślonej kopii dalej „OK”.

### Deviations from the plan and the specification
1. **`linkPair` zostaje** (bez kopiowania), a łączenie z tematami to nowe `linkPairWithTopics` → `LinkedPair`; `undoLinkPair` dostaje `copies`.
   Wołający ISSUE-013 bez zmian.
2. **`unlinkPair` bez `personId`** dzieli z ekranu pierwszej osoby pary i — jak każde rozłączenie od teraz — sprząta kopie sprzed połączenia.
3. **#R22 — etykiety kafelków to imiona** (przy tym samym imieniu — imię i nazwisko), nie etykiety z reguły 7 [[nowe-spotkanie]]: ekran osoby
   nie czyta listy wszystkich osób.
4. **#13a — nieudany odczyt pytania** pomija pytanie (panel #13 jak dotąd); spotkanie jest już zapisane. Specyfikacja tego nie mówi.
5. **Wymyślona pełna kopia bez kopii z `created_at` sprzed `linked_at`** (plan: „także kopia sprzed”): prawdziwa kopia ma ich 0, a kod
   traktuje taką kopię jak temat własny sprzed połączenia — reguła starej, bez osobnej obsługi.
6. **Arkusze z `showDragHandle`** (#R19a, #R22) mają w drzewie dostępności dwa „Zamknij” (uchwyt Fluttera i ✕) — tak samo jak istniejące
   arkusze #R10–#R16.

### Checked on the emulator
`Medium_Phone_API_36.1` (411 dp; krok 0 przy 360 dp), wymyślona kopia `--showcase` wczytana przez „Stan danych”: 17 z 17 liczb zgodnych.
- **#13a:** spotkanie z 6 osobami → 12 kafelków, para „Testowa i Zmyślony” z trzema wspólnymi; zaznaczenie → „Odhaczysz 1 temat”; dwa →
  „Odhacz omówione” → start z „Odhaczono 2 tematy.” → „Cofnij” → oba tematy (i kopie u pary) znowu otwarte (sprawdzone na ekranie osoby).
- **Ekran osoby:** sekcja #R17 z „w styczniu 2027 · wspólny z parą”, „Omówione · 1” rozwija listę z datą; **nowy temat** z miesiącem „lip” —
  rok sam 2027, zdanie o parze, „Zapisano temat.”, temat na górze z „wspólny z parą”; **odhaczenie** z arkusza → „Odhaczono temat.” →
  „Omówione · 2”; **powrót do otwartych** (#R19a) — z kopią; **usunięcie** → okno „… zniknie u obojga z pary. Osoby zostają.” → pasek →
  „Cofnij” → temat wraca; **porzucenie** wpisanego tematu → „Odrzucić temat?”.
- **Para:** „Rozłącz parę” → #R22 z trzema tematami z czasu pary i zdaniem „kopie (1)”; „Usuń” przy jednym → zostały pozostałe (już bez
  „wspólny”), przewodnik sprzed połączenia u pierwszej osoby → „Cofnij” → para i tematy wróciły. **Łączenie** → okno „Połączyć tematy?”
  („Testowa Wymyślińska ma 2 tematy, których nie ma Zmyślony Przykładowski.”) → „Połącz tematy” → wszystkie tematy „wspólny z parą”.
- **Tryb ciemny** — sekcja tematów; **360 dp i 200 %** — wiersze tematów łamią się bez ucinania, ✎ z prawej.
- `flutter test`: wszystkie zielone poza **trzema zamierzonymi** — `write_fake_copy_test.dart` („every … topic starts with a made-up
  stem”: etykiety „January 2026” są teraz w formacie starej) i dwa w `person_screen_test.dart` (ISSUE-013, warunek 9: sekcja tematów zepchnęła
  „Połącz w parę” poniżej widoku testu — trzeba przewinąć).

### Not checked by `dev`
TalkBack na głos · klawiatura fizyczna (fokus wierszy tematów, kafelków #13a i #R22) · arkusze #R18, #R21, #R22 i #13a w trybie ciemnym
i przy 200 % (poza krokiem 0) · czas pasków bez usługi dostępności · zrzuty dla autora · test skryptu bramki w `test/tool/` (`qa`) ·
**prawdziwa kopia — pełna bramka** (`dart run tool/topic_check.dart <kopia>`, `qa`). **Stan emulatora:** dane wymyślonej kopii zmienione
w trakcie sprawdzania (para 1 i 2 rozłączona, temat „Testowy temat z emulatora”) — przed sprawdzeniem `qa` wyczyścić dane aplikacji
i wczytać `--showcase` od nowa.

## Verification
> `qa`, 2026-12-18. Flutter 3.41.1. `flutter test --timeout 120s`: **931 zielone**, 0 pominiętych · `flutter analyze` czyste · `dart format`
> bez zmian. Testy wyłącznie na wymyślonych osobach i tematach (`test/support/topic_fixtures.dart`, `person_fixtures.dart`, `fake_copy.dart`).
> Przegląd `ui` (subagent) przed stopem #2: nic blokującego, 4 drobne usterki — poprawione niżej.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 tematy osoby | `topic_read_test`: otwarte od najnowszego (remis po wyższym `id`), omówione od ostatniego omówienia, „wspólny” tylko przy kopii w tym samym stanie (kopia tylko omówiona — nie), cudze tematy nie należą · `topic_screens_test`: #R17 pod urodzinami i nad ksywkami, kolejność, etykiety czytnika („…, w lipcu 2027, wspólny z parą”), „Bez tematów.” / „Bez otwartych tematów.”, „Omówione · 1” rozwija i zwija, wiersz #R19 z datą omówienia |
| 2 dopisanie i poprawka | `topic_writer_test`: obcięcie, `created_at` = teraz, bez `legacy_id`, jedna osoba; pusty, brak osoby i przerwanie po temacie albo po kopii → nic nie zapisane (ten sam odcisk); poprawka: tekst co do znaku nic nie pisze, pole dotknięte (spacje zdjęte) to zmiana, nowa obcięta, `created_at`, `legacy_id`, osoby i omówienie zostają, sama „kiedy”, „Bez daty”; przerwanie → ten sam odcisk · `topic_rules_test`: 12 miesięcy formatu starej ↔ po polsku w miejscowniku (z twardą spacją), etykiety spoza formatu bez zmian, `nearestYear` w grudniu i marcu · `topic_screens_test`: zdanie o parze, „Zapisz temat” wyłączony pusty i bez zmiany, „lip” → 2027 (zegar testu 2026-12-16), rok zmieniony na 2028, zapis u obojga „July 2028”; sam rok — „Wybierz też miesiąc.” i zapis wyłączony; etykieta spoza formatu pokazana jak zapisana i czyszczona „Bez daty” (U2); okno „Odrzucić temat?” — „Pisz dalej” zostawia, „Odrzuć” nic nie zapisuje |
| 3 omówione | `topic_writer_test`: `archived_at` = teraz u tematu i kopii, „Cofnij” → **ten sam odcisk**; obie kopie kafelka, omówiony, nieistniejący — każdy raz, reszta pominięta; „Cofnij” zostawia temat omówiony ponownie później; przerwanie → ten sam odcisk; powrót do otwartych z kopią, „Cofnij” → ten sam odcisk, otwarty odrzucony · `topic_screens_test`: „Omówione” w #R18 → „Odhaczono temat.” → „Cofnij” → ten sam odcisk; #R19a „Przywróć do otwartych” → obie kopie otwarte → „Cofnij” → ten sam odcisk |
| 4 usuwanie | `topic_writer_test`: otwarty, omówiony, własny i pary — łącza i temat (z kopią), „Cofnij” → **ten sam odcisk** i `legacy_id` z importu; przerwanie po łączach → ten sam odcisk; nieistniejący odrzucony; „Cofnij” na zajęte `id` odrzucone bez zapisu · `topic_screens_test`: okno „„…” zniknie u obojga z pary. Osoby zostają.”, „Zostaw” nic nie zmienia, „Usuń” → pasek → „Cofnij” → ten sam odcisk |
| 5 pytanie po spotkaniu | `topic_read_test`: para obecna w całości — jej kopie raz, na miejscu pierwszej z nich, przed tematami każdej osoby, w kolejności spotkania; jedna osoba z pary — jej tematy, wspólny jako jedno `id`; bez otwartych tematów, bez osób i spotkanie jutro — bez pytania, dziś i wczoraj — z pytaniem · `topic_screens_test` (#13a): **spotkanie jest w bazie, gdy pytanie stoi**; „Testyna i Przykładek” nad wspólnym tematem, potem tematy osób; „Odhacz omówione” wyłączony bez wyboru; **10 s bez odpowiedzi — arkusz zostaje**; jeden kafelek → „Odhaczysz 1 temat” → wynik `TopicsDiscussed` (1 temat, obie kopie omówione, reszta otwarta); „Dalej” → `true`, „wstecz” → nic nie omówione; bez otwartych tematów — panel #13 z „Dalej” i zamknięcie po czasie · `start_screen_test`: „Odhaczono 2 tematy.” → „Cofnij” → „Tematy wróciły do otwartych.”, oba otwarte · emulator: 12 kafelków przy 360 dp i 200 %, „Dalej” i przycisk na ekranie (krok 0) |
| 6 para w czasie bycia parą | `topic_writer_test`: dopisanie u osoby w parze — dwie kopie z jednym `created_at`; poprawka kopii znalezionej po dawnym tekście, nic poza nimi; odhaczenie i usunięcie z kopią; po rozłączeniu nic już nie idzie do drugiej osoby · `topic_screens_test`: „Zmiana dotyczy też pary: …”, poprawka zmienia obie |
| 7 łączenie pary | `pair_topics_test`: `topicsToCopy`; „Osobno” — sam wiersz pary, „Cofnij” → ten sam odcisk; „Połącz tematy” — brakujące otwarte w obie strony, z chwilą połączenia, bez `legacy_id`, z „kiedy”, omówione nie, potem 0 : 0; „Cofnij” zabiera kopie tylko nietknięte (zmieniona → odmowa bez zapisu); przerwanie po parze albo po kopiach → ten sam odcisk · `topic_screens_test`: okno #R21 („ma 1 temat, którego nie ma …”), dotknięcie obok — nic, „Połącz tematy” → kopie, „Cofnij” → ten sam odcisk; bez tematów do skopiowania okna nie ma (testy ISSUE-013 łączą bez niego) |
| 8 rozłączenie pary | `pair_topics_test` (krok 0, zachowany): z każdej strony i dla każdej decyzji podział = algorytm starej przepisany krok po kroku, mieszane decyzje też, `restorePair` → **ten sam odcisk**; tematy z czasu pary dla obu stron, kopie z chwili łączenia (2), obca osoba i para odrzucone; przerwanie po tematach, łączach, parze → ten sam odcisk · `topic_screens_test`: #R22 zamiast okna, domyślnie „Oboje” (zaznaczone), zdanie o kopiach (1), ✕ nic nie zmienia, „Usuń” przy jednym → para i ten temat znikają, kopia sprzed połączenia też, temat sprzed zostaje u właścicielki → „Cofnij” → ten sam odcisk; bez tematów z czasu pary — okno #R13 ze zdaniem o kopiach |
| 9 ponowny import | `topic_writer_test` i `pair_topics_test` na zaimportowanej wymyślonej kopii: odmowa i nic się nie zmienia po usunięciu, odhaczeniu, powrocie, poprawce, dopisaniu (wpis spoza kopii), rozłączeniu z podziałem i połączeniu z kopiami (wpisy spoza kopii); po „Cofnij” usunięcia, odhaczenia, powrotu, rozłączenia i połączenia — przechodzi |
| 10 bramka „Dotyka danych” | `tool/topic_check.dart` na prawdziwej kopii — niżej; `test/tool/topic_check_test.dart`: wszystkie „OK” na dwóch wymyślonych kopiach i **w wyniku nie ma ani jednego tekstu kopii** (całe słowa), `--counts` — same liczby; zepsuta kopia → `false`. Pełna wymyślona kopia (141 tematów, 18 par) — `dart run`, wszystkie „OK” (w `flutter test` trwałaby ok. 8 min) |
| 11 wygląd i dostępność | `expectTouchAndContrast` na ekranie osoby z #R17 i rozwiniętym #R19, `androidTapTarget` / `labeledTapTarget` / `textContrast` na #R18 z kafelkami „kiedy”, #R22 i #13a — w jasnym i ciemnym · 360 dp i 200 %: ekran osoby i #R22 bez przelania, #13a z „Dalej” i „Odhacz omówione” na ekranie · czytnik: „Zapisane. 3 osoby · 1 aktywność · dziś. Omówiliście któryś temat? 3 otwarte tematy.”, kafelek „…, Testyna Wymyślińska i Przykładek Zmyślony, w lipcu 2027”, #R22 „Komu zostaje: …, Oboje” zaznaczone · przegląd `ui`: kontrast nowych par z tokenów (niżej), zrzuty jasne, ciemne i 200 % |

### Data gate — real copy
`dart run tool/topic_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, **exit 0**; skrypt wypisuje same liczby:
- odcisk po imporcie **`a27902c2d1f15ef1`** — zgodny z odciskiem tej kopii; tematy **141** (otwarte 123, omówione 18), pary 18; liczby kroku 0 bez
  zmian (*Dev report*);
- **każdy temat (141) usunięty i przywrócony** — tylko on, kopia u pary (98 razy) i ich łącza, „Cofnij” → ten sam odcisk: 141 z 141 (14,3 s);
- **każdy otwarty (123) odhaczony i cofnięty** — chwila omówienia tylko jemu i kopii (86 z kopią): 123 z 123; **każdy omówiony (18) wrócił
  do otwartych i cofnięty**: 18 z 18;
- **każda para (18) rozłączona z obu stron, z każdym podziałem** (144 rozłączenia) — wiersz pary, tematy według podziału i kopie sprzed
  połączenia, omówione, osoby i spotkania zostają, „Cofnij” → ten sam odcisk: 144 z 144; przy „Oboje” znika 20 kopii sprzed połączenia;
- **każda para połączona ponownie z „Połącz tematy”** (22 kopie) i „Cofnij” → odcisk sprzed; potem para przywrócona → odcisk po imporcie: 18 z 18;
- **pytanie po spotkaniu** na 205 spotkaniach z ostatniego roku: z pytaniem **195**, kafelków 1153 — każdy to otwarte tematy osób ze spotkania,
  temat pary raz; odhaczenie i „Cofnij” → ten sam odcisk: 195 z 195; spotkanie jutro — bez pytania;
- strażnik importu: odmawia i nic nie zmienia po usunięciu, odhaczeniu, powrocie, rozłączeniu z podziałem, połączeniu z kopiami, dopisaniu
  (wpis spoza kopii) i poprawce; po „Cofnij” przechodzi z odciskiem jak po imporcie;
- dopisanie (osoba bez pary — jeden wiersz i łącze; w parze — z kopią), poprawka bez zmian nic nie pisze, poprawka zmienia tylko temat i kopię:
  10 z 10;
- **plik kopii nietknięty** (SHA-256 przed i po: `0a2263a576cdbc3c…`).

Przerwanie w połowie: każda operacja i każde „Cofnij” to jedna transakcja — testy z przerwaniem po każdym kroku (`afterStep`) zostawiają
odcisk sprzed zmiany; spotkanie zapisuje się przed pytaniem (test). Schemat, import, porównanie, kopia i odtworzenie bez zmian — migracja,
migawka i odtworzenie nie dotyczą.

### Privacy
- Manifest wydania (`aapt dump permissions`): bez `INTERNET` — `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`,
  `FOREGROUND_SERVICE`, jak dotąd. Bez nowych bibliotek. Rozmiar wydania **60,2 MB** (ISSUE-014: 59,8 MB).
- `adb logcat -d` po całym przejściu na emulatorze (22 tys. linii, 326 z aplikacji): **0** wymyślonych imion i tematów w liniach aplikacji
  (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład- szukane wprost; trafienia tylko w systemowym wyborze pliku). Log skasowany.
- Testy, zrzuty, skrypt i wymyślone kopie: wyłącznie wymyślone osoby i tematy; teksty tematów `--showcase` zaczynają się od wymyślonego rdzenia
  (lista blokady łapie pierwsze słowa prawdziwych tematów).

### Fixes during qa
- **`dev`, z przeglądu `ui`:** U1 — „Dalej” w pasie #13a z nakładką przycisku tekstowego 6 % / 4 % zamiast domyślnych 10 % / 8 % (z rozbłyskiem
  4,32 → 4,86 w jasnym) · U2 — „Bez daty” także przy etykiecie spoza formatu starej · U3 — twarde spacje: „…, a [osoba] — 1.” w #R21 i nagłówek
  pary w #13a; podsumowanie „6 osób · …” już je miało (fałszywy alarm przeglądu) · U4 — kafelki #R22 do dwóch linii.
- **`dev`, z testów:** „O czym porozmawiać?” i „Odhaczysz / Odhaczono N tematy” z twardą spacją (test twardych spacji, wzór podsumowań
  aplikacji) · skrypt bramki: po połączeniu bez tematów do skopiowania import odmawia zdaniem o zmianie, nie o wpisach spoza kopii.
- **Testy z *Dev report*:** `write_fake_copy_test` przepuszcza etykiety „kiedy” w formacie starej; dwa testy ISSUE-013 przewijają do
  „Zmień grupy” pod nową sekcją tematów.
- Przegląd `ui` przyjął odstępstwa `dev` 3, 4, 6 (wpisane w [[osoba]] i [[nowe-spotkanie]]) i pięć rzeczy zbudowanych inaczej niż w specyfikacji
  (#13a bez zamykania przeciągnięciem, pas do czterech linii przy 200 %, „Wybierz też miesiąc.”, „kiedy” w #R19a, okno usunięcia skraca do 60 znaków);
  1, 2, 5 — bez wpisu (kod, nie ekran).

### Stop #2 — author
Emulator z wymyśloną kopią `--showcase` (świeżo wczytaną); zrzuty jasne, ciemne i 200 % z przeglądu.
- **2026-12-18, autor: „Ok”** — przepływ, tempo i wygląd przyjęte. Pytanie o D2 szło razem z krokiem 2 (pytanie po 195 z 205 spotkań
  z ostatniego roku, „Dalej” to jedno dotknięcie więcej): **Q-a zostaje bez zmian**.

### Not checked live
- TalkBack na głos (drzewo dostępności i etykiety sprawdzone testami i `uiautomator`; czytnik na żywo — na telefonie autora, ISSUE-022).
- Ekran na telefonie autora (360 dp, prawdziwy TalkBack, klawiatura ekranowa w arkuszu tematu) — do sprawdzenia po instalacji (ISSUE-022).
- Klawiatura fizyczna: fokus na wierszach tematów, kafelkach #13a, „kiedy” i #R22.
- Czas pasków „Cofnij” bez usługi dostępności (usługa była włączona dla `uiautomator`; reguła i czas bez zmian od ISSUE-010).
- Zrzuty ciemne #R19a, #R21 i paska na starcie; temat na 300 znaków na żywo (kod i testy łamania sprawdzone).
