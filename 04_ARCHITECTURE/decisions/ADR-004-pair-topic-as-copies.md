---
title: "ADR-004 — Temat pary jako dwie kopie"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-015-topics]]"
source: "reguły tematów starej aplikacji (`catch_up_topic_repository.dart`, `person_detail_screen.dart`, `couple_separation_dialog.dart`; przeczytane 2026-12-18) · [[ISSUE-003-data-model]] → Technical Notes · [[ADR-003-pair-as-one-record]] · [[data-model]] → `topics`, `topic_persons`"
created: 2026-12-18
updated: 2026-12-18
---

# ADR-004 — Temat pary jako dwie kopie

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-18. Autor przyjął na stopie #1 [[ISSUE-015-topics]] (D1 = a: „tak, bierzemy rekomendacje”). Falsyfikator — krok 0
tego zadania, przed budową.

## Context
- **Stara aplikacja trzyma temat pod osobą.** Temat pary to **dwie kopie** o tym samym tekście, po jednej u każdej osoby. W czasie bycia parą
  dopisanie, omówienie i usunięcie powtarza się u drugiej osoby: temat szuka się po tekście (bez wielkości liter, po obcięciu), osobnym
  zapisem „w tle”, a błąd przechodzi po cichu. Poprawki nie powtarza, więc kopie mogą się rozjechać.
- **Łączenie** kopiuje brakujące otwarte tematy w obie strony (kopia dostaje chwilę połączenia). **Rozłączenie** rozpoznaje dwa rodzaje
  tematów: kopie sprzed połączenia (tekst tematu drugiej osoby, który ona miała przed połączeniem) usuwa sama, a tematy z czasu pary dzieli
  według wyboru autora (A · wspólny · B · usuń). Do obu potrzebne są **osobne wiersze z własną chwilą utworzenia**.
- **Nowy schemat pozwala na temat kilku osób** (`topic_persons`), ale import v1 dał każdemu tematowi jedną osobę i niczego nie scalił.
  [[ISSUE-003-data-model]] odłożyło scalanie do ISSUE-015 jako „osobną, widoczną decyzję”. Tematy pary z importu są dziś dwiema kopiami.
- **Do ISSUE-023 import musi dać się powtórzyć**, a każda zmiana rekordów z importu go zatrzymuje (D4 = a z [[ISSUE-010-meeting-list]]).

## Decision
**Temat zawsze należy do jednej osoby (`topic_persons` = jeden wiersz). Temat pary to dwie kopie, jak w starej aplikacji i jak po imporcie.**
W czasie bycia parą każda zmiana tematu — dopisanie, poprawka, omówienie, powrót do otwartych, usunięcie — dotyczy też jego kopii u drugiej
osoby, **w tej samej transakcji**. Kopia to temat drugiej osoby o tym samym tekście (bez wielkości liter, po obcięciu) i w tym samym stanie
(otwarty albo omówiony). Inaczej niż w starej, poprawka też przechodzi na kopię, więc kopie przestają się rozjeżdżać. Łączenie
i rozłączenie stosują reguły starej bez zmian.

## Options considered

| Opcja | Za | Przeciw | Dlaczego (nie) |
|---|---|---|---|
| **(a) Dwie kopie, zmiany powtarzane w jednej transakcji** | reguły łączenia i rozłączenia przechodzą ze starej jeden do jednego; rekordy z importu zostają nietknięte; import, porównanie i format kopii bez zmian; ekran osoby czyta tematy jednej osoby | ten sam tekst dwa razy w bazie — wspólna historia (ISSUE-019) i MCP (ISSUE-028) zwijają kopie pary po tekście; kopie rozpoznawane po tekście, więc rozjechane w starej aplikacji nie zostaną rozpoznane | **rekomendowane** |
| (b) Jeden wspólny temat dla obojga (`topic_persons` z dwiema osobami) | temat pary raz, zmiana raz; tak przewidział schemat | schemat nie pamięta, czyj był temat przed połączeniem, więc przy rozłączeniu kopie sprzed połączenia nie wrócą same (każdy temat trzeba by rozstrzygać ręcznie albo dołożyć kolumnę = migracja); scalenie kopii z importu przepisuje rekordy 18 par i zatrzymuje import aż do ISSUE-023; porównanie importu pole po polu („osoba tematu”) do zmiany | odrzucone |
| (c) Temat przy parze (nowa tabela albo `pair_id` przy temacie) | podział przy rozłączeniu wynika z kształtu | zmiana schematu: migracja, migawka przed zmianą i przeliczenie zapisu importu ([[data-model]] → *Schema changes*); para znika przy rozłączeniu, więc jej tematy i tak trzeba przenieść na osoby; import musiałby rozpoznawać kopie | odrzucone |
| (d) Dwie kopie bez powtarzania — para nie rusza tematów | najmniej kodu | to nie jest reguła starej, tylko jej brak: omówienie u jednej osoby zostawia temat otwarty u drugiej, a pytanie po spotkaniu pokazałoby go dwa razy | odrzucone |

## Consequences
- **Positive:** ISSUE-015 nie zmienia importu, porównania, kopii ani schematu · rozłączenie działa jak w starej, łącznie z automatycznym
  sprzątaniem kopii sprzed połączenia · rekordy z importu zmieniają się tylko wtedy, gdy autor coś zrobi.
- **Negative:** reguła „temat pary = kopia o tym samym tekście” żyje w kodzie (`lib/topics/`), nie w SQL — jak reguła pary z
  [[ADR-003-pair-as-one-record]] · każdy czytelnik tematów pary (wspólna historia, MCP, pytanie po spotkaniu) zwija kopie po tekście.
- **Co to obali:** krok 0 [[ISSUE-015-topics]], skrypt na prawdziwej kopii, który wypisuje same liczby. Decyzja upada, jeśli **więcej niż
  1 na 10 tematów z czasu pary nie ma kopii u drugiej osoby** (kopie w starej się rozjechały i powtarzanie po tekście ich nie złapie) albo
  jeśli kopie z chwili łączenia mają `created_at` **sprzed** `linked_at` (zegar telefonu i chmury), bo wtedy rozłączenie uzna je za tematy
  własne. Wtedy wracamy na stop z naprawą jednorazową albo z (b).

## Follow-up — 2026-12-18, [[ISSUE-015-topics]]
**Falsyfikator sprawdzony przed budową, nie spełnił się** (`tool/topic_check.dart --counts` na kopii z 2026-12-14, same liczby): otwarte
tematy osób w 18 parach — 88, z kopią u drugiej osoby **86**; tematy z czasu pary — 48, **bez kopii 2 (4,2 %)**, poniżej progu 1 na 10;
kopii z chwili łączenia z `created_at` sprzed `linked_at` — **0** (11 tematów z ostatniej minuty przed połączeniem to oryginały, ich kopie
u drugiej osoby są nowsze); kopie z chwili łączenia, które rozłączenie sprzątnie — 20. Rozłączenie z każdym podziałem i ponowne połączenie
z kopiowaniem przeszły na prawdziwej kopii z tym samym odciskiem po „Cofnij” ([[ISSUE-015-topics]] → *Verification*). Reguła żyje
w `lib/topics/` i `lib/persons/pair_writer.dart`; zachowanie rozłączenia jest testem porównanym z algorytmem starej przepisanym krok po kroku
(`test/persons/pair_topics_test.dart`).
