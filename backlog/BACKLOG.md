---
title: "Friendsheet — Backlog"
type: backlog
status: active
created: 2026-12-14
updated: 2026-12-18
---

# Backlog

> Kolejność = kolejność budowy. Etapy 0 i 1 mają własne pliki w `issues/`; dalsze zadania dostają plik, gdy bierze je `planning`
> (szczegóły pisane dziś i tak by się zmieniły). **Status mieszka w tabeli; opis zadania w jego pliku.**

## Stage 0 — Foundations

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| [[ISSUE-001-agents-repo]] | Repo agentów, blokada danych osobowych, publikacja na GitHubie | `/pm` startuje; blokada odrzuca próbny plik z danymi; przegląd zrobiony przed pierwszym pushem | **done 2026-12-14** |
| [[ISSUE-002-code-repo]] | Publiczne repo kodu, identyfikator i nazwa aplikacji | pusta aplikacja na emulatorze, README do pokazania | **done 2026-12-15** |

## Stage 1 — Data (riskiest first)

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| [[ISSUE-003-data-model]] | Model danych i schemat v1 | każde pole ze starej bazy ma miejsce albo zapisany powód pominięcia | **done 2026-12-15** |
| [[ISSUE-004-import]] | Import z kopii Firebase | liczby kontrolne zgodne, porównanie pole po polu bez różnic | **done 2026-12-15** |
| [[ISSUE-005-data-state-screen]] | Ekran „Stan danych" | autor sam widzi liczby i porównuje je z kopią | **done 2026-12-15** |
| [[ISSUE-006-backup]] | Kopia zapasowa ze stanami z 30 dni | kopia robi się w tle i otwiera się na komputerze bez aplikacji | **done 2026-12-15** |
| [[ISSUE-007-restore]] | Odtworzenie i migawka przed zmianą bazy | drugie urządzenie pokazuje ten sam odcisk danych | **done 2026-12-15** |

