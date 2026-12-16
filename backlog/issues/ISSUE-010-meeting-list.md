---
title: "ISSUE-010 — Lista spotkań: szukanie, poprawianie, usuwanie z „Cofnij”"
type: issue
stage: 2
priority: MUST
created: 2026-12-16
updated: 2026-12-16
---

# ISSUE-010 — Lista spotkań: szukanie, poprawianie, usuwanie z „Cofnij”

## Scope
Drugi krok drogi z [[PROJECT_BRIEF]] (*„po latach szybko wracasz do tego, kto był, co się działo”*): **lista wszystkich spotkań** otwierana
z ekranu startowego, **szukanie po nazwie i po osobie**, **szczegóły spotkania**, **poprawianie** (nazwa, dzień, waga, osoby, aktywności)
i **usuwanie z „Cofnij”**. W dzienniku jest 1029 spotkań od 2006 roku ([[RECON]]), więc lista musi być płynna, a szukanie znaleźć spotkanie
sprzed lat w kilku dotknięciach.

**To pierwsze zadanie, które zmienia i usuwa rekordy z importu.** Dotyka danych: usuwanie przechodzi bramkę „Dotyka danych”
([[DEFINITION_OF_DONE]]), a poprawianie otwiera lukę strażnika ponownego importu ([[ISSUE-009-quick-add]] → *Technical Notes*). Co następne
wczytanie kopii robi z poprawionym albo usuniętym spotkaniem, rozstrzyga autor na stopie #1.

**Do ISSUE-023 autor dalej wpisuje i poprawia spotkania tylko w starej aplikacji.** Ekran powstaje teraz, na telefon trafia w ISSUE-022.

## Acceptance Criteria
- [x] **Lista:** wszystkie spotkania od najnowszego, z dniem; układ (grupowanie po latach i miesiącach albo inne) według specyfikacji `ui`.
      Płynna przy 1029 spotkaniach i więcej (sprawdzone na emulatorze w buildzie profile). Wejście z ekranu startowego.
- [x] **Szukanie po nazwie i osobie** („gotowe, gdy” z tabeli): spotkanie sprzed lat znalezione po fragmencie nazwy **i** po osobie (imię,
      nazwisko, ksywka), bez wielkości liter i z polskimi znakami jak w „Nowym spotkaniu” ([[ISSUE-009-quick-add]] → reguły szukania).
      Liczba dotknięć do spotkania sprzed lat policzona na emulatorze. Brak wyników mówi, czego szukano.
- [x] **Szczegóły spotkania:** nazwa, dzień, waga, osoby, aktywności i notatki (do odczytu). Spotkanie bez osób z importu (17 w kopii) pokazane
      bez błędu.
- [x] **Poprawianie według reguł zapisu** ([[data-model]] → *Rules that are not tables*): nazwa, dzień, waga, osoby, aktywności — w jednej
      transakcji; `updated_at` = teraz, `created_at` i `legacy_id` bez zmian; nic poza tym spotkaniem się nie zmienia; aktywności, których
      ekran nie pokazuje do wyboru, nie giną po cichu przy zapisie (*Technical Notes*). Przerwany zapis nie zostawia połowy zmiany.
- [x] **Usuwanie z „Cofnij”:** usunięcie w jednej transakcji zabiera spotkanie z jego notatkami i łączami do osób, aktywności i zdjęć; osoby
      i aktywności zostają. „Cofnij” przywraca te same wiersze z tymi samymi `id` — **odcisk danych po „Cofnij” jest ten sam co przed usunięciem**.
      **D3 = U1:** okno „Usunąć spotkanie?” przed usunięciem, pasek „Cofnij” przez 4 s (przy czytniku nie znika sam).
- [x] **Ponowny import po poprawce albo usunięciu:** następne wczytanie kopii nie cofa po cichu poprawki ani nie przywraca po cichu usuniętego
      spotkania — **D4 = (a), stop #1 2026-12-16:** po każdej zmianie w nowej aplikacji od ostatniego importu wczytanie odmawia i nic
      nie zmienia (test); usunięcie cofnięte „Cofnij” nie jest zmianą; start przypomina, że do przejścia wpisuje się i poprawia w starej.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii — usunięcie i „Cofnij” dają ten sam odcisk, liczby kontrolne przed i po
      zgodne z oczekiwanymi; skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta listę,
      wyniki szukania, przyciski i pasek „Cofnij” po polsku · tekst 200 % bez ucinania · pasek „Cofnij” nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Dopisywanie i poprawianie notatek** → ISSUE-011; tu notatki tylko do odczytu, a poprawianie spotkania ich nie zmienia.
- **Osoby** (lista, szczegóły, spotkania jednej osoby, ksywki) → ISSUE-012 · **zakładanie par i grup** → ISSUE-013 · **drzewo aktywności,
  ikony, scalanie** → ISSUE-014.
- **Wspólna historia** (osoby, para, grupa, „co najmniej N z M”) → ISSUE-019; tu szukanie po jednej osobie.
- **Kosz** — odzysk usuniętego spotkania po dniach; po pasku „Cofnij” zostaje odtworzenie stanu z kopii (stany z 30 dni, [[ISSUE-007-restore]]).
- **Zdjęcia przy spotkaniu** → ISSUE-017; usuwanie zabiera łącza do zdjęć, ale ekran ich nie pokazuje.
- **Zrzuty w README** → ISSUE-034, po tym zadaniu.
- **Zmiana schematu bazy:** schemat v1 ma wszystkie pola; spotkanie usuwa się naprawdę, bez kolumny „usunięte” (*Technical Notes*).
- **Ekran na telefonie autora** → ISSUE-022.

## Technical Notes
- **Import dziś** (`lib/import/importer.dart`): jedna transakcja kasuje **wszystko**, co zapisał poprzedni import, i zapisuje kopię od nowa.
  Strażnik `recordsMadeInThisApp` odmawia tylko przy rekordach bez `legacy_id` i przy zdjęciach. **Poprawka spotkania z importu** (ma
  `legacy_id`) zniknęłaby więc przy następnym wczytaniu bez odmowy, a **usunięte spotkanie z importu** wróciłoby. To samo dotyczy notatek
  dopisanych do spotkań z importu (ISSUE-011). Dziś import ma tylko nową kopię — nie wie, co wpisał poprzedni import, więc nie odróżni zmiany
  w nowej aplikacji od zmiany w starej. Wyjście do rozstrzygnięcia w planie: decyzja autora na stopie #1, w duchu D4 z [[ISSUE-009-quick-add]]
  (tam: odmowa).
- **Obudzony pomysł z *Parked*:** jeśli zmieni się komunikat odmowy importu, budzi się wiersz „twarde spacje w komunikatach … liczba w zdaniu
  odmowy importu” ([[BACKLOG]] → *Parked*) — pytanie na stopie #1, czy wchodzi.
- **Usuwanie i „Cofnij” — wzór Grobinga** ([[PROJECT_BRIEF]] §2: „Grobing ma … cofanie usunięcia”): ADR-022 Grobinga i
  `grobing-code/lib/data/deletion.dart` (przeczytane 2026-12-16). Usunięcie kasuje wiersze w jednej transakcji i **zwraca migawkę** usuniętych
  wierszy z ich `id`; „Cofnij” wstawia ją z powrotem w jednej transakcji, rodzice przed dziećmi, przez drift (ekrany i kopia w tle to widzą);
  odcisk po „Cofnij” = odcisk przed usunięciem. Pasek „Cofnij” w Grobingu: 4 s (decyzja autora K2), przy czytniku nie znika sam; Flutter
  3.41 trzyma pasek z akcją, więc czas trzeba podać jawnie. Bez zmiany schematu. Odrzucone tam: kosz z kolumną `deleted_at` (filtr w każdym
  zapytaniu, migracja) i tabela kosza. **Inaczej niż w Grobingu:** kopia Friendsheeta trzyma stany z 30 dni ([[ADR-004-backup-format-and-history]]),
  więc pomyłka zauważona po pasku jest do odzyskania odtworzeniem, nawet gdy kopia w tle zapisała już stan po usunięciu.
