---
title: "ADR-005 — Zdjęcie w aplikacji: kopia 2048 px bez EXIF i spójność plików z kopią"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-017-photos]]"
source: "Grobing `04_ARCHITECTURE/decisions/ADR-008`, `ADR-009` (przeczytane 2026-12-19) · [[PROJECT_BRIEF]] → Architecture („zdjęcia w aplikacji zmniejszone (2048 px), oryginały zostają tam, gdzie są”), Security · [[backup-format]] (`media/`, odcisk liczy pliki zdjęć) · [[data-model]] → `media`, `meeting_media`, `person_media`"
created: 2026-12-19
updated: 2026-12-19
---

# ADR-005 — Zdjęcie w aplikacji: kopia 2048 px bez EXIF i spójność plików z kopią

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR. Numer 005, bo 004 występuje dwa razy ([[ADR-004-backup-format-and-history]],
> [[ADR-004-pair-topic-as-copies]]) — porządek numeracji zgłoszony `docs`.

## Status
accepted — 2026-12-19. Autor przyjął na stopie #1 [[ISSUE-017-photos]] (D5 = E-a: „tak, bierzemy rekomendacje”). Rozmiar 2048 px był
już decyzją briefu; autor rozstrzygnął, że data i miejsce ze zdjęcia nie przechodzą do aplikacji. Falsyfikator — krok 0 tego zadania (rozmiar
kopii, czas kopii i odcisku przy 243 zdjęciach) i F1 (orientacja, brak EXIF), przed resztą budowy.

## Context
- **Brief:** „Zdjęcia: w aplikacji zmniejszone (2048 px), oryginały zostają tam, gdzie są” · kopia to jeden plik wysyłany w całości
  ([[ADR-004-backup-format-and-history]]) · co Claude przeczyta przez MCP (ISSUE-028), trafia do Anthropic (*Security*).
- **Wzór — Grobing ADR-008** (ten sam autor, ten sam Flutter): JPEG 85, dłuższy bok ≤ 2048 px, obrót z EXIF zapisany w pikselach, **bez
  EXIF**; przygotowanie w kodzie natywnym, bo `image_picker` nie zmniejsza HEIF; systemowe okno wyboru bez uprawnień. Spójność: jedna
  lista plików dla odcisku i archiwum, plik przed wierszem, usunięcie kasuje wiersz, plik bez wiersza zabiera sprzątanie po godzinie.
  Zmierzone tam: 2048 × 1536, orientacja poprawna, 205 MB zdjęć → kopia ok. 22 s na komputerze, odcisk 4,9 s.
- **Ten kod już liczy zdjęcia:** odcisk danych bierze SHA-256 każdego pliku w `media/`, archiwum kopii bierze tę samą listę plików co odcisk,
  odtworzenie podmienia `media/` razem z bazą. Brakuje dodawania, przygotowania, sprzątania i ekranów.
- **Plik zdjęcia z telefonu niesie EXIF:** datę i godzinę zrobienia, model telefonu i — przy włączonej lokalizacji aparatu — współrzędne
  GPS (np. czyjś dom).

## Decision
1. **Kopia dostępowa:** JPEG jakości 85, dłuższy bok najwyżej 2048 px (mniejsze bez zmiany rozmiaru), obrót z EXIF zapisany w pikselach,
   **bez EXIF** — także bez daty i lokalizacji. Oryginał zostaje w galerii telefonu; aplikacja go nie rusza. Przygotowanie: kod natywny
   z Grobinga (`PhotoPreparation.kt`), wynik najpierw poza `media/`.
2. **Wybór:** `image_picker` z włączonym Android Photo Picker, wersje przypięte dokładnie jak w Grobingu — bez uprawnień do pamięci,
   zdjęć i aparatu, bez internetu.
3. **Nazwa pliku bez treści:** `media/zdjecia/<32 znaki hex, losowo>.jpg` — nazwa nie mówi nic o spotkaniu ani osobie (ścieżka trafia
   do kopii i manifestu).
4. **Spójność z kopią** (Grobing ADR-008 pkt 3, bez zmian): plik przeniesiony do `media/` z czasem „teraz” **przed** transakcją, która
   wstawia wiersz; usunięcie kasuje wiersze (wiersz `media` bez łącza znika w tej samej transakcji); plik bez wiersza starszy niż godzina
   zabiera **sprzątanie** pod zamkiem danych — przed migawką każdej kopii i przy starcie. „Cofnij” odmawia, gdy pliku już nie ma.
5. **Schemat v1 bez zmian:** zdjęcie należy do spotkania **albo** osoby (jedno łącze); kadr, tło, podpis i data nie wchodzą
   ([[zdjecia]] F-f, F-i).

