---
title: "ISSUE-020 — Tryb pokazywania, bez notatek, także na telewizorze"
type: issue
stage: 3
priority: MUST
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-020 — Tryb pokazywania, bez notatek, także na telewizorze

## Scope
Autor pokazuje dziennik innym ([[PROJECT_BRIEF]] §3a, krok 6): podaje telefon albo wyświetla go na telewizorze. Prywatne rzeczy znikają,
niczego nie da się zmienić, a telefon trzymany poziomo ma układ czytelny z kanapy.

## Acceptance Criteria
- [x] 1. Żadna notatka nie pojawia się w tym trybie — ani treść, ani liczba, ani zaproszenie do dopisania, także w opisach dla czytnika. Test
      przechodzi po wszystkich ekranach trybu.
- [x] 2. Tak samo tematy, ksywki (także w szukaniu), wagi i statystyki.
- [x] 3. W tym trybie nie da się nic zmienić: baza odrzuca zapis, a przycisków zmian nie ma. Plik bazy po wyjściu jest taki sam.
- [x] 4. Tryb włącza się ze wspólnej historii (ta sama historia, osoby, N i rok) i z menu startu; „Zakończ” jest na każdym ekranie poza podglądem
      zdjęcia i prowadzi na start.
- [x] 5. Zdjęcia widać i da się je otworzyć; bez „Dodaj zdjęcia” i bez usuwania.
- [x] 6. Poziomo (od 720 dp) wspólna historia stoi w dwóch kolumnach, zdjęcie zajmuje całą wysokość, a w trybie pokazywania tekst jest większy.
- [x] 7. Ekran nie gaśnie, dopóki tryb trwa.

## Out of Scope
Wysyłanie obrazu na telewizor (robi to telefon: „Przesyłanie ekranu” albo kabel) · ukrywanie pojedynczych zdjęć albo spotkań (zmiana bazy) ·
blokada telefonu przed wyjściem z aplikacji (ma ją Android: „Przypnij aplikację”) · układ szeroki pozostałych ekranów.

## Technical Notes
- **Prywatne tabele przesłonięte, nie filtrowane.** Drugie połączenie z tym samym plikiem dostaje puste tabele tymczasowe o tych samych nazwach
  (`notes`, `nicknames`, `topics`, `topic_persons`); SQLite szuka nazwy bez schematu najpierw w `temp`, więc każde zapytanie aplikacji trafia
  w pustą. Potem `PRAGMA query_only = ON`: zapis odrzuca sama baza. Próba na wymyślonym dzienniku 2026-12-30: 266 notatek → 0, 13 tematów → 0,
  5 ksywek → 0, spotkania i osoby bez zmian, trzy zapisy odrzucone, plik bajt w bajt ten sam.
- Tabele tymczasowe w pamięci (`PRAGMA temp_store = MEMORY`), bo telefon może nie mieć katalogu na pliki tymczasowe SQLite.
- Test wylicza wszystkie tabele i każe każdą zaliczyć do prywatnych albo widocznych, więc nowa tabela (awatary, opisy zdjęć) zatrzyma go, dopóki
  ktoś nie zdecyduje.
- Wejście i wyjście budują ekrany od nowa, tą samą drogą co po odtworzeniu kopii (`_generation` w `friendsheet_app.dart`), więc żaden stary
  ekran z notatką nie zostaje pod spodem.

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**. Specyfikacja: [[pokazywanie]].

### Steps
1. `lib/data/show_database.dart`: połączenie tylko do odczytu z pustymi prywatnymi tabelami.
2. `lib/app/show_mode.dart`: znacznik trybu dla ekranów, okno T1, pasek T2, większy tekst, niegasnący ekran (`ScreenOn.kt`).
3. `friendsheet_app.dart`: włączanie i wyłączanie; ekrany bez przycisków zmian (start, lista spotkań, spotkanie, osoba, osoby, grupa, grupy, zdjęcia,
   historia).
4. Układ szeroki: `story_screen.dart`, `story_entry.dart`, `photo_viewer_screen.dart`.
5. Testy: połączenie, wejście i wyjście, przejście po wszystkich ekranach, układ szeroki.