- **Klucze obce bez kaskady** (`lib/data/database.dart`): usunięcie spotkania musi samo zabrać `notes`, `meeting_persons`,
  `meeting_activities` i `meeting_media`, dzieci przed rodzicem. Klucze obce są włączone, więc pominięta tabela kończy się błędem,
  a nie osieroconymi wierszami.
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-16 — `meetings_list_provider.dart`,
  `meetings_list_screen.dart`, `meeting_card.dart`, `meeting_detail_screen.dart`, `meeting_detail_provider.dart`, `add_meeting_provider.dart`,
  `meeting_repository.dart`, `app_pl.arb`). Własnymi słowami; **(→)** znaczy, że nowa aplikacja robi inaczej, i mówi dlaczego:
  - **Lista „Moje spotkania”:** pogrupowana po latach i miesiącach, od najnowszych; rozwinięte na starcie: bieżący miesiąc i ostatni wcześniejszy
    miesiąc ze spotkaniami. Karta: nazwa, data, liczba uczestników (ostrzeżenie przy braku), waga, liczba notatek. Pusta lista: „Brak spotkań —
    dotknij +, aby dodać pierwsze!”.
  - **Szukanie:** tylko po **nazwie spotkania**, fragment w dowolnym miejscu, bez wielkości liter; działa od **3 znaków** i wtedy lista robi się
    płaska. „Brak wyników dla »…«”. **(→)** Także po osobie („gotowe, gdy” z tabeli); reguły dopasowania osoby i zwijanie polskich znaków jak
    w „Nowym spotkaniu”. Próg 3 znaków i układ wyników — decyzja `ui`.
  - **Szczegóły:** nazwa, data, waga · ostrzeżenie „bez uczestników” · uczestnicy · aktywności — **tylko liście drzewa**: rodzic zapisany obok
    dziecka jest ukryty · notatki (dopisywane i poprawiane tutaj — u nas ISSUE-011) · przycisk „Edytuj”.
  - **Poprawianie:** ten sam ekran co dodawanie, wypełniony; te same reguły (nazwa, osoby, aktywności wymagane); `updatedAt` = teraz.
    Wybrane aktywności pokazuje tylko spośród „do wyboru”, a identyfikatory rodziców trzyma w zapisie bez pokazywania. **(→)** Wymóg „co
    najmniej jedna osoba” przy poprawianiu spotkania bez osób z importu — decyzja w planie (stara zmusiłaby do dodania osoby, żeby poprawić
    samą nazwę). **(→)** Aktywność, której nie ma wśród „do wyboru”, a jest w spotkaniu z importu, nie może zniknąć przy zapisie poprawki tylko
    dlatego, że ekran jej nie pokazał.
  - **Usuwanie:** ikona kosza na szczegółach → okno „Usuń spotkanie · Czy na pewno chcesz usunąć to spotkanie? Tej operacji nie można cofnąć.”
    → usunięcie bez cofania. Osoby i aktywności zostają. **(→)** „Cofnij” według wzoru Grobinga (wyżej); czy zostaje też okno — decyzja `ui`
    i autora.
- **Dzień i chwile** ([[ADR-002-meeting-day-and-instants]]): dzień spotkania to data kalendarzowa; `updated_at` w UTC z mikrosekundami.
- **Ścieżka zapisu z ISSUE-009** (`lib/meetings/meeting_writer.dart`, `search.dart`, `suggestions.dart`): walidacja przed pierwszym zapisem,
  jedna transakcja, rodzic zaraz po dziecku, szukanie osób ze zwijaniem znaków — punkt wyjścia dla poprawiania i szukania.
- **Dane osobowe:** makiety, testy i zrzuty wyłącznie z wymyślonymi osobami z jawnie zmyślonych rdzeni (`personal-data.md`). Przejście na
  prawdziwej kopii wypisuje tylko liczby i odcisk.
- **Ustawienia poza bazą:** `backup.json` leży obok bazy, nie w niej, żeby nie zmieniać odcisku danych ani schematu
  (`lib/backup/backup_settings.dart`). Ten sam wzór pasuje do zapamiętania stanu po imporcie (plan → D4).