## Options considered
| Opcja | Za | Przeciw | Status |
|---|---|---|---|
| Oryginał bajt w bajt | pełna jakość, cały EXIF (data, miejsce — przyszłe „spotkanie ze zdjęć”) | 3–5 MB na zdjęcie: kopia 1–1,75 GB przy kilkuset zdjęciach, wysyłana w całości; HEIF bez pewnego dekodowania; lokalizacja w kopii i w odczycie MCP | rejected — brief mówi 2048 px |
| **2048 px, JPEG 85, bez EXIF** | zgodne z briefem; jeden format dla każdego wejścia; kopia ok. 0,1–0,2 GB przy 243 zdjęciach (H3); żadnej lokalizacji ani modelu telefonu w kopii i w MCP; sprawdzone w Grobingu | data i miejsce zrobienia nie przechodzą — trzeba je odczytać z oryginału, gdy przyjdzie potrzeba | **chosen** |
| 2048 px, JPEG 85, z EXIF | data i miejsce w aplikacji bez nowej kolumny | współrzędne domów znajomych w każdej kopii na Dysku i w tym, co przeczyta Claude przez MCP; EXIF po obrocie trzeba poprawiać (orientacja) | rejected (stop #1, D5) |
| 2048 px bez EXIF, **data zrobienia w bazie** | data zostaje, bez lokalizacji | nowa kolumna = pierwsza migracja schematu, a żaden ekran tego zadania daty nie pokazuje; ISSUE-018 i tak doda datę z nazwy i aparatu dla zdjęć z folderu | rejected teraz — wraca z ISSUE-018 |
| 1600 / 1280 px | najmniejsza kopia | przybliżenie twarzy na zdjęciu grupowym miękkie albo bezużyteczne | rejected |
| Spójność: usunięcie czeka na zamek kopii (bez sprzątania) | prostsze | usunięcie zdjęcia może czekać na kopię w tle; pliki po przerwanym dodawaniu zostają na zawsze | rejected (jak w Grobingu) |

## Consequences
- **Positive:** brak nowych uprawnień; kopia rośnie o zdjęcia raz (stany dni to same bazy); prywatność — w aplikacji, kopii i MCP nie ma
  lokalizacji ani modelu telefonu; wzór sprawdzony w Grobingu.
- **Negative / trade-offs:**
  - zdjęcie w aplikacji nie zastąpi oryginału do druku ani dużego powiększenia;
  - „spotkanie ze zdjęć” (*Parked*) musi czytać datę i miejsce z oryginału w chwili wyboru;
  - plik usuniętego zdjęcia zostaje w `media/` do najbliższego sprzątania (przed następną kopią albo przy starcie; zdjęcie dodane mniej niż
    godzinę wcześniej — dłużej) — do tego czasu odcisk różni się od tego sprzed dodania, więc do ISSUE-023 wczytanie kopii jeszcze odmawia;
  - kod natywny nie ma testu automatycznego w `flutter test` — sprawdza go agent na emulatorze;
  - odcisk liczy SHA-256 każdego zdjęcia, więc „Stan danych”, kopia i wczytanie kopii zwalniają z liczbą zdjęć — krok 0 [[ISSUE-017-photos]]
    mierzy to przy 243 zdjęciach.

## Follow-up — 2026-12-19, [[ISSUE-017-photos]]
- **Krok 0 (falsyfikator)** na emulatorze, build profile, 243 wymyślone zdjęcia po 0,77 MB (186,5 MB): kopia 187,0 MB i 45 s — w progach.
  Znaleziony błąd kodu sprzed zdjęć: kopia liczyła SHA-256 wszystkich zdjęć osobno dla stanu bieżącego i każdego z 30 stanów dni (173 s
  przy połowie danych). Teraz skróty zdjęć liczą się raz na kopię (`digestMediaFiles`, `mediaDigests`) — **definicja odcisku bez zmian**.
- **Odcisk na „Stanie danych” 8,6 s** (próg 5 s) → decyzja autora: opcja (a) — SHA-256 plików zdjęć liczy w silniku aplikacji kod natywny
  (`MessageDigest`, `PhotoPreparation.kt` → `sha256`): ok. 1 s, ten sam odcisk co Dart (sprawdzone na emulatorze). Izolaty i kopia w tle
  liczą w Darcie. Odrzucone: (b) zostawić 8,6 s; (c) pamięć skrótów po nazwie, rozmiarze i czasie — odcisk przestałby czytać pliki.
- Wdrożone i sprawdzone: bramka na prawdziwej kopii 16 z 16 (1186 zdjęć), odtworzenie na drugim emulatorze z tym samym odciskiem, F1:
  obrót z EXIF w pikselach, bez EXIF i GPS.
