---
title: "ADR-003 — Para jako jeden rekord"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-003-data-model]]"
source: "RECON (18 par) · ISSUE-013 (pary i grupy, rozłączenie) · reguły par starej aplikacji (`person_repository`, `catch_up_topic_repository`)"
created: 2026-12-15
updated: 2026-12-17
---

# ADR-003 — Para jako jeden rekord

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-15. Autor przyjął na stopie #1 [[ISSUE-003-data-model]].

## Context
- Stara aplikacja zapisuje parę **dwa razy**: każda z osób ma `partnerId` drugiej i tę samą chwilę `partnerLinkedAt`. Łączenie i rozłączanie
  zmienia oba dokumenty w jednym zapisie wsadowym.
- Na kopii z 2026-12-14: 36 osób z partnerem, **wszystkie pary wzajemne**, z tą samą chwilą po obu stronach. Wychodzi 18 par.
- Reguły, które przechodzą do ISSUE-013: osoba ma najwyżej jednego partnera; po rozłączeniu tematy z czasu bycia parą rozdziela się
  według decyzji autora; przy łączeniu wspólne tematy się scala.

## Decision
**Tabela `pairs`: jeden wiersz na parę — dwie osoby i `linked_at`.** `person_a_id` < `person_b_id`, każda z tych kolumn jest unikalna.
Rozłączenie usuwa wiersz. Regułę „osoba w najwyżej jednej parze, w dowolnej kolumnie” pilnuje ścieżka zapisu i jej test (ISSUE-013), a import
sprawdza ją na kopii.

## Options considered

| Opcja | Za | Przeciw | Dlaczego (nie) |
|---|---|---|---|
| **Wiersz pary z dwiema osobami** | jeden fakt w jednym miejscu, data raz; „dokładnie dwie osoby” wynika z kształtu; rozłączenie = jeden wiersz | „najwyżej jedna para na osobę” między kolumnami a i b nie wynika z `UNIQUE` | **wybrane** |
| `partner_id` i data przy osobie (jak w starej) | przeniesienie jeden do jednego | ten sam fakt dwa razy; wzajemność i zgodność dat tylko dzięki dyscyplinie zapisu | odrzucone |
| Para jako grupa z oznaczeniem „para” | wspólny kod z grupami we wspólnej historii | inne reguły: grupa ma dowolnie wielu członków, a osoba wiele grup; para ma dokładnie dwie osoby, jedną na osobę i rozdzielanie tematów | odrzucone |
| Wiersz pary z samą datą + `pair_id` przy osobie | „jedna para na osobę” wynika z kształtu | „dokładnie dwie osoby” tylko w zapisie; rozłączenie zmienia trzy wiersze | odrzucone, blisko wybranej |

## Consequences
- **Positive:** liczba par to liczba wierszy (18), więc liczba kontrolna importu jest prosta · zapytania wspólnej historii o parę (ISSUE-019)
  mają obie osoby w jednym wierszu.
- **Negative:** jedna reguła żyje w kodzie, nie w SQL — jak reguły rodzin w Grobingu.
- **Co to obali:** ISSUE-013 — reguła rozłączenia albo „para w grupie” potrzebuje czegoś, czego jeden wiersz nie uniesie (np. historii
  dawnych par).

## Follow-up — 2026-12-17, [[ISSUE-013-pairs-groups]]
**Falsyfikator sprawdzony, nie spełnił się.** Stara aplikacja przy rozłączeniu usuwa `partnerId` i `partnerLinkedAt` u obu osób — nie
trzyma historii dawnych par — a grupy zawierają same osoby, nie pary. Jeden wiersz na parę wystarcza: rozłączenie usuwa wiersz, „Cofnij”
wstawia go z tym samym `id` i `linked_at`. Reguła „najwyżej jedna para na osobę, w dowolnej kolumnie” żyje w `lib/persons/pair_writer.dart`
i jego testach, a na prawdziwej kopii odmowa drugiej pary przeszła 36 z 36 (obie kolumny każdej z 18 par). Schemat bez zmian.
Scalanie i podział tematów pary przy łączeniu i rozłączeniu przeszły do ISSUE-015 (D1 = a).
