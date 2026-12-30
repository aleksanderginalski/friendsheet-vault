---
title: "ISSUE-021 — Widget urodzin na pulpicie"
type: issue
stage: 3
priority: MUST
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-021 — Widget urodzin na pulpicie

## Scope
Pulpit telefonu mówi, kto ma urodziny dziś, w najbliższych 7 dniach i kto miał je do 2 dni temu ([[PROJECT_BRIEF]] §3a krok 4, §3b).
Zastępuje przypomnienia Buddy'ego, dlatego jest gotowy przed przejściem (ISSUE-023).

## Acceptance Criteria
- [x] 1. Widget pokazuje urodziny od 2 dni wstecz do 7 dni naprzód, z właściwym słowem („dziś”, „jutro”, „za 3 dni”, „wczoraj”, „2 dni temu”)
      i datą; także na przełomie roku i 29 lutego.
- [x] 2. Zmienia się po północy bez otwierania aplikacji, także po ponownym uruchomieniu telefonu oraz po zmianie godziny i strefy czasowej.
- [x] 3. Dotknięcie osoby otwiera jej ekran: gdy aplikacja jest zamknięta, otwarta i w trybie pokazywania.
- [x] 4. „Złożone” chowa wpis do następnego roku, „Cofnij” go przywraca.
- [x] 5. Gdy nikt nie ma urodzin w tych dniach, widget pokazuje najbliższe osoby i datę.
- [x] 6. Zmiana daty, imienia, dodanie i usunięcie osoby, import i odtworzenie kopii zmieniają widget od razu.
- [x] 7. Bez nowych uprawnień. Widgetu nie ma na ekranie blokady.
- [x] 8. Czytelny w jasnym i ciemnym, przy tekście 200 % i na najmniejszej szerokości.

## Out of Scope
Powiadomienia ([[PROJECT_BRIEF]] §3b: tylko, jeśli autor poprosi) · ludek w pustym widgecie (ISSUE-024) · awatary w wierszach (ISSUE-033) · lista
urodzin w aplikacji · rok urodzenia i wiek · „Złożone” w kopii zapasowej.

