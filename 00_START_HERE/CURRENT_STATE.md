---
title: "Friendsheet — Current State"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-30
---

# Current State

> Jedyne miejsce, które mówi, co jest w toku. Krótkie i zmienne.

## Maturity stage
MVP.

## Mode — one run to the end, then one review session
**Decyzja autora 2026-12-30** („działaj z kolejnymi zadaniami, aż skończysz wszystko; masz moją zgodę na wszystko, co jest związane
z wyglądem”; plan zatwierdzony tego samego dnia). Obowiązuje do ISSUE-036:
- zadania idą ciągiem w jednym przebiegu, każde z pełnym łańcuchem, commitem i pushem; wygląd rozstrzyga agent;
- **oba stopy są odłożone do [[ISSUE-036-review-session]]**: w *Verification* stoi „odłożony”, nigdy „ok”, a każda decyzja podjęta za autora
  ma odrzucony wariant i trafia na listę tej sesji;
- **zmiana schematu bazy — zgoda z góry na dwie:** awatary (ISSUE-033, v2 — zrobione) i opisy zdjęć (ISSUE-029, v3), pod warunkiem: migawka i jedna
  transakcja, test z każdej wcześniejszej wersji, prawdziwa kopia z tymi samymi liczbami i zgodnym odciskiem, ponowne wczytanie kopii ze starej
  aplikacji dalej działa ([[ADR-007-avatar-as-named-choices]]). Jedna niezgodność zatrzymuje zadanie;
- prawdziwe zdjęcia (ISSUE-018): skrypt na tym komputerze wypisuje same liczby. MCP i opisy zdjęć (ISSUE-028, 029): tylko wymyślone dane,
  prawdziwe uruchamia autor;
- fałszywe trafienie strażnika w nazwie wymyślonej przez agenta: zmiana nazwy i zapis, bez czekania. Wyjątki na liście dalej tylko z autorem;
- wszystkie inne stopy z `autonomous-flow.md` obowiązują: zadanie idzie do *Waiting for the author*, a przebieg bierze następne niezależne.

## In progress
- [[ISSUE-018-photos-from-folder]] — zbudowane i sprawdzone, czeka na autora (niżej).

**Przebieg wstrzymany (autor, 2026-12-30: „nie zaczynaj kolejnego, dokończymy innego dnia”).** Następna sesja wznawia go od **ISSUE-024**, w tym
samym trybie. Wszystko do ISSUE-033 jest zapisane i wypchnięte.

## Next
Kolejność przebiegu: ~~035~~ → ~~018~~ (zbudowane) → ~~019~~ → ~~020~~ → ~~021~~ → ~~032~~ → ~~033~~ → **ISSUE-024 → 025 → 026 → 027 → 028 → 029 → 036** (sesja oceny). Po niej:
poprawki, **ISSUE-022** (Google Play — autor 2026-12-30: „dopiero po sesji oceny”; zmienia R7 z [[2026-12-19-retro-02]]), końcówki 018, 027
i 029 na prawdziwych danych, ISSUE-023 (przejście).

## Recently done
- [[ISSUE-033-avatars-in-app]] (2026-12-30) — awatary znajomych: kreator po dotknięciu kółka na ekranie osoby ([[awatar]]), postać zamiast litery na
  wszystkich ekranach. **Pierwsza zmiana schematu (v2)**: obie prawdziwe kopie z tymi samymi wierszami i odciskiem, przerwanie zostawia starą
  bazę, kopia odtworzona na drugim emulatorze z tym samym odciskiem. Stop #2 odłożony do sesji oceny.
- [[ISSUE-032-avatar-base]] (2026-12-30) — baza awatarów poza repo: postać w 8 kierunkach z chodem, 3 wzrosty, 4 sylwetki, 11 fryzur, zarost, okulary,
  nakrycia głowy, stroje ([[awatary]] → *Base*). Jeden plik Dart rysuje wszystko i wejdzie do aplikacji bez zmian. Strona do obejrzenia:
  `_prototypy/awatary-baza/awatary.html`. Stop #2 odłożony do sesji oceny.
- [[ISSUE-021-birthday-widget]] (2026-12-30) — widget urodzin na pulpicie ([[widget-urodzin]]): dziś, 2 dni wstecz, 7 dni naprzód, „Złożone” z „Cofnij”,
  dotknięcie otwiera osobę. Zmienia się sam po północy (do 10 minut), także po ponownym uruchomieniu telefonu. Bez nowych uprawnień i bez zmiany
  schematu; na ekranie blokady go nie ma. Stop #2 odłożony do sesji oceny.
- [[ISSUE-020-show-mode]] (2026-12-30) — tryb pokazywania ([[pokazywanie]]): cała aplikacja bez notatek, tematów, ksywek, wag i statystyk, nic
  nie da się zmienić. Prywatne tabele są puste już w połączeniu z bazą, więc nowy ekran jest bezpieczny od razu. Wejścia: wspólna historia
  i start → ⋮. Poziomo historia w dwóch kolumnach i zdjęcie na całą wysokość, na telewizor. Bez zmiany schematu. Stop #2 odłożony do sesji oceny.
