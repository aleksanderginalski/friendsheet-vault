---
title: "ISSUE-036 — Sesja oceny"
type: issue
stage: 4
priority: MUST
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-036 — Sesja oceny

## Scope
Autor (2026-12-30): „Gdy już wszystko skończysz, zróbmy sobie taką osobną sesję, w której będziesz mi pokazywać, co i jak działa, a ja będę to
oceniał”. Agent pokazuje na emulatorze z wymyślonym dziennikiem wszystko, co powstało w przebiegu bez stopów ([[CURRENT_STATE]] → *Mode*).

## Acceptance Criteria
- [ ] 1. Każde zadanie przebiegu ma stację: najwyżej trzy kroki, decyzje podjęte za autora z odrzuconym wariantem i ocena autora — „ok”,
      „pomiń” albo uwaga.
- [ ] 2. Każda uwaga jest zapisana jako poprawka albo zadanie; stopy #1 i #2 w plikach zadań dostają wynik.
- [ ] 3. Autor obejrzał nowe zrzuty do README, zanim wyszły na GitHub.

## Out of Scope
Prawdziwe dane · instalacja na telefonie (ISSUE-022) · przejście (ISSUE-023).

## Technical Notes
- **Dziennik do pokazania:** `dart run tool/write_fake_copy.dart <plik poza repo> --review --today=<dzień sesji>` — urodziny wypadają wokół tego
  dnia. Kopię wczytuje się w aplikacji („Stan danych”) albo wgrywa gotową bazę.
  Awatary dla niego: `dart run tool/fake_avatars.dart <plik bazy>` (część osób zostaje z literą).
- Pełne tabele decyzji są w plikach zadań (*Decisions taken for the author*). Tu tylko kroki i pytania.

## Stations
> Stacja dochodzi przy zamknięciu każdego zadania przebiegu. Ocena: „ok” · „pomiń” · uwaga.

| Zadanie | Kroki (najwyżej trzy) | Pytanie do autora | Ocena |
|---|---|---|---|
| [[ISSUE-035-bar-title]] | „Osoby” i „Statystyki” — większe tytuły · „Statystyki” → „Co” → aktywność: nazwa w treści | — | |
| [[ISSUE-018-photos-from-folder]] | strona na komputerze: Enter, P, „Zbuduj paczkę” · telefon: „Stan danych” → „Wczytaj paczkę zdjęć” → „Dodaj” · „Cofnij dodanie zdjęć” | czy miniatura na podsumowaniu ma się otwierać po dotknięciu | |
| [[ISSUE-019-shared-story]] | osoba → „Wspólna historia”, rok wstecz · ⋮ → „Wspólna historia” → „Przykładowe biuro” → „Co najmniej…” · rozwinąć „Planszówki u Testyny” | czy „Zmień” ma zaczynać od pustego wyboru | |
| [[ISSUE-020-show-mode]] | wspólna historia → ikona w pasku → „Pokaż” · obrócić telefon poziomo, otworzyć zdjęcie · „Zakończ” | czy pary i spotkania zaplanowane mają być widoczne; czy jest zdjęcie, którego nie wolno pokazać; czy listy osób bez liczby spotkań | |
| [[ISSUE-021-birthday-widget]] | pulpit: kto ma dziś urodziny → dotknąć osobę · „Złożone”, potem „Cofnij” · rozciągnąć widget | minione przed nadchodzącymi czy po nich; samo imię czy z nazwiskiem; czy „Złożone” jest jasne; czy ksywka może stać na pulpicie | |
| [[ISSUE-032-avatar-base]] | strona `awatary.html` na komputerze: „Losowa osoba” kilka razy · złożyć kogoś, kogo autor zna · spacer na dole | czy styl i sylwetki pasują; której fryzury albo dodatku brakuje; czy „krągła” to dobre słowo | |
| [[ISSUE-033-avatars-in-app]] | „Osoby” → ktoś z literą → kółko → złożyć znajomego, „Obróć”, „Zapisz awatar” · ta sama osoba na listach i w statystykach · kreator → „Usuń awatar” → „Cofnij” | czy awatary mają być też w widgecie urodzin; czy mają przetrwać ponowne wczytanie kopii ze starej aplikacji (dziś je zatrzymują); czy znajomi mogą je widzieć w trybie pokazywania; czy dodać „Losuj” | |
