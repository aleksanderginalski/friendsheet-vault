---
title: "ISSUE-033 — Awatar w aplikacji"
type: issue
stage: 4
priority: SHOULD
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-033 — Awatar w aplikacji

## Scope
Awatar przy osobie: kreator na jej ekranie i postać zamiast inicjału w całej aplikacji. Postać z [[ISSUE-032-avatar-base]], bez zmian w rysunku.
**Pierwsza zmiana schematu bazy (v1 → v2)** — bramka „Dotyka danych”.

## Acceptance Criteria
- [x] 1. Na ekranie osoby autor robi, zmienia i usuwa awatar; usunięcie ma „Cofnij”.
- [x] 2. Awatar stoi wszędzie, gdzie stał inicjał osoby, także w statystykach i wspólnej historii; osoba bez awatara zostaje z inicjałem.
- [x] 3. Baza v1 przechodzi na v2 w jednej transakcji, z migawką przed zmianą; przerwanie zostawia v1 w całości; kopie z v1 dalej się odtwarzają.
- [x] 4. Po przejściu wczytanie kopii ze starej aplikacji działa jak przedtem; z zapisanym awatarem odmawia i mówi dlaczego.
- [x] 5. Awatar wraca po odtworzeniu z kopii.
- [x] 6. Prawdziwa kopia: po przejściu te same liczby i odcisk piętnastu tabel sprzed zmiany; plik źródłowy bez zmian.
- [x] 7. Usunięcie osoby bez powiązań zabiera jej awatar, a „Cofnij” go oddaje. W trybie pokazywania awatary widać, kreatora nie ma.
- [x] 8. Trzy drobiazgi z *Parked*: krótsza podpowiedź na „Osobach”, pola z dwuwierszową podpowiedzią wracają do jednego wiersza po wpisaniu,
      ✕ w tym samym miejscu w obu rodzajach arkuszy.

## Out of Scope
Awatar autora i mapa (ISSUE-025) · ludek (ISSUE-024) · awatary w widgecie urodzin · losowanie awatara · nowe fryzury i dodatki ponad ISSUE-032.

## Technical Notes
- Decyzja o bazie: [[ADR-007-avatar-as-named-choices]]. Ekran: [[awatar]].
- Rysunek postaci: `lib/avatar/figure.dart`, kopia pliku z `_prototypy/awatary-baza/`; od tego zadania prawdą jest plik w aplikacji.
- Wszystkie miejsca z osobą rysuje jeden widget `InitialDisc`, więc awatar podstawia się w nim; mapę osoba → wygląd trzyma jedno miejsce nad
  wszystkimi ekranami.

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**; na zmianę schematu jest zgoda autora
> z góry, pod warunkami.

1. **Baza:** tabela `avatars`, wersja 2, krok migracji, zapis schematu v2, test przejścia z v1 z danymi.
2. **Import:** `import.json` z wersją schematu; porównanie pomija puste tabele dodane później; awatar liczy się jako wpis zrobiony w aplikacji.
3. **Zapis:** zapis, usunięcie i „Cofnij” awatara; usunięcie osoby z awatarem.
4. **Pokazywanie:** mapa awatarów nad ekranami, `InitialDisc` rysuje postać, nowa rola koloru.
5. **Kreator** i wejście z ekranu osoby.
6. **Drobiazgi** z warunku 8.
7. **Sprawdzenie prawdziwej kopii:** narzędzie `tool/avatar_check.dart` wypisuje same liczby.

