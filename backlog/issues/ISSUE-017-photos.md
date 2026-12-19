---
title: "ISSUE-017 — Zdjęcia przy spotkaniu i osobie"
type: issue
stage: 3
priority: MUST
created: 2026-12-19
updated: 2026-12-19
---

# ISSUE-017 — Zdjęcia przy spotkaniu i osobie

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („zdjęcia przy spotkaniu i osobie”), krok 2 z §3a — **„Dopisuje kilka słów albo zdjęcie — od razu albo
następnego dnia”** — i „jak to wyglądało” z wizji; sygnał 2 z §1 liczy spotkania z notatką **albo zdjęciem**. „Gotowe, gdy” z tabeli: **dodane
z galerii, są w kopii i wracają po odtworzeniu** · z [[ISSUE-010-meeting-list]] (D4 = a): migracja schematu zmienia odcisk danych, więc musi
przeliczyć zapis importu (`import.json`), gdy przed migracją się zgadzał.

**Co już jest** (od [[ISSUE-003-data-model]], [[ISSUE-006-backup]], [[ISSUE-007-restore]]): miejsce na zdjęcie w schemacie v1 — `media`
(ścieżka pliku), `meeting_media` i `person_media` z kolejnością, kształt Grobinga (jego ADR-009) · kopia ma `media/` ([[backup-format]]),
a odcisk danych liczy każdy plik zdjęcia (`lib/data/data_state.dart`) · odtworzenie podmienia folder `media/` razem z bazą · „Stan danych”
pokazuje liczbę zdjęć (dziś 0). **Czego nie ma:** nic zdjęć nie dodaje ani nie pokazuje; sprzątanie plików bez wiersza czeka na to zadanie
(`lib/backup/backup_service.dart`); import odmawia przy każdym wierszu zdjęć jako „wpisie, którego nie ma w żadnej kopii”
(`lib/import/importer.dart` → `recordsMadeInThisApp`).

Zadanie dokłada:
- **wybór z galerii** systemowym oknem wyboru zdjęć — bez uprawnień do pamięci i bez internetu;
- **kopię dostępową**: zdjęcie zmniejszone do 2048 px ([[PROJECT_BRIEF]] → *Architecture*), JPEG, **bez EXIF**, więc także bez lokalizacji;
  oryginał zostaje w galerii (wzór: Grobing ADR-008);
- **zdjęcia spotkania i osoby na ekranach**: dodanie (przy „Nowym spotkaniu” i później), podgląd na cały ekran, usuwanie z „Cofnij” — układ,
  miejsca i kolejność ustala `ui` (O2–O5);
- **spójność plików z kopią**: plik przed wierszem, sprzątanie plików bez wiersza (Grobing ADR-008 pkt 3);
- **co ponowny import robi ze zdjęciami** (O1 — decyzja autora).

**Dotyka danych:** nowe pliki w folderze danych, usuwanie, kopia i odtworzenie ze zdjęciami, zachowanie importu — obowiązuje bramka „Dotyka
danych” ([[DEFINITION_OF_DONE]]) z przejściem na prawdziwej kopii. **Schemat:** v1 ma już miejsce na zdjęcie, jego łącza i kolejność, więc
migracja jest potrzebna tylko wtedy, gdy specyfikacja doda coś, czego v1 nie ma: zdjęcie w kółku osoby z kadrem, tło, podpis albo datę zdjęcia
(O3). Wtedy będzie to **pierwsza migracja tej aplikacji**: migawka `pre-update/`, kopia v1 odtwarzana w v2 i przeliczenie `import.json`
(wiersz z ISSUE-010).

**Do ISSUE-023:** stara aplikacja nie ma zdjęć ([[RECON]] → *SoT*), więc w starej nic się ich nie wpisuje. Ponowny import zastępuje jednak
dane w całości — dlatego O1.

## Acceptance Criteria
> Punkt wyjścia z tabeli; układ, wejścia, teksty i zabezpieczenia ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1
> (D1 = a, D2 = Z-b, D3 = M1, D4 = N-a, D5 = E-a). Zamknięte 2026-12-19: każdy warunek ma dowód w *Verification*; bramka na prawdziwej
> kopii 16 z 16; stop #2 — „ok, ok, ok”. Bez migracji schematu (F-f). Po kroku 0 decyzja autora: odcisk zdjęć liczony natywnie.

- [x] **Dodanie z galerii:** przy spotkaniu i przy osobie (miejsca — O2, O4), jedno albo kilka zdjęć naraz. Systemowe okno wyboru, **bez
      nowego uprawnienia** w manifeście wydania (nadal bez `INTERNET`, bez uprawnień do pamięci i zdjęć). Zapisany plik: JPEG, dłuższy bok
      ≤ 2048 px (mniejsze bez powiększania), orientacja zapisana w pikselach, **bez EXIF** — sprawdzone na zdjęciu z obrotem w EXIF
      i lokalizacją GPS.
- [x] **Zapis:** plik trafia do `media/` **przed** wierszem; wiersz `media` i łącze w jednej transakcji, nowe zdjęcie na końcu listy,
      `position` 0, 1, 2… bez dziur. Przerwany zapis nie zostawia wiersza bez pliku; plik bez wiersza zabiera sprzątanie.
- [x] **Pokazanie:** zdjęcia spotkania na jego szczegółach, zdjęcia osoby na jej ekranie (O2, O3), podgląd na cały ekran (O5). Miniatury
      dekodowane w rozmiarze kafelka, więc ekran z wieloma zdjęciami nie zwalnia.
- [x] **Usuwanie zdjęcia:** zabrane ze spotkania albo osoby; wiersz `media` bez żadnego łącza znika w tej samej transakcji, plik — przy
      sprzątaniu. Po „Cofnij” **ten sam odcisk danych**, także plików.
- [x] **Usunięcie spotkania ze zdjęciami:** łącza zdjęć znikają jak dziś, a od teraz także wiersz `media` bez łączy; „Cofnij” → **ten sam
      odcisk**. Usunięcie osoby ze zdjęciami — odmowa jak dziś (D1 = b z [[ISSUE-012-persons]]) albo według O2.
- [x] **Sprzątanie:** przed migawką każdej kopii i przy starcie, pod zamkiem danych: plik w `media/` bez wiersza, starszy niż godzina, znika;
      plik z wierszem — nigdy. Kopia zrobiona w trakcie dodawania albo usuwania zdjęcia ma każdy plik, który nazywa jej migawka.
- [x] **Kopia i odtworzenie:** kopia ze zdjęciami z jednego emulatora odtworzona przez ekran na drugim → ten sam odcisk i te same pliki
      (SHA-256); stan z wybranego dnia wraca ze zdjęciami tej kopii ([[backup-format]] → *Known limits*).
- [x] **„Stan danych”:** liczba zdjęć = wiersze `media`; odcisk zmienia się po dodaniu zdjęcia i wraca po „Cofnij” usunięcia.
- [x] **Ponowny import** według O1 — test dla dodania, usunięcia i „Cofnij”.
- [x] **Bramka „Dotyka danych”:** na prawdziwej kopii, na jednorazowym emulatorze: wymyślone zdjęcia dodane do prawdziwych spotkań i osób,
      kopia odtworzona na drugim emulatorze z tym samym odciskiem; każde zdjęcie usunięte i przywrócone, spotkanie ze zdjęciami usunięte
      i przywrócone — za każdym razem ten sam odcisk; import zachowuje się według O1. Przy migracji (O3) — także prawdziwa kopia v1 przeniesiona
      do v2: liczby zgodne, `import.json` przeliczony. Skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Rozmiar kopii ze zdjęciami (sygnał dla H3):** kopia z 243 wymyślonymi zdjęciami 2048 px na emulatorze — rozmiar pliku, czas kopii
      i czas odcisku zapisane. H3 na prawdziwych zdjęciach rozstrzyga ISSUE-018.
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta
      zdjęcie (np. „Zdjęcie 2 z 5”) i przyciski po polsku · tekst 200 % bez ucinania · pasek „Cofnij” nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Zdjęcia z folderu na komputerze ze spisem** → ISSUE-018: dopasowanie do spotkań, data zdjęcia z nazwy i aparatu, prawdziwy pomiar H3.
- **Spotkanie ze zdjęć** (data i miejsce ze zdjęcia) — *Parked*. **Aparat** (zrobienie zdjęcia z aplikacji) — „Gotowe, gdy” mówi
  „z galerii”; budzi się, gdy autor poprosi.
- **Oryginały w aplikacji**, druk i przybliżanie ponad 2048 px ([[PROJECT_BRIEF]] → *Architecture*) · **edycja zdjęć**: obrót, przycięcie
  pliku, filtry.
- **Zdjęcie w kółku osoby i kadr** — to miejsce awatara (D-013, ISSUE-033), chyba że O3 rozstrzygnie inaczej.
- **Tryb pokazywania** (czy zdjęcia widać przy pokazywaniu innym) → ISSUE-020 · **wspólna historia ze zdjęciami** → ISSUE-019.
- **Telefon autora** → ISSUE-022: HEIF z prawdziwego aparatu, rozmiar wydania, czas odcisku i sprzątania przy setkach zdjęć · **kopia plik
  po pliku** — *Parked* (budzi się przy 500 MB) · **odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).