## Implementation plan
> `planning`, 2026-12-16 (auto-flow, po `ui`). Specyfikacje: [[lista-spotkan]], [[spotkanie]], [[nowe-spotkanie]] → *Edit mode*,
> [[ekran-startowy]] → *ISSUE-010*; [[style]] v1.7 (rola *pasek komunikatu*). Makieta (katalog sesji; przy zamknięciu do
> `_prototypy/lista-spotkan/`): `file:///C:/Programowanie/Friendsheet/_prototypy/lista-spotkan/makieta-lista-spotkan.html` (przeniesiona przy zamknięciu).
> **Schemat v1 bez zmian.** Zadanie **dotyka danych** (usuwanie, zmiana rekordów z importu, strażnik importu) — bramka „Dotyka danych”
> obowiązuje (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Gdzie jest lista** — O1 w [[lista-spotkan]] | **E2:** lista jest na ekranie startowym, pod nazwą, liczbą spotkań i przypomnieniem; „Nowe spotkanie” przy dole; szukanie to 1 dotknięcie od otwarcia aplikacji · **E1:** osobny ekran „Spotkania”, na starcie przycisk „Spotkania · 1029”; start zostaje jak dziś, każde szukanie +1 dotknięcie | **E2.** Ostatnie spotkania widać od razu (także to, które właśnie zapisałeś), a spotkanie sprzed lat to 3 dotknięcia i 2 wpisywania zamiast 4 · 2. W etapie 4 scena stanie nad listą |
| D2 | **Układ listy** — O2 | **L1:** jedna oś czasu od najnowszego, nagłówki miesięcy przyklejone u góry, przy przewijaniu suwak z dymkiem roku · **L2:** lata zwijane jak w starej (rozwinięte bieżący i poprzedni), w środku nagłówki miesięcy | **L1.** Czytasz jak dziennik; w przeszłość prowadzi szukanie albo suwak, bez rozwijania. L2, gdy chcesz widzieć listę lat z liczbami |
| D3 | **Usuwanie** — O3 w [[spotkanie]] | **U1:** ⋮ → „Usuń spotkanie” → okno „Usunąć spotkanie? … zniknie razem z 2 notatkami. Osoby i aktywności zostają” → lista z paskiem „Cofnij” przez 4 s · **U2:** bez okna, pasek „Cofnij” przez 8 s. W obu: przy czytniku ekranu pasek nie znika sam; po pasku zostaje odtworzenie z kopii (stany z 30 dni) | **U1** — jak w Grobingu, który zatwierdziłeś (ADR-022, 4 s). Usuwanie jest rzadkie, a pasek łatwo przeoczyć; okno mówi, ile notatek zniknie |
| D4 | **Co następne wczytanie kopii robi po poprawce albo usunięciu w nowej aplikacji.** *Przed czym się chronimy:* przed tym, że wczytanie kopii **po cichu** cofnie Twoją poprawkę albo przywróci usunięte spotkanie, a Ty się o tym nie dowiesz. Dziś tak by się stało: import kasuje wszystko i zapisuje kopię od nowa, a strażnik widzi tylko nowe wpisy | **(a) odmowa po każdej zmianie:** po udanym imporcie aplikacja zapamiętuje odcisk danych w pliku obok bazy; przy następnym wczytaniu, jeśli dane się zmieniły (poprawka, usunięcie, nowe spotkanie, później też notatka), wczytanie się nie zaczyna: „w aplikacji są zmiany, których nie ma w żadnej kopii — import by je cofnął”. Usunięcie cofnięte „Cofnij” nie liczy się jako zmiana. Wyjście: odtworzenie stanu sprzed zmiany. Koszt: mały — plik, porównanie, testy · **(b) ostrzeżenie i wybór:** ten sam zapis, ale zamiast odmowy okno „Wczytanie cofnie zmiany zrobione w tej aplikacji (zostaną w kopii zapasowej)” i „Wczytaj mimo to”. Koszt: jak (a) plus okno; zmiana przepada, jeśli klikniesz z rozpędu · **(c) jak dziś:** import cofa po cichu. Koszt: zero; łamie zasadę „danych nie wolno zgubić” bez słowa | **(a).** To przedłużenie D4 z [[ISSUE-009-quick-add]], na które się zgodziłeś: do przejścia prawdą jest stara aplikacja, a nowa trafi na telefon dopiero w ISSUE-022. Odmowa niczego nie kasuje, a przy okazji zamyka tę samą lukę dla notatek (ISSUE-011). Przypomnienie na starcie powie: „Do przejścia wpisuj i poprawiaj spotkania w starej aplikacji…” |
| D5 | **Obudzony pomysł z *Parked*** — twarde spacje w komunikatach `lib/import/` i `lib/backup/` oraz liczba w zdaniu odmowy importu zamiast „— 7 razy” | **(a) tylko komunikaty odmowy importu**, które to zadanie i tak przepisuje (D4): twarde spacje i „w aplikacji jest 7 wpisów, których nie ma w żadnej kopii…” · **(b) cały wiersz z *Parked*:** wszystkie komunikaty kopii i importu na ekranach · **(c) nic** — zostaje w *Parked* | **(a).** Przepisujemy te zdania i tak; reszta komunikatów kopii to inne ekrany i osobny przegląd. Wiersz w *Parked* zostaje dla reszty |

**Stop #1 — 2026-12-16, autor: „tak, plan z rekomendacjami”** → D1 = E2 (lista na starcie), D2 = L1 (oś czasu z suwakiem), D3 = U1
(okno + „Cofnij” 4 s), D4 = (a) odmowa po każdej zmianie, D5 = (a) tylko komunikaty odmowy importu.

Bez decyzji, do wiadomości: drugi obudzony pomysł (etykieta nieaktywnej strzałki wstecz) dotyczy „Stanu danych”, „Konfiguracji kopii”
i „Odtwórz z kopii” — tych ekranów to zadanie nie zmienia.

### What you will see after this task
Przy D1 = E2 i D2 = L1: po otwarciu aplikacji pod nazwą i liczbą spotkań stoi pole „Szukaj: nazwa albo osoba”, a pod nim Twoje spotkania
od najnowszego, z nagłówkami miesięcy; w każdym wierszu nazwa, dzień, liczba notatek i kto był. Wpisujesz „tes” — na górze osoby, dotykasz
Testyny i widzisz tylko jej spotkania; dopisujesz „plan” i jest planszówka sprzed lat. Dotknięcie spotkania otwiera szczegóły: dzień tygodnia
i „11 lat temu”, osoby (dotknięcie → lista ich spotkań), aktywności, notatki do czytania. „Popraw” otwiera znany ekran dodawania, wypełniony;
„Zapisz zmiany” działa po zmianie. ⋮ → „Usuń spotkanie” → okno → lista z ciemnym paskiem „Usunięto „…”. Cofnij”. **Do ISSUE-023 poprawiasz
spotkania w starej aplikacji** — przy D4 (a) zmiana tutaj zatrzyma następne wczytanie kopii.

### Technical choices (not for decision)
- **Odczyt listy** — `lib/meetings/meeting_list.dart`: jedno odczytanie spotkań z osobami (w kolejności) i liczbą notatek, w pamięci (ok.
  1029 wierszy, jak szukanie osób w ISSUE-009 — bez zapytania na każdą literę); czytane od nowa po powrocie z każdego ekranu. Szukanie
  w `lib/meetings/search.dart`: nazwa spotkania (słowa gdziekolwiek, zwinięte znaki) i osoby z liczbą spotkań — te same `fold` i etykiety
  (`shortName`) co „Nowe spotkanie”.
- **Poprawka** — `updateMeeting(db, id, MeetingEdit, {now, afterStep})` w `lib/meetings/meeting_writer.dart`: walidacja przed pierwszym
  zapisem (nazwa, waga, dzień; osoby i aktywności wymagane tylko, gdy spotkanie je miało — E-b; **dodane** aktywności muszą być „do wyboru”,
  pozostawione — nie), potem **jedna transakcja**, która pisze **tylko zmienione części** (E-d): nazwa, dzień, waga i `updated_at` jednym
  `UPDATE`; łącza osób przepisane tylko, gdy lista się zmieniła; łącza aktywności — tylko gdy widoczna lista się zmieniła, z rodzicem po
  dziecku; nowe osoby i aktywności jak w `saveNewMeeting`. `created_at`, `legacy_id` i notatki nietknięte. Ukryty rodzic: ta sama funkcja
  dla szczegółów i trybu poprawiania.
- **Usuwanie z migawką** — `lib/meetings/deletion.dart`, wzór Grobinga `lib/data/deletion.dart` (ADR-022): `deleteMeeting` w jednej
  transakcji usuwa `notes`, `meeting_persons`, `meeting_activities`, `meeting_media`, potem `meetings` i zwraca migawkę wierszy z ich `id`;
  `restoreDeletion` wstawia je z powrotem rodzicami naprzód, przez drift (ekrany i kopia w tle słyszą zmianę). Bierzemy klasę migawki
  i kolejność tabel; części o grobach, osobach i plikach zdjęć nie ma.
- **Pasek „Cofnij”** — `lib/app/undo_bar.dart` według Grobinga `lib/app/widgets/deletion.dart`: czas podany jawnie (Flutter 3.41 trzyma pasek
  z akcją), `persist` przy czytniku, „Czas na działanie” przez nową metodę kanału Androida `recommendedTimeout`
  (`AccessibilityManager.getRecommendedTimeoutMillis`, wzór: Grobing `external_link.dart`). Motyw: `snackBarTheme` i role
  `inverseSurface` / `onInverseSurface` / `inversePrimary` z [[style]] v1.7.
- **Strażnik importu (D4 a)** — `lib/import/import_record.dart`: po udanym imporcie odcisk danych (`readDataState`) zapisany do `import.json`
  obok bazy, **atomowo** (plik tymczasowy, potem zmiana nazwy). Przed importem: baza niepusta i (brak zapisu albo inny odcisk) → odmowa
  bez zmian w bazie. `recordsMadeInThisApp` zostaje — daje dokładniejszy komunikat z liczbą. Pusta baza — import bez warunku.
  `tool/import_check.dart` (baza w pamięci) jawnie bez zapisu. **Skutek na przyszłość:** zmiana schematu przed ISSUE-023 (ISSUE-017 —
  zdjęcia) zmieni odcisk, więc jej migracja musi przeliczyć zapis, gdy przed migracją się zgadzał — `docs` dopisze to do wiersza ISSUE-017.
- **Ekrany** — `lib/app/meeting_list.dart` (pole, filtr osoby, lista; przy E2 część startu), `lib/app/meeting_screen.dart` (szczegóły),
  `lib/app/new_meeting_screen.dart` z trybem poprawiania (parametr ze spotkaniem do poprawy), `lib/app/start_screen.dart` (D1),
  `lib/app/polish.dart` (odległość w czasie, dzień tygodnia). Lista na `CustomScrollView`, nagłówki miesięcy przyklejone (technikę
  rozstrzyga krok 0), własny suwak z dymkiem roku (L1).
- **Bez nowych bibliotek i uprawnień.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą), na emulatorze z wymyślonymi danymi (`tool/write_fake_copy.dart --full`, ok. 1000 spotkań):
   (1) lista z przyklejonymi nagłówkami miesięcy w buildzie profile — przy szybkim przewijaniu od góry do 2006 nakładka wydajności bez
   klatek ponad 16 ms w wątku UI i rastra; (2) pasek z akcją znika po 4 s, a przy włączonym TalkBacku zostaje; (3) `recommendedTimeout`
   zwraca wartość z ustawień. Zrzuty. Któreś nie działa → stop, zanim reszta.
