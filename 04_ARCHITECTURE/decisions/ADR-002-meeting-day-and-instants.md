---
title: "ADR-002 — Dzień spotkania jako data kalendarzowa, chwile jako tekst UTC z mikrosekundami"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-003-data-model]]"
source: "ISSUE-003 → Technical Notes (dzień lokalny) · ISSUE-004 AC-2 (porównanie pole po polu) · brief §1 (format czytelny bez aplikacji)"
created: 2026-12-15
updated: 2026-12-15
---

# ADR-002 — Dzień i chwila

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-15. Autor przyjął na stopie #1 [[ISSUE-003-data-model]] (D1).

## Context
Zmierzone na kopii z 2026-12-14 (skrypt wypisuje same liczby):
- `date` spotkania to chwila w UTC, zapisana na trzy sposoby: **856** o północy UTC (spotkania z arkusza pierwszej migracji),
  **80** o polskiej północy (22:00 albo 23:00 UTC — wybór daty w starej aplikacji), **93** z dowolną godziną.
- **Dzień w UTC różni się od dnia w polskim kalendarzu w 83 spotkaniach.** Odczytanie dnia wprost z chwili w UTC przesunęłoby je o dobę.
- Stara aplikacja ma tylko wybór daty (`showDatePicker`, bez wyboru godziny) i godziny nigdy nie pokazuje.
- Wszystkie 3518 chwil w kopii ma pełne mikrosekundy. 2295 z nich straciłoby coś przy zapisie w milisekundach, a wszystkie przy zapisie
  w sekundach — domyślnym zapisie `drift` i zapisie Grobinga.
- Emulator chodzi w strefie UTC, a telefon autora w polskiej. Dzień liczony przy wyświetlaniu byłby różny na obu.

## Decision
1. **Dzień spotkania to data kalendarzowa `RRRR-MM-DD`**, w tekście, bez godziny i bez strefy. Import liczy go z chwili według polskiego
   kalendarza (CET/CEST, reguła UE), **nigdy według strefy urządzenia**. Godzina ze starej chwili wypada (D1 w zadaniu).
2. **Chwile (`created_at`, `updated_at`, `archived_at`, `linked_at`) to tekst ISO-8601 w UTC z mikrosekundami**, przez opcję `drift`
   `store_date_time_values_as_text`. Bez strat względem kopii i czytelne w każdej przeglądarce SQLite.

## Options considered

| Opcja | Za | Przeciw | Dlaczego (nie) |
|---|---|---|---|
| **Dzień jako tekst + chwile jako tekst UTC z µs** | bez strat; dzień nie zależy od strefy; czytelne bez aplikacji | opcja `drift` obowiązuje wszystkie kolumny czasu, więc zmiana później to migracja każdej | **wybrane** |
| Zapis domyślny `drift`: sekundy od 1970 (Grobing), dzień jako chwila | zero konfiguracji, wzór Grobinga | gubi część sekundy w 3518 chwilach, więc porównanie z kopią potrzebuje wyjątku; dzień jako chwila to dokładnie ten błąd z 83 spotkaniami | odrzucone |
| Dzień jako tekst + chwile jako liczba mikrosekund | bez strat, łatwe sortowanie | nieczytelne bez przeliczenia; własny konwerter przy każdej kolumnie | odrzucone |
| Sama chwila, dzień liczony przy wyświetlaniu (jak w starej) | jedno pole | dzień zależy od strefy telefonu: na emulatorze 83 spotkania zmieniają dzień | odrzucone |

## Consequences
- **Positive:** porównanie pole po polu w ISSUE-004 jest dokładne, z jednym wyjątkiem: dniem zamiast chwili · kopia czyta się na komputerze
  bez przeliczeń · wyjazd w inną strefę nie przesuwa spotkań.
- **Negative:** reguła polskiego kalendarza żyje w kodzie importu. Reguła UE obowiązuje od 1996, a najstarsze spotkanie jest z 2006 —
  wcześniejszych dat nie ma. Tekst ISO z `drift` sortuje źle tylko w obrębie jednej milisekundy.
- **Co to obali:** pierwszy krok `dev` — chwila z mikrosekundami zapisana i odczytana przez `drift` w trybie tekstowym nie wraca identyczna
  (wtedy wraca opcja trzecia) · ISSUE-004 — dzień po imporcie różni się od dnia w starej aplikacji w którymkolwiek spotkaniu.

## Verified
- 2026-12-15, [[ISSUE-003-data-model]] krok 0: chwila z mikrosekundami wraca z `drift` w trybie tekstowym identyczna.
- 2026-12-15, [[ISSUE-004-import]]: dzień według reguły UE w kodzie = dzień w kalendarzu komputera w strefie polskiej (tak liczy go stara
  aplikacja na telefonie w Polsce) w 1029 z 1029 spotkań prawdziwej kopii; od dnia w UTC różni się w 83. Na emulatorze w strefie GMT dni
  wymyślonej kopii są te same co na komputerze.