## Technical Notes
- **Wzór — Grobing** (`{grobing}`, tylko do odczytu; przeczytane 2026-12-19: `04_ARCHITECTURE/decisions/ADR-008`, `ADR-009`, `ADR-010`,
  `ADR-013`, `pubspec.yaml`, spis `lib/app/photo/`, `lib/data/photos.dart`). Własnymi słowami:
  - **Kopia dostępowa** (ADR-008): JPEG jakości 85, dłuższy bok najwyżej 2048 px, obrót z EXIF zapisany w pikselach, bez EXIF. Robi ją kod
    natywny `PhotoPreparation.kt` (`ImageDecoder` od Androida 9, `BitmapFactory` + `ExifInterface` niżej), bo `image_picker` nie zmniejsza
    HEIF. Wybór: `image_picker` 1.2.4 z włączonym Android Photo Picker (`image_picker_android` 0.8.13+17) — bez uprawnień do pamięci
    i aparatu; wersje przypięte dokładnie, zmiana to przegląd. Na Androidzie 16 okno wymaga „Gotowe” nawet przy jednym zdjęciu — poza
    kontrolą aplikacji.
  - **Spójność z kopią** (ADR-008 pkt 3): jedna lista plików dla odcisku i archiwum, robiona po migawce bazy; dodanie — plik powstaje poza
    `media/`, potem przeniesienie, a dopiero potem wiersz; usunięcie kasuje tylko wiersz; plik bez wiersza zabiera **sprzątanie**
    (`sweepOrphanMedia`) pod zamkiem danych — przed każdą kopią i przy starcie, tylko plik starszy niż godzina.
  - **Rekord i łącza** (ADR-009): wiersz `media` bez łącza nie przeżywa transakcji, która go takim zostawiła. Kadr (ADR-010) i tło (ADR-013)
    to kolumny łącza — u nas tylko, gdy O3 = zdjęcie w kółku.
  - **Inaczej niż w Grobingu:** Grobing nie ma zdjęć spotkania; zdjęcia osoby zapisuje z „Zapisz” formularza, a tu ekrany zapisują od razu
    (wzór aplikacji: notatki, tematy — z „Cofnij”); bez profilowego (miejsce awatara).
- **Co już robi kod** (`friendsheet-code`): `data_state.dart` liczy SHA-256 każdego pliku w `media/` do odcisku (definicja Grobinga);
  `backup_archive.dart` bierze jedną listę plików dla odcisku i archiwum; `data_stamp.dart` widzi zmianę plików zdjęć przy „czy robić kopię”;
  `restore_service.dart` i `restore_swap.dart` podmieniają `media/` razem z bazą; `deletion.dart` usuwa łącza zdjęć razem ze spotkaniem
  (wiersze `media` zostają — do zmiany); usunięcie osoby z wierszem w `person_media` kończy się odmową (D1 = b); importer liczy każdy wiersz
  `media`, `meeting_media` i `person_media` jako wpis spoza kopii i odmawia.
- **Ile:** [[RECON]] — folder zdjęć autora 243 pliki, 589 MB (ISSUE-018); brief H3 szacuje kopię ze zdjęciami na 0,1–0,17 GB. Kopia bez zdjęć:
  5,31 MB przy 31 stanach ([[backup-format]] → *Evidence*). Zdjęcia nie wchodzą do stanów dni, więc kopia rośnie o zdjęcia raz. Odcisk przy
  setkach zdjęć: w Grobingu 4,9 s na 205 MB na komputerze — liczą go „Stan danych”, kopia i każde wczytanie kopii (D4).
- **Zdjęcia do testów i zrzutów wyłącznie wymyślone i generowane w kodzie** w chwili testu (jak `lib/dev/fictional_photo.dart` Grobinga) —
  nigdy zdjęcie z telefonu ani z sieci. Strażnik danych przepuszcza obrazy tylko w `android/app/src/main/res/` i `docs/screenshots/`
  (`personal-data.md`), więc plik testowy JPEG w repo nie przejdzie i nie powinien.
- **Przykłady wyłącznie z wymyślonymi** osobami i spotkaniami (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-).

### Rozstrzygnięte na stopie #1 (2026-12-19) — było `⚠️ OPEN` (O1 → D1 = a, O2 → D2 = Z-b, O3 → [[zdjecia]] F-f — bez zdjęcia w kółku, bez migracji, O4 → D3 = M1 i D4 = N-a, O5 → [[zdjecia]] F-a–F-e, F-h)
- **O1 — ponowny import a zdjęcia** (dane; decyzja autora, bo zmienia, od kiedy zdjęcia są w użyciu). Dziś import odmawia przy każdym wierszu
  zdjęć, a zapis importu liczy też pliki zdjęć. (a) **jak każda zmiana w nowej aplikacji (D4):** zdjęcie dodane przed ISSUE-023 zatrzymuje
  wczytanie kopii, a usunięte — przestaje; import bez zmian; zdjęcia na co dzień od przejścia · (b) **zdjęcia przeżywają import:** import
  zapamiętuje łącza po `legacy_id` spotkania i osoby i wstawia je z powrotem, a zapis importu liczy wszystko poza zdjęciami; potrzebna reguła
  dla zdjęcia przy spotkaniu albo osobie, których nie ma w nowej kopii; nowa ścieżka zapisu w imporcie — ADR · (c) **dodawanie ukryte do
  przejścia:** ekrany są, ale zdjęcia dochodzą dopiero przy ISSUE-023. Ta sama decyzja dotknie zdjęć z folderu (ISSUE-018), jeśli przyjdą
  przed przejściem. **Robocze założenie dla `ui`: (a)** — to samo zdanie D5, co przy innych zmianach.
- **O2 — zdjęcia na ekranie osoby** (`ui`): tylko zdjęcia dodane do osoby · także zdjęcia spotkań, na których była (wyliczone, bez łącza) ·
  „kto jest na zdjęciu” przy zdjęciu spotkania dokłada łącze osoby (wzór Grobinga). Usunięcie osoby ze zdjęciami: odmowa jak dziś czy
  zabiera jej łącza.
- **O3 — zdjęcie w kółku nagłówka osoby** (`ui`; rozstrzyga, czy jest migracja). Rekomendacja robocza: **nie** — kółko to miejsce awatara
  (D-013, ISSUE-033). Tak → kadr przy łączu (Grobing ADR-010) = migracja v1 → v2 ze wszystkim, co wyżej.
- **O4 — gdzie dodaje się zdjęcie spotkania** (`ui`): „Nowe spotkanie” ([[kierunki]]: „waga i zdjęcie w »Więcej«”), szczegóły spotkania,
  wiersz listy („Dopisz” z [[ISSUE-011-notes]]); ile zdjęć naraz; ile dotknięć dokłada do typowego wpisu (H2: 11 · 7); czy „spotkania bez
  notatki z ostatnich dni” liczą także zdjęcie (sygnał 2 briefu).
- **O5 — podgląd i kolejność** (`ui`): pełny ekran z przesuwaniem i przybliżeniem; kolejność — dodania czy z przestawianiem; usuwanie
  z podglądu, z siatki czy z obu, z „Cofnij”.


**Po `ui` (2026-12-19):** O3 rozstrzygnięte jako decyzja projektowa [[zdjecia]] F-f — **bez zdjęcia w kółku, więc schemat v1 bez migracji**;
O5 — decyzje F-a–F-e, F-h ([[zdjecia]]). Na stop #1: O1 → D1, O2 → D2, O4 → D3 i D4, a ADR-005 → D5.