- [[ISSUE-019-shared-story]] (2026-12-30) — wspólna historia osoby, pary albo grupy ([[wspolna-historia]]): rok po roku albo wszystkie lata,
  „co najmniej N z M” z liczbą spotkań przy każdym N, powtarzające się spotkania w jednym wpisie, notatki, zdjęcia, tematy. Wejścia: osoba,
  para, grupa, start → ⋮. Prawdziwa kopia: 0 niezgodnych w 1983 listach. Tylko odczyt. Stop #2 odłożony do sesji oceny.
- [[ISSUE-018-photos-from-folder]] (zbudowane 2026-12-30, **otwarte**) — komputer: strona, na której autor zatwierdza wątpliwe zdjęcia,
  i jedna paczka ([[ADR-006-package-from-the-computer]]); telefon: „Stan danych” → „Wczytaj paczkę zdjęć”, podsumowanie przed zapisem,
  „Cofnij” całej paczki. Prawdziwy folder: 194 z 243 zdjęć ma proponowane spotkanie, paczka i kopia po ok. 71 MB. Bez zmiany schematu.
- [[ISSUE-035-bar-title]] (2026-12-30) — tytuły pasków naprawdę mają 22 sp (od ISSUE-008 miały ok. 14); nazwa aktywności na „Kto przy”
  i „Połącz z inną” zeszła z paska do treści, z kółkiem; pasek podglądu zdjęcia rośnie z tekstem. Stop #2 odłożony do sesji oceny.
- [[ISSUE-017-photos]] (2026-12-19) — zdjęcia przy spotkaniu i osobie: systemowe okno wyboru bez uprawnień, kopia 2048 px bez EXIF
  ([[ADR-005-photo-access-copy-and-consistency]]), sekcja pod notatkami (M1), na osobie własne i „Ze spotkań” (Z-b), wiersz przy „Nowym
  spotkaniu” (N-a), podgląd na cały ekran (zawsze ciemny), usuwanie z „Cofnij”, sprzątanie plików bez wiersza. Bez migracji schematu.
  Krok 0: kopia z 243 wymyślonymi zdjęciami 187 MB; odcisk zdjęć liczony natywnie (decyzja autora). Prawdziwa kopia: 1186 zdjęć, każde
  usunięcie z „Cofnij” — ten sam odcisk; odtworzenie na drugim emulatorze — ten sam odcisk.

## Waiting for the author
- **Zdjęcia z folderu (ISSUE-018):** po ostatnim wczytaniu kopii ze starej aplikacji (ISSUE-023) zatwierdzić na stronie 105 zdjęć
  z proponowanym spotkaniem i, jeśli chce, 49 bez spotkania albo daty; potem wczytać paczkę w telefonie. Jak: README kodu → *Zdjęcia
  z folderu na komputerze*. Zatwierdzać można wcześniej, decyzje zostają. Od 2026-12-30.
- **Kopia klucza przesyłania i haseł** w zaszyfrowanym miejscu, poza komputerem (BACKLOG → *Non-code — author*; README kodu → *Podpis
  wydania*) — warunek startu ISSUE-022 (po sesji oceny). Budzi się, gdy autor powie „zrobione”. Od 2026-12-19.
- W *Parked* dwa pomysły obudzone przez ISSUE-008 — twarde spacje w komunikatach kopii i etykieta nieaktywnej strzałki: decyzja przy planie
  ISSUE-022 (te same ekrany na telefonie).

## Retro
**6 z 10.** Ostatnie: [[2026-12-19-retro-02]] (po ISSUE-009–017, 034; R5–R9). Wcześniej: [[2026-12-16-retro-01]].

## Until the switch (ISSUE-023)
Spotkania, notatki, osoby (także ksywki i daty urodzin), pary, grupy, aktywności **oraz tematy do rozmowy** wpisuje się i poprawia **tylko
w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie odinstalowywać. **Każda zmiana zapisana
w nowej aplikacji zatrzymuje następne wczytanie kopii** (D4, od [[ISSUE-009-quick-add]]); zmiana cofnięta „Cofnij” zmianą nie jest. Start,
ekran osoby i ekran grupy mówią to jednym zdaniem: „wpisuj i poprawiaj wszystko w starej aplikacji” (D5); ekran aktywności tego zdania nie
ma. Po ISSUE-022 nowa aplikacja będzie na telefonie autora — od tej chwili to zdanie nie jest teorią. **Wyjątki** (jedyna lista do
poprawiania, [[2026-12-19-retro-02]] R6): statystyki tylko czytają, więc wczytania nie zatrzymują ([[ISSUE-016-statistics]]) · **zdjęcia**
([[ISSUE-017-photos]], D1 = a) dodaje się tylko w nowej — stara ich nie ma — a mimo to zdjęcie przy prawdziwym spotkaniu albo osobie
zatrzymuje wczytanie; przestaje po usunięciu zdjęcia, gdy sprzątanie zabierze jego plik (przed następną kopią albo przy starcie) · **awatary** ([[ISSUE-033-avatars-in-app]]) działają
tak samo: awatar prawdziwej osoby zatrzymuje wczytanie, dopóki się go nie usunie.
