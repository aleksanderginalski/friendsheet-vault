---
title: "ISSUE-018 — Zdjęcia z folderu na komputerze razem ze spisem"
type: issue
stage: 3
priority: MUST
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-018 — Zdjęcia z folderu na komputerze razem ze spisem

## Scope
Autor ma na komputerze folder 243 zdjęć (589 MB) i spis z kickoffu, który proponuje, do którego spotkania należy każde z nich ([[RECON]]).
To zadanie przenosi je do aplikacji: na komputerze narzędzie, które pewne dopasowania bierze samo, a wątpliwe pokazuje autorowi do
zatwierdzenia; w telefonie wczytanie jednej paczki z podsumowaniem przed zapisem. Realizuje zasadę z [[PROJECT_BRIEF]]: „Komputer → telefon:
tylko paczki do zatwierdzenia w telefonie. Nigdy ciche zapisy”.

## Acceptance Criteria
- [x] 1. Zdjęcia oznaczone w spisie jako pewne wchodzą do paczki same; prawdopodobne, do sprawdzenia i bez spotkania — tylko po decyzji
      autora na lokalnej stronie. Decyzje zostają po zamknięciu strony.
- [x] 2. Zdjęcie w paczce: JPEG 85, dłuższy bok najwyżej 2048 px, obrót w pikselach, **bez EXIF** ([[ADR-005-photo-access-copy-and-consistency]]).
- [x] 3. Telefon pokazuje podsumowanie (ile zdjęć, do których spotkań, ile już jest, ile bez spotkania) i nic nie zapisuje przed
      dotknięciem „Dodaj”. „Cofnij” zabiera całą paczkę.
- [x] 4. Ta sama paczka drugi raz nie dodaje niczego. Przerwanie w dowolnym miejscu zostawia dane takie, jakie były, a ponowne wczytanie kończy.
- [x] 5. Paczka uszkodzona, obca albo ze zdjęciem niosącym EXIF jest odrzucona w całości, ze zdaniem, co zrobić.
- [x] 6. Zmierzony rozmiar kopii z prawdziwymi zdjęciami (H3) i ten sam odcisk po otwarciu kopii.
- [x] 7. Żadne prawdziwe dane w repo; strona działa tylko na tym komputerze (127.0.0.1); narzędzia wypisują liczby, nie nazwy.
- [ ] 8. **Autor zatwierdza wątpliwe zdjęcia i wczytuje paczkę w telefonie** — po ostatnim imporcie (ISSUE-023). Do tego czasu zadanie jest
      otwarte.

## Out of Scope
Opisy zdjęć (ISSUE-029) · data zdjęcia w bazie (dniem zdjęcia jest dzień spotkania; schemat bez zmian) · tworzenie spotkań ze zdjęć
(*Parked*) · zdjęcia do osób (dodaje się je w telefonie) · zdjęcia spoza tego folderu.

## Technical Notes
- Spis: tabela rozdzielana średnikiem, kolumny `plik; data zdjecia; skad data; pewnosc; data spotkania; spotkanie; osoby; id spotkania`.
  243 wiersze: 89 pewnych, 53 prawdopodobne, 52 do sprawdzenia, 28 bez spotkania, 21 bez dnia. Identyfikator spotkania to stary
  identyfikator z Firebase — w bazie `meetings.legacy_id` ([[ADR-001-record-identity]]).
- Zdjęcie dodane przed ostatnim importem zatrzymuje wczytanie kopii (D1 z [[ISSUE-017-photos]]), więc paczka idzie po nim.
- Linia o przeliczeniu `import.json` przy pierwszej zmianie schematu przechodzi do ISSUE-033 — tu schemat się nie zmienia.

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**. Specyfikacja ekranu:
> [[paczka-z-komputera]]. Decyzja o formacie: [[ADR-006-package-from-the-computer]].

### Steps
1. `lib/packages/photo_package.dart`: format (zapis i odczyt), `lib/photos/jpeg_header.dart` (wymiary i ślad EXIF).
2. `lib/packages/photo_package_loader.dart`: rozpoznanie spotkań, dodanie w jednej transakcji, cofnięcie.
3. `lib/packages/package_from_document.dart` i ekran `lib/app/photo_package_screen.dart`; sekcja „Zdjęcia z komputera” na „Stanie danych”.
4. Komputer: `tool/photo_folder.dart` (serwer na 127.0.0.1 ze stroną zatwierdzania i budowaniem paczki) i `tool/photo_folder/`.
   Zmniejszanie: pakiet `image` jako zależność **tylko** narzędzi i testów (`dev_dependencies`), nie trafia do aplikacji.
5. `tool/photo_package_check.dart`: bramka na prawdziwej kopii — same liczby.