## Stage 2 — Daily logging

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| [[ISSUE-030-review-fixes]] | Drobiazgi z przeglądów ekranów ISSUE-005–007 (wydzielone z ISSUE-008) | polskie etykiety dostępności, bez „Wszystkich tabel”, „dziś” pod datą, twarde spacje, „najnowszy” szarszy, łącznik w nazwie pliku | **done 2026-12-15** |
| [[ISSUE-031-avatar-prototype]] | Prototyp awatarów znajomych: baza w stylu osadnika z Settlers II (warstwy: ciało, włosy, koszulka; podmiana kolorów), czterech wymyślonych znajomych w jednej statystyce — decyzja autora D-012 | autor widzi wymyślonych znajomych jako awatary w statystyce i mówi „tak” albo „nie” pomysłowi; zapisane: kto rysuje bazę (autor, grafik, gotowa baza z licencją), czy głowa z pianki zostaje, zmiana zakresu w briefie; prototyp poza repo, bez danych | **done 2026-12-16** |
| [[ISSUE-008-style]] | Styl: kierunki z ludkiem, jasny i ciemny, makieta dodawania | autor wybrał kierunek; zmierzone dotknięcia w starej aplikacji i na makiecie (H2) — zrobione · z [[ISSUE-031-avatar-prototype]]: awatary i ludek to pixel art w stylu osadników (D-013, [[awatary]]) — wejście do wyboru stylu aplikacji | **done 2026-12-16** |
| [[ISSUE-009-quick-add]] | Szybkie dodawanie spotkania: ostatnio widziani, para i grupa jednym dotknięciem | typowe spotkanie (3 osoby) szybciej niż w starej · z [[ISSUE-004-import]]: rozstrzygnąć, co ponowny import robi z wpisami z nowej aplikacji — dziś odmawia przy rekordzie bez `legacy_id`, ale nie widzi notatek ani łączy dopisanych do rekordów z importu · z [[ISSUE-006-backup]] (D16): czy nieudana albo stara kopia ma być widoczna też na ekranie startowym · z [[ISSUE-008-style]] (D-014): układ „Nowe spotkanie” z [[kierunki]] → *Version 9* jako propozycja (osoba jako popiersie na kółku, do etapu 4 inicjał na tym samym miejscu; ✓ po prawej stronie chipa); **autor wpisuje osoby i aktywności z palca** — pole wpisywania główną drogą, zostaje aktywne po wyborze; H2 na tej drodze 11 · 7 wobec 15 · 7 ([[kierunki]] → *H2*) · kafelek wyboru z wargą i rola „wybrane” z [[style]]; fokus z klawiatury na kafelkach i polach (dziś ramkę ma tylko przycisk z wargą) · komunikat pod polem chowa się za klawiaturą (przegląd `ui`) · czas typowego spotkania w starej aplikacji autor może zmierzyć stoperem (opcjonalnie) | **done 2026-12-16** |
| [[ISSUE-010-meeting-list]] | Lista spotkań: szukanie, poprawianie, usuwanie z „Cofnij" | spotkanie sprzed lat znalezione po nazwie i osobie | **done 2026-12-16** |
| [[ISSUE-034-readme-screenshots]] | Zrzuty w README z wymyślonymi osobami: wyjątek dla obrazów w jednym folderze `friendsheet-code` w strażniku danych, `.gitignore` i testach strażnika (repo agentów), 2–3 zrzuty z emulatora | README pokazuje dodawanie i listę spotkań na wymyślonych osobach; strażnik przepuszcza tylko ten folder, test strażnika to sprawdza · decyzja autora D5 = (b) na stopie #1 [[ISSUE-009-quick-add]] (2026-12-16): osobne zadanie po ISSUE-010, bo zmiana strażnika idzie z własnym commitem i przeglądem; wcześniej *Parked* (D3 z [[ISSUE-002-code-repo]]) | **done 2026-12-17** |
| [[ISSUE-011-notes]] | Notatki dopisywane od razu i później | spotkania bez notatki z ostatnich dni są pod ręką | **done 2026-12-17** |
| [[ISSUE-012-persons]] | Osoby: lista, szczegóły, ksywki, urodziny | wszystko, co dziś da się zapisać o osobie · z [[ISSUE-009-quick-add]] (przegląd `ui`): osoby o tym samym imieniu i nazwisku bez ksywki mają na kafelkach „Nowego spotkania” jednakową etykietę — ekran osób prosi o ksywkę (reguła starej aplikacji); ile takich par jest w prawdziwym dzienniku, pokaże tylko skrypt z samymi liczbami, za zgodą autora | **done 2026-12-17** |
| [[ISSUE-013-pairs-groups]] | Pary i grupy, także rozłączenie pary | reguły ze starej aplikacji zachowane i przetestowane | **done 2026-12-17** |
| [[ISSUE-014-activities]] | Aktywności: drzewo, ikony, scalanie | dwa poziomy i scalanie bez utraty przypisań | **done 2026-12-18** |
| [[ISSUE-015-topics]] | Tematy do rozmowy i pytanie po spotkaniu | po zapisie aplikacja pyta, co omówiono · z [[ISSUE-013-pairs-groups]] (D1 = a): scalanie tematów przy łączeniu pary i podział przy rozłączeniu — reguły starej w [[ISSUE-013-pairs-groups]] → *Technical Notes*; dziś para łączy się i rozłącza bez ruszania tematów | **done 2026-12-18** |
| ISSUE-016 | Proste podsumowanie roku | z kim i co najczęściej, rok do roku | draft |