1. **`dev`:** `lib/meetings/` — odczyt listy, szukanie po nazwie i osobie, `updateMeeting`, usuwanie z migawką.
2. **`dev`:** strażnik importu (D4) i komunikaty odmowy (D5).
3. **`dev`:** motyw (pasek), pasek „Cofnij”, kanał czasu.
4. **`dev`:** lista (D1, D2), szczegóły, tryb poprawiania, start, przypomnienie S5.
5. **`dev`:** `tool/edit_delete_check.dart` — sprawdzenie na prawdziwej kopii (bramka, niżej).
6. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 lista | test widżetu: kolejność od najnowszego (zaplanowane na górze, w dniu — ostatnio wpisane), nagłówki miesięcy z liczbą, wiersz bez osób · emulator: ok. 1000 spotkań, nakładka wydajności w buildzie profile (krok 0), suwak z rokiem (L1) albo lata (L2) |
| 2 szukanie | testy `search`: nazwa — słowa gdziekolwiek, zwinięte znaki, bez wielkości liter; osoby — reguły z ISSUE-009, tylko z spotkaniami, najwyżej 3, liczba; filtr osoby i słowo razem · test widżetu: „bez wyników” z tekstem i osobą · emulator: **liczba dotknięć** do wymyślonego spotkania sprzed lat (E2: 3 · 2) |
| 3 szczegóły | test widżetu: osoby w kolejności, ukryty rodzic przy dziecku, notatki w kolejności, „Nikt nie jest wpisany.”, odległość w czasie i dzień tygodnia (testy `polish`: odmiana, przyszłość) |
| 4 poprawianie | testy `updateMeeting`: zmiana nazwy, dnia, wagi, osób, aktywności — **każdy inny wiersz bazy bez zmian** (porównanie tabel wymyślonej kopii); nietknięte łącza zachowują kolejność z importu; `created_at`, `legacy_id`, notatki bez zmian; `updated_at` = teraz; aktywność spoza „do wyboru” zostaje; spotkanie bez osób zapisane bez osób (E-b); „Bez zmian” nic nie zapisuje; **błąd w połowie transakcji → baza bez zmian** (ten sam odcisk) · test widżetu: tryb poprawiania wypełniony, „Zapisz zmiany” po zmianie, „Odrzucić zmiany?” |
| 5 usuwanie z „Cofnij” | testy `deletion`: usuwa spotkanie, jego notatki i łącza, nic więcej (liczby); osoby i aktywności zostają; **„Cofnij” → ten sam odcisk co przed usunięciem**; błąd w połowie → baza bez zmian · test widżetu: okno (U1) z liczbą notatek, pasek 4 s, pasek zostaje przy czytniku |
| 6 ponowny import (D4) | testy: po poprawce, po usunięciu i po nowym spotkaniu import odmawia i nic nie zmienia; po usunięciu i „Cofnij” import przechodzi; pusta baza — przechodzi; brak zapisu przy niepustej bazie — odmowa; zapis po udanym imporcie; przerwany import nie zmienia zapisu |
| 7 bramka „Dotyka danych” | `tool/edit_delete_check.dart` na prawdziwej kopii — *When the task touches data* niżej |
| 8 wygląd i dostępność | `theme_test`: pary paska z [[spotkanie]] w obu trybach · `expectTouchAndContrast` na liście, szczegółach i w trybie poprawiania w obu trybach · emulator: 200 %, drzewo dostępności (nagłówki miesięcy jako nagłówki, liczba wyników ogłaszana, pasek „Cofnij”) |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): usunięcie, „Cofnij” i poprawka to każde **jedna transakcja SQLite** — albo całość,
  albo nic. Usunięcie zabiera tylko wiersze tego spotkania; poprawka pisze tylko zmienione części jednego spotkania. **Zabicie aplikacji
  w czasie paska „Cofnij”** gubi migawkę (jest w pamięci) — spotkanie zostaje usunięte; odzysk przez „Odtwórz z kopii” (stany z 30 dni,
  [[ISSUE-007-restore]]). **Zapis po imporcie:** `import.json` pisany po commicie importu, atomowo. Przerwanie między commitem a zapisem
  zostawia stary zapis → następny import odmawia (strona bezpieczna); wyjście: odtworzenie stanu sprzed tego importu.
- **Schemat:** bez zmian — bez migracji i migawki.
- **Prawdziwa kopia** (bramka): `tool/edit_delete_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/import_check.dart` w [[ISSUE-004-import]]) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym ·
  **każde spotkanie po kolei usunięte i przywrócone „Cofnij” → za każdym razem ten sam odcisk** · usunięcie zabiera dokładnie jego notatki
  i łącza (liczby kontrolne przed i po) · poprawka na próbce spotkań (z notatkami, bez osób, z aktywnością spoza „do wyboru”) zmienia tylko
  ten wiersz i jego łącza — reszta tabel identyczna · strażnik: po poprawce i po usunięciu import tej samej kopii odmawia, a baza zostaje bez
  zmian; po „Cofnij” import przechodzi. **Wypisuje tylko liczby, odciski i „OK / NIEZGODNE”** (`personal-data.md`); wynik trafia do
  *Verification*. Bez emulatora z prawdziwymi danymi — nic tu nie zależy od telefonu.
- **Do ISSUE-023** prawdziwe spotkania wpisujesz i poprawiasz tylko w starej aplikacji; te ekrany na Twój telefon trafią w ISSUE-022.

### Verification steps
**Agent na emulatorze** (wymyślona pełna kopia wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` · krok 0
(wydajność, pasek, czas) · szukanie: „tes” → osoba → „plan” → spotkanie z licznikiem dotknięć · szczegóły (z notatkami, bez osób,
zaplanowane) · poprawka nazwy, dnia, wagi, osoby i aktywności; „Odrzucić zmiany?” · usunięcie z oknem i „Cofnij”; pasek przy TalkBacku ·
import po poprawce: odmowa, liczby bez zmian; po usunięciu i „Cofnij”: import przechodzi · zrzuty stanów z [[lista-spotkan]] i [[spotkanie]]
w jasnym i ciemnym · tekst 200 % · drzewo dostępności · `aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych · przegląd `ui` jako
subagent · **`tool/edit_delete_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** znajdź na emulatorze wymyślone spotkanie sprzed lat po osobie i słowie z nazwy; popraw je; usuń i cofnij.
2. **Tempo:** czy lista przewija się płynnie, a szukanie nadąża za pisaniem?
3. **Wygląd:** zrzuty w jasnym i ciemnym, z paskiem „Cofnij” — czy to dalej D?

### Closing (docs)
- **Kod:** `lib/meetings/` (lista, szukanie, poprawka, usuwanie), `lib/import/` (zapis po imporcie, komunikaty), `lib/app/` (lista, szczegóły,
  tryb poprawiania, start, pasek, motyw, `polish.dart`), kanał Androida (`MainActivity.kt` albo nowy plik), `tool/edit_delete_check.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status; wiersz ISSUE-017: migracja przelicza zapis importu; *Parked*: wynik D5) · `CURRENT_STATE.md`
  (*Until the switch*: poprawiasz też w starej) · `DOC_MAP.md` (wiersze `05_DESIGN/`: `lista-spotkan.md`, `spotkanie.md`) · [[lista-spotkan]],
  [[spotkanie]], [[ekran-startowy]] (warianty po stopie #1) · [[style]] (pomiar paska z `theme.dart`) · [[data-model]] (*Rules that are not
  tables*: poprawka pisze tylko zmienione części, usuwanie z migawką, zapis po imporcie poza bazą).