## Implementation plan
> `planning`, 2026-12-19 (auto-flow, po `ui`). Specyfikacja: [[zdjecia]] (nowa — sekcja #Z1–#Z7, podgląd #V1–#V6, decyzje F-a–F-k);
> [[spotkanie]] #P17 i #P7; [[osoba]] #R20; [[nowe-spotkanie]] #11a i #13. Makieta (od razu w trwałym miejscu poza gitem):
> `file:///C:/Programowanie/Friendsheet/_prototypy/zdjecia/makieta-zdjecia.html` — warianty D2–D4 obok siebie.
> Decyzja techniczna: [[ADR-005-photo-access-copy-and-consistency]] (proposed). **Schemat v1, format kopii v1 i odtworzenie bez zmian;
> import — według D1.**

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Zdjęcia a ponowne wczytanie kopii do przejścia** (O1) | **(a)** jak każda zmiana w nowej aplikacji: zdjęcie dodane do prawdziwego spotkania przed ISSUE-023 zatrzymuje wczytanie kopii („w aplikacji jest 1 wpis, którego nie ma w żadnej kopii — import by go skasował”); po usunięciu zdjęcia wczytanie wraca, gdy sprzątanie zabierze plik (najpóźniej po następnej kopii albo przy starcie) · **(b)** zdjęcia przeżywają wczytanie: import odkłada je i podpina z powrotem do tych samych spotkań i osób, a zdjęcia nie liczą się jako zmiana; potrzebna reguła, gdy spotkanie ze zdjęciem zniknęło ze starej, i osobny ADR — ok. pół sesji więcej i nowa droga zapisu w imporcie · **(c)** „Dodaj zdjęcia” ukryte do przejścia — ekrany są, ale używasz ich od ISSUE-023 | **(a).** Ta sama reguła co dla spotkań, notatek, osób i tematów; import bez zmian, więc nic nie może zgubić zdjęć po cichu. Zdjęć na co dzień i tak używasz od przejścia, a do niego zostało 6 zadań. Skutek dla ISSUE-018: zdjęcia z folderu też zatrzymają wczytanie — ich paczkę wczytasz po ostatnim imporcie (decyzja przy ISSUE-018) |
| D2 | **Ekran osoby** (O2) — makieta, sekcja 3 | **Z-b:** zdjęcia dodane do osoby, a pod nimi „Ze spotkań · 12” — 6 zdjęć ze spotkań, na których była, i „Pokaż wszystkie”; w podglądzie „Pokaż spotkanie”, bez usuwania · **Z-a:** tylko zdjęcia dodane do osoby | **Z-b.** Zdjęcie dodane raz przy spotkaniu widać u każdej osoby z tego spotkania — bez dodawania drugi raz. Minus: zdjęcie grupowe stoi też u osoby, której na nim nie widać |
| D3 | **Gdzie zdjęcia na szczegółach spotkania** (O4) — makieta, sekcja 1 | **M1:** ostatnia sekcja, pod notatkami, „Dodaj zdjęcia” jak „Dopisz notatkę” · **M2:** na górze, pod dniem — pierwsze, co widać; „Kto” zjeżdża niżej | **M1.** Kolejność jak w zdaniu z briefu: kto był, co się działo, jak to wyglądało. Notatka i zdjęcie, obie drogi kroku 2, w jednym miejscu |
| D4 | **Gdzie dodajesz zdjęcie przy „Nowym spotkaniu”** (O4) — makieta, sekcja 4 | **N-a:** wiersz „Zdjęcia · można później” pod notatką, widoczny od razu · **N-b:** w „Więcej”, pod wagą. Typowy wpis bez zdjęcia: +0 w obu; z jednym zdjęciem N-a +3, N-b +4 dotknięcia | **N-a.** Krok 2 briefu stawia „kilka słów albo zdjęcie” obok siebie; schowane w „Więcej” łatwo pominąć |
| D5 | **Data i miejsce w zdjęciu — przed czym się chronimy?** ([[ADR-005-photo-access-copy-and-consistency]]) | **E-a:** aplikacja trzyma zdjęcie 2048 px **bez** daty, miejsca i modelu telefonu; oryginał z tym wszystkim zostaje w galerii · **E-b:** z datą i miejscem (współrzędne GPS, jeśli aparat je zapisał) | **E-a.** Chronimy się przed współrzędnymi domów znajomych w każdej kopii na Dysku i w tym, co przeczyta Claude przez MCP (ISSUE-028). Kosztuje: przyszłe „spotkanie ze zdjęć” (*Parked*) przeczyta datę z oryginału w chwili wyboru. Wzór Grobinga, który już zatwierdziłeś |

**Stop #1 — 2026-12-19, autor: „tak, bierzemy rekomendacje”** → D1 = (a) (zdjęcie zatrzymuje wczytanie kopii jak każda zmiana; import
bez zmian zachowania), D2 = Z-b (zdjęcia osoby i „Ze spotkań · N”), D3 = M1 (pod notatkami), D4 = N-a (wiersz pod notatką), D5 = E-a (bez
EXIF; [[ADR-005-photo-access-copy-and-consistency]] → accepted). Zgoda obejmuje krok 0 na emulatorze i bramkę na prawdziwej kopii (same
liczby). Bez ADR-006 — przy D1 = (a) import się nie zmienia.

Bez decyzji, do wiadomości:
- **Bez migracji schematu** (O3 → [[zdjecia]] F-f): miejsce na zdjęcia jest od v1, a kółko osoby zostaje dla inicjału i awatara. Wiersz
  z ISSUE-010 („migracja musi przeliczyć `import.json`”) przechodzi na pierwsze zadanie, które zmieni schemat (ISSUE-018 albo ISSUE-033) —
  `docs` przy zamknięciu.
- **Krok 0 to pomiar kopii z 243 wymyślonymi zdjęciami na emulatorze** (sygnał dla H3; prawdziwe zdjęcia — ISSUE-018). Za duża albo za wolna
  kopia = stop przed resztą.
- **Bramka na prawdziwej kopii** — skrypt na tym komputerze, same liczby i odcisk; zgoda na plan = zgoda na ten przebieg.

### What you will see after this task
Przy rekomendacjach: na „Nowym spotkaniu” pod notatką stoi „Zdjęcia · można później” i „Dodaj zdjęcia”. Systemowe okno pokazuje galerię;
wybrane zdjęcia stają jako miniatury, dotknięcie zdejmuje je z wyboru, a „Zapisz spotkanie” czeka sekundę czy dwie, aż się przygotują. Panel
„Zapisane!” liczy też zdjęcia. Na szczegółach spotkania pod notatkami jest siatka zdjęć i „Dodaj zdjęcia”. Dotknięcie zdjęcia otwiera je na
cały ekran na ciemnym tle: przesuwasz palcem albo „‹ Poprzednie / Następne ›”, przybliżasz dwukrotnym dotknięciem albo palcami. ⋮ → „Usuń
zdjęcie” → okno → pasek z „Cofnij”. Na ekranie osoby pod „Spotkaniami razem” są jej zdjęcia i „Ze spotkań · N”. „Stan danych” liczy
zdjęcia, kopia je zawiera, a odtworzenie przywraca. Na Twój telefon trafi w ISSUE-022.

### Technical choices (not for decision)
- **Wybór i przygotowanie** (ADR-005, wzór Grobinga): `image_picker` 1.2.4 + `image_picker_android` 0.8.13+17 +
  `image_picker_platform_interface` 2.11.2, przypięte dokładnie, z `useAndroidPhotoPicker = true`; `pickMultiImage(limit: 20)` bez
  `maxWidth` i `imageQuality`. `PhotoPreparation.kt` z Grobinga (pakiet `com.friendsheet.journal`, kanał w `MainActivity`): `ImageDecoder`
  od Androida 9, `BitmapFactory` + `ExifInterface` na 7–8 (minSdk sprawdzi `dev`), JPEG 85, ≤ 2048 px, obrót w pikselach, bez EXIF; wynik
  w katalogu roboczym w pamięci podręcznej aplikacji, nie w `media/`. Dart: `lib/photos/photo_preparer.dart` (interfejs + kanał; w testach
  atrapa).
- **Zapis** — `lib/photos/photo_writer.dart`, czysty Dart z `drift`, bez Fluttera (używa go skrypt bramki): `addMeetingPhoto` /
  `addPersonPhoto` — plik przeniesiony do `media/zdjecia/<32 hex>.jpg` i dotknięty czasem „teraz” **przed** transakcją, w niej wiersz `media`
  i łącze na końcu listy; `deletePhoto` — łącze i wiersz `media` bez łączy w jednej transakcji, zwraca migawkę z `id`; `undoDeletePhoto` —
  wstawia ją z powrotem na to samo miejsce, **odmawia, gdy pliku nie ma**; `sweepOrphanMedia(db, mediaDir, olderThan: 1 h)` — pliki bez
  wiersza, potem puste katalogi. „Nowe spotkanie”: pliki przenoszone przed transakcją spotkania, wiersze w niej (`meeting_writer.dart`).
- **Odczyt** — `lib/photos/photo_list.dart`: zdjęcia spotkania i osoby po `position`; przy D2 = Z-b — zdjęcia spotkań osoby
  (`meeting_persons` ⨝ `meeting_media`, od najnowszego dnia, w spotkaniu po `position`) z liczbą.
- **Usunięcie spotkania** (`lib/meetings/deletion.dart`): łącza zdjęć znikają jak dziś, **od teraz także wiersze `media` bez łączy**, w tej samej
  transakcji i w migawce; „Cofnij” je przywraca, a odmawia, gdy któregoś pliku już nie ma. Okno #P7 liczy zdjęcia.
- **Sprzątanie pod zamkiem danych** (`DataLock`): w `backup_service.dart` przed znacznikiem i migawką każdej kopii (z przycisku i w tle) oraz
  przy starcie (`main.dart`), błąd sprzątania nigdy nie przerywa kopii (plik zostaje do następnego). Lista plików dla odcisku i archiwum
  już jest jedna i robiona po migawce (`backup_archive.dart`) — bez zmian.
- **Import przy D1 = (a):** bez zmiany zachowania; `recordsMadeInThisApp` liczy zdjęcie **raz** (wiersz `media`), a nie każde łącze — dziś
  jedno zdjęcie dałoby „2 wpisy”. Przy (b) — osobny ADR-006 i plan importu przed budową.
