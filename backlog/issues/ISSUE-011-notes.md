---
title: "ISSUE-011 — Notatki dopisywane od razu i później"
type: issue
stage: 2
priority: MUST
created: 2026-12-17
updated: 2026-12-17
---

# ISSUE-011 — Notatki dopisywane od razu i później

## Scope
Drugi krok drogi z [[PROJECT_BRIEF]] §3a: *„Dopisuje kilka słów albo zdjęcie — od razu albo następnego dnia.”* Na tym kroku stoi sygnał 2
z §1: co najmniej połowa spotkań ma notatkę albo zdjęcie.

**Od razu** działa od [[ISSUE-009-quick-add]]: pole notatki na „Nowym spotkaniu” ([[nowe-spotkanie]] #11). To zadanie dokłada **później**:
- **dopisywanie, poprawianie i usuwanie notatek** na szczegółach spotkania ([[spotkanie]] P6 — dziś tylko do odczytu; [[nowe-spotkanie]] E6
  odsyła poprawianie notatek tutaj);
- **spotkania bez notatki z ostatnich dni pod ręką** („gotowe, gdy” z tabeli): dopisanie następnego dnia nie zaczyna się od szukania
  spotkania na liście.

**Dotyka danych:** usuwanie notatki jest na liście bramki „Dotyka danych” ([[DEFINITION_OF_DONE]]), więc obowiązuje przejście na prawdziwej
kopii. **Schemat v1 bez zmian:** notatka jest już osobnym rekordem z kolejnością ([[data-model]] → `notes`).

**Do ISSUE-023 notatki dalej wpisuje się w starej aplikacji.** Każda notatka dopisana, poprawiona albo usunięta tutaj zatrzymuje następne
wczytanie kopii (D4 = a z [[ISSUE-010-meeting-list]]). Ekran powstaje teraz, a na telefon trafia w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia z tabeli i specyfikacji; rozstrzygnięcia ze stopu #1: D1 = B2, D2 = W1, D3 = (a), D4 = 7 dni (*Implementation plan*).
> Zamknięte 2026-12-17: każdy warunek ma dowód w *Verification*.

- [x] **Pod ręką** („gotowe, gdy” z tabeli): spotkania bez notatki z ostatnich dni widać na starcie bez szukania, a dotknięcie prowadzi
      prosto do dopisania. Okno czasu, liczba i miejsce na ekranie według specyfikacji `ui` (stara aplikacja: do 3 spotkań z 60 dni,
      *Technical Notes*). Spotkanie z notatką znika z tej grupy od razu po zapisie. Spotkania z importu i z nowej aplikacji liczą się tak
      samo. Liczba dotknięć od otwarcia aplikacji do zapisanej notatki przy wczorajszym spotkaniu policzona na emulatorze i porównana ze starą.
- [x] **Dopisywanie później:** nowa notatka trafia na koniec listy spotkania. Spacje na brzegach są obcinane, a pusta notatka się nie zapisuje.
      Zapis to jedna transakcja: notatka i `updated_at` spotkania = teraz (reguła starej, *Technical Notes*). Nic poza tym spotkaniem i jego
      notatkami się nie zmienia.
- [x] **Poprawianie notatki:** zmienia się tekst jednej notatki, a kolejność zostaje. Bez zmiany nic się nie zapisuje. Przerwany zapis
      nie zostawia połowy zmiany.
- [x] **Usuwanie notatki:** usunięcie zabiera jedną notatkę, a pozostałe zachowują kolejność (`position` 0, 1, 2… bez dziur, [[data-model]]
      → *Rules*). Sposób zabezpieczenia (okno, „Cofnij” albo oba) według specyfikacji `ui` i decyzji autora. Po cofnięciu **odcisk danych jest
      ten sam co przed usunięciem**.
- [x] **Od razu:** notatka przy zapisie „Nowego spotkania” działa jak w [[ISSUE-009-quick-add]] (test regresji). Czy po zapisie spotkania
      bez notatki aplikacja coś proponuje, rozstrzyga specyfikacja `ui`.
- [x] **Ponowny import:** po dopisaniu, poprawieniu albo usunięciu notatki w nowej aplikacji następne wczytanie kopii odmawia i niczego
      nie zmienia — test dla każdej z trzech zmian. Usunięcie cofnięte „Cofnij” zmianą nie jest.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii: dopisanie, poprawienie, usunięcie i cofnięcie. Liczby kontrolne i odcisk
      są zgodne z oczekiwanymi. Skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta
      notatki, pole i przyciski po polsku · tekst 200 % bez ucinania · pasek „Cofnij” (jeśli jest) nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Szukanie w notatkach** — nadal nie (decyzja L-f w [[lista-spotkan]]: notatki to też prywatne żarty).
- **Pytanie po spotkaniu o tematy do rozmowy** → ISSUE-015.
- **Zdjęcie zamiast notatki** (druga połowa sygnału 2) → ISSUE-017.
- **Powiadomienia** o spotkaniu bez notatki — aplikacja nie ma powiadomień; brief przy urodzinach: „bez powiadomień, chyba że autor o nie
  poprosi”.
- **Zmiana kolejności notatek** przeciąganiem — stara jej nie miała.
- **Formatowanie** (pogrubienie, listy) i zdjęcia w treści notatki.
- **Tryb pokazywania bez notatek** → ISSUE-020.
- **Notatka przy poprawianiu spotkania** — tryb poprawiania „Nowego spotkania” zostaje bez pola notatki ([[nowe-spotkanie]] E6).
- **Odświeżenie zrzutów w README** — po tym zadaniu zrzut startu pokaże starszy wygląd ([[ISSUE-034-readme-screenshots]] → *What this plan
  does not give*).
- **Zmiana schematu bazy** · **ekran na telefonie autora** → ISSUE-022.

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-17 — `meeting_notes_section.dart`,
  `meeting_detail_provider.dart`, `meeting_repository.dart`, `buddy_widget_provider.dart`). Własnymi słowami; **(→)** znaczy, że nowa
  aplikacja robi inaczej, z podanym powodem:
  - **Notatki na szczegółach spotkania:** każda jest osobną pozycją listy. Pod listą jest pole z podpowiedzią „co się działo, co warto
    zapamiętać” i okrągły „+”. Enter albo „+” dopisuje na koniec i od razu zapisuje. Tekst jest obcinany, pusty pomijany, bez limitu długości.
    W czasie zapisu przyciski są wyłączone.
  - **Usuwanie:** „X” przy notatce usuwa ją od razu — bez pytania i bez cofania. **(→)** Z zabezpieczeniem, bo notatka jest niezastąpiona;
    jakim — `ui` i autor.
  - **Poprawianie:** nie ma go; zostaje usunięcie i wpisanie od nowa. **(→)** Poprawianie jest, bo [[nowe-spotkanie]] E6 odesłało je tutaj.
  - **Zapis notatek odświeża `updatedAt` spotkania** (przez `updateMeeting`). Nowa aplikacja bierze to bez zmian, bo notatka jest częścią
    spotkania.
  - **Spotkania bez notatki pod ręką:** Buddy (*Won't* w briefie) pokazywał na ekranie głównym przycisk „Zapisz wspomnienia”, gdy były
    spotkania bez notatki z ostatnich **60 dni**. Brał do **3**, od najnowszego dnia, a przycisk otwierał czat z AI, w którym się dopisywało.
    **(→)** Bez AI; okno czasu, liczbę i miejsce ustala `ui`.
- **Ponowny import:** `import.json` ([[ISSUE-010-meeting-list]], D4 = a, `lib/import/import_record.dart`) trzyma odcisk danych z chwili
  importu. Odcisk obejmuje tabelę `notes`, więc dopisana notatka zatrzyma import bez zmiany w importerze; brakuje tylko testu. Luka
  z [[ISSUE-004-import]] → *Technical Notes* (notatka bez `legacy_id` niewidoczna dla strażnika) jest zamknięta tym samym odciskiem.
- **Kolejność i unikalność:** `notes` ma `UNIQUE (meeting_id, position)` (`lib/data/database.dart`). Usunięcie ze środka przenumerowuje
  dalsze notatki w tej samej transakcji. Po drodze nie może powstać zderzenie z unikalnością, więc przesuwa się od najniższej. Notatka
  z importu nie ma własnego starego identyfikatora: jej adresem jest spotkanie i miejsce. Przenumerowanie zmienia ten adres, ale po
  każdej zmianie ponowny import i tak odmawia.
- **Usuwanie i „Cofnij” — wzór już jest:** `lib/meetings/deletion.dart` (migawka wierszy z `id`, przywrócenie w jednej transakcji, odcisk
  po „Cofnij” = odcisk przed usunięciem; ADR-022 Grobinga) i pasek `lib/app/undo_bar.dart` (4 s, przy czytniku nie znika sam).
- **Ścieżki, które to zadanie rusza:** `lib/meetings/meeting_writer.dart` (notatka przy dodawaniu; `updateMeeting` notatek nie rusza
  i ma tak zostać) · `lib/meetings/meeting_details.dart` (odczyt notatek po `position`) · `lib/meetings/meeting_list.dart` (liczba notatek
  w wierszu — gotowe źródło dla „bez notatki”) · `lib/app/meeting_screen.dart` · `lib/app/start_screen.dart`.
- **„Ostatnie dni”:** dzień spotkania to data kalendarzowa ([[ADR-002-meeting-day-and-instants]]), więc okno liczy się od dzisiejszego
  dnia w strefie telefonu. Spotkania zaplanowane (dzień w przyszłości) — decyzja `ui`.
- **Dane osobowe:** makiety, testy i zrzuty wyłącznie z wymyślonymi osobami z jawnie zmyślonych rdzeni (`personal-data.md`). Przejście
  na prawdziwej kopii wypisuje tylko liczby i odcisk.

## Implementation plan
> `planning`, 2026-12-17 (auto-flow, po `ui`). Specyfikacje: [[spotkanie]] (#P6–#P16, #P8n, decyzje P-g–P-j, O5), [[lista-spotkan]] (#6a,
> L-g), [[ekran-startowy]] (#S5a, O4). Makieta (katalog sesji; przy zamknięciu do `_prototypy/notatki/`):
> `file:///C:/Programowanie/Friendsheet/_prototypy/notatki/makieta-notatki.html` (przeniesiona przy zamknięciu).
> **Schemat v1 bez zmian.** Zadanie **dotyka danych** (usuwanie notatki, zmiana rekordów z importu) — obowiązuje bramka „Dotyka danych”
> (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Gdzie na starcie są spotkania bez notatki** — O4 w [[ekran-startowy]] | **B2:** przy takim spotkaniu na liście, po prawej, stoi „Dopisz”; nic nie dochodzi do ekranu · **B1:** nad szukaniem sekcja „Bez notatki · 3” z trzema spotkaniami, każde z „Dopisz”; lista zaczyna się ok. 200 dp niżej (widać 1–2 spotkania zamiast 4) | **B2.** Ostatnie spotkania i tak są na górze listy, każde stoi w jednym miejscu, a „Dopisz” znika razem z brakiem notatki. B1, gdy chcesz to mieć bardziej na widoku |
| D2 | **Gdzie piszesz notatkę** — O5 w [[spotkanie]] | **W1:** arkusz od dołu z nazwą spotkania, „wczoraj · kto był” i polem — ten sam nad startem i nad szczegółami; „Dopisz” ze startu nie zmienia ekranu, po zapisie zostajesz na starcie · **W2:** jak w starej — pole „Dopisz kilka słów…” pod notatkami na szczegółach; poprawiana notatka zamienia się w pole z „Usuń · Anuluj · Zapisz”; „Dopisz” ze startu przenosi na szczegóły | **W1.** Dotknięć tyle samo (2 · 1), ale poprawianie i usuwanie są w jednym miejscu, a przy spotkaniu z wieloma osobami pole W2 jest na samym dole |
| D3 | **Usuwanie notatki.** *Przed czym się chronimy:* przed zgubieniem notatki jednym dotknięciem — w starej „X” usuwał od razu, bez cofnięcia, a notatka jest tym, czego nie odtworzysz z pamięci | **(a) jak spotkanie:** „Usuń notatkę” → okno „Usunąć notatkę?” → pasek „Cofnij” przez 4 s · **(b) bez okna:** pasek „Cofnij” przez 8 s · **(c) jak w starej:** od razu, bez cofnięcia. W (a) i (b) przy czytniku ekranu pasek nie znika sam; po pasku zostaje odtworzenie z kopii (30 dni) | **(a)** — ten sam wzór, który wybrałeś dla spotkań (D3 = U1 w [[ISSUE-010-meeting-list]]). Usuwanie notatki jest rzadkie, więc okno nie spowalnia codziennej pracy |
| D4 | **Jak długo spotkanie bez notatki ma „Dopisz” na starcie** | **7 dni licząc dziś** · **3 dni** · **60 dni** jak Buddy w starej. W każdej: bez zaplanowanych, bez przypomnień i bez listy zaległości; starsze dopisujesz ze szczegółów (3 · 1) | **7 dni.** Brief: „od razu albo następnego dnia”, tydzień zostawia zapas na weekend. Przy 60 dniach i notatce w ok. 1/3 spotkań „Dopisz” stałby przy większości listy jak lista wyrzutów |

**Stop #1 — 2026-12-17, autor: „Róbmy jak rekomendujesz”** → D1 = B2 („Dopisz” w wierszu listy), D2 = W1 (arkusz od dołu), D3 = (a)
(okno + „Cofnij” 4 s), D4 = 7 dni licząc dziś.

Bez decyzji, do wiadomości:
- **„Nowe spotkanie” zostaje bez zmian** (P-j w [[spotkanie]]): notatkę „od razu” wpisujesz tam jak dziś; zapisane bez notatki od razu ma „Dopisz”
  na starcie.
- **Notatka zapisana = spotkanie poprawione** (`updated_at`, reguła starej). Każda zmiana notatki w nowej aplikacji zatrzymuje następne wczytanie
  kopii — przypomnienie na starcie już to mówi, nowego tekstu nie ma.
- Obudzone pomysły z *Parked* (komunikaty kopii i importu, etykieta strzałki) dotyczą innych ekranów — to zadanie ich nie zmienia.

### What you will see after this task
Przy D1 = B2, D2 = W1: po otwarciu aplikacji przy wczorajszych „Planszówkach u Testyny” stoi zielone „Dopisz”. Dotykasz — od dołu wysuwa się
arkusz „Dopisz notatkę” z nazwą spotkania i „wczoraj · Testyna W., Przykładek, Zmyślek”, klawiatura już jest. Piszesz, „Zapisz notatkę” —
arkusz znika, na dole „Zapisano notatkę.”, a w wierszu zamiast „Dopisz” jest „· 1 notatka”. Na szczegółach każda notatka ma w rogu ✎;
dotknięcie otwiera ten sam arkusz z jej tekstem, a tam „Usuń notatkę” → okno → „Usunięto notatkę.” z „Cofnij”. Pod notatkami — „Dopisz
notatkę”. **Do ISSUE-023 prawdziwe notatki dalej wpisujesz w starej aplikacji;** ten ekran trafi na Twój telefon w ISSUE-022.

### Technical choices (not for decision)
- **Ścieżka zapisu notatek** — nowy `lib/meetings/notes.dart`, każda operacja to **jedna transakcja**, z `now` i `afterStep` do testów jak
  `updateMeeting` i `deleteMeeting`:
  - `addNote(db, meetingId, text)` — tekst obcięty ze spacji na brzegach, pusty odrzucony przed pierwszym zapisem; `position` = liczba notatek
    spotkania (na koniec, bez dziur); w tej samej transakcji `meetings.updated_at` = teraz (UTC z mikrosekundami, [[ADR-002-meeting-day-and-instants]]).
  - `updateNote(db, noteId, text) → bool` — tekst jak zapisany = nic się nie zapisuje (`updated_at` zostaje, jak E-c przy spotkaniu); zmieniony —
    obcięty, pusty odrzucony; `content` i `updated_at` spotkania razem. Kolejność i `id` bez zmian.
  - `deleteNote(db, noteId) → NoteSnapshot` — migawka: wiersz notatki z `id` i miejscem oraz `updated_at` spotkania sprzed usunięcia. Usunięcie,
    **przenumerowanie dalszych notatek w górę wiersz po wierszu, rosnąco** (unikalność `meeting_id + position` nie może się po drodze zderzyć),
    `updated_at` = teraz.
  - `restoreNote(db, snapshot)` — dalsze notatki z powrotem w dół (wiersz po wierszu, malejąco), wstawienie notatki z tym samym `id` i miejscem
    (`insertOrAbort` — zajęte `id` = błąd bez zapisu), `updated_at` spotkania wraca do wartości z migawki, **jeśli od usunięcia nic go nie
    zmieniło**. Wynik: **odcisk po „Cofnij” = odcisk przed usunięciem.** Wzór: `lib/meetings/deletion.dart` ([[ISSUE-010-meeting-list]], który
    wziął go z ADR-022 Grobinga) — bez zmian w idei, inna tabela i przenumerowanie.
- **Odczyt** — `MeetingDetails.notes` staje się listą `StoredNote` (`id`, `content`) zamiast samych tekstów, bo poprawka i usunięcie idą po
  `id`; `meeting_screen.dart` i testy szczegółów idą za tym. **Reguła „Dopisz”** jako czysta funkcja w `lib/meetings/` (np.
  `needsNote(summary, today)`: zero notatek i dzień od dziś − 6 do dziś przy D4 = 7) na danych, które lista już czyta (`MeetingSummary.day`,
  `noteCount`) — bez nowego zapytania.
- **Pasek „Cofnij”** — `lib/app/undo_bar.dart` dostaje ogólną postać (co przywrócić, jaki komunikat po sukcesie i po błędzie), żeby spotkanie
  i notatka miały jeden pasek; zachowanie dla spotkań bez zmian (testy ISSUE-010 zostają zielone).
- **Ekrany** — przy W1 nowy `lib/app/note_sheet.dart` (arkusz [[spotkanie]] #P10–#P16, otwierany z listy i ze szczegółów; okno „Odrzucić
  notatkę?” przy zmienionym tekście, także przy geście wstecz); `meeting_screen.dart` (panele notatek jako przyciski z ✎, „Dopisz notatkę”,
  pasek po usunięciu); `meeting_list_view.dart` („Dopisz” w wierszu przy B2 — osobny cel od wiersza, z własną etykietą dla czytnika) albo
  `start_screen.dart` (sekcja przy B1); po zapisie ze startu lista czytana od nowa. Pole: wiele linii, wielka litera na początku zdania,
  Enter = nowa linia.
- **Strażnik importu** — kod bez zmian: odcisk w `import.json` obejmuje `notes` i `meetings.updated_at`; dochodzą testy.
- **Bez nowych bibliotek, uprawnień i zmiany schematu.**

### Steps
0. **Falsyfikator** (`dev`, przed resztą): (1) test `notes.dart` — pięć notatek, usunięcie drugiej, „Cofnij” → pozycje 0–4 i ten sam odcisk;
   przenumerowanie bez błędu unikalności; (2) na emulatorze przy D2 = W1: arkusz nad startem z klawiaturą — pole i „Zapisz notatkę” widoczne
   nad klawiaturą przy tekście 100 % i 200 % na ekranie 360 dp szerokości, okno „Odrzucić notatkę?” przy geście wstecz. Zrzuty z wymyślonymi
   danymi. Któreś nie działa → stop, zanim reszta.
1. **`dev`:** `lib/meetings/notes.dart`, `StoredNote` w szczegółach, reguła „Dopisz”.
2. **`dev`:** pasek „Cofnij” w ogólnej postaci.
3. **`dev`:** ekrany według D1–D4: arkusz albo pole, szczegóły, start / lista.
4. **`dev`:** `tool/note_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
5. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 pod ręką | testy reguły „Dopisz”: dziś, wczoraj, dzień 7 (jest), dzień 8 (nie ma), jutro (nie ma), z notatką (nie ma), z importu i z nowej aplikacji tak samo · test widżetu: „Dopisz” w wierszu (B2) albo sekcja z najwyżej 3 (B1), znika po zapisie · emulator: **liczba dotknięć** od otwarcia aplikacji do zapisanej notatki przy wczorajszym spotkaniu (cel 2 · 1; stara 4 · 1 + przewijanie) |
| 2 dopisywanie później | testy `addNote`: na końcu, obcięta, pusta odrzucona bez zapisu, `updated_at` = teraz, **każdy inny wiersz bazy bez zmian** (porównanie tabel wymyślonej kopii), błąd w połowie → ten sam odcisk · test widżetu: „Zapisz notatkę” wyłączony przy pustym, pasek „Zapisano notatkę.” |
| 3 poprawianie | testy `updateNote`: zmienia tylko `content` tej notatki i `updated_at` spotkania; bez zmiany nic nie pisze; pusty odrzucony; błąd w połowie → ten sam odcisk · test widżetu: arkusz (albo pole) z tekstem, zapis dopiero po zmianie, „Odrzucić notatkę?” |
| 4 usuwanie | testy `deleteNote` / `restoreNote`: zabiera jedną notatkę, dalsze bez dziur, **„Cofnij” → ten sam odcisk co przed usunięciem**, także usunięcie pierwszej, środkowej i ostatniej; błąd w połowie → bez zmian; zajęte `id` → „Cofnij” nic nie pisze · test widżetu: okno (D3 = a), pasek 4 s, przy czytniku zostaje |
| 5 od razu | testy ISSUE-009 notatki przy zapisie „Nowego spotkania” zostają zielone (regresja) |
| 6 ponowny import | testy: po dopisaniu, po poprawce i po usunięciu notatki import odmawia i nic nie zmienia; po usunięciu i „Cofnij” przechodzi |
| 7 bramka „Dotyka danych” | `tool/note_check.dart` na prawdziwej kopii — niżej |
| 8 wygląd i dostępność | `expectTouchAndContrast` na szczegółach z notatkami, arkuszu i starcie z „Dopisz” w obu trybach (pomiar 2026-12-17 w [[spotkanie]]) · emulator: tekst 200 %, drzewo dostępności („Notatka 1 z 2: … Popraw”, „Dopisz notatkę do „…”” osobno od wiersza), pasek „Cofnij” przy TalkBacku |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): dopisanie, poprawka, usunięcie i „Cofnij” to każde **jedna transakcja SQLite** —
  albo całość (notatka, kolejność i `updated_at` spotkania), albo nic. Każda dotyka tylko notatek jednego spotkania i jego `updated_at`.
  **Zabicie aplikacji w czasie paska „Cofnij”** gubi migawkę (jest w pamięci) — notatka zostaje usunięta; odzysk przez „Odtwórz z kopii”
  (stany z 30 dni, [[ISSUE-007-restore]]). **Tekst w arkuszu przed zapisem** nie przeżywa zabicia aplikacji — jak wpis w „Nowym spotkaniu”
  (N2 w [[nowe-spotkanie]]).
- **Schemat:** bez zmian — bez migracji i migawki.
- **Prawdziwa kopia** (bramka): `tool/note_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/edit_delete_check.dart`) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym · **każda notatka po kolei
  usunięta i przywrócona „Cofnij” → za każdym razem ten sam odcisk**, a po usunięciu kolejność bez dziur i reszta tabel bez zmian (poza
  `updated_at` tego spotkania) · poprawka na próbce notatek i dopisanie na próbce spotkań (z notatkami i bez) zmieniają tylko swoje wiersze ·
  strażnik: po dopisaniu, poprawce i usunięciu import tej samej kopii odmawia, a baza zostaje bez zmian; po „Cofnij” przechodzi. **Wypisuje
  tylko liczby, odciski i „OK / NIEZGODNE”** (`personal-data.md`) — treść notatek nigdy nie trafia na ekran ani do pliku; wynik trafia do
  *Verification*. Bez emulatora z prawdziwymi danymi — nic tu nie zależy od telefonu.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”; brakujące spotkania z ostatnich dni dopisane przez „Nowe
spotkanie”): `flutter test`, `flutter analyze`, `dart format` · krok 0 · „Dopisz” przy wczorajszym spotkaniu → notatka → zapis, z licznikiem
dotknięć · poprawka i usunięcie z „Cofnij” na szczegółach; „Odrzucić notatkę?” · import po dopisaniu: odmowa, liczby bez zmian · zrzuty: start
z „Dopisz”, arkusz dopisywania i poprawiania, szczegóły z notatkami, pasek „Cofnij” — w jasnym i ciemnym · tekst 200 % · drzewo dostępności ·
`aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych · przegląd `ui` jako subagent · **`tool/note_check.dart` na prawdziwej kopii** — same
liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze dopisz notatkę do wczorajszego wymyślonego spotkania prosto ze startu; popraw ją na szczegółach; usuń i cofnij.
2. **Tempo:** czy od otwarcia aplikacji do zapisanej notatki nic nie każe Ci szukać ani czekać?
3. **Wygląd:** zrzuty startu z „Dopisz” i arkusza w jasnym i ciemnym — czy to dalej D?

### Closing (docs)
- **Kod:** `lib/meetings/notes.dart`, `meeting_details.dart`, reguła „Dopisz”, `lib/app/` (arkusz albo pole, `meeting_screen.dart`,
  `meeting_list_view.dart` albo `start_screen.dart`, `undo_bar.dart`), `tool/note_check.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status) · `CURRENT_STATE.md` (*Until the switch*: zmiana notatki też zatrzymuje wczytanie kopii) ·
  [[spotkanie]], [[lista-spotkan]], [[ekran-startowy]] (warianty po stopie #1, odrzucone jako zapis) · [[data-model]] (*Rules that are not
  tables*: ścieżka zapisu notatek, przenumerowanie, „Cofnij” z `updated_at`).
- **Poza gitem:** makieta → `_prototypy/notatki/`.
- **`friendsheet-agents`:** skill `pm` — w zdaniu o odmowie wczytania kopii dopisać notatki (wzór R3 z retro 1).

### What this plan does not give
Szukania w notatkach · pytania po spotkaniu o tematy (ISSUE-015) · zdjęć zamiast notatki (ISSUE-017) · powiadomień i listy zaległości ·
zmiany kolejności notatek · szkicu, który przeżyje zabicie aplikacji · odświeżenia zrzutów w README (pokażą start bez „Dopisz”) · ekranu na
Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-17. Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` czyste, `dart format` na `lib/` i `tool/`. Bez nowych bibliotek,
> uprawnień i zmiany schematu.

### What was built
- **`lib/meetings/notes.dart`** (nowy) — `addNote`, `updateNote`, `deleteNote` → `NoteSnapshot`, `restoreNote`; każda to jedna transakcja
  z `now` i `afterStep` do testów, wyjątek `NoteRejected` (pusta notatka, brak spotkania albo notatki) przed pierwszym zapisem.
  Dopisanie: tekst obcięty, miejsce = najwyższe + 1, `meetings.updated_at` = teraz. Poprawka: tekst jak zapisany (także po obcięciu) → nic,
  `false`. Usunięcie: przenumerowanie dalszych wiersz po wierszu rosnąco. „Cofnij”: dalsze w dół malejąco, wstawienie z tym samym `id`
  i miejscem (`insertOrAbort`), `updated_at` wraca, jeśli od usunięcia nikt go nie zmienił.
- **`lib/meetings/meeting_details.dart`** — `storedNotes` (`StoredNote`: `id`, `content`); `notes` zostało jako lista tekstów (getter), więc
  istniejące testy i okno usuwania spotkania działają bez zmian.
- **`lib/meetings/meeting_list.dart`** — `noteNudgeDays = 7` i `needsNote(summary, today)` (D4): zero notatek, dzień od dziś − 6 do dziś.
- **`lib/app/note_sheet.dart`** (nowy) — arkusz #P10–#P16: tytuł i „Zamknij”, kontekst (nazwa, „4 dni temu · kto”), pole aktywne od razu
  (3–8 linii, wielka litera na początku zdania, Enter = nowa linia), przy poprawianiu „Usuń notatkę” i zdanie przy pustym polu,
  „Zapisz notatkę” wyłączony bez treści albo bez zmiany, okno „Odrzucić notatkę?” przy zmienionym tekście (wstecz, „Zamknij”, uchwyt),
  okno „Usunąć notatkę?”, błąd zapisu pod przyciskiem z tekstem w polu.
- **`lib/app/meeting_screen.dart`** — notatka jako panel-przycisk z ✎ (#P6, czytnik: „Notatka 1 z 2: … ”, podpowiedź „poprawić”),
  „Dopisz notatkę” (#P6a), pasek „Zapisano notatkę.” i pasek „Usunięto notatkę.” z „Cofnij” (#P8n); zdanie „Bez notatki.” usunięte (spec).
- **`lib/app/meeting_list_view.dart`** — „Dopisz” w wierszu (#6a, D1 = B2): osobny cel od wiersza, czytnik: „Dopisz notatkę do „…””;
  przy tekście 200 % pod liniami wiersza. Arkusz otwiera się nad listą, po zapisie lista czytana od nowa i pasek „Zapisano notatkę.”.
  `start_screen.dart` podaje dzień i zegar.
- **`lib/app/undo_bar.dart`** — jedna funkcja paska z „Cofnij” dla spotkania (`showUndoBar`, bez zmian dla wołających) i notatki
  (`showNoteUndoBar`): ten sam czas 4 s, ta sama reguła czytnika, komunikaty „Przywrócono notatkę.” / „Nie udało się przywrócić notatki…”.
- **`lib/app/polish.dart`** — `whoLine` (wspólna linia „kto był” dla wiersza listy i arkusza).
- **`tool/note_check.dart`** (nowy) — bramka na prawdziwej kopii (*When the task touches data*); test narzędzia na wymyślonej kopii
  (`test/tool/`) zostaje dla `qa`.

### Falsifier (step 0)
1. **Przenumerowanie i „Cofnij”** — test jednorazowy (poza repo, skasowany po przebiegu): pięć notatek, usunięcie pierwszej, drugiej,
   środkowej i ostatniej, za każdym razem miejsca 0–3 bez błędu unikalności, po „Cofnij” **ten sam odcisk**; błąd w połowie usunięcia →
   ten sam odcisk; poprawka bez zmiany → `false`; puste → `NoteRejected`, bez zapisu. **Przeszło.**
2. **Arkusz nad startem na emulatorze** (`Medium_Phone_API_36.1`, 1080 × 2400, kopia `--showcase`): tekst 100 % — pole, „Zapisz notatkę”
   i kontekst nad klawiaturą; **tekst 200 % — nad klawiaturą pole o wysokości 158 dp (3 linie) i cały „Zapisz notatkę”**, kontekst
   w dwóch liniach. Wstecz z wpisanym tekstem → „Odrzucić notatkę?”; „Pisz dalej” zostawia tekst. **Przeszło.** Zrzuty w katalogu sesji.

`tool/note_check.dart` na **wymyślonej** pełnej kopii (1029 spotkań, 286 notatek, 158 ze środka listy): wszystkie warunki „OK”,
42 s. Na prawdziwej kopii uruchamia `qa`.

### Deviations from the plan and the specification
1. **Przeciąganie arkusza** — własny uchwyt zamyka arkusz jak „wstecz” (przez `maybePop`), arkusz nie jedzie za palcem. Flutter 3.41.1
   zamyka przeciągnięty arkusz przez `Navigator.pop` z pominięciem `PopScope` (`bottom_sheet.dart`, `onClosing`), więc wpisana notatka
   zniknęłaby bez okna #P15. Do przeglądu `ui`.
2. **#P14 „w toku”** — przycisk wyłączony na czas zapisu, bez wskaźnika 24 dp: zapis trwa milisekundy, wskaźnik by tylko mignął.
   Pole zostaje aktywne (tylko do odczytu), żeby przy błędzie klawiatura i tekst zostały.
3. **Nieudane usunięcie notatki** — zdanie w kolorze błędu w arkuszu, a nie pasek: arkusz jest otwarty, pasek pod przyciemnieniem byłby
   słabo widoczny.
4. **Etykiety osób w arkuszu otwartym ze szczegółów** — `shortName` wśród osób spotkania, nie całego dziennika (szczegóły nie czytają
   wszystkich osób); w rzadkim przypadku arkusz powie „Testyna”, a lista „Testyna W.”.
5. **Miejsce nowej notatki** = najwyższe + 1 zamiast liczby notatek — to samo przy kolejności bez dziur, a nie zderza się, gdyby starsze
   dane miały dziurę.

### Checked on the emulator
Wymyślona kopia `--showcase` wczytana przez „Stan danych” (17 z 17 liczb zgodnych), dziś = 2026-12-17:
- **„Dopisz”** przy spotkaniach z 2026-12-13 i 2026-12-12 (bez notatki); brak przy 2026-12-14 (z notatką) i 2026-12-09 (8 dni). Cel
  „Dopisz” 104 × 48 dp, osobno od wiersza w drzewie dostępności.
- **Dotknięcia do zapisanej notatki od otwarcia aplikacji: 2 · 1** („Dopisz” · tekst · „Zapisz notatkę”). Po zapisie: pasek „Zapisano
  notatkę.”, w wierszu „· 1 notatka”, „Dopisz” znika.
- **Szczegóły:** panel notatki z ✎ (cel = panel 996 × 137 px, po poprawce granic węzła — wcześniej węzeł czytnika obejmował marginesy),
  „Dopisz notatkę” pod nim; bez notatek sam przycisk.
- **Poprawka:** arkusz „Popraw notatkę” z tekstem; po wyczyszczeniu zdanie „Pusta notatka się nie zapisze…”, „Zapisz notatkę” wyłączony;
  po zmianie — zapis, pasek, nowy tekst w panelu.
- **Usunięcie:** „Usuń notatkę” → „Usunąć notatkę?” („Notatka zniknie z „Spacer”. Spotkanie zostaje.”) → „Usunięto notatkę.” z „Cofnij”
  (przy włączonej usłudze dostępności pasek czeka) → „Cofnij” → notatka z powrotem.
- **Ponowne wczytanie kopii po dopisaniu notatki:** „Nie wczytano — dane w aplikacji bez zmian … w aplikacji są zmiany, których nie ma
  w żadnej kopii”.
- **Tekst 200 %** (start, wiersz z „Dopisz” pod liniami, arkusz) i **tryb ciemny** (start, szczegóły, arkusz poprawiania) — zrzuty.
- `flutter test`: wszystkie zielone poza **jednym zamierzonym** — `meeting_screen_test.dart` „no people, no notes…” szuka „Bez notatki.”,
  które specyfikacja #P6 usunęła.

### Not checked by `dev`
Notatka z emoji i polskimi znakami (wpisywanie przez `adb` zna tylko ASCII) · bardzo długa notatka w arkuszu · spotkanie z wieloma notatkami
na szczegółach · TalkBack na głos · czas paska „Cofnij” bez usługi dostępności · płynność listy w buildzie profile (reguła „Dopisz” to
porównanie dwóch dat na wiersz) · prawdziwa kopia.

### For qa
- Testy: `notes.dart` (każda funkcja, przerwanie w połowie, odcisk po „Cofnij”, `updated_at`, zajęte `id`), `needsNote` (dni 0, 6, 7,
  jutro, z notatką), widżety arkusza, szczegółów i wiersza z „Dopisz”, strażnik importu po dopisaniu, poprawce i usunięciu notatki,
  test `tool/note_check.dart` na wymyślonej kopii; poprawić test „Bez notatki.” w `meeting_screen_test.dart`.
- Bramka: `dart run tool/note_check.dart <kopia>` na prawdziwej kopii — same liczby.
- Przegląd `ui`: odstępstwa 1–4.
- Emulator zostawiony włączony, z wymyśloną kopią `--showcase` i dwiema notatkami dopisanymi w tej aplikacji (wczytanie kopii odmawia —
  do odtworzenia: odinstalować aplikację).

## Verification
> `qa`, 2026-12-17. Flutter 3.41.1. `flutter test --timeout 120s`: **632 z 632 zielonych** (po poprawkach z przeglądu `ui`) (nowe: `test/meetings/notes_test.dart`,
> `test/app/notes_screen_test.dart`, `test/tool/note_check_test.dart`; poprawiony `meeting_screen_test.dart` — zamiast „Bez notatki.”
> sam „Dopisz notatkę”, #P6). `flutter analyze` czyste, `dart format --set-exit-if-changed` na `lib/`, `test/`, `tool/` czyste.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 pod ręką | `notes_test`: `needsNote` — dziś, wczoraj, dzień −6 (jest), dzień −7, jutro, zaplanowane, z notatką (nie ma), przez granicę miesiąca i roku; w odczytanej liście dwa spotkania z 2026-12-14 (import i bez notatki), bez zaplanowanego · `notes_screen_test`: „Dopisz” tylko przy tych dwóch, osobny cel czytnika „Dopisz notatkę do „…””; **2 dotknięcia i 1 wpisywanie** do zapisanej notatki, wiersz traci „Dopisz” i dostaje „· 1 notatka”; 200 % — „Dopisz” pod liniami wiersza · emulator: to samo (2 · 1; stara 4 · 1 + przewijanie), 8 dni — bez „Dopisz” |
| 2 dopisywanie później | `notes_test`: na końcu, obcięta (z emoji i nową linią), `updated_at` = teraz, reszta spotkania i każda inna tabela bez zmian; pusta i same spacje — odmowa bez zapisu; spotkania nie ma — odmowa; **przerwanie po każdym kroku → ten sam odcisk** · `notes_screen_test`: arkusz z nazwą i „17 lat temu · kto”, pole aktywne (klawiatura), „Zapisz notatkę” wyłączony przy pustym i samych spacjach, zapis → pasek „Zapisano notatkę.”, trzecia notatka w bazie |
| 3 poprawianie | `notes_test`: zmienia tylko treść tej notatki i `updated_at`, `id` i miejsce zostają; tekst jak zapisany (także ze spacjami na brzegach) → `false`, nic; pusty → odmowa; przerwanie → ten sam odcisk · `notes_screen_test`: dotknięcie panelu → „Popraw notatkę” z tekstem, zapis wyłączony bez zmiany i przy pustym (zdanie o pustej notatce), po zmianie — zapis i nowy tekst |
| 4 usuwanie (D3 = a) | `notes_test`: pierwsza, środkowa i ostatnia z pięciu — reszta bez dziur, **„Cofnij” → ten sam odcisk i te same `id`**; jedyna notatka spotkania; przerwanie usunięcia (2 kroki) i „Cofnij” w połowie → bez zmian; zajęte `id` → „Cofnij” nic nie pisze; „Cofnij” po innej zmianie spotkania zostawia nowszy `updated_at` · `notes_screen_test`: okno „Usunąć notatkę?” z „Notatka zniknie z „Planszówki u Testyny”. Spotkanie zostaje.”, „Zostaw” — nic; „Usuń” → pasek, „Cofnij” → notatka na swoim miejscu, „Przywrócono notatkę.”, ten sam odcisk; **pasek znika po 4 s, przy czytniku zostaje po 30 s** |
| 5 od razu | testy notatki przy zapisie „Nowego spotkania” z ISSUE-009 (`meeting_writer_test`, `new_meeting_screen_test`) zielone, kod bez zmian |
| 6 ponowny import | `notes_test`: po dopisaniu, po poprawce i po usunięciu notatki import odmawia (`changedHereMessage`) i nic nie zmienia; po usunięciu i „Cofnij” przechodzi · emulator: „Nie wczytano — dane w aplikacji bez zmian … w aplikacji są zmiany, których nie ma w żadnej kopii” |
| 7 bramka „Dotyka danych” | `tool/note_check.dart` na prawdziwej kopii — *Data gate* niżej · `note_check_test`: na wymyślonej kopii wszystko „OK”, a w wyniku **ani jednego tekstu kopii** |
| 8 wygląd i dostępność | `expectTouchAndContrast` (48 dp, etykiety, kontrast, każdy przycisk ma akcję) na szczegółach z notatkami i na starcie z „Dopisz”, jasny i ciemny; arkusz — cele i etykiety w obu trybach; 200 % — arkusz z 10 liniami tekstu i start bez przepełnienia · emulator: 200 % — nad klawiaturą 3 linie pola (158 dp) i „Zapisz notatkę”; cele: „Dopisz” 104 × 48 dp, panel notatki = panel (po poprawce `dev`), „Usuń notatkę” 149 × 48 dp; pomiar kontrastu nowych par — [[spotkanie]] → *Style rules applied* 2026-12-17 |

### Data gate
`dart run tool/note_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, wynik — same liczby (kod wyjścia 0):
- odcisk po imporcie **a27902c2d1f15ef1** — ten sam co w bramkach ISSUE-005, 007 i 010; spotkania **1029**, z notatką **64**, notatek **286**;
  kolejność notatek po imporcie bez dziur;
- **286 z 286** notatek (169 ze środka listy) usuniętych po kolei: zabiera jedną, reszta spotkania bez dziur · nic poza notatkami
  i `updated_at` tego spotkania się nie zmienia · **„Cofnij” → ten sam odcisk** (41,3 s);
- import po usunięciu notatki odmawia i nic nie zmienia · po „Cofnij” przechodzi, odcisk jak po pierwszym imporcie · import po dopisaniu
  odmawia;
- dopisanie na próbce 20 spotkań (10 z notatkami, 10 bez): na końcu, obcięte, reszta bez zmian poza `updated_at` — **20 z 20**;
- poprawka na 20 notatkach: bez zmian niczego nie zapisuje **20 z 20** · zmienia tylko treść i `updated_at` **20 z 20** · import po poprawkach
  odmawia · na koniec kolejność bez dziur;
- **plik kopii nietknięty** (SHA-256 przed = po).
- **Przerwanie w połowie:** testy z błędem wstrzykniętym po każdym kroku dopisania (2), poprawki (2), usunięcia (2) i „Cofnij” (1) — za
  każdym razem ten sam odcisk. **Zmiana schematu:** nie dotyczy (schemat v1). **Odtworzenie na drugim urządzeniu:** nie dotyczy — format
  kopii bez zmian; usunięta notatka wraca z kopii jak każdy stan z 30 dni ([[ISSUE-007-restore]]).

### Privacy and release
- Tylko wymyślone osoby i notatki w testach (`meeting_fixtures.dart`, „Wymyślona…”, „Zmyślona…”), na zrzutach (kopia `--showcase`)
  i w narzędziu (tekst „Dopisana notatka testowa” tylko w bazie w pamięci).
- `logcat` z całej sesji na emulatorze (dopisywanie, poprawka, usuwanie, „Cofnij”, wczytanie kopii): 65 326 linii, 637 aplikacji
  i Fluttera, **0 trafień** wymyślonych notatek i imion; dwa trafienia słowa „spacer” to nazwa klasy launchera Androida.
- `aapt` na wydaniu: **bez `INTERNET`**; WAKE_LOCK, ACCESS_NETWORK_STATE, RECEIVE_BOOT_COMPLETED, FOREGROUND_SERVICE (WorkManager, jak od
  ISSUE-006) i wewnętrzne uprawnienie odbiornika androidx. APK 58,6 MB (ISSUE-010: 58,4 MB).

### Fixes during qa (role `dev`), from the `ui` review
- **„Cofnij” notatki naciśnięte na liście po zamknięciu szczegółów nie odświeżało listy:** wiersz dalej miał „Dopisz” i nie miał
  „· 1 notatka” (przy czytniku pasek czeka, więc to zwykła droga), a „Dopisz” dopisałoby drugą notatkę. Teraz start słucha zmian tabeli
  `notes` (`tableUpdates` drifta) i czyta listę od nowa po każdej zmianie notatki, skądkolwiek. Test `notes_screen_test` (usunięcie na
  szczegółach → wstecz → „Cofnij” na liście → „· 1 notatka”, bez „Dopisz”, ten sam odcisk) **nie przechodzi bez poprawki** (sprawdzone
  przez chwilowe wyłączenie nasłuchu) i przechodzi z nią · emulator: po „Cofnij” na liście „3 notatki” od razu.
- **Strefa przeciągania arkusza 28 dp, kreska jaśniejsza niż w innych arkuszach:** teraz przeciąga się za uchwyt i wiersz tytułu
  (76 dp; „Zamknij” dalej działa dotknięciem), kreska w kolorze tekstu pomocniczego bez przezroczystości (jak `showDragHandle`). Test:
  przeciągnięcie za tytuł zamyka, strefa ≥ 48 dp, „Zamknij” zamyka · emulator: przeciągnięcie od tytułu zamyka arkusz.
- **`useSafeArea: true`** (uwaga z przeglądu): arkusz na pełną wysokość przy 200 % nie wchodzi pod pasek stanu.

### ui review (subagent, 2026-12-17)
Dwie usterki (wyżej) — poprawione. Odstępstwa `dev` 1–4 **przyjęte** i wpisane do [[spotkanie]] (*Navigation*, #P6, #P10, #P11,
*States*, *Open*), plus podpowiedź czytnika „poprawić” przy #P6 (jak „pokazać spotkania” przy osobach). Odstępstwo 5 dotyczy danych —
poza przeglądem. Sprawdzone i zgodne: #P6–#P16 i #P8n/#P9 według specyfikacji, lista #6a (tylko 7 dni, 104 × 48 dp, 200 % pod liniami,
etykieta „Dopisz notatkę do „…”” zaczyna się od widocznego słowa — SC 2.5.3), tryb ciemny (role), kontrast z `theme.dart` (✕ „Zamknij”
pod nakładkami 4,36 · 5,75 ≥ 3; reszta w pomiarze 2026-12-17), cele ≥ 48 dp, skrajne dane (długa notatka, 3 notatki, 200 %), ton i twarde
spacje, nic nie blokuje trybu pokazywania (ISSUE-020; liczba notatek w wierszu będzie potrzebowała flagi). Uwagi bez blokady: podświetlenie
wiersza kończy się przed „Dopisz” (dwa osobne cele) · „Dopisz” na telefonie 360 dp przy 100 % niesprawdzone na zrzucie (nazwa ma ok.
164 dp) · warianty O4/O5 zamknięte przy zamknięciu (`docs`, 2026-12-17).

### Screenshots (made-up data, outside the repo)
Katalog sesji `C:\Users\user\AppData\Local\Temp\claude\s\841793403694\scratchpad\` — `s1`–`s22`: start z „Dopisz” (jasny, ciemny, 200 %),
arkusz dopisywania i poprawiania (pusty, z tekstem, długi, 200 %, ciemny), okna „Odrzucić notatkę?” i „Usunąć notatkę?”, pasek „Cofnij”,
szczegóły z 1 i 3 notatkami (jasny, ciemny); po poprawkach: `s23` (lista po „Cofnij”), `s24` (uchwyt arkusza).

### Not checked live
- TalkBack na głos (sprawdzone drzewo dostępności i testy, nie mowa) — do sprawdzenia po instalacji (ISSUE-022)
- notatka z polskimi znakami i emoji wpisana na emulatorze (`adb` wpisuje tylko ASCII; w testach jest „🎲 ż”)
- czas paska „Cofnij” na emulatorze bez usługi dostępności (sprawdzony testem: 4 s, przy czytniku zostaje)
- płynność listy w buildzie profile — reguła „Dopisz” to porównanie dwóch dat na wiersz; nie mierzone
- arkusz i klawiatura na telefonie autora — do sprawdzenia po instalacji (ISSUE-022)
- „Dopisz” w wierszu na telefonie 360 dp przy tekście 100 % (emulator ma 411 dp) — do sprawdzenia po instalacji (ISSUE-022)

### Stop #2 — author
**2026-12-17, autor: „ok”** — przepływ (dopisanie ze startu, poprawka, usunięcie i „Cofnij”), tempo i wygląd na emulatorze
z wymyślonym dziennikiem.

### Package files (for `docs`)
- **`friendsheet-code`:** `lib/meetings/notes.dart` (nowy) · `lib/meetings/meeting_details.dart` · `lib/meetings/meeting_list.dart` ·
  `lib/app/note_sheet.dart` (nowy) · `lib/app/meeting_screen.dart` · `lib/app/meeting_list_view.dart` · `lib/app/start_screen.dart` ·
  `lib/app/undo_bar.dart` · `lib/app/polish.dart` · `tool/note_check.dart` (nowy) · `test/meetings/notes_test.dart` (nowy) ·
  `test/app/notes_screen_test.dart` (nowy) · `test/tool/note_check_test.dart` (nowy) · `test/app/meeting_screen_test.dart`. Nic więcej —
  `git status` pokazuje dokładnie te pliki.
- **`friendsheet-vault`:** `backlog/issues/ISSUE-011-notes.md` (nowy) · `backlog/BACKLOG.md` · `05_DESIGN/spotkanie.md` ·
  `05_DESIGN/lista-spotkan.md` · `05_DESIGN/ekran-startowy.md` — plus to, co `docs` zmieni przy zamknięciu (*Closing*).
- **`friendsheet-agents`:** skill `pm` (*Closing*), jeśli `docs` go zmieni.
- **Poza gitem:** makieta przeniesiona do `_prototypy/notatki/makieta-notatki.html` (2026-12-17).
  Zrzuty i wynik bramki zostają w katalogu sesji, nie trafiają do repo.
- Treść sprawdzona: w zmianach tylko wymyślone osoby i notatki; wynik bramki na prawdziwej kopii to same liczby i skrót odcisku.