- **Poza gitem:** makieta → `_prototypy/lista-spotkan/`.
- **`friendsheet-agents`:** skill `pm` mówi o odmowie importu po wpisach z nowej aplikacji (ISSUE-009, D4) — przy D4 (a) także po poprawce
  i usunięciu (R3 z retro 1).

### What this plan does not give
Dopisywania i poprawiania notatek (ISSUE-011) · ekranu osoby (ISSUE-012; osoba prowadzi na razie do listy jej spotkań) · szukania po kilku
osobach i wspólnej historii (ISSUE-019) · szukania w notatkach · kosza na usunięte po dniach · zdjęć (ISSUE-017) · zrzutów w README (ISSUE-034)
· ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-16. Flutter 3.41.1 (przypięty). `flutter analyze` czyste (lib, tool, test), `dart format` bez zmian. **Testy: 483 zielone,
> 7 czerwonych — wszystkie przez zamierzone zmiany tekstów i strażnika** (*For qa*). Testów nie pisałem. Schemat v1 bez zmian, **bez nowych
> bibliotek i uprawnień** (kanał „Czas na działanie” czyta ustawienie systemu, bez uprawnienia).

### What was built
- **`lib/meetings/`** — `meeting_list.dart` (odczyt listy raz: spotkania od najnowszego, osoby w kolejności, liczba notatek; szukanie po nazwie
  — słowa gdziekolwiek, zwinięte znaki; osoby ze spotkaniami według reguł ISSUE-009; etykiety osób liczone raz) · `meeting_details.dart`
  (odczyt jednego spotkania; `shownActivities` ukrywa rodzica zapisanego razem z dzieckiem) · `deletion.dart` (wzór Grobinga ADR-022:
  usunięcie w jednej transakcji zwraca migawkę z `id`, `restoreMeeting` wstawia ją z powrotem w jednej transakcji) · `meeting_writer.dart`
  (`updateMeeting`: walidacja przed zapisem, jedna transakcja, **tylko zmienione części**, osoby i aktywności wymagane tylko, gdy spotkanie
  je miało — E-b, pozostawiona aktywność spoza „do wyboru” przechodzi, dodana — nie; wspólne `_problems`, `_peopleIds`, `_activityIds`)
  · `suggestions.dart` (wydzielone `readPeople`, wspólne dla listy i „Nowego spotkania”).
- **`lib/import/import_record.dart`** — zapis odcisku po imporcie w `import.json` obok bazy (atomowo: plik tymczasowy, potem zmiana nazwy);
  `InMemoryImportMemory` dla narzędzia na PC. **`importer.dart`** — D4 (a): niepusta baza i (brak zapisu albo inny odcisk) → odmowa
  „w aplikacji są zmiany, których nie ma w żadnej kopii — import by je cofnął”; po udanym imporcie zapis odcisku. D5 (a): „w aplikacji jest
  7 wpisów, których nie ma w żadnej kopii — import by je skasował” (liczba w zdaniu, twarde spacje, bez „— 7 razy”). `import_from_document.dart`
  i `data_state_screen.dart` podają `FileImportMemory`; `tool/import_check.dart` bez zmian (baza w pamięci, bez strażnika).
- **`lib/app/`** — `meeting_list_view.dart` (lista na starcie, D1 = E2: pole szukania przypięte, filtr osoby z ✕, podpowiedzi osób, liczba
  wyników, przypięty miesiąc, wiersze 80 dp, szybki suwak z dymkiem roku — D2 = L1) · `meeting_screen.dart` (szczegóły #P1–#P9, okno
  „Usunąć spotkanie?” — D3 = U1) · `undo_bar.dart` (pasek „Cofnij” 4 s, `persist` przy czytniku, „Czas na działanie”; „Zapisano zmiany.”)
  · `accessibility_time.dart` + `AccessibilityTime.kt` (kanał `recommendedTimeout`, wzór Grobinga) · `new_meeting_screen.dart` (tryb poprawiania
  E1–E11) · `start_screen.dart` (lista pod nagłówkiem, S5 „Do przejścia wpisuj i poprawiaj…”) · `theme.dart` (role paska
  `inverseSurface` / `onInverseSurface` / `inversePrimary`, `snackBarTheme`) · `choice_tile.dart` (parametr `selectedIcon` — ✕ filtra) ·
  `polish.dart` (`monthTitle`, `weekday`, `distanceInTime`) · `friendsheet_app.dart` (ekran spotkania i tryb poprawiania).
- **`tool/edit_delete_check.dart`** — bramka „Dotyka danych” na PC (*When the task touches data*): baza w pamięci, same liczby, odciski
  i „OK / NIEZGODNE”. `meeting_writer.dart` i `deletion.dart` nie importują już Fluttera (narzędzie działa w samym Darcie).

### Falsifier (step 0)
Emulator `Medium_Phone_API_36.1`, build profile, ok. 1020 wymyślonych spotkań, 40 szybkich przesunięć w dół i 40 w górę; nakładka wydajności.
Emulator rysuje przez tłumacza OpenGL ES na karcie hosta, więc **raster** jest tu wolny dla każdej listy — liczy się porównanie.

| Technika | UI śr. / maks. (dół · góra) | Raster śr. (dół · góra) | Wynik |
|---|---|---|---|
| grupa na każdy miesiąc (`SliverMainAxisGroup` + `PinnedHeaderSliver`, ok. 240 grup) — pierwszy pomiar | 16,7 / 53,6 | 8,2 | ❌ |
| to samo, etykiety osób liczone raz | 15,2 / 36,7 · 9,2 / 34,5 | 7,2 · 11,8 | ❌ |
| odniesienie: jedna płaska lista, nagłówki w środku, nic nie przypięte | 4,9 / 13,2 · 7,4 / 42,5 | 12,6 · 11,8 | — |
| **zbudowane: jedna płaska lista + miesiąc pierwszego wiersza przypięty pod polem** | **4,3 / 8,1 · 4,8 / 17,0** | 13,3 · 12,1 | ✅ UI |

1. **Lista:** grupy miesięcy kosztowały wątek UI ok. 3× płaskiej listy — odpadły (plan: „technikę rozstrzyga krok 0”). Zbudowana technika
   ma wątek UI na poziomie listy bez przypinania. **Raster ma skoki ponad 16 ms także w odniesieniu** — to emulator, nie technika; liczba
   z telefonu → ISSUE-022. ✅ (UI) / do telefonu (raster).
2. **Pasek „Cofnij”:** bez usługi ułatwień dostępu znika przed 6,8 s; z włączoną usługą (Menu ułatwień dostępu) zostaje — Flutter zgłasza
   wtedy `accessibleNavigation`, jak przy TalkBacku. ✅
3. **„Czas na działanie” = 10 s:** pasek jest po 6,7 s, nie ma go po 12,3 s. ✅

### Deviations from the plan and the specification
1. **Przypięty miesiąc bez „wypychania”** (krok 0): przypięty nagłówek należy do pola szukania i zmienia napis, gdy nagłówek następnego miesiąca
   wjedzie pod pole; nie przesuwa się w górę jak przy grupach. Pierwszy miesiąc nie ma nagłówka w środku listy (pokazuje go pole).