## Technical Notes
- **Widget nie otwiera bazy.** Druga kopia SQLite w tym samym procesie nie widzi blokad pierwszej ([howtocorrupt](https://www.sqlite.org/howtocorrupt.html),
  2.3), a budzenie Fluttera dla czterech wierszy jest drogie. Aplikacja zapisuje prywatny plik `birthday_widget.json`: każde urodziny z dnia,
  od 10 dni wstecz do 3 lat naprzód, z gotowym imieniem i datą. Reguły dat (29 lutego, przełom roku) zostają w jednym miejscu, w Darcie; Android
  liczy tylko różnicę dni.
- Plik leży obok bazy, więc ma tę samą ochronę: niedostępny dla innych aplikacji i wyłączony z kopii Androida. Do kopii Friendsheeta nie wchodzi,
  bo da się go odtworzyć z bazy.
- **Północ:** `AlarmManager.setWindow` typu `RTC`, okno 10 minut. Dokumentacja: *„This alarm does not wake the device up; if it goes off while the
  device is asleep, it will not be delivered until the next time the device wakes up”*; od Androida 12 okno poniżej 10 minut jest wydłużane;
  uprawnienia wymaga dopiero alarm dokładny ([AlarmManager](https://developer.android.com/reference/android/app/AlarmManager)). Kto nie śpi
  o północy, zobaczy zmianę najdalej o 0:10; kto śpi, zobaczy ją przy pierwszym włączeniu ekranu.
- Alarmy znikają przy ponownym uruchomieniu (ta sama strona). `TIME_SET` i `TIMEZONE_CHANGED` wolno odbierać z manifestu
  ([wyjątki](https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions)). Zapasowo Android sam
  odświeża widget raz na dobę (`updatePeriodMillis`).
- **Jedno dotknięcie, dwa cele w wierszu listy:** wiersze listy mają jeden wspólny szablon `PendingIntent`, więc osoba i „Złożone” idą przez
  niewidoczną aktywność `WidgetTouch`.
- Lista: `androidx.core:core-remoteviews` 1.1.0 (Google, bez sieci) — jedna droga dla wszystkich wersji Androida.
- Ekran blokady: kategoria `not_keyguard` w `xml-v36`
  ([Android Developers Blog](https://android-developers.googleblog.com/2025/03/widgets-on-lock-screen-faq.html)).

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**. Specyfikacja: [[widget-urodzin]].

### Steps
1. `lib/persons/birthday_calendar.dart`: urodziny z dni, z imieniem i datą — czyste funkcje.
2. `lib/widget/birthday_widget.dart`: czyta osoby, zapisuje plik (najpierw obok, potem podmiana), odświeża widget; słucha zmian osób i ksywek.
3. `BirthdayRules.kt` (co pokazać danego dnia), `BirthdayWidget.kt` (rysowanie, północ, „Złożone”), `WidgetTouch.kt`, układy i kolory w `res/`.
4. `MainActivity.kt`, `main.dart`, `friendsheet_app.dart`: otwarcie osoby po dotknięciu, na zimno i w trakcie.
5. Testy: Dart (kalendarz, plik, otwieranie osoby, kolory zgodne z paletą, manifest) i JUnit dla `BirthdayRules.kt`.

### When the task touches data
Nie dotyka: widget czyta osobny plik, a baza jest tylko czytana. Przerwanie w trakcie zapisu zostawia poprzedni plik; następny start zapisze nowy.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Najpierw dziś, potem minione, potem nadchodzące | minione na końcu, jak wymienia je brief | spóźnione życzenia da się złożyć teraz, a dwa wiersze mieszczą się bez przewijania |
| „Złożone” tylko przy dziś i minionych | także przy nadchodzących | schowany z wyprzedzeniem wpis nie przypomniałby w sam dzień |
| „Cofnij” w nagłówku | ostatni wiersz listy (tak było do przeglądu) · samo „Złożone”, bez powrotu | przypadkowe dotknięcie zgubiłoby czyjeś urodziny na rok, a ostatni wiersz trzeba przewinąć |
| Drugie „Złożone” w ciągu 1,5 s się nie liczy | każde dotknięcie działa | telefon pokazuje zmianę po ok. sekundzie; niecierpliwe drugie dotknięcie schowałoby następną osobę |
| „Złożone” zostaje tylko w telefonie | zapis w bazie i w kopii | byłaby to zmiana schematu dla czegoś, co po dwóch dniach traci znaczenie |
| Czcionka telefonu | Nunito jako obrazek | czytnik by jej nie przeczytał i nie rosłaby z tekstem |
| Imię i nazwisko | samo imię | w dzienniku kilka osób ma to samo imię |
| Nie na ekranie blokady | pozwolić | imiona znajomych widziałby każdy, kto podniesie telefon |
| Przy braku urodzin ikona tortu | czekać na ludka | ludek powstaje w ISSUE-024 i wejdzie w to miejsce |
| Zmiana do 10 minut po północy | co do minuty | wymagałoby uprawnienia do dokładnych alarmów |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu. Odstępstwa: `WidgetTouch` stoi w `BirthdayWidget.kt`, nie w osobnym pliku · dotknięcie osoby zamyka otwarte arkusze i okna, ale
zatrzymuje się na formularzu z niezapisaną treścią i otwiera osobę nad nim · aplikacja otwarta z „ostatnich” nie wraca do osoby dotkniętej wcześniej.
Nowe biblioteki: `androidx.core:core-remoteviews` 1.1.0 (Google, bez sieci) i `junit` (tylko testy).

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 dni, słowa i daty | `test/persons/birthday_calendar_test.dart` (przełom roku, 29 lutego) · `BirthdayRulesTest.kt` · emulator: 30 grudnia, 7 stycznia, 29 lutego 2028 |
| 2 północ, ponowne uruchomienie, godzina, strefa | emulator: przy zabitej aplikacji widget zmienił się sam o 0:05 · po ponownym uruchomieniu właściwy dzień i ustawiony następny alarm · Nowy Jork, Tokio, Warszawa |
| 3 dotknięcie osoby | `test/app/widget_touch_test.dart` (10), także w trybie pokazywania i nad niezapisanym formularzem · emulator: aplikacja zamknięta, otwarta, z „ostatnich” |
| 4 „Złożone” i „Cofnij” | JUnit · emulator, także dwa szybkie dotknięcia |
| 5 nikt nie ma urodzin | JUnit · emulator: „za 17 dni”, wszystkie schowane, po trzech latach |
| 6 zmiany widać od razu | `test/widget/birthday_widget_test.dart` (zmiana, dodanie, usunięcie) · `test/app/restore_screen_test.dart` (odtworzenie) |
| 7 uprawnienia i ekran blokady | `aapt` na wydaniu: te same cztery uprawnienia co wcześniej, bez `INTERNET` · system widzi kategorię „pulpit, nie blokada” |
| 8 wygląd | emulator: jasny, ciemny, 200 %, 3 pola szerokości · test: kolory widgetu równe palecie aplikacji |

- **Czy testy by zauważyły:** pięć celowych usterek (3 dni wstecz, kolejność, brak odświeżenia po odtworzeniu, arkusz pod osobą, ksywka zawsze) — każda
  zatrzymała test.
- `flutter test`: 1188 przeszło · JUnit: 7 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian. Log: 0 trafień na 77 wymyślonych nazw.
- **Szybkość:** nasza część „Złożone” trwa ok. 0,06 s; pulpit pokazuje zmianę po ok. sekundzie, bo sam wstrzymuje widgety po dotknięciu.
- **Nie sprawdzone:** Android starszy niż 12 (biblioteka idzie tam inną drogą, a takiego emulatora nie ma) · prawdziwy telefon i jego pulpit · prawdziwy ekran
  blokady z widgetami. Dwa ostatnie: ISSUE-022.
- **Przegląd `ui`** (osobny agent, bez historii): nic nie blokowało — [[widget-urodzin]] → *Review*.
- Stop #1 i stop #2: **odłożone do sesji oceny** ([[ISSUE-036-review-session]]).
