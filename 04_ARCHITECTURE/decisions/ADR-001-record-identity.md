---
title: "ADR-001 — Tożsamość rekordu: liczba z bazy i stary identyfikator obok"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-003-data-model]]"
source: "ISSUE-003 AC-2 · ISSUE-004 (import powtarzalny, odcisk) · ISSUE-018 (spis zdjęć po starych identyfikatorach) · wzór Grobinga"
created: 2026-12-15
updated: 2026-12-15
---

# ADR-001 — Tożsamość rekordu

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-15. Autor przyjął na stopie #1 [[ISSUE-003-data-model]].

## Context
- Rekordy starej aplikacji mają identyfikatory dokumentów Firestore: 20 znaków, litery i cyfry, unikalne w kopii (sprawdzone na kopii
  z 2026-12-14 dla spotkań, osób, aktywności i tematów).
- Stary identyfikator jest potrzebny po imporcie: spis zdjęć (ISSUE-018) łączy zdjęcia ze spotkaniami właśnie po nim, a porównanie pole
  po polu (ISSUE-004) szuka po nim rekordu.
- Import da się powtarzać od zera aż do przejścia (ISSUE-023). Drugi import tego samego pliku ma dać ten sam odcisk danych, a odcisk liczy
  się z treści tabel razem z `id` (wzór Grobinga).
- Nie ma synchronizacji ani drugiego urządzenia, które tworzyłoby rekordy (brief → *Architecture*).

## Decision
**`id` to liczba nadawana przez bazę; rekord ze starej aplikacji ma obok `legacy_id` (tekst, unikalny, pusty dla rekordów nowych).**
Import nadaje `id` w stałej kolejności: według `createdAt`, a przy remisie według `legacy_id`. Ten sam plik daje więc te same `id`, a świeższa
kopia dokłada nowe rekordy na końcu i nie przenumerowuje starszych.

## Options considered

| Opcja | Za | Przeciw | Dlaczego (nie) |
|---|---|---|---|
| **Liczba + `legacy_id`** | wzór Grobinga: odcisk, kopia i odtworzenie zakładają liczby; krótkie klucze obce; stary identyfikator tam, gdzie ma znaczenie | dwie kolumny tożsamości w pięciu tabelach | **wybrane** |
| Identyfikator Firestore jako klucz główny, nowe rekordy z losowym tekstem | jedna tożsamość, bez mapowania przy imporcie | dwa źródła identyfikatorów w jednej kolumnie; 20-znakowe klucze obce w każdej tabeli łączącej; kod Grobinga do przerobienia | odrzucone |
| UUID dla każdego rekordu + `legacy_id` | stabilne między urządzeniami | rozwiązuje synchronizację, której nie będzie; i tak potrzebuje `legacy_id` | odrzucone: koszt bez przypadku |

## Consequences
- **Positive:** moduły Grobinga (odcisk, kopia, odtworzenie) pasują bez zmian · drugi import tego samego pliku daje te same `id`.
- **Negative:** `id` jest stabilne tylko w obrębie jednej bazy i jej kopii. Gdyby coś poza telefonem zapamiętało `id` (paczka
  z komputera, ISSUE-029) przed ponownym importem, wskazywałoby źle. Po przejściu (ISSUE-023) importów już nie ma.
- **Co to obali:** ISSUE-004 — drugi import tego samego pliku daje inny odcisk.

## Verified
- 2026-12-15, [[ISSUE-004-import]]: na prawdziwej kopii import do świeżej bazy, drugi import do tej samej i import do drugiej świeżej bazy
  dają ten sam odcisk. Na wymyślonej kopii z remisami `createdAt` też. Warunek: `id` nadaje import jawnie, a nie `AUTOINCREMENT` — mutant
  z `AUTOINCREMENT` wywraca test.