2. **Bez odmiany imion w zdaniach:** liczba wyników „24 spotkania” (osoba stoi w filtrze nad nią), brak wyników z filtrem: „Nic nie pasuje do
   „…” wśród spotkań tej osoby.” — zamiast „z Testyną W.”: polskich imion nie da się odmienić automatycznie. Do poprawy w [[lista-spotkan]] #4.
3. **Przy podpowiedziach osób liczba wyników stoi przy nagłówku „Spotkania · 208”**, nie w przypiętym polu — inaczej „208 spotkań” stało nad
   „Osoby” (emulator).
4. **Pole na górę przy dotknięciu** i zapas pod krótkimi wynikami (jak [[nowe-spotkanie]] #5) — bez tego nagłówek startu zabierał pół miejsca
   nad klawiaturą (emulator). **Osoba z podpowiedzi zostawia pole aktywne**, więc osoba i słowo to 3 · 2 (było 4 · 2 na emulatorze).
5. **„Nowe spotkanie” w dolnym pasku `Scaffold`** (krok 0: pasek „Cofnij” go zasłaniał) i schowany, gdy pole szukania ma fokus (jak makieta).
6. **„Cofnij” w wadze 700** jak każdy przycisk tekstowy (motyw), nie 800 · **nakładka „Cofnij” to kolor działania 10 %** (stała
   `SnackBarAction` Fluttera), nie kolor tła 6 % — pomiar: 6,27 / 5,09 bez rozbłysku. Do przeliczenia przez `ui` z rozbłyskiem.
7. **Nazwa nietknięta zostaje co do spacji:** porównanie bez obcinania; obcinana jest tylko nazwa wpisana (znalezione narzędziem na wymyślonej
   kopii: „poprawka bez zmian” zapisywała 5 z 46 — stara aplikacja nie obcinała spacji, kopia ma takie nazwy).
8. Pliki: `lib/meetings/meeting_list.dart` + `meeting_details.dart` (plan: jeden), widok w `lib/app/meeting_list_view.dart` (plan:
   `lib/app/meeting_list.dart` — ta sama nazwa co w `lib/meetings/`). `importer.dart` bierze `plural` z `lib/app/polish.dart`.
9. **Wiersze listy: czytnik dostaje akcję** (`Semantics.onTap`) — `excludeSemantics` zabierał ją `InkWell` (emulator: wiersze nie były
   „clickable”). **Fokus pola zdejmowany przed otwarciem spotkania** — po powrocie wracał i klawiatura zasłaniała pasek „Cofnij”.
10. **Przypięty miesiąc czyta ułożenie listy dopiero po jej pierwszym ułożeniu** — test odtworzenia złapał odczyt przed (start pod innym
    ekranem).

### Checked on the emulator
`Medium_Phone_API_36.1`, build profile, wymyślone dane (ok. 1020 spotkań; potem `pm clear` i wymyślona pełna kopia). Zrzuty (nietrwałe, poza
repo): `file:///C:/Users/user/AppData/Local/Temp/claude/s/390473335312/scratchpad/shots/`.
- Lista na starcie, przypięte pole i miesiąc, suwak; szukanie „tes” → 3 osoby z liczbą i „ostatnio”, ksywka z dopiskiem, „Spotkania · 208”;
  osoba → filtr „Testowy Testowiak · 24” z ✕, słowo „wiecz” → 5 spotkań, najstarsze z 2015.
- „Wstecz”: ze szczegółów na listę bez klawiatury, potem czyści tekst, potem filtr.
- Szczegóły: dzień tygodnia i „6 lat temu”, „za 4 miesiące” (zaplanowane), „Nikt nie jest wpisany.” / „Bez notatki.”, rodzic ukryty.
- Poprawianie: nazwa ze spacją na początku → „Bez zmian.”, przycisk wyłączony; zmiana nazwy → „Zapisano zmiany.”; zmiana wagi zapisana.
- Usuwanie: okno z liczbą notatek („razem z notatką”), pasek nad „Nowe spotkanie” w jasnym i ciemnym, „Cofnij” → spotkanie na swoim miejscu.
- Tryb ciemny (lista, szczegóły, okno, pasek), tekst 200 % (lista z przypiętym miesiącem, szczegóły).
- Import: przy wpisach z ISSUE-009 — „w aplikacji jest 7 wpisów…” (D5); po `pm clear` import do pustej bazy → `import.json` z odciskiem;
  ponowny bez zmian → przechodzi; po zmianie wagi → „w aplikacji są zmiany, których nie ma w żadnej kopii…” (D4).
- `tool/edit_delete_check.dart` na **wymyślonej** pełnej kopii: 11 × OK (1029 usunięć i „Cofnij”, 46 poprawek, strażnik).

### Not checked by `dev`
- **TalkBack na głos** i pasek przy TalkBacku (sprawdzone z Menu ułatwień dostępu, które Flutter traktuje tak samo).
- Spotkanie z 80 osobami na liście i w szczegółach (wiersz pokazuje trzy kółka i „+N”); notatka z emoji (notatek się tu nie wpisuje).
- Fokus z klawiatury fizycznej na wierszach (nakładka 6 % — *Known gaps* [[style]]).
- Raster na prawdziwym telefonie — ISSUE-022.

### For qa
- **7 czerwonych testów — zamierzone zmiany:** `importer_test` i trzy w `meeting_writer_test` (komunikat D5 z liczbą w zdaniu, `count` = 1),
  `start_screen_test` (S5 „wpisuj i poprawiaj”), `data_state_screen_test` ×2 (komunikat D5; test „błąd w połowie zapisu” wczytuje kopię
  `importCopy` bez zapisu odcisku, więc ekran — już ze strażnikiem — odmawia przed błędem: trzeba przygotować go z zapisem).
- **Bramka na prawdziwej kopii:** `dart run tool/edit_delete_check.dart <kopia>` (ścieżka z `project-config.md`); oczekiwany odcisk po imporcie
  kopii z 2026-12-14 — ten z bramki ISSUE-005/007. Na wymyślonej trwa ok. 30 s.
- **Stan emulatora:** po `pm clear` wczytana wymyślona pełna kopia, potem waga spotkania z 2027-04-17 zmieniona z 1 na 2 → import odmawia (D4).
  Konfiguracji kopii nie ma. Menu ułatwień dostępu włączone (dla `uiautomator`), więc pasek „Cofnij” nie znika sam.
- **Do przeglądu `ui`:** odstępstwa 1–6; przypięty miesiąc bez „wypychania”; tekst #4 i *States* w [[lista-spotkan]].

## Verification
> `qa`, 2026-12-16. Flutter 3.41.1. **`flutter test`: 573 zielone** (490 wcześniejszych, w tym 7 poprawionych pod D4/D5/S5, + 83 nowe)
> · `flutter analyze` czyste · `dart format` bez zmian. **Bramka „Dotyka danych”: przeszła na prawdziwej kopii** (niżej).

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 lista | `meeting_list_test`: od najnowszego, zaplanowane na górze, w jednym dniu ostatnio wpisane pierwsze; osoby w kolejności z zapisu, liczba notatek, miesiąc; etykiety dwóch Testyn („Testyna W.”, „Testyna Z.”) · `meeting_list_view_test`: kolejność wierszy na starcie, „2009-06-12 · 2 notatki”, „bez osób”, nagłówki miesięcy, wiersz dla czytnika jako jeden przycisk · emulator: ok. 1029 wymyślonych spotkań, krok 0 (*Dev report*) |
| 2 szukanie | `meeting_list_test`: nazwa — fragment, wielkość liter, „lzyn” → Łżyna, słowa w dowolnej kolejności; filtr osoby; osoba **i** słowo → spotkanie z 2009; osoby tylko ze spotkaniami, najwyżej 3, ksywka · `meeting_list_view_test`: „tes” → „Osoby” i „Spotkania · N”, osoba → filtr „Testyna Wymyślińska · 3”, pole zostaje aktywne, „plansz” → 1 spotkanie; brak wyników z tekstem i „wśród spotkań tej osoby”; „wstecz” czyści tekst, potem filtr; osoba na szczegółach → lista jej spotkań · emulator: **osoba i słowo w 3 dotknięciach i 2 wpisywaniach** (pole · „tes” · osoba · „wiecz” · spotkanie) |
| 3 szczegóły | `meeting_list_test` (odczyt: kolejność, ukryty rodzic przy dziecku, aktywność spoza „do wyboru” bez dziecka widoczna) · `meeting_screen_test`: „2009-06-12 · piątek · 17 lat temu · waga 5”, osoby po kolei, „Planszówki · Gry” bez wiersza „Gry”, notatki z emoji i polskimi znakami; „Nikt nie jest wpisany.”, „Bez notatki.” bez błędu; „za 4 miesiące” · `polish_test` (miesiące, dni tygodnia, odległość w czasie z odmianą) |
| 4 poprawianie | `meeting_update_test` (12): nazwa, dzień, waga — **każdy inny wiersz dziennika bez zmian**; `updated_at` = teraz, `created_at`, `legacy_id`, notatki bez zmian; nietknięte łącza w kolejności z importu (dziecko, rodzic, dziecko 2, rodzic); nowe łącza od 0; rodzic po dziecku po zmianie aktywności; aktywność spoza „do wyboru” zostaje, dodać jej się nie da; E-b; E-c (6 spotkań: nic nie zapisane, ten sam odcisk); nazwa ze spacją na początku nietknięta; nowa osoba i aktywność; **błąd po każdym z 3 kroków → ten sam odcisk**; złamane reguły → nic nie zapisane · `meeting_screen_test`: „Popraw spotkanie” wypełnione, bez notatki, „Bez zmian.” i wyłączony przycisk, zmiana → zapis → „Zapisano zmiany.” (bez „Zapisane!”), E-b „Brakuje: co”, E11 „Odrzucić zmiany?” |
| 5 usuwanie z „Cofnij” | `deletion_test`: znika spotkanie, 2 notatki, 3 + 4 łącza i łącze zdjęcia — nic więcej, zdjęcie zostaje; **„Cofnij” → odcisk sprzed usunięcia** (każde z 6 spotkań); błąd w połowie → nic; brak spotkania; „Cofnij” przy zajętym `id` → nic · `meeting_screen_test`: okno z „razem z 2 notatkami” / „z notatką” / bez dopisku; „Usuń” oddaje migawkę · `meeting_list_view_test`: lista bez spotkania, „5 spotkań”, „Cofnij” → 6 i ten sam odcisk, „Przywrócono spotkanie.”; „Zostaw” — nic; **pasek znika po 4 s; przy czytniku zostaje po 30 s; „Czas na działanie” 10 s → jest po 7 s, nie ma po 11 s** · emulator: to samo w jasnym i ciemnym |
| 6 ponowny import (D4 = a, D5 = a) | `import_record_test`: import do pustej bazy zapisuje odcisk (bez pliku `.tmp`); bez zmian → przechodzi; po poprawce i po usunięciu → odmowa, nic nie zmienione; po usunięciu i „Cofnij” → przechodzi; niepusta baza bez zapisu → odmowa; nieczytelny zapis = brak; przerwany import nie zmienia zapisu; komunikaty D5 (1, 3, 7, 12, 22) i D4 · `importer_test`, `meeting_writer_test`, `data_state_screen_test`: komunikat D5 z liczbą w zdaniu · `start_screen_test`: S5 „wpisuj i poprawiaj” · emulator: D5 („jest 7 wpisów…”), import do pustej bazy → `import.json`, ponowny bez zmian → przechodzi, po zmianie wagi → odmowa D4 |
| 7 bramka „Dotyka danych” | `tool/edit_delete_check.dart` na prawdziwej kopii — *Data gate* niżej |
| 8 wygląd i dostępność | `theme_test`: pasek komunikatu z palety, napis i „Cofnij” ≥ 4,5 także pod nakładką 10 % i 20 % w obu trybach · `expectTouchAndContrast` (48 dp, etykiety, kontrast, każdy przycisk ma akcję) na liście, z podpowiedziami i z filtrem, na szczegółach i w „Popraw spotkanie”, jasny i ciemny · 200 % bez przepełnienia (lista, szukanie, szczegóły) · emulator: ciemny, 200 % — zrzuty niżej |

### Data gate
`dart run tool/edit_delete_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, wynik — same liczby (kod wyjścia 0):
- odcisk po imporcie **a27902c2d1f15ef1** — ten sam co w bramkach ISSUE-005 i ISSUE-007; spotkania **1029** (64 z notatkami, 17 bez osób — jak [[RECON]]);
- **1029 z 1029**: usunięcie zabiera dokładnie spotkanie, jego notatki i łącza · **1029 z 1029**: „Cofnij” → ten sam odcisk · po wszystkich: liczby jak po imporcie (23,9 s);
- import po usunięciu odmawia i nic nie zmienia · po „Cofnij” przechodzi, odcisk jak po pierwszym imporcie;
- próbka 47 spotkań (20 pierwszych, wszystkie bez osób, 10 z notatkami, 10 z aktywnością spoza „do wyboru” bez dziecka): poprawka bez zmian niczego nie zapisuje **47 z 47** · zmienia tylko to spotkanie i jego łącza **47 z 47** · zostawia `created_at`, `legacy_id`, notatki (i nietknięte aktywności) **47 z 47** · import po poprawkach odmawia;
- **plik kopii nietknięty** (SHA-256 przed = po).
- Przerwanie w połowie: testy z błędem wstrzykniętym po każdym kroku usunięcia (2), poprawki (3) i importu (zapis odcisku bez zmian). Zmiana schematu: nie dotyczy (schemat v1). Odtworzenie na drugim urządzeniu: nie dotyczy — format kopii bez zmian, usunięte spotkanie wraca z kopii jak każdy stan z 30 dni ([[ISSUE-007-restore]]).

### Privacy and release
- Tylko wymyślone osoby w testach (`test/support/meeting_fixtures.dart`: Testyna, Przykładek, Łżyna, Żartomir; nazwiska z rdzeni Wymyśl-, Zmyśl-, Testow-), na zrzutach i w narzędziu (nazwa poprawki „Poprawka N” tylko w bazie w pamięci).
- `logcat` z całej sesji zrzutów (szukanie, szczegóły, poprawianie, usuwanie, „Cofnij”): 352 linie aplikacji i Fluttera, **0 trafień** rdzeni wymyślonych imion i nazw spotkań w całym dzienniku (15 562 linie).
- `aapt` na wydaniu: **bez `INTERNET`**; WAKE_LOCK, ACCESS_NETWORK_STATE, RECEIVE_BOOT_COMPLETED, FOREGROUND_SERVICE (WorkManager, jak od ISSUE-006) i wewnętrzne uprawnienie odbiornika androidx. APK 58,4 MB (ISSUE-009: 57,5 MB).

### Fixes during qa (role `dev`)
- **„Cofnij” w trybie ciemnym:** tekst panelu „Zapisane!” jasnego trybu (#1A6B1D) dawał **4,39:1** pod nakładką samego `SnackBarAction` (10 % koloru działania + rozbłysk) — złapał to nowy `theme_test`. Teraz warga jasnego trybu (#0F5C14): 7,27 w spoczynku, 5,29 przy wciśnięciu. Jasny tryb bez zmian (#9BE68F: 7,95 / 4,92).
- Siedem testów sprzed zadania przepisanych na nowe teksty (D4, D5, S5); test „błąd w połowie zapisu” na „Stanie danych” przygotowuje teraz bazę z zapisem odcisku.

### ui review (subagent, 2026-12-16)
- **Odstępstwa `dev` 1–10 i zmiana `qa` (ciemne „Cofnij”) — przyjęte.** `ui` zapisał je w [[lista-spotkan]] (pole na górę, pole aktywne po
  osobie, liczba bez odmiany imion, „Spotkania · N”, przypięty miesiąc, „Nowe spotkanie” w dolnym pasku, stan „Ta osoba nie ma jeszcze
  spotkań.”), [[spotkanie]] (rola paska, waga 700, nakładka `SnackBarAction`, nowy pomiar: najciaśniej 4,90 w jasnym pod nakładką 20 %),
  [[style]] (v1.8) i [[ekran-startowy]] (*Elements in order*, *Sketch*, *Taps* dla zbudowanego E2); w [[nowe-spotkanie]] E5 — nazwa
  nietknięta co do znaku.
- **Usterki — poprawione w tej samej rundzie (rola `dev`):**
  1. pasek po nieudanym „Cofnij” znikał po 4 s → zostaje do „OK” (`persist`; test: po 30 s jest);
  2. paski z błędami ucinały się przy dużym tekście → bez limitu linii, jedną linię ma tylko „Usunięto „…”.”;
  3. pasek miał rozmyty cień Material 3 → `elevation: 0` („głębia tylko z wargi”; `theme_test`);
  4. „Spotkania · N” przy podpowiedziach nie był ogłaszany → nagłówek z `liveRegion` (test semantyki);
  5. przypięty miesiąc zmieniał napis za wcześnie (te same słowa dwa razy jeden pod drugim) → zmienia się, gdy nagłówek z listy schowa
     się pod polem (emulator, zrzut `sheet-7`);
  6. nazwy ze spacją z importu były wcięte → wyświetlane bez spacji na brzegach (wiersz, tytuł, okno, pasek); zapis bez zmian (test);
  7. przy dużym tekście nazwa w wierszu do trzech linii.
- Czego `ui` nie widział na zrzutach: TalkBack na głos, dymek roku, pusty dziennik, stany błędów, 80 osób, „Nikt nie jest wpisany.” /
  „Bez aktywności.”, okno „Odrzucić zmiany?” — te stany sprawdzają testy widżetów (*Conditions → evidence*).

### Screenshots (made-up data, outside the repo)
`file:///C:/Users/user/AppData/Local/Temp/claude/s/390473335312/scratchpad/review/` — 01 lista (jasny) · 02 „tes” · 03 filtr osoby i słowo · 04 bez
wyników · 05 szczegóły z notatkami · 06 „Popraw spotkanie” · 07 menu ⋮ · 08 okno „Usunąć spotkanie?” · 09 pasek „Cofnij” (jasny) · 10 po
„Cofnij” · 11 lista (ciemny) · 12 szczegóły (ciemny) · 13 pasek „Cofnij” (ciemny) · 14–16 tekst 200 % (lista, szczegóły, poprawianie) ·
po poprawkach przeglądu: `sheet-5` (pasek bez cienia nad „Nowe spotkanie”), `sheet-7` (przypięty miesiąc na granicy marca i lutego).

### Not checked live
- TalkBack na głos i pasek przy TalkBacku — sprawdzone test `accessibleNavigation` i emulator z Menu ułatwień dostępu (Flutter traktuje je tak samo).
- Raster listy na telefonie (na emulatorze skoki ponad 16 ms także w liście odniesienia) — do sprawdzenia po instalacji (ISSUE-022).
- Klawiatura fizyczna: fokus na wierszach listy (nakładka 6 %, *Known gaps* [[style]]).
- Spotkanie z 80 osobami na prawdziwym ekranie — wiersz pokazuje trzy kółka i „+N”, szczegóły to lista wierszy (34 osoby w jednym spotkaniu sprawdzone na emulatorze w ISSUE-009).
- Wygląd i czas listy na telefonie autora — ISSUE-022.

### Stop #2 — author
**„Ok”** (autor, 2026-12-16) — trzy kroki na emulatorze z wymyśloną pełną kopią: przepływ (osoba i słowo w szukaniu, „Popraw”, usunięcie
i „Cofnij”), tempo (przewijanie listy i suwak, szukanie przy pisaniu), wygląd (jasny i ciemny, pasek „Cofnij”).

### Package files (for `docs`)
- **`friendsheet-code`:**
  - nowe: `lib/meetings/meeting_list.dart`, `meeting_details.dart`, `deletion.dart` · `lib/import/import_record.dart` ·
    `lib/app/meeting_list_view.dart`, `meeting_screen.dart`, `undo_bar.dart`, `accessibility_time.dart` ·
    `android/app/src/main/kotlin/com/friendsheet/journal/AccessibilityTime.kt` · `tool/edit_delete_check.dart`
  - zmienione: `lib/meetings/meeting_writer.dart`, `suggestions.dart` · `lib/import/importer.dart`, `import_from_document.dart` ·
    `lib/app/start_screen.dart`, `new_meeting_screen.dart`, `friendsheet_app.dart`, `theme.dart`, `choice_tile.dart`, `polish.dart`,
    `data_state_screen.dart` · `android/app/src/main/kotlin/com/friendsheet/journal/MainActivity.kt`
  - testy nowe: `test/support/meeting_fixtures.dart`, `test/meetings/meeting_list_test.dart`, `deletion_test.dart`,
    `meeting_update_test.dart`, `test/import/import_record_test.dart`, `test/app/polish_test.dart`, `meeting_list_view_test.dart`,
    `meeting_screen_test.dart`
  - testy zmienione: `test/import/importer_test.dart`, `test/meetings/meeting_writer_test.dart`, `test/app/start_screen_test.dart`,
    `data_state_screen_test.dart`, `theme_test.dart`
- **`friendsheet-vault`:**
  - nowe: `backlog/issues/ISSUE-010-meeting-list.md`, `05_DESIGN/lista-spotkan.md`, `05_DESIGN/spotkanie.md`
  - zmienione: `backlog/BACKLOG.md`, `05_DESIGN/ekran-startowy.md`, `05_DESIGN/nowe-spotkanie.md`, `05_DESIGN/brand/style.md`
  - przy zamknięciu `docs`: `00_START_HERE/CURRENT_STATE.md`, `00_START_HERE/DOC_MAP.md`, `04_ARCHITECTURE/data-model.md`
- **`friendsheet-agents`:** skill `pm` — odmowa importu także po poprawce i usunięciu w nowej aplikacji (R3 z retro 1).
- **Poza gitem:** makieta → `_prototypy/lista-spotkan/makieta-lista-spotkan.html` (przeniesiona przy zamknięciu).
- **Do zapisu przez `docs`:**
  - wiersz ISSUE-017: migracja schematu przelicza zapis importu (`import.json`), gdy przed migracją się zgadzał (D4 = a);
  - wiersz ISSUE-022: raster listy na telefonie (na emulatorze skoki także w liście odniesienia), TalkBack na głos przy pasku „Cofnij”
    i liczbie wyników, rozmiar wydania 58,4 MB;
  - *Parked*, wiersz twardych spacji: komunikaty odmowy importu zrobione (D5 = a), reszta komunikatów `lib/backup/` i `lib/import/` czeka;
  - `CURRENT_STATE.md` → *Until the switch*: także poprawiaj w starej; zmiana tutaj zatrzymuje wczytanie kopii;
  - [[data-model]] → *Rules that are not tables*: poprawka pisze tylko zmienione części, usunięcie z migawką i „Cofnij”, zapis po imporcie
    poza bazą (`import.json`).