### When the task touches data
Nie dotyka: drugie połączenie tylko czyta i nie potrafi zapisać. Przerwanie w dowolnej chwili nic nie zmienia.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Cała aplikacja w jednym trybie | sam ekran historii bez notatek | jedno dotknięcie osoby albo spotkania wychodziłoby z historii prosto w notatki |
| Prywatne tabele puste już w bazie | warunek „nie pokazuj” na każdym ekranie | warunek trzeba pamiętać przy każdym nowym ekranie; tu zapomnieć się nie da |
| Ukryte także ksywki, tematy, wagi i statystyki | tylko notatki | ksywki bywają żartem, a waga i ranking mówią znajomemu, jak ważny był |
| „Zakończ” prowadzi na start | powrót do tej samej historii | na telewizorze pokazałby ją z notatkami |
| „Zakończ” pyta | jedno dotknięcie bez pytania (tak było do przeglądu) | telefon trzyma znajomy; pomyłka odsłoniłaby notatki |
| Bez liczby spotkań w wierszach osób | zostawić, tylko „Statystyki” ukryte | wiersz pod wierszem to ten sam ranking |
| Pasek mówi tylko „Pokazujesz dziennik” | „Notatki ukryte” | znajomy zapytałby, co jest ukryte. Autor dowiaduje się tego w oknie przed włączeniem |
| Zdjęcia, pary, urodziny i spotkania zaplanowane widać | ukryć też je | po to jest pokazywanie; pytanie na sesję oceny |
| Telewizor = telefon poziomo, bez własnej funkcji przesyłania | wysyłanie obrazu z aplikacji | wymagałoby sieci, a aplikacja nie ma uprawnienia do internetu |
| Układ szeroki także poza trybem pokazywania | tylko w trybie | telefon poziomo ma ten sam kłopot z wysokością; dwa układy to dwa razy więcej do sprawdzania |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu. Prywatność trzyma się w jednym miejscu (`lib/data/show_database.dart`), a ekrany tylko chowają przyciski i puste sekcje.
Poza planem, po przeglądzie `ui`: pytanie przed zakończeniem, „Kto?” zamiast ołówka, listy osób bez liczb, ukryte paski systemowe poziomo,
powiększenie całego układu powyżej 960 dp. Dwie zmiany dotykają wszystkich ekranów: okna mają najwyżej 560 dp szerokości, a „·” i „za” nie
zostają na końcu linii w spotkaniu, osobie i historii.

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 żadnej notatki, także dla czytnika | `test/app/show_mode_test.dart`: przejście po 9 ekranach trybu każdą drogą, pionowo i poziomo; szuka każdej prywatnej treści i słów, które ją zapowiadają, w tekstach i w drzewie dla czytnika |
| 2 tematy, ksywki, wagi, statystyki | ten sam test · ksywka nie znajduje nikogo · listy osób bez liczb |
| 3 nic się nie zmienia | `test/data/show_database_test.dart`: zapis odrzucony, plik bajt w bajt ten sam; każda tabela bazy musi być zaliczona do prywatnych albo widocznych · test przejścia: plik po wyjściu bez zmian |
| 4 wejścia i „Zakończ” | test: ta sama historia, osoby, N i rok; „Zakończ” spod otwartego arkusza → start |
| 5 zdjęcia | test: bez ⋮ i bez paska w podglądzie |
| 6 układ szeroki | testy: dwie kolumny, zdjęcie na całą wysokość, 200 %, telewizor 1920 dp |
| 7 ekran nie gaśnie | test wywołania · emulator: `FLAG_KEEP_SCREEN_ON` tylko w trybie |

- **Czy test by zauważył:** cztery celowe usterki (odsłonięte tabele, waga, sekcja tematów, „Nowa grupa”) — każda zatrzymała test (przed poprawkami z przeglądu; potem test tylko
  zaostrzono: szuka też słowa „Zmień”).
- `flutter test`: 1162 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian · wydanie: bez `INTERNET` (`aapt`).
- **Emulator:** jasny, ciemny, 200 % przy 360 dp, poziomo, 960 dp i 1920 dp. Log: 0 trafień na 201 wymyślonych nazw i notatek.
- **Po obróceniu telefonu emulator czasem kilka sekund pokazuje stary obraz.** Tak samo robi zwykła aplikacja i ustawienia Androida (6 na 6), więc to
  emulator. Na prawdziwym telefonie do sprawdzenia w ISSUE-022.
- **Nie sprawdzone:** prawdziwy telewizor i prawdziwe przesyłanie ekranu — sesja oceny albo ISSUE-022.
- **Przegląd `ui`** (osobny agent, bez historii): nic nie blokowało, 12 uwag — [[pokazywanie]] → *Review*.
- Stop #1 i stop #2: **odłożone do sesji oceny** ([[ISSUE-036-review-session]]).