- **Ekrany:** `lib/app/photo_section.dart` (#Z1–#Z7, wspólny dla spotkania i osoby; miniatury `Image.file` z `cacheWidth` w rozmiarze kafelka),
  `lib/app/photo_viewer_screen.dart` (#V1–#V6: `PageView` + `InteractiveViewer`, przyciski, role ciemne w obu trybach, pasek „Cofnij” —
  wzór `undo_bar.dart`), `meeting_screen.dart` (#P17, #P7), `person_screen.dart` (#R20), `new_meeting_screen.dart` (#11a, #13), teksty
  i odmiana w `polish.dart` („3 zdjęcia”, „5 zdjęć”).
- **Wymyślone zdjęcia** (`tool/fake_photos.dart`): obrazy rysowane w kodzie (wzór `fictional_photo.dart` Grobinga), z szumem, żeby JPEG
  ważył jak zdjęcie; zapis **poza repo**, na emulator przez `adb push` do galerii. W testach — bajty generowane w teście. Żadnego pliku
  obrazu w repo (strażnik i tak odmówi).
- **Bez nowych uprawnień** (test manifestu i `aapt` na wydaniu: bez `INTERNET`, bez `READ_MEDIA_*`, `READ_EXTERNAL_STORAGE`, `CAMERA`),
  **bez zmiany schematu, formatu kopii i odtworzenia.**

### Steps
0. **Falsyfikator** (`dev`, po przeniesieniu `PhotoPreparation.kt`, przed resztą): na emulatorze 243 wymyślone obrazy 4000 × 3000 przez
   prawdziwe przygotowanie → `media/` i wiersze przy wymyślonych spotkaniach. Zmierzyć: średni rozmiar pliku, rozmiar pliku kopii, czas kopii
   z przycisku i w tle, czas odcisku na „Stanie danych” i przy wczytaniu kopii, czas sprzątania. Plus F1: zdjęcie z aparatu emulatora pionowo
   i poziomo z lokalizacją (`geo fix`) → JPEG ≤ 2048 px, obraz prosto, plik bez segmentu EXIF (sprawdzone skryptem na komputerze).
   **Stop**, gdy kopia > 500 MB (próg *Parked* „kopia plik po pliku”), kopia w tle nie mieści się w czasie zadania w tle albo odcisk na „Stanie
   danych” trwa dłużej niż 5 s — wtedy decyzja autora przed resztą.
1. **`dev`:** zależności, `PhotoPreparation.kt`, `lib/photos/` (preparer, writer, list, sprzątanie), `deletion.dart`, licznik w importerze,
   sprzątanie w kopii i przy starcie — z testami (`qa` dopisze resztę).
2. **`dev`:** ekrany według D2–D4, `polish.dart`, `tool/fake_photos.dart`.
3. **`dev`:** `tool/photo_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
4. **`qa`:** testy na każdy warunek, emulator, przegląd `ui` jako subagent, bramka, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 dodanie z galerii | test widżetu (atrapa okna i przygotowania): „Dodaj zdjęcia” na spotkaniu, osobie i „Nowym spotkaniu” dodaje wybrane w kolejności, limit 20 · test manifestu + `aapt` na wydaniu: żadnego nowego uprawnienia · emulator (F1): JPEG ≤ 2048 px, obrót z EXIF w pikselach, **bez EXIF** (skrypt na komputerze szuka segmentu APP1 i GPS — 0), mniejsze bez powiększania |
| 2 zapis | testy `photo_writer`: plik w `media/` przed wierszem; `position` 0, 1, 2…; przerwanie po przeniesieniu, a przed transakcją → wiersza nie ma, plik jest i zabiera go sprzątanie; błąd w transakcji → nic nie zapisane · „Nowe spotkanie”: zdjęcia w transakcji spotkania, odrzucone spotkanie → 0 wierszy |
| 3 pokazanie | testy widżetu: siatka w kolejności, czytnik „Zdjęcie 2 z 5”, podgląd od dotkniętego, przyciski na końcach nieaktywne, Z-b z liczbą i „Pokaż wszystkie” · test: miniatura z `cacheWidth` · emulator: 40 zdjęć bez zacięć (build profile) |
| 4 usuwanie zdjęcia | testy: usunięcie → wiersz `media` znika z łączem, plik zostaje; „Cofnij” → **ten sam odcisk**; „Cofnij” bez pliku → odmowa i zdanie #V6 · test widżetu: ⋮ → okno → pasek, przy czytniku pasek nie znika sam |
| 5 usunięcie spotkania i osoby | testy `deletion.dart`: spotkanie z 3 zdjęciami — wiersze `media` znikają, „Cofnij” → ten sam odcisk; okno #P7 liczy zdjęcia · osoba z własnym zdjęciem — odmowa „na 1 zdjęciu” (jest od ISSUE-012, test dla pewności) |
| 6 sprzątanie | testy z zegarem: plik bez wiersza starszy niż 1 h znika, młodszy zostaje, plik z wierszem nigdy, puste katalogi znikają · test kopii: zdjęcie dodane i usunięte między migawką a archiwum — kopia ma każdy plik swojej migawki (F4 Grobinga) · sprzątanie przy starcie i przed kopią woła się pod zamkiem |
| 7 kopia i odtworzenie | test: archiwum ze zdjęciami — `media/` i `files[]` zgodne, odcisk z manifestu = odcisk bazy · emulator: kopia ze zdjęciami z jednego emulatora odtworzona przez ekran na drugim → ten sam odcisk, te same SHA-256 plików · stan dnia wraca ze zdjęciami tej kopii |
| 8 „Stan danych” | test: liczba zdjęć = wiersze `media`; odcisk po dodaniu inny, po „Cofnij” usunięcia taki sam |
| 9 ponowny import (D1) | testy: po dodaniu zdjęcia import odmawia „1 wpis” (nie „2”) i niczego nie zmienia; po usunięciu i sprzątaniu — wczytanie znów możliwe; po „Cofnij” usunięcia — odmowa jak przed usunięciem |
| 10 bramka „Dotyka danych” | `tool/photo_check.dart` na prawdziwej kopii — niżej; test skryptu na wymyślonej kopii: wszystko „OK” i **w wyniku nie ma ani jednej nazwy z kopii** |
| 11 rozmiar kopii (H3) | krok 0 — liczby w *Dev report* |
| 12 wygląd i dostępność | `expectTouchAndContrast` na sekcji i podglądzie w obu trybach · test: podgląd w rolach ciemnych także w jasnym · test etykiet czytnika (miniatura, podgląd, plakietka ✕) · emulator: tekst 200 %, drzewo dostępności, animacje wyłączone (zmiana zdjęcia bez przesuwania), klawiatura — ramka fokusu na miniaturze na zewnątrz |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, brak prądu):
  - *przygotowanie zdjęcia* — wynik powstaje w katalogu roboczym poza `media/`; przerwanie zostawia tam plik, który aplikacja czyści przy
    starcie. Baza i `media/` nietknięte;
  - *między przeniesieniem pliku a transakcją* — plik w `media/` bez wiersza: niczego nie psuje (odcisk go liczy, kopia go zawiera, wiersza
    nie ma), sprzątanie zabierze go po godzinie. **Nigdy odwrotnie** — wiersz nie powstaje przed plikiem;
  - *transakcja* (dodanie, usunięcie, usunięcie spotkania, „Cofnij”) — SQLite cofa całość: albo jest wszystko, albo nic;
  - *sprzątanie* — kasuje tylko pliki bez wiersza, pod zamkiem danych, więc nie trafi na plik, który kopia właśnie pakuje; przerwane zostawia
    resztę na następny raz. Wierszy nie rusza nigdy;
  - *kopia i odtworzenie* — bez zmian od ISSUE-006 i ISSUE-007: przerwana kopia zostawia poprzedni plik na Dysku, przerwane odtworzenie —
    poprzednie dane w całości (podmiana bazy razem z `media/`).
- **Migracja i migawka:** nie ma — schemat v1 bez zmian. Mechanizm migawki `pre-update/` czeka na pierwszą migrację.
- **Prawdziwa kopia:** `tool/photo_check.dart <kopia z 2026-12-14> <folder>` na tym komputerze, folder w `personal_data_dir`, usunięty po
  sprawdzeniu. Baza z importu kopii kodem aplikacji, zdjęcia — wymyślone pliki. Sprawdza: **każde** spotkanie i **każda** osoba dostaje
  zdjęcie · każde zdjęcie usunięte i przywrócone („Cofnij”) → ten sam odcisk · każde spotkanie ze zdjęciem usunięte i przywrócone → ten sam
  odcisk · osoba ze zdjęciem — odmowa usunięcia · sprzątanie z zegarem: zostają dokładnie pliki z wierszem · kopia zapisana kodem aplikacji
  (testowy klucz) i odtworzona do katalogu tymczasowego → ten sam odcisk, te same SHA-256 · import po zdjęciach odmawia z liczbą = liczba
  zdjęć, po usunięciu wszystkich i sprzątaniu odcisk = zapis importu. **Wypisuje tylko liczby, odciski i „OK / NIEZGODNE”** (`personal-data.md`).
  Wzór: `tool/backup_check.dart` i `tool/topic_check.dart`.
- **Przed czym się chronimy:** utrata zdjęcia (plik przed wierszem, sprzątanie tylko bez wiersza, „Cofnij” z tym samym `id`, kopia
  z migawką i plikami z jednej listy) · lokalizacja i model telefonu w kopii i w MCP (D5) · zdjęcie z prawdziwego telefonu w repo (wymyślone
  i generowane, strażnik).

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”, wymyślone zdjęcia z `tool/fake_photos.dart` w galerii
emulatora): `flutter test`, `flutter analyze`, `dart format` · krok 0 i F1 · „Nowe spotkanie” z 2 zdjęciami → szczegóły → podgląd →
przesuwanie, przybliżanie → usuń → „Cofnij” · zdjęcie przy osobie, Z-b „Ze spotkań” → „Pokaż spotkanie” · usunięcie spotkania ze zdjęciami
i „Cofnij” · kopia → odtworzenie na drugim emulatorze (odcisk) · zrzuty: spotkanie ze zdjęciami, dodawanie w toku, podgląd, okno usunięcia,
osoba, „Nowe spotkanie” z miniaturami — jasny i ciemny · tekst 200 % · drzewo dostępności · animacje wyłączone · `aapt` na wydaniu ·
`logcat`: bez danych · przegląd `ui` jako subagent · **`tool/photo_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze dodaj dwa wymyślone zdjęcia przy „Nowym spotkaniu”, a jedno następnego dnia ze szczegółów — czy tak chcesz
   dodawać zdjęcia?
2. **Tempo:** otwórz zdjęcie, przejdź do następnego, przybliż, usuń i cofnij — czy coś jest za wolne albo nie tam, gdzie szukasz?
3. **Wygląd:** zrzuty spotkania i osoby ze zdjęciami w jasnym i ciemnym oraz ciemny podgląd — czy to dalej D?

### Closing (docs)
- **Kod:** `pubspec.yaml` / `pubspec.lock`, `android/…/PhotoPreparation.kt`, `MainActivity.kt`, `lib/photos/`, `lib/meetings/deletion.dart`,
  `lib/meetings/meeting_writer.dart`, `lib/import/importer.dart`, `lib/backup/backup_service.dart`, `lib/main.dart`, `lib/app/` (sekcja,
  podgląd, trzy ekrany, `polish.dart`), `tool/photo_check.dart`, `tool/fake_photos.dart`, testy, README kodu (zdjęcia, wymyślone zdjęcia
  na emulatorze).
- **Vault:** ten plik · `BACKLOG.md` (status; wiersz ISSUE-017 — bez migracji; linia o przeliczeniu `import.json` przechodzi do pierwszego
  zadania ze zmianą schematu; wiersz ISSUE-018 — skutek D1; *Parked* „Spotkanie ze zdjęć” — skutek D5) · [[ADR-005-photo-access-copy-and-consistency]]
  → accepted · [[data-model]] (sekcja *Zdjęcia*, lista ADR) · [[backup-format]] („do ISSUE-017 pusto” → dowody z kroku 0) · `CURRENT_STATE.md`
  (*Until the switch*: zdjęcia) · [[zdjecia]], [[spotkanie]], [[osoba]], [[nowe-spotkanie]] (warianty po stopie #1 jako zapis) · [[style]]
  (reguła: podgląd zdjęcia w rolach ciemnych — `ui`) · `DOC_MAP.md` (`zdjecia.md`, `_prototypy/zdjecia/`, ADR-005) · **numeracja dwóch
  ADR-004** — do uporządkowania.
- **Repo agentów:** `pm` → *Constraints*: zdjęcie dodane albo usunięte w nowej aplikacji też zatrzymuje wczytanie kopii (przy D1 = a).
- **Poza gitem:** makieta jest już w `_prototypy/zdjecia/`.

### What this plan does not give
Zdjęć z folderu na komputerze i prawdziwego pomiaru H3 (ISSUE-018) · daty i miejsca ze zdjęcia, spotkania ze zdjęć (*Parked*) · aparatu
w aplikacji · zdjęcia w kółku osoby, kadru, profilowego · oznaczania osób na zdjęciach · przestawiania kolejności · znaku „ze zdjęciami”
na liście spotkań · zdjęć we wspólnej historii (ISSUE-019) i w trybie pokazywania (ISSUE-020) · HEIF z prawdziwego aparatu i ekranu na
Twoim telefonie (ISSUE-022) · kopii plik po pliku (*Parked*).


## Dev report
> `dev`, 2026-12-19 (auto-flow). Zatrzymane na progu kroku 0 (odcisk > 5 s), autor wybrał (a) — natywny SHA-256; potem dokończone
> i przejrzane na emulatorze. Flutter 3.41.1 (przypięty) — zgodny.

### Step 0 — falsifier (emulator `Friendsheet_Restore`, x86_64, 2 GB RAM)
Jednorazowy pomiar (`integration_test/step0_photos_measure_test.dart` + `test_driver/step0_driver.dart` — **do usunięcia przed `qa`**, nie
wchodzą do commita): wymyślone obrazy 2600 × 1950 z `tool/fake_photos.dart` przez prawdziwe `PhotoPreparation.kt` → `media/zdjecia/`,
243 wiersze przy 6 wymyślonych spotkaniach, 30 stanów dni = kopie bazy.

| Pomiar | debug, ziarno 9 (354 KB/zdjęcie) | **profile, ziarno 22 (767 KB/zdjęcie)** | Próg z planu |
|---|---|---|---|
| przygotowanie jednego zdjęcia (≤ 2048 px, JPEG 85) | 191 ms | 227 ms | — |
| zdjęcia razem | 86,1 MB | **186,5 MB** | — |
| odcisk danych („Stan danych”, sprawdzenie przed wczytaniem kopii) | 5,2 s | **8,6 s** | **≤ 5 s — przekroczony** |
| kopia z 1 stanem | 20,6 s, 86,0 MB | 45,6 s, 186,4 MB | — |
| kopia z 31 stanami — **przed poprawką** | **172,6 s** | — | mieści się w zadaniu w tle (10 min), ale 8× za dużo |
| kopia z 31 stanami — po poprawce | — | **45,3 s, 187,0 MB** | ≤ 500 MB ✅, czas w tle ✅ |
| sprzątanie (243 pliki, nic do zabrania) | 23 ms | 22 ms | — |

- **Znalezione i poprawione w kroku 0:** kopia liczyła SHA-256 wszystkich zdjęć **osobno dla stanu bieżącego i każdego z 30 stanów dni**
  (`backup_archive.dart` → `_dayEntry`). Teraz skróty zdjęć liczą się raz na kopię (`digestMediaFiles`, nowy parametr `mediaDigests`
  w `readDataState`) — **definicja odcisku bez zmian**, te same bajty; dowód: `tool/photo_check.dart` (kopia otwarta: ten sam odcisk).
- **Odcisk 8,6 s** to SHA-256 w czystym Darcie (`package:crypto`, ok. 22 MB/s na emulatorze). Ten sam plik 186 MB natywnym `sha256sum`
  na tym emulatorze: **0,28 s** (odczyt 0,09 s) — ok. 30× szybciej. Rośnie liniowo z bajtami zdjęć: 1000 zdjęć po 0,75 MB ≈ 35 s.
- Rozmiar wymyślonego zdjęcia zależy od ziarna — 354–767 KB; prawdziwe zdjęcia 2048 px (H3) zmierzy ISSUE-018. F1 (zdjęcie z aparatu
  emulatora z lokalizacją, brak EXIF) — po decyzji, razem z przejściem ekranów.

### What was built
- **Wybór i przygotowanie:** `image_picker` 1.2.4 + `image_picker_android` 0.8.13+17 + `image_picker_platform_interface` 2.11.2, przypięte
  (`pubspec.yaml`). **Uprawnienia:** manifest `image_picker_android` dokłada tylko `FileProvider` i wyłączoną usługę Play Services do
  instalacji okna wyboru — **żadnego `uses-permission`**. W zależnościach przechodnio wchodzi `http` (z `image_picker_platform_interface`,
  używany tylko w kodzie dla przeglądarki) — bez `INTERNET`; `no_cloud_sdk_test` go nie zabrania. Do sprawdzenia `aapt` na wydaniu (`qa`).
  `PhotoPreparation.kt` z Grobinga (pakiet i kanał Friendsheeta, kody błędów `unreadable` / `no_space` / `prepare_failed` dla #Z6),
  zarejestrowany w `MainActivity.kt`.
- **Dane** (`lib/photos/`, czysty Dart): `photo_preparer.dart` (interfejs, 2048 / 85), `platform_photo_preparer.dart` (kanał),
  `photo_store.dart` — `PhotoStore.prepare/place/add`, `addPlaced`, `insertMeetingPhotos`, `deletePhoto` / `restorePhoto` (to samo miejsce
  i `id`; odmowa `PhotoFileMissing`, gdy pliku nie ma), `takeUnlinkedMedia`, `sweepOrphanMedia` (pliki bez wiersza starsze niż godzina,
  potem puste katalogi), `photoStagingDir` = `photos-incoming/` obok `media/` w katalogu danych (ta sama partycja — przeniesienie to
  `rename`; poza kopią, odciskiem i odtworzeniem, które ruszają tylko nazwane elementy); `photo_list.dart` — zdjęcia spotkania, osoby
  i zdjęcia spotkań osoby (Z-b).
- **Zmiany istniejących ścieżek:** `deletion.dart` — usunięcie spotkania zabiera wiersze `media` bez łączy (w migawce), „Cofnij” je
  przywraca i odmawia przy brakującym pliku; `meeting_writer.dart` — `MeetingDraft.photos` w transakcji spotkania; `importer.dart` — zdjęcie
  liczy się raz (D1 = a); `backup_service.dart` — sprzątanie pod zamkiem przed znacznikiem i migawką każdej kopii (także w tle);
  `main.dart` — przy starcie czyszczenie `photos-incoming/` i sprzątanie pod zamkiem; `data_state.dart` / `backup_archive.dart` — skróty
  zdjęć raz na kopię (krok 0).
- **Ekrany** (według D2–D4, jeszcze **nie przejrzane na emulatorze**): `photo_picker.dart`, `photo_section.dart` (#Z1–#Z7),
  `photo_viewer_screen.dart` (#V1–#V6, role ciemne w obu trybach), `person_photos.dart` (#R20 Z-b), `meeting_screen.dart` (#P17 pod
  notatkami, zdanie #P7 ze zdjęciami), `person_screen.dart` (#R20 pod #R4), `new_meeting_screen.dart` (#11a pod notatką, #12b wyłączony
  w trakcie przygotowania, #13 „· 2 zdjęcia”), `friendsheet_app.dart`, `meeting_list_view.dart`, `undo_bar.dart`.
- **Narzędzia:** `tool/fake_photos.dart` (wymyślone obrazy rysowane w kodzie, zapis poza repo); `tool/photo_check.dart` — bramka na
  prawdziwej kopii. **Przebieg na pełnej wymyślonej kopii** (1029 spotkań, 157 osób, 1186 zdjęć): wszystkie 16 sprawdzeń OK — 1186 z 1186
  usunięć z „Cofnij” i 1029 z 1029 usunięć spotkań z tym samym odciskiem, 157 odmów usunięcia osoby, sprzątanie zabrało dokładnie 1 stary
  plik bez wiersza, kopia otwarta z tym samym odciskiem i SHA-256, po usunięciu wszystkich zdjęć odcisk = po imporcie; 2 min 28 s.
- `flutter analyze` czyste (poza `avoid_print` w jednorazowym pliku pomiaru).
- **Istniejące testy:** 982 z 983 zielone. Czerwony zgodnie z planem: `test/meetings/deletion_test.dart` („… 1 photo link go — nothing
  else”) sprawdza dawną regułę — wiersz `media` zostawał po usunięciu spotkania; od ISSUE-017 znika razem z ostatnim łączem (ADR-005)
  — do przepisania przez `qa`. Dwa inne czerwone (#13 i #13a) były moją regresją — zgubiona twarda spacja w „1 aktywność” przy edycji
  skryptem — poprawione.

### Deviations from the plan
- **Ekrany i warstwa danych powstały równolegle z pomiarem kroku 0**, nie po nim — plan mówił „przed resztą”. Żadna z opcji decyzji
  niżej ich nie zmienia (dotyczy tylko liczenia odcisku), ale kolejność była inna niż w planie.
- **Poprawka liczenia odcisku w kopii** (`mediaDigests`) — spoza listy plików planu; bez niej kopia z 30 stanami liczyłaby zdjęcia
  31 razy.
- **Staging w katalogu danych** (`photos-incoming/`), nie w pamięci podręcznej, jak mówiło *Technical choices*: ta sama partycja co `media/`
  daje przeniesienie bez kopiowania, a `restore_swap.dart` rusza tylko nazwane elementy.

### Stop — decision for the author
Odcisk przy 186 MB zdjęć: 8,6 s na „Stanie danych” i przy każdym wczytaniu kopii (do ISSUE-023). Opcje (`dev` → autor, przez `pm`):
- **(a) natywny SHA-256 dla plików zdjęć** w aplikacji (Android `MessageDigest`, kanał jak `PhotoPreparation`): ta sama definicja odcisku
  (SHA-256 to SHA-256 — test porównuje z Dartem na emulatorze), spodziewane ok. 0,3–0,5 s przy 186 MB i liniowo dalej; kopia w tle zostaje
  w Darcie (45 s w tle nikomu nie przeszkadza). Koszt: ok. godzina, jeden plik Kotlina i wybór ścieżki w `readDataState`.
  **Rekomendacja `dev`.**
- **(b) zostawić** — 8,6 s z samym kręcącym się wskaźnikiem na „Stanie danych” (bez zdania), pomiar na telefonie w ISSUE-022; rośnie ze zdjęciami (1000 zdjęć ≈ 35 s).
- **(c) pamięć skrótów** (nazwa + rozmiar + czas → SHA-256) w pliku obok bazy: powtórne liczenie ok. 0,1 s, ale odcisk przestaje czytać
  pliki — uszkodzone zdjęcie w telefonie nie zmieni odcisku. Odrzucam.

**Decyzja autora (2026-12-19): „Opcja a”** — natywny SHA-256. Zrobione:
- `PhotoPreparation.kt` → metoda `sha256` (Android `MessageDigest`, bufor 1 MB, na wątku przygotowania zdjęć);
  `platform_photo_preparer.dart` → `platformMediaDigests` (przy błędzie kanału — Dart, nigdy brakujący skrót);
- `data_state.dart` → `MediaDigester mediaDigester = digestMediaFiles` (Dart domyślnie: testy, komputer, izolaty, kopia w tle); `main.dart`
  ustawia natywny w silniku aplikacji — „Stan danych” i sprawdzenie przed wczytaniem kopii;
- **pomiar na emulatorze, profile, ta sama paczka 243 zdjęć / 186,5 MB:** natywnie **1,0 s**, Dart w tym samym przebiegu 41,5 s —
  **odcisk ten sam** (`same as Dart: true`). Emulator był w tym przebiegu ok. 4× wolniejszy niż w pierwszym (Dart 8,6 s → 41,5 s,
  przygotowanie 227 → 296 ms, kopia 45 → 119 s) — host obciążony; stosunek natywny / Dart ok. 30–40×. Telefon — ISSUE-022.
- **Nie zmienione, do wiadomości `qa`:** odtworzenie sprawdza odcisk w izolacie, więc w Darcie (stan bieżący i wybrany dzień — dwa
  przejścia po zdjęciach; przy 186 MB ok. 2 × 8,6 s na emulatorze w lepszym przebiegu). Kopia w tle — Dart, raz na kopię.

### Checked on the emulator (`Friendsheet_Restore`, debug, wymyślona kopia `--showcase`, wymyślone zdjęcia w galerii)
- **Szczegóły spotkania (M1):** pusta sekcja — nagłówek i „Dodaj zdjęcia”; okno systemowe („Friendsheet 2 will only have access to the
  photos you select”), 3 zdjęcia → kafelki ze wskaźnikiem i „Dodaję zdjęcia: 2 z 3…”, potem siatka 3 × 318 px (121 dp przy 411 dp);
  pasek „Dodano 3 zdjęcia.”.
- **Podgląd:** ciemny w jasnym trybie, „1 z 3” i „Lepienie pierogów · 2026-12-14”, „‹ Poprzednie” wyłączone na pierwszym, „Następne ›”
  przechodzi; czytnik: „Zdjęcie 2 z 3 ze spotkania „…””. ⋮ → „Usuń zdjęcie” → okno ze zdaniem #V5 → siatka „1 z 2, 2 z 2” i pasek
  „Usunięto zdjęcie.” + „Cofnij” → zdjęcie wraca na swoje miejsce (3 z 3).
- **Osoba (Z-b):** „Zdjęcia” + „Dodaj zdjęcia”, „Ze spotkań · 3” z miniaturami; podgląd zdjęcia ze spotkania bez ⋮, z „Pokaż spotkanie”
  → spotkanie; własne zdjęcie osoby → okno „Zdjęcie zniknie z ekranu osoby …”.
- **„Nowe spotkanie” (N-a):** wiersz „Zdjęcia · można później”, 2 miniatury 72 dp z plakietką ✕; zapis → panel „Zapisane. 2 osoby ·
  1 aktywność · 2 zdjęcia · dziś” (z pytaniem o tematy, bo para ma otwarte).
- **Usunięcie spotkania z 3 zdjęciami:** okno „… zniknie razem z 3 zdjęciami. Osoby i aktywności zostają w dzienniku, a oryginały
  zdjęć — w galerii telefonu.” → lista z „Cofnij” → spotkanie wraca z 3 zdjęciami.
- **„Stan danych”:** „Zdjęcia 5”; **wczytanie kopii odmawia:** „w aplikacji jest 6 wpisów” (5 zdjęć + nowe spotkanie — zdjęcie raz).
- **F1:** zdjęcie z aparatu emulatora (1392 × 1856, EXIF bez obrotu i GPS) z dopisanym na komputerze wymyślonym EXIF — obrót 6 i GPS
  (`exif_inject.py` w katalogu sesji) → w aplikacji **1856 × 1392, bez segmentu EXIF, bez GPS**; obrazy 3000 × 2250 → 2048 × 1536,
  pionowe → 1536 × 2048; mniejsze bez powiększania (skrypt czyta nagłówek JPEG i wypisuje same liczby).
- **Tryb ciemny:** szczegóły ze zdjęciami i okno usunięcia spotkania — role ciemne.
- **Poprawione w trakcie:** miniatura nie miała działania dla czytnika (etykieta bez `onTap` w `Semantics`) — dodane, w zrzucie drzewa
  miniatury są teraz `clickable`; „Dodaj zdjęcia” na „Nowym spotkaniu” stało 12 dp za daleko w prawo — wnętrze przycisku 4 dp z lewej.

### Not checked by `dev` (dla `qa`)
- tekst 200 % i telefon 360 dp; klawiatura fizyczna (ramka fokusu na miniaturze); przesuwanie palcem i przybliżanie w podglądzie
  (sprawdzone przyciski); 40 zdjęć przy jednym spotkaniu (płynność w profile); błąd „nie da się go otworzyć” (plik, którego Android nie
  dekoduje) i brak miejsca; zdjęcie bez pliku (#Z7); pasek „Cofnij” bez usługi dostępności (4 s);
- kopia ze zdjęciami → odtworzenie przez ekran na drugim emulatorze; `aapt` na wydaniu (uprawnienia);
- **testy:** `deletion_test` do przepisania (wiersz `media` znika z ostatnim łączem); nowe testy według *AC → evidence*; `tool/photo_check.dart`
  na prawdziwej kopii (bramka) i jego test na wymyślonej (na pełnej wymyślonej kopii przeszedł — wyżej);
- README kodu: nowa sekcja „Zdjęcia” (wymyślone zdjęcia na emulatorze, bramka).

## Verification
> `qa`, 2026-12-19. Flutter 3.41.1. `flutter test --timeout 120s` — **1035 zielonych** (nowe: `test/photos/photo_store_test.dart` (21),
> `test/photos/photo_data_paths_test.dart` (8), `test/app/photo_screens_test.dart` (17), `test/tool/photo_check_test.dart` (2), fałszywki
> `test/support/photo_fakes.dart`; przepisany: `test/meetings/deletion_test.dart` — wiersz `media` znika z ostatnim łączem) ·
> `flutter analyze` czyste · `dart format` bez zmian. **Bramka „Dotyka danych” — komplet** (niżej). Zdjęcia w testach to bajty
> generowane w teście; żaden plik obrazu nie trafia do repo.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 dodanie z galerii | `photo_screens_test`: „Dodaj zdjęcia” na spotkaniu (2 zdjęcia, pasek „Dodano 2 zdjęcia.”, pliki z okna wyrzucone), na osobie i na „Nowym spotkaniu” · `aapt` na wydaniu: `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` (WorkManager, jak przed zadaniem) — **bez `INTERNET`, `READ_MEDIA_*`, `READ_EXTERNAL_STORAGE`, `CAMERA`**; test manifestu (`repo_invariants`) zielony · emulator (F1): zdjęcie 1392 × 1856 z obrotem 6 i GPS w EXIF → w aplikacji **1856 × 1392, bez segmentu EXIF, bez GPS**; 3000 × 2250 → 2048 × 1536, pionowe → 1536 × 2048, mniejsze bez powiększania |
| 2 zapis | `photo_store_test`: plik w `media/zdjecia/<32 hex>.jpg` z czasem „teraz” przed wierszem, `position` 0, 1, 2, staging pusty po dodaniu; przerwanie po przeniesieniu → plik bez wiersza, nigdy odwrotnie; właściciel usunięty → `PhotoOwnerNotFound`, bez wiersza, plik dla sprzątania; nieudane przygotowanie (każdy powód) → nic nigdzie; „Nowe spotkanie”: zdjęcia w transakcji spotkania, przerwanie po kroku „photos” → nic · emulator: plik uszkodzony z galerii → „Nie dodano 1 zdjęcia — nie da się go otworzyć.”, dobre z tego samego wyboru dodane |
| 3 pokazanie | `photo_screens_test`: siatka pod notatkami (M1), czytnik „Zdjęcie 2 z 2”, podgląd „1 z 2” + kontekst, ciemny w jasnym trybie, przyciski na końcach wyłączone, Z-b z „Ze spotkań · 2” i „Pokaż spotkanie”, osoba bez zdjęć — sam „Dodaj zdjęcia” · emulator: przesuwanie w bok w obie strony (2→3→4, 4→3→2), dwukrotne dotknięcie przybliża 2× · **płynność, build profile, 40 zdjęć 2048 px:** budowanie klatki śr. 1,1 ms (p90 1,6) wobec 0,9 (1,3) bez zdjęć; raster śr. 6,4 ms (p90 9,6) wobec 10,8 (16,6); klatek > 16 ms: 16 z 336 wobec 57 z 329 |
| 4 usuwanie zdjęcia | `photo_store_test`: łącze i wiersz `media` znikają, dalsze przesunięte, plik zostaje; „Cofnij” każdego → **ten sam odcisk**; „Cofnij” bez pliku → `PhotoFileMissing`, nic nie zapisane; zdjęcie przy spotkaniu i osobie — wiersz zostaje · `photo_screens_test`: ⋮ → okno ze zdaniem #V5 (ciemne także w jasnym trybie) → pasek → „Cofnij” → zdjęcie na swoim miejscu · emulator: pasek bez usługi dostępności widoczny po 1,5 s, zniknął przed 6 s (4 s) |
| 5 usunięcie spotkania i osoby | `deletion_test`: spotkanie ze zdjęciem — wiersz `media` znika, zdjęcie także przy osobie zostaje, „Cofnij” z plikiem → ten sam odcisk, bez pliku → odmowa; przerwanie po „photos” → nic · `photo_screens_test`: okno #P7 „razem z 2 zdjęciami” (i zdania dla 1, 0, notatek) · emulator: spotkanie z 3 zdjęciami usunięte i przywrócone · bramka: 157 z 157 odmów usunięcia osoby ze zdjęciem |
| 6 sprzątanie | `photo_store_test`: stary plik bez wiersza (61 min) znika, młody (59 min) zostaje, plik z wierszem nigdy, puste katalogi znikają · `photo_data_paths_test`: kopia sprząta najpierw (stary plik nie jest w kopii, młody i z wierszem są) · start: `clearPhotoStaging`, sprzątanie pod zamkiem (`main.dart`) |
| 7 kopia i odtworzenie | `photo_data_paths_test`: każdy stan dnia z odciskiem z tymi zdjęciami, `files[]` ma pliki `media/`, odcisk manifestu = danych · **emulator → drugi emulator:** kopia z 7 zdjęciami (`Friendsheet_Restore`, odcisk `7d536526fd38da0d`) odtworzona przez ekran na `Medium_Phone_API_36.1` → **ten sam odcisk `7d536526fd38da0d`**, 7 zdjęć; plik kopii przed i po: SHA-256 `c3e7d2d1414ea074…` bez zmian |
| 8 „Stan danych” | `photo_data_paths_test`: liczba = wiersze `media`, odcisk inny po dodaniu, ten sam po „Cofnij”; skróty natywne / Dart / podane — ten sam odcisk, zdjęcia czytane raz · emulator: „Zdjęcia 5” |
| 9 ponowny import (D1 = a) | `photo_data_paths_test`: po dodaniu odmowa „1 wpis” i nic się nie zmienia; po usunięciu — odmowa, dopóki plik jest; po sprzątaniu import przechodzi; po „Cofnij” — odmowa · emulator: „w aplikacji jest 6 wpisów” (5 zdjęć + nowe spotkanie) |
| 10 bramka | `tool/photo_check.dart` na prawdziwej kopii — niżej; `photo_check_test` na dwóch wymyślonych kopiach: OK, **w wyniku ani jednej nazwy z kopii**, folder roboczy usunięty, kopia nietknięta |
| 11 rozmiar (H3) | krok 0 (*Dev report*): 243 wymyślone zdjęcia, 186,5 MB → kopia 187,0 MB, 45 s; odcisk 8,6 s w Darcie → natywnie 1,0 s (ten sam) |
| 12 wygląd i dostępność | `expectTouchAndContrast` (cele 48 dp, etykiety, kontrast, każdy przycisk ma działanie) na sekcji w jasnym i ciemnym, podglądzie i osobie · emulator: 360 dp i 200 % — siatka bez ucinania, podgląd: słowa bez „Pokaż spotkanie”, strzałki z nim (czytnik: „Poprzednie”, „Następne”); ramka fokusu z klawiatury 3 dp na zewnątrz miniatury; zdjęcie bez pliku (#Z7) — „…, nie da się go pokazać” i „Nie da się pokazać tego zdjęcia.” |

### Real copy — the gate
`dart run tool/photo_check.dart <kopia z 2026-12-14> <folder w personal_data_dir>` — **16 z 16 OK**, 2 min 50 s, same liczby:
- odcisk po imporcie **`a27902c2d1f15ef1`** (= ISSUE-004 i każda bramka od tamtej pory); 1029 spotkań, 157 osób;
- 1186 zdjęć (każde spotkanie i każda osoba): wiersze = pliki = 1186, każdy wiersz ma plik, pozycje bez dziur;
- import odmawia „1186 wpisów” (każde zdjęcie raz) i niczego nie zmienia;
- **1186 z 1186** zdjęć usuniętych i przywróconych, **1029 z 1029** spotkań ze zdjęciem usuniętych i przywróconych — za każdym razem ten sam
  odcisk; 157 z 157 odmów usunięcia osoby ze zdjęciem;
- sprzątanie zabrało dokładnie 1 stary plik bez wiersza, młody został, 1186 plików z wierszem zostało;
- kopia zapisana kodem aplikacji (testowy klucz) i otwarta: 1186 zdjęć, odcisk `4700e2aac52b1514` = odcisk danych, te same SHA-256 plików;
- po usunięciu i sprzątaniu wszystkich zdjęć odcisk = po imporcie, import znów przechodzi.
- **Źródło nietknięte:** SHA-256 pliku kopii przed i po `0a2263a576cdbc3c…`; folder roboczy usunięty przez narzędzie.

**Przerwanie w połowie:** testy `afterStep` (usunięcie zdjęcia po „link” i „media”, usunięcie spotkania po „links”, „photos”, „meeting”,
zapis „Nowego spotkania” po „photos”) — nic nie zapisane; plik przeniesiony bez wiersza nie psuje niczego i znika przy sprzątaniu; staging
czyszczony przy starcie. **Schemat bez zmian** — migracji i migawki nie ma (decyzja F-f).

### Privacy
`adb logcat -d` po całym przejściu (100 573 linie, 1458 aplikacji): wymyślone nazwiska, nazwy spotkań i ścieżki `zdjecia/` — **0**;
„Wymyslone” (nazwa folderu galerii) 8 razy, wyłącznie `MediaProvider` systemu przy moim skanowaniu galerii. Zdjęcia na emulatorze —
wymyślone obrazy z `tool/fake_photos.dart` i scena testowa aparatu emulatora. Prawdziwe dane nie trafiły na żaden emulator.
**Uwaga:** w trakcie `qa` do komputera podłączono fizyczny telefon (adb: `moto_g82_5G`). Polecenia bez wskazanego urządzenia zostały przez
adb odrzucone („more than one device”) i nie wykonały się nigdzie; od tej chwili każde szło jawnie na `emulator-5554`. Na telefonie nic nie
uruchomiono ani nie zainstalowano.
**Blokada danych przy commicie (docs, 2026-12-19):** odmowa dla `tool/fake_photos.dart:70, 73, 78` (linia 458 listy) — nazwa zmiennej
rysującej wymyślone wzgórza. Za zgodą autora zmieniona nazwa zmiennej; listy i wyjątków nie ruszano.

### Fixes during qa
- **Dolny pasek podglądu nie mieścił się** z „Pokaż spotkanie” (test widżetu: przepełnienie o 224 px; 360 dp i duży tekst) → strzałki
  „‹ ›” z nazwami dla czytnika, gdy słowa się nie mieszczą (liczone z szerokości tekstu stylem przycisku) — zgodnie z *States → skrajny*.
- Z przeglądu `ui`: okno #V5 szło za trybem telefonu (białe nad ciemnym podglądem) → ciemne zawsze, test; szerokość liczona stylem
  `labelLarge` zamiast przycisku (15 sp) → styl przycisku; podpowiedź strzałek czytana podwójnie → `Tooltip(excludeFromSemantics)`;
  „Przygotowuję zdjęcia…” bez wskaźnika 24 dp → wskaźnik.

### UI review (subagent, 2026-12-19)
Nic nie blokowało. Poprawione: #1 (okno #V5), #3 (szerokość), #4 (wskaźnik), podwójne czytanie strzałek. **Nie poprawione, drobiazg #2:**
miniatura dekodowana po szerokości (1,5 × kafelek) — zdjęcie 16:9 jest w miniaturze powiększone ok. 1,19×, panorama 3:1 ok. 2× (miękka);
zdjęcia 4:3 i pionowe bez zmian. Dopisane przez `ui` do specyfikacji (odstępstwa lepsze od niej): `zdjecia.md` #V3, *States*, #Z4, #Z6;
`osoba.md` #R20; `spotkanie.md` #P7. Reguła „podgląd zdjęcia = role ciemne” do [[style]] — `ui` przy zamknięciu.

### Screenshots for the author
Katalog sesji (wymyślone osoby i obrazy): `…/scratchpad/shots/` — `m1-trzy.png` (spotkanie, 3 zdjęcia), `podglad.png` (podgląd),
`A1-okno-usun-ciemne.png` (okno usunięcia po poprawce), `po-usunieciu.png` (pasek „Cofnij”), `osoba-zb.png` (osoba, Z-b),
`A3-nowe-przygotowuje.png` i `nowe-dwa.png` („Nowe spotkanie”), `ciemny-spotkanie.png` (tryb ciemny), `200-podglad-zb.png` (200 %, 360 dp).

### Stop #2 — author (2026-12-19)
Emulator `Medium_Phone_API_36.1`, build profile, wymyślony dziennik `--showcase` i wymyślone zdjęcia w galerii, usługa dostępności
wyłączona. Odpowiedzi: **1. przepływ — „ok”** (dodawanie przy „Nowym spotkaniu” i ze szczegółów) · **2. tempo — „ok”** (podgląd,
przesuwanie, przybliżanie, usuwanie z „Cofnij”) · **3. wygląd — „ok”** (zrzuty i ekran osoby z „Ze spotkań”).

### Package for `docs`
- **friendsheet-code:** `pubspec.yaml`, `pubspec.lock`, `README.md`,
  `android/app/src/main/kotlin/com/friendsheet/journal/MainActivity.kt`, `…/PhotoPreparation.kt` (nowy),
  `lib/main.dart`, `lib/photos/photo_preparer.dart`, `lib/photos/platform_photo_preparer.dart`, `lib/photos/photo_store.dart`,
  `lib/photos/photo_list.dart` (nowe), `lib/data/data_state.dart`, `lib/backup/backup_archive.dart`, `lib/backup/backup_service.dart`,
  `lib/import/importer.dart`, `lib/meetings/deletion.dart`, `lib/meetings/meeting_writer.dart`, `lib/app/friendsheet_app.dart`,
  `lib/app/meeting_screen.dart`, `lib/app/meeting_list_view.dart`, `lib/app/new_meeting_screen.dart`, `lib/app/person_screen.dart`,
  `lib/app/undo_bar.dart`, `lib/app/photo_picker.dart`, `lib/app/photo_section.dart`, `lib/app/photo_viewer_screen.dart`,
  `lib/app/person_photos.dart` (nowe), `tool/fake_photos.dart`, `tool/photo_check.dart` (nowe), `test/meetings/deletion_test.dart`,
  `test/photos/photo_store_test.dart`, `test/photos/photo_data_paths_test.dart`, `test/app/photo_screens_test.dart`,
  `test/tool/photo_check_test.dart`, `test/support/photo_fakes.dart` (nowe). Jednorazowe pliki pomiaru (`integration_test/step0_…`,
  `integration_test/photos_scroll_…`, `test_driver/`) usunięte — nie wchodzą.
- **friendsheet-vault:** ten plik, `backlog/BACKLOG.md`, `04_ARCHITECTURE/decisions/ADR-005-photo-access-copy-and-consistency.md`,
  `05_DESIGN/zdjecia.md` (nowe), `05_DESIGN/spotkanie.md`, `05_DESIGN/osoba.md`, `05_DESIGN/nowe-spotkanie.md`; przy zamknięciu według
  *Closing (docs)*: `CURRENT_STATE.md`, `DOC_MAP.md`, `04_ARCHITECTURE/data-model.md`, `04_ARCHITECTURE/backup-format.md`,
  `05_DESIGN/brand/style.md` (reguła `ui`: podgląd zdjęcia w rolach ciemnych).
- **friendsheet-agents:** `.claude/skills/pm/SKILL.md` (*Constraints*: zdjęcie dodane albo usunięte w nowej aplikacji też zatrzymuje
  wczytanie kopii).
- **Poza gitem:** makieta `_prototypy/zdjecia/makieta-zdjecia.html` — już na miejscu.

### Not checked live
- telefon autora: HEIF z prawdziwego aparatu, czas przygotowania i odcisku przy prawdziwych zdjęciach, okno wyboru Androida na telefonie —
  do sprawdzenia po instalacji (ISSUE-022)
- TalkBack na głos (sprawdzone drzewo dostępności i testy, nie mowa) — ISSUE-022
- brak miejsca w telefonie przy dodawaniu (#Z6 „w telefonie brakuje miejsca”) — tylko test widżetu
- nieudane usunięcie i nieudane „Cofnij” zdjęcia na żywo — tylko kod i test „Cofnij bez pliku”
- miniatury panoram (drobiazg #2 z przeglądu `ui`) — nie poprawione
- odtworzenie kopii z setkami zdjęć na telefonie (czas; odtworzenie liczy odcisk w Darcie, w izolacie)