### What happens when it is interrupted
| Chwila | Skutek |
|---|---|
| w trakcie migawki | zostaje plik `.partial`, baza v1 nietknięta; następny start robi migawkę od nowa |
| w trakcie migracji | transakcja się cofa, baza v1 w całości, migawka już jest; następny start próbuje jeszcze raz |
| po migracji, przed pierwszym ekranem | baza v2; `import.json` nie wymaga żadnego kroku |
| w trakcie zapisu albo usuwania awatara | jedna transakcja: jest stary albo nowy |

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Awatar zatrzymuje wczytanie kopii do ISSUE-023, jak zdjęcie | awatary przechodzą przez import | ta sama zasada co przy zdjęciach; przenoszenie to nowe ryzyko tuż przed przejściem |
| Wejście: kółko ze znaczkiem i pozycja w ⋮ | osobny wiersz na ekranie osoby | kreator jest używany raz na osobę, wiersz zabierałby miejsce zawsze |
| Jeden przewijany ekran wyborów pod stałym podglądem | zakładki „Włosy / Twarz / Strój” | nic nie jest schowane i działa przy dużym tekście |
| Kafelki pokazują tę samą osobę z jedną zmianą | same nazwy albo osobne ikonki | wybiera się podobieństwo |
| Osoba bez awatara zostaje z inicjałem | domyślna postać u każdego | dwie takie same postacie nic nie mówią, a inicjał mówi |
| Bez awatarów w widgecie urodzin | twarze w wierszach widgetu | obrazy w widgecie mają limit pamięci i osobny kod w Kotlinie; do dołożenia, gdy autor zechce |
| Bez przycisku „Losuj” | losowa postać na start | losowa osoba nie jest podobna do znajomego |
| `import.json` nie jest przeliczany; porównanie pomija puste tabele dodane po jego zapisie ([[ADR-007-avatar-as-named-choices]]) | przeliczenie w migracji, jak w planie przebiegu | ten sam cel (wczytanie kopii działa dalej), a migracja nie dotyka drugiego pliku, więc przerwanie nie ma czego zepsuć |
| W trybie pokazywania awatary widać i okno „Pokazać innym?” to mówi | ukryć jak ksywki | to rysunek, który ma cieszyć; autor wie o nim przed pokazaniem |
| Uchwyt arkusza notatki 48 dp zamiast 28 | przysunąć pozostałe arkusze | ✕ stoi wszędzie w tym samym miejscu, a strefa przeciągania rośnie |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu, bez nowych bibliotek i uprawnień. Odstępstwa i dodatki:
- `import.json` bez przeliczania (tabela wyżej).
- Na niskim ekranie (poniżej 520 dp wysokości, bez układu dwóch kolumn) podgląd przewija się razem z wyborami, bo inaczej zabrałby cały ekran.
- `tool/backup_check.dart` mówi „niezgodne”, gdy SQLite nie umie otworzyć uszkodzonego pliku; wcześniej kończył się błędem.
- `tool/fake_avatars.dart` daje wymyślone awatary wymyślonemu dziennikowi (do sesji oceny i zrzutów).
- Pierwsza migracja: `lib/data/database.steps.dart` jest generowany; przepis na następną w README kodu → *Baza danych*.

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 zrobić, zmienić, usunąć, „Cofnij” | `test/app/avatar_screen_test.dart` · emulator: zapis, „Odrzucić zmiany?”, usunięcie i „Cofnij” |
| 2 wszędzie zamiast inicjału | testy ekranów · emulator: start, „Osoby”, osoba, grupa, spotkanie, „Nowe spotkanie”, para, szukanie, statystyki, wspólna historia |
| 3 migracja, migawka, przerwanie, kopie z v1 | `test/drift/friendsheet/migration_test.dart` · `test/data/pre_update_snapshot_test.dart` · `test/backup/restore_service_test.dart` · aktualizacja w miejscu na emulatorze: 15 → 16 tabel, 2652 wiersze identyczne, migawka równa starej bazie (niezależne porównanie w Pythonie) |
| 4 wczytanie kopii po przejściu | `test/import/import_record_test.dart` · prawdziwe kopie: dwa ponowne wczytania przeszły, z awatarem odmowa bez zmiany danych |
| 5 awatar po odtworzeniu | kopia z emulatora (137 zdjęć, 32 awatary) odtworzona na drugim, nowym emulatorze w wersji wydania: **ten sam odcisk `2e353c876d706f2a`** |
| 6 prawdziwa kopia | tabela niżej |
| 7 usunięcie osoby, tryb pokazywania | `test/avatar/avatar_store_test.dart` · `test/app/show_mode_test.dart` · emulator |
| 8 trzy drobiazgi | `test/app/sheet_title_test.dart` · `test/app/avatar_screen_test.dart` · emulator przy 200 % |

**Prawdziwe kopie** (`tool/avatar_check.dart`, same liczby, folder roboczy usunięty):

| | 2026-12-14 | 2026-12-19 |
|---|---|---|
| wiersze w 15 tabelach przed i po | 8313 = 8313 | 8362 = 8362 |
| odcisk v1, po migracji bez nowej tabeli | `a27902c2d1f15ef1`, ten sam | `1777218283f21b48`, ten sam |
| przerwana migracja | v1 w całości | v1 w całości |
| odcisk v2, równy świeżo utworzonej bazie | `58529f223b29938b` | `0b23d6a2758c2320` |
| awatary dla wszystkich, kopia zaszyfrowana i otwarta | 157, `5597bba3a7c6da5e` zgodny | 159, `bbd6fb20f82a13a2` zgodny |
| po usunięciu awatarów | odcisk v2 sprzed nich, wczytanie przechodzi | tak samo |
| plik źródłowy | bez zmian | bez zmian |

- **Czy testy by zauważyły:** dziewięć celowych usterek (uchwyt 28 dp, podpowiedź zostająca w dwóch wierszach, ułamkowy piksel, kółko złączone
  z nazwiskiem dla czytnika, kreator w trybie pokazywania, fryzura pod czapką, znikający wiersz „Bez zmian.”, kolor zarostu nad kafelkiem,
  próg ✓) — każda zatrzymała test.
- `flutter test`: 1246 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian. W pierwszym przebiegu jeden test kopii przekroczył limit 30 s
  na obciążonym komputerze; sam i w powtórzonej całej części przeszedł.
- **Wydanie:** bez `INTERNET`, te same cztery uprawnienia; `arm64-v8a` 22,9 MB. Log z odtwarzania: 0 trafień na 497 wymyślonych słów.
- **Przegląd `ui`** (osobny agent, bez historii): [[awatar]] → *Review*. Sześć usterek, wszystkie poprawione i obejrzane na emulatorze.
- **Znalezione poza zadaniem:** po obrocie telefonu aplikacja czasem zostaje w starym układzie do następnego obrotu (4 z 24 obrotów na emulatorze
  z Androidem 16). Pusta aplikacja Fluttera robi to samo (3 z 48), więc to nie nasz kod. Do sprawdzenia na telefonie: ISSUE-022.
- **Nie sprawdzone:** prawdziwy telefon · czytnik ekranu na głos (sprawdzone drzewo dostępności). Oba: ISSUE-022.
- Stop #1 i stop #2: **odłożone do sesji oceny** ([[ISSUE-036-review-session]]).