### When the task touches data
Dodaje wiersze `media` i `meeting_media` do spotkań i pliki do `media/zdjecia/`. Kolejność jak w ADR-005: plik przed wierszem, wiersze
w jednej transakcji. Przerwanie: w trakcie rozpakowania — nic w danych, resztki kasuje start; po przeniesieniu plików, przed transakcją —
pliki bez wierszy zabiera sprzątanie po godzinie; w transakcji — SQLite ją cofa. Schemat bez zmian.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Paczka bez hasła, przenoszona kablem | paczka szyfrowana hasłem jak kopia | w paczce nie ma nazw ani dat z aparatu, tylko zdjęcia; hasło na telefonie to pół minuty czekania przy każdej paczce. Gdy paczka ma iść przez Dysk, decyzja wraca |
| W telefonie zatwierdza się całą paczkę | wybór zdjęcie po zdjęciu | wybór jest na komputerze, na dużym ekranie; pojedyncze zdjęcie usuwa się potem przy spotkaniu |
| Data zdjęcia nie wchodzi do bazy | kolumna z datą | dzień spotkania mówi to samo; bez zmiany schematu |
| Jedno zdjęcie na ekranie przy zatwierdzaniu, z klawiaturą | siatka wszystkich wątpliwych | 154 decyzje: jedno pytanie naraz i Enter są szybsze niż szukanie w siatce |
| „Cofnij” całej paczki stoi na „Stanie danych”, dopóki autor nie wyjdzie z ekranu | pasek na 4 s jak przy usuwaniu (D3 z [[ISSUE-010-meeting-list]]) | paczka może mieć ponad sto zdjęć; po pasku zostawałoby usuwanie po jednym |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu. Poza nim: `pubspec.yaml` ma `image` 4.11.0 tylko w `dev_dependencies` (w aplikacji go nie ma) · `tool/photo_check.dart`
oddał zapis i otwarcie kopii do wspólnej funkcji (`backupAndOpen`), z której korzysta też nowa bramka. Strona zatwierdzania jest tekstem
w Darcie, bo strażnik nie przepuszcza plików HTML. Serwer słucha na 127.0.0.1, pod adresem z losowym słowem, i sprawdza nagłówki `Host`
i `Origin`, więc inna strona otwarta obok niczego nie odczyta ani nie zapisze.

## Verification
> `qa`, 2026-12-30. **Zadanie zostaje otwarte:** warunek 8 należy do autora, po ostatnim imporcie.

| Warunek | Dowód |
|---|---|
| 1 pewne same, reszta po decyzji | `test/tool/photo_folder_test.dart` · strona w przeglądarce na wymyślonym folderze: Enter, P, Z, szukanie; przytrzymany Enter zapisuje jedną decyzję; decyzje są po odświeżeniu |
| 2 JPEG 85, ≤ 2048 px, bez EXIF | test na zdjęciu z obrotem, miejscem i modelem w EXIF · telefon odrzuca paczkę, w której jest coś innego |
| 3 podsumowanie, „Cofnij” | `test/app/photo_package_screen_test.dart` · emulator: 1 → 11 → 1 zdjęć |
| 4 drugi raz nic, przerwanie | `test/packages/photo_package_test.dart` (przerwanie po plikach i po każdym spotkaniu) · bramka niżej |
| 5 zła paczka odrzucona w całości | testy: obca, nowsza, ucięta, zmieniony bajt, za duże zdjęcie, EXIF, brak miejsca |
| 6 **H3: jedna kopia z prawdziwymi zdjęciami ma 71 MB** | bramka niżej (ISSUE-017 szacował 187 MB na wymyślonych) |
| 7 żadnych danych w repo | strażnik przy commicie · narzędzia wypisują liczby · log emulatora: 0 trafień na 56 wymyślonych nazw |

- **Bramka na prawdziwej kopii** (`tool/photo_package_check.dart`, same liczby, na tym komputerze), dwa razy: kopia z 2026-12-14 — odcisk
  po imporcie `a27902c2d1f15ef1` jak w każdej bramce; nowsza z 2026-12-19 — `1777218283f21b48`. W obu to samo: 243 zdjęcia ze spisu są
  w folderze (poza spisem jest 15 plików); 89 pewnych, 194 z proponowanym spotkaniem → 194 zdjęcia do 59 spotkań, 0 nieczytelnych; paczka
  71,8 MB z 590,6 MB oryginałów, 25 s; dodanie 0,3 s; przerwane w połowie — 0 wierszy; drugi raz — 0 nowych; import odmawia, a po
  „Cofnij” i sprzątaniu ma ten sam odcisk i znów przechodzi; kopia otwarta — ten sam odcisk. Pliki źródłowe bez zmian.
- **Odtworzenie na drugim emulatorze** (wymyślone dane, jednorazowy emulator, usunięty): kopia ze zdjęciami z dwóch paczek → ten sam
  odcisk, te same liczby, identyczne wiersze zdjęć.
- `flutter test`: 1088 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian · wydanie: bez `INTERNET` (`aapt2`).
- **Emulator:** jasny, ciemny, 200 % przy 360 dp. Znalezione i poprawione przed przeglądem: zdanie o złym pliku chowało się pod
  krawędzią przy 200 %.
- **Przegląd `ui`** (osobny agent, bez historii): nic nie blokowało, 17 uwag; poprawione 16. Najważniejsze: przytrzymany Enter mógł
  zatwierdzać zdjęcia bez oglądania · „Cofnij” całej paczki znikało po 4 s · „wszystkie są już w dzienniku” obok „2 zostaną pominięte” ·
  nieczytelny plik liczył się do paczki. Zostawiona jedna, opcjonalna (nr 17: „na” i „co” na końcu wiersza).
- Zaraz po „Cofnij” odcisk różni się od tego sprzed dodania, dopóki sprzątanie nie zabierze plików (po godzinie) — tak jak przy usunięciu
  jednego zdjęcia ([[ADR-005-photo-access-copy-and-consistency]] → *Consequences*).
- Stop #1 i stop #2: **odłożone do sesji oceny** (ISSUE-036).

**Kroki dla sesji oceny:** (1) Strona na komputerze z wymyślonym folderem: Enter, P, szukanie, „Zbuduj paczkę”. (2) Telefon: ⋮ → „Stan
danych” → „Wczytaj paczkę zdjęć” → podsumowanie → „Dodaj”. (3) „Cofnij dodanie zdjęć”. Pytanie z przeglądu: czy miniatura na podsumowaniu
ma się otwierać po dotknięciu.