## Stage 3 — Photos, shared story, birthdays

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| ISSUE-017 | Zdjęcia przy spotkaniu i osobie | dodane z galerii, są w kopii i wracają po odtworzeniu · z [[ISSUE-010-meeting-list]] (D4 = a): migracja schematu zmienia odcisk danych, więc musi przeliczyć zapis importu (`import.json`), gdy przed migracją się zgadzał — inaczej następne wczytanie kopii odmówi | draft |
| ISSUE-018 | Zdjęcia z folderu na komputerze razem ze spisem | pewne wchodzą same, wątpliwe zatwierdza autor; zmierzony rozmiar kopii (H3) | draft |
| ISSUE-019 | Wspólna historia: osoby, para, grupa, „co najmniej N z M" | liczby jak w prototypie na komputerze · z [[ISSUE-015-topics]] ([[ADR-004-pair-topic-as-copies]]): temat pary to dwie kopie, po jednej u każdej osoby — wspólna historia pary zwija je po tekście (obcięty, bez wielkości liter) | draft |
| ISSUE-020 | Tryb pokazywania, bez notatek, także na telewizorze | żadna notatka nie pojawia się w tym trybie (test) · z [[ISSUE-011-notes]] (przegląd `ui`): bez sekcji notatek, „Dopisz notatkę” i arkusza na szczegółach; bez „Dopisz” i liczby notatek w wierszach listy, także w etykiecie czytnika (jedna flaga w `_MeetingRow`) · z [[ISSUE-015-topics]]: tematy do rozmowy w trybie pokazywania — propozycja `ui`: ukryte jak notatki ([[osoba]] → *States*, #R17–#R19) | draft |
| ISSUE-021 | Widget urodzin na pulpicie | dziś, do 7 dni naprzód, do 2 dni wstecz; zmienia się o północy bez otwierania aplikacji | draft |
| ISSUE-022 | Instalacja ze sklepu i próba aktualizacji | aktualizacja na telefonie zachowuje dane · z ISSUE-002: nazwa pod ikoną nie ucina się na telefonie autora; `aapt` na wydaniu bez INTERNET · z [[ISSUE-003-data-model]]: baza otwiera się na telefonie (dołączony SQLite `arm64-v8a`; emulator to `x86_64`) · z [[ISSUE-004-import]]: import przerwany zabiciem aplikacji na telefonie zostawia poprzednie dane (na komputerze sprawdzone na plikach z chwili przerwania) · z [[ISSUE-005-data-state-screen]]: wczytanie prawdziwej kopii przyciskiem na telefonie — czas na ekranie (emulator 3,5 s) i odczucie autora („Stan danych”, stop #2: „pomiń”) · z [[ISSUE-006-backup]]: kopia do prawdziwego Dysku Google (na emulatorze były Pobrane) · kopia w tle na telefonie przy oszczędzaniu baterii · czas zabezpieczenia klucza na telefonie (emulator 30,9 s; tekst „do minuty” można wtedy zawęzić) · plik klucza otwarty oficjalnym `age` z hasłem wpisanym w terminalu · `aapt` na wydaniu: bez `INTERNET`, cztery uprawnienia WorkManagera · z [[ISSUE-007-restore]]: odtworzenie z prawdziwego Dysku na telefonie (pusty folder → wyszukiwarka okna) · czas otwierania kopii na telefonie i tekst „to potrwa do minuty” (na zimnych emulatorach przy małej pamięci hosta: 82,5 s wydanie, ponad 2 min debug) · stop #2 odtworzenia „pomiń” — odczucie autora przy odtworzeniu na telefonie · z [[ISSUE-030-review-fixes]]: wygląd poprawek na telefonie (stop #2 „pomiń”) · TalkBack czyta „Wstecz” na głos (sprawdzone drzewo dostępności, nie mowa) · z [[ISSUE-008-style]]: styl D na telefonie autora — kroje Nunito, kolory, przycisk z wargą, systemowy ekran startu w obu trybach · reguła 60 % (wartość pod etykietą) na telefonie o szerokości 360 dp · TalkBack czyta napisy przycisków zwykłym zapisem, nie wersalikami (sprawdzone drzewo, nie mowa) · rozmiar wydania z krojami (+665 KB) · z [[ISSUE-009-quick-add]]: „Nowe spotkanie” na telefonie autora — wygląd, klawiatura ekranowa i fizyczna (ramka fokusu), TalkBack na głos (sprawdzone drzewo, nie mowa), panel „Zapisane!” przy oszczędzaniu baterii, rozmiar wydania (57,5 MB; przy ISSUE-008 55,5 MB) · z [[ISSUE-010-meeting-list]]: płynność listy spotkań na telefonie — raster (na emulatorze skoki ponad 16 ms także w liście odniesienia; wątek UI 4,3–4,8 ms) · TalkBack na głos: pasek „Cofnij” (nie znika sam), ogłaszana liczba wyników, wiersz listy jako jeden przycisk (sprawdzone drzewo i test, nie mowa) · klawiatura fizyczna na wierszach listy · dymek roku na suwaku · rozmiar wydania (58,4 MB) · z [[ISSUE-034-readme-screenshots]]: zrzuty do sklepu mają inne wymagania rozmiaru — strażnik przepuszcza dziś tylko PNG 540 × 1200 w `friendsheet-code/docs/screenshots/`, więc wyjątek dla nich to decyzja autora w tym zadaniu (strażnik, `.gitignore`, testy) · z [[ISSUE-011-notes]]: arkusz notatki z klawiaturą na telefonie autora · „Dopisz” w wierszu listy na telefonie 360 dp przy tekście 100 % (emulator ma 411 dp) · TalkBack na głos: panel notatki („Notatka 1 z 2: … poprawić”), „Dopisz notatkę do „…””, arkusz i pasek „Usunięto notatkę.” (sprawdzone drzewo i testy, nie mowa) · z [[ISSUE-012-persons]]: lista osób i ekran osoby na telefonie 360 dp — TalkBack na głos (wiersz osoby jako jeden przycisk, „Urodziny: 14 marca, za N dni”, panel bliźniaka, arkusze ksywki, urodzin i poprawki; sprawdzone drzewo i testy, nie mowa) · klawiatura fizyczna: fokus na wierszach osób, kafelkach siatki urodzin i przyciskach w panelach · płynność listy osób przy pełnym dzienniku (157 osób; na emulatorze nie mierzona w buildzie profile) · rozmiar wydania (59,0 MB) · z [[ISSUE-013-pairs-groups]]: lista grup, grupa i arkusze pary i grup na telefonie 360 dp — TalkBack na głos („…, odejdzie po zapisie”, „…, jest już w parze: …”, „Grupy, 10 grup”; sprawdzone drzewo i testy, nie mowa) · klawiatura fizyczna: fokus na kafelkach składu i grup · czas pasków „Cofnij” bez usługi dostępności · lista grup przy 200 % („Nowa grupa” w pasku) · rozmiar wydania (59,4 MB) · z [[ISSUE-014-activities]]: drzewo aktywności, arkusze z siatką ikon, scalanie i „Nowe spotkanie” z ikonami na telefonie 360 dp, także przy tekście 200 % (zrzuty z 411 dp) · TalkBack na głos („Kawa, w: Jedzenie i picie, 3 spotkania”, „…, nie do wyboru przy spotkaniu”, „Ikona: kawa”; sprawdzone drzewo i testy, nie mowa) · klawiatura fizyczna: ramka fokusu na ikonach siatki (sprawdzona testem) · długa nazwa w tytule ekranu scalania · rozmiar wydania (59,8 MB) · z [[ISSUE-015-topics]]: sekcja tematów, arkusze „Nowy temat” / „Popraw temat” (klawiatura ekranowa, kafelki „kiedy”), „Omówiony temat”, „Rozłączyć parę?” z tematami i pytanie po spotkaniu na telefonie 360 dp — TalkBack na głos („…, w lipcu 2027, wspólny z parą”, „Zapisane. … Omówiliście któryś temat? N otwartych tematów.”, „Komu zostaje: …”; sprawdzone drzewo i testy, nie mowa) · klawiatura fizyczna: fokus na wierszach tematów, kafelkach pytania, „kiedy” i podziału · czas pasków „Cofnij” bez usługi dostępności · zrzuty ciemne „Omówiony temat”, okna „Połączyć tematy?” i paska na starcie · temat na 300 znaków na żywo · rozmiar wydania (60,2 MB) | draft |
| **ISSUE-023** | **PRZEJŚCIE:** świeża kopia z Firebase i ostatni import | nowe liczby zgodne, kopia odtworzona na drugim urządzeniu, zgoda autora · z [[ISSUE-005-data-state-screen]]: po przejściu przycisk „Wczytaj kopię” znika (D9) · z [[ISSUE-007-restore]]: razem z nim komunikat O8 odtworzenia („To wygląda na kopię pierwszej wersji…”) · z [[ISSUE-009-quick-add]]: z ekranu startowego znika przypomnienie „Do przejścia wpisuj spotkania w starej aplikacji…” ([[ekran-startowy]] S5); odmowa importu przy wpisach z nowej aplikacji (D4) zostaje albo idzie razem z „Wczytaj kopię” | draft |

## Stage 4 — Friend avatars and the marshmallow figure

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| ISSUE-032 | Baza awatara: 8 kierunków (5 rysowanych + 3 lustrzane), wzrost, sylwetka, więcej fryzur i dodatki (okulary, broda, czapka) — prototyp poza repo, wymyślone osoby | autor widzi bazę w 8 kierunkach z wyborem wzrostu, sylwetki, fryzur i dodatków i mówi „tak”; specyfikacja i koszt warstwy w [[awatary]] · z [[ISSUE-031-avatar-prototype]]: głowa krótsza o rząd (0,37 → ok. 0,32 wysokości) · punkt startu: zatwierdzona postać z rundy 3 w `_prototypy/awatary-runda3/` obok repozytoriów, poza gitem ([[awatary]] → *Round 3*; dopisane przy retro 1) | draft |
| ISSUE-033 | Awatar w aplikacji: awatar przy osobie (zmiana schematu — bramka „Dotyka danych”), kreator, awatary w statystyce | autor robi awatar znajomego w aplikacji; awatar wraca po odtworzeniu z kopii · postać zapisana jako siatka znaków (tekst), więc bez wyjątku dla obrazów w strażniku danych · z [[ISSUE-031-avatar-prototype]]: wygląd i rozpoznawalność na telefonie (prototypy tylko w przeglądarce), płynność chodu na żywo | draft |
| ISSUE-024 | Arkusz póz ludka na siatce pikseli | autor zatwierdził postać **przed** kodem animacji · D-013: ludek = głowa-pianka na bazie awatara z ISSUE-032, ten sam styl ([[awatary]]); szkice wersji 1–8 w [[kierunki]] | draft |
| ISSUE-025 | Scena na ekranie głównym z ostatnio widzianymi | płynna na telefonie autora, zatrzymana przy wyłączonych animacjach · D-013: ostatnio widziani jako awatary | draft |
| ISSUE-026 | Puste ekrany, start, ikona aplikacji | żadnego obrazu z Midjourney w aplikacji | draft |

## Stage 5 — MCP

| # | Zadanie | Gotowe, gdy | Status |
|---|---|---|---|
| ISSUE-027 | Najnowsza kopia na komputerze bez ręcznej pracy | komputer czyta wczorajszą kopię · z [[ISSUE-006-backup]]: bez wpisywania hasła za każdym razem — drugi odbiorca przy konfiguracji albo klucz odszyfrowany raz i trzymany na komputerze; format v1 pozwala na oba | draft |
| ISSUE-028 | Serwer MCP tylko do odczytu | Claude Code odpowiada na pytania o osoby, spotkania, notatki i zdjęcia · z [[ISSUE-015-topics]] ([[ADR-004-pair-topic-as-copies]]): temat pary to dwie kopie — odpowiedzi o tematach pary zwijają je po tekście | draft |
| ISSUE-029 | Opisywanie zdjęć na komputerze i paczka do telefonu | autor zatwierdza paczkę w telefonie, nic nie wchodzi po cichu | draft |

## Parked — each wakes up on an event

| Pomysł | Budzi się, gdy |
|---|---|
| „Tego dnia" sprzed lat | po przejściu autor wraca do historii rzadziej niż raz w miesiącu (H4) |
| Własny rytm znajomości | autor zauważy, że kogoś zaniedbał, a aplikacja milczała |
| Spotkanie ze zdjęć (data i miejsce ze zdjęcia) | ISSUE-017 gotowe i autor dodaje spotkania z galerii w ręku |
| Pełne wykresy ze starej aplikacji | autorowi zabraknie ich przy ISSUE-016 |
| Wspólna historia jako plik do wysłania | pierwsze „wyślij mi to" po pokazaniu |
| Kopia zdjęć plik po pliku | kopia przekroczy 500 MB |
| „Go" automatem (autor, 2026-12-15): agent sam zakłada repo, robi `git init`, `remote add` i pierwszy push, gdy przegląd plików nie ma wątpliwości, a blokada danych przechodzi. Zmiana w `git-autonomy-boundary.md`, `command-guard.ps1` i jego testach | następne nowe repo (np. serwer MCP, etap 5) |
| Wektory C2SP modułu `age` w `flutter test` (z [[ISSUE-006-backup]]): pliki binarne, więc wymagają wyjątku w strażniku danych, `.gitignore` i testach strażnika — decyzja autora (`personal-data.md`). Dziś sprawdzane skryptem poza repo | następna zmiana modułu `age` albo wersji `cryptography` / `pointycastle` |
| Wyłączenie Firebase i kluczy administratora | trzy miesiące po przejściu, odtworzenie sprawdzone **i** wiadomo, czy są tam inne konta |
| Twarde spacje w komunikatach z `lib/backup/` i `lib/import/` pokazywanych na ekranach — a w odmowie importu liczba w zdaniu („w aplikacji jest 7 wpisów, których nie ma w żadnej kopii…”) zamiast dopisku „— 7 razy” (przegląd `ui` [[ISSUE-009-quick-add]], 2026-12-16) (powody nieudanej kopii, odmowy odtworzenia, etykiety tabeli wyniku: „Trwa kopia w tle…”, „spotkania z notatką”) — z [[ISSUE-030-review-fixes]] | następna zmiana tych komunikatów albo przegląd ekranu, który je pokazuje · **⏰ obudzone 2026-12-16** przez [[ISSUE-008-style]] (przegląd i nowy wygląd tych ekranów), poza jego planem — do decyzji autora · **2026-12-16, [[ISSUE-010-meeting-list]] (D5 = a): komunikaty odmowy importu zrobione** (liczba w zdaniu, twarde spacje); czekają komunikaty `lib/backup/` i reszta `lib/import/` |
| Etykieta nieaktywnej strzałki wstecz w trakcie kroków (czytnik mówi tylko „przycisk, wyłączony”) na „Stanie danych”, „Konfiguracji kopii” i „Odtwórz z kopii” — jedna linia na ekran; z przeglądu `ui` [[ISSUE-030-review-fixes]] | ISSUE-008 (wygląd tych ekranów) albo pierwsza zmiana któregoś z nich · **⏰ obudzone 2026-12-16** przez [[ISSUE-008-style]] (przegląd i nowy wygląd tych ekranów), poza jego planem — do decyzji autora |

## Non-code — author

| Co | Kiedy | Status |
|---|---|---|
| Skopiować folder z kopią danych w drugie miejsce | przed etapem 1 | **zrobione 2026-12-14** |
| Uzupełnić brakujące daty urodzin w starej aplikacji | przed ISSUE-023 | ready |
| Zainstalować Dysk Google na komputerze | przed ISSUE-027 | draft |
| Kopia klucza przesyłania i haseł w zaszyfrowanym miejscu, poza komputerem (README kodu → *Podpis wydania*) | przed ISSUE-022 | ready |
| Hasło kopii zapasowej zapisać poza telefonem i poza Dyskiem — bez niego kopii nie da się otworzyć ([[ISSUE-006-backup]], [[konfiguracja-kopii]]) | przy pierwszej konfiguracji kopii na telefonie (ISSUE-022) | draft |
