---
title: "Friendsheet — Document Map"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-30
---

# Document Map

> Co gdzie leży. Nowy folder = nowy wiersz w tej samej zmianie.
> ⚠️ W tym vaulcie nie ma imion, nazw spotkań, notatek ani zdjęć. Dane żyją w aplikacji i w kopii poza repozytoriami.

| Miejsce | Po co | Dodane |
|---|---|---|
| `00_START_HERE/CURRENT_STATE.md` | co w toku i co dalej — czytaj najpierw | 2026-12-14 |
| `00_START_HERE/DEFINITION_OF_DONE.md` | kiedy zadanie jest gotowe; bramka dla danych | 2026-12-14 |
| `00_START_HERE/kickoff/` | `GOAL` (słowa autora, zamrożone, **tylko lokalnie** — poza gitem) · `RECON` (stan starej aplikacji) · `PROJECT_BRIEF` (po co, zakres, zasady) · `SESSION_STATE` (decyzje) | 2026-12-14 |
| `backlog/BACKLOG.md` | wszystkie zadania, statusy, parking | 2026-12-14 |
| `backlog/issues/` | szczegóły zadań; dalsze pliki dopisuje `planning` | 2026-12-14 |
| `04_ARCHITECTURE/` | `data-model.md` — model danych, tabele schematu, mapa pól starej kopii · `backup-format.md` — format pliku kopii, kontrakt na lata, i jak otworzyć kopię bez aplikacji ([[ISSUE-006-backup]]) · `decisions/` — ADR-y (co najmniej trzy opcje, po akceptacji tylko dopisywanie). **Numer 004 występuje dwa razy** (`ADR-004-backup-format-and-history`, `ADR-004-pair-topic-as-copies` z [[ISSUE-015-topics]]) — pliki i łącza zostają, bo przyjętych ADR-ów się nie przepisuje; numeracja idzie dalej od 005 ([[ADR-005-photo-access-copy-and-consistency]], [[ISSUE-017-photos]]; [[ADR-006-package-from-the-computer]], [[ISSUE-018-photos-from-folder]]; [[ADR-007-avatar-as-named-choices]], [[ISSUE-033-avatars-in-app]]). Powód: pierwszy model danych ([[ISSUE-003-data-model]]) | 2026-12-15 |
| `05_DESIGN/` | specyfikacje ekranów, po jednym pliku na ekran (`stan-danych.md`, `konfiguracja-kopii.md`, `odtworzenie.md`, od [[ISSUE-009-quick-add]] `nowe-spotkanie.md` i `ekran-startowy.md`, od [[ISSUE-010-meeting-list]] `lista-spotkan.md` i `spotkanie.md`, od [[ISSUE-012-persons]] `lista-osob.md` i `osoba.md`, od [[ISSUE-013-pairs-groups]] `lista-grup.md` i `grupa.md`, od [[ISSUE-014-activities]] `aktywnosci.md` — drzewo, scalanie i mapa ikon, od [[ISSUE-016-statistics]] `statystyki.md` — ranking, rok na dole, ruch, od [[ISSUE-017-photos]] `zdjecia.md` — sekcja „Zdjęcia” i podgląd na cały ekran, wspólne dla spotkania i osoby, od [[ISSUE-018-photos-from-folder]] `paczka-z-komputera.md` — paczka zdjęć w telefonie i strona zatwierdzania na komputerze, od [[ISSUE-019-shared-story]] `wspolna-historia.md`, od [[ISSUE-020-show-mode]] `pokazywanie.md` — reguły trybu pokazywania i układ szeroki dla całej aplikacji, od [[ISSUE-021-birthday-widget]] `widget-urodzin.md` — widget na pulpicie telefonu, od [[ISSUE-033-avatars-in-app]] `awatar.md` — kreator i miejsca z awatarem); `brand/` — `kierunki.md`: kierunki stylu A–D, szkice ludka (wersje 1–8), pomiar kontrastu, H2 i cel ludka (awatary znajomych, D-012); `awatary.md`: prototypy awatarów w trzech rundach, pomiar wzoru (osadnicy z Settlers II — same liczby) i specyfikacja własnej postaci (D-013, [[ISSUE-031-avatar-prototype]]), od [[ISSUE-032-avatar-base]] *Base* — obowiązujący opis postaci: siatka, kierunki, wybory, koszt warstwy; `style.md`: wytyczne wybranego stylu D (role kolorów w obu trybach, krój, ikony, kształty, ton, reguły pikselowych postaci, pomiar kontrastu; wartości żyją w kodzie), [[ISSUE-008-style]], D-014. Powód: pierwsza specyfikacja ekranu ([[ISSUE-005-data-state-screen]]); `brand/` — kierunki stylu przy [[ISSUE-008-style]] | 2026-12-30 |
| `07_RETRO/` | retro co 10 zamkniętych zadań, plik `RRRR-MM-DD-retro-NN.md`: co szło źle, decyzje R1…Rn i gdzie je zapisano, czy fakty vaulta są nadal prawdą. Powód: pierwsze retro ([[2026-12-16-retro-01]]) | 2026-12-16 |

**Poza vaultem, poza gitem:** `_prototypy/` obok repozytoriów — makiety i prototypy, które są wejściem do późniejszego zadania
(katalog sesji Claude'a znika przy sprzątaniu). Tylko wymyślone osoby i własna grafika. Od [[2026-12-16-retro-01]] (R2). Dziś:
`styl9/`, `awatary-runda3/`, `awatary-baza/` ([[ISSUE-032-avatar-base]]: rysunek postaci w Darcie, strona i sprawdzenie), `nowe-spotkanie/`, `lista-spotkan/` ([[ISSUE-010-meeting-list]]), `notatki/` ([[ISSUE-011-notes]]), `osoby/` ([[ISSUE-012-persons]]), `pary-grupy/` ([[ISSUE-013-pairs-groups]]), `aktywnosci/` ([[ISSUE-014-activities]]), `tematy/` ([[ISSUE-015-topics]]), `statystyki/` ([[ISSUE-016-statistics]]), `zdjecia/` ([[ISSUE-017-photos]]).
