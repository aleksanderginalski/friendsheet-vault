---
title: "ADR-007 — Awatar jako nazwane wybory w osobnej tabeli; zapis importu przeżywa zmianę schematu"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-033-avatars-in-app]]"
source: "[[awatary]] → Base (rysunek z reguł, jeden plik Dart) · [[data-model]] → Schema changes, Rules that are not tables · [[ADR-001-record-identity]] · https://www.sqlite.org/lang_altertable.html · https://www.sqlite.org/json1.html (przeczytane 2026-12-30)"
created: 2026-12-30
updated: 2026-12-30
---

# ADR-007 — Awatar jako nazwane wybory w osobnej tabeli; zapis importu przeżywa zmianę schematu

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-30. Zgoda autora z góry na zmianę bazy przy awatarach, pod warunkami z [[CURRENT_STATE]] → *Mode*. Kształt wybrał agent; autor
ocenia go w [[ISSUE-036-review-session]].

## Context
- Awatar to kilkanaście wyborów (fryzura, kolor włosów, strój…), z których jeden plik Dart rysuje postać ([[awatary]] → *Base*). Obrazka nie ma.
- Wyborów będzie przybywać: nowa fryzura, nowy dodatek, nowy kolor. Każda zmiana schematu kosztuje tu pełną bramkę danych.
- To **pierwsza zmiana schematu** (v1 → v2). Odcisk danych obejmuje listę tabel, więc nowa, nawet pusta tabela zmienia odcisk każdej bazy. Zapis
  ostatniego importu (`import.json`) trzyma odcisk; bez poprawki następne wczytanie kopii ze starej aplikacji odmówiłoby, choć nic się nie zmieniło.

## Decision
1. **Osobna tabela `avatars`:** `person_id` (klucz i łącze do osoby) i `look` (tekst). Osoba bez awatara nie ma wiersza i zostaje z inicjałem.
2. **`look` to obiekt JSON z nazwanymi wyborami** w stałej kolejności kluczy: `{"hair":"curly","hairColour":"brown",…}`. Ten sam wygląd daje zawsze
   ten sam tekst, więc „Cofnij” przywraca ten sam odcisk. Kolory też mają nazwy, nie numery.
3. **Czytanie wybacza:** nieznana nazwa albo brak klucza → wartość domyślna tego wyboru; tekst, który nie jest obiektem JSON → inicjał. Nowa
   fryzura, dodatek i kolor nie wymagają zmiany schematu.
4. **Migracja v1 → v2 tylko dokłada pustą tabelę**, w jednej transakcji z numerem wersji. Żaden istniejący wiersz nie jest dotykany.
5. **`import.json` nie jest przepisywany przy migracji.** Od teraz zapisuje też wersję schematu, a porównanie przy imporcie pomija tabele dodane po
   tej wersji, **o ile są puste**. Zapis bez wersji pochodzi ze schematu v1.
6. **Awatar zatrzymuje wczytanie kopii** tak jak zdjęcie ([[ISSUE-017-photos]], D1 = a): import zastępuje osoby, a awatara nie ma w żadnej kopii
   starej aplikacji. Po usunięciu awatarów wczytanie znowu działa.

## Options considered
| Opcja | Za | Przeciw | Status |
|---|---|---|---|
| **Osobna tabela, jeden tekst z nazwanymi wyborami** | nowy wybór bez zmiany schematu; wygląd czyta się i zapisuje zawsze w całości; nazwy czytelne dla ISSUE-028 | baza nie pilnuje wartości — robi to kod i test | **chosen** |
| Osobna tabela, 13 kolumn | baza zna każdy wybór, zapytanie „kto ma okulary” jest proste | każda nowa warstwa to zmiana schematu i cała bramka danych; takiego zapytania nikt nie potrzebuje | rejected |
| Kolumna w `persons` | bez nowej tabeli | zmienia tabelę z prawdziwymi danymi i każde miejsce, które ją przepisuje (import, porównanie pole po polu) | rejected |
| Gotowa siatka znaków albo obrazek w bazie | rysunek nie zależy od wersji kodu | po każdej poprawce rysunku stare awatary zostają stare; nie da się ich zmienić w kreatorze | rejected |
| Numery zamiast nazw | krócej | wstawienie koloru w środek listy przemalowuje wszystkich | rejected |

**Zapis importu:** odrzucone przepisanie `import.json` po migracji (tak planował [[ISSUE-010-meeting-list]]). Przerwanie między migracją a zapisem
zostawiałoby bazę, za którą nikt nie ręczy, a znacznik „do przepisania” mógłby po awarii zaręczyć za dane zmienione później. Porównanie, które rozumie
starszy zapis, nie ma żadnego kroku do przerwania.

**Awatary przeniesione przez import po `legacy_id`** — odrzucone do przejścia: import musiałby umieć zachować coś, czego nie ma w pliku, i odmawiać
przy osobie, która zniknęła. Tę samą drogę autor odrzucił przy zdjęciach.

## Consequences
- **Positive:** migracja bez ryzyka dla istniejących danych; następne fryzury i dodatki bez migracji; import po aktualizacji działa bez żadnego kroku.
- **Negative / trade-offs:**
  - odcisk każdej bazy zmienia się raz, przy przejściu na v2; odciski z v1 zapisane w zadaniach i kopiach dotyczą stanu sprzed zmiany;
  - awatarów nie warto robić przed ISSUE-023, tak jak zdjęć;
  - kolejna **kolumna** w starej tabeli wymagałaby innego porównania z `import.json` — dlatego ISSUE-029 (opisy zdjęć) też ma dostać osobną tabelę.
