---
title: "Friendsheet — Data model"
type: data-model
status: active
source: "[[ISSUE-003-data-model]] · PROJECT_BRIEF §Architecture · [[RECON]]"
ADR: ["[[ADR-001-record-identity]]", "[[ADR-002-meeting-day-and-instants]]", "[[ADR-003-pair-as-one-record]]", "[[ADR-004-pair-topic-as-copies]]", "[[ADR-005-photo-access-copy-and-consistency]]", "[[ADR-007-avatar-as-named-choices]]"]
created: 2026-12-15
updated: 2026-12-30
---

# Friendsheet — Data model

> **Żywy dom modelu danych.** Zmiana modelu trafia tutaj, a zmiana schematu w kodzie idzie razem z migracją (*Schema changes* niżej).
> **Przyjęty przez autora 2026-12-15** na stopie #1 [[ISSUE-003-data-model]]. Wzór: model Grobinga (jego `04_ARCHITECTURE/data-model.md`), czyli
> zdjęcie jako rekord z łączami, reguły w ścieżkach zapisu, schemat każdej wersji zapisany w repo.
> ⚠️ Bez imion, nazw i treści: tu są tylko pola i liczby.

## Stack

- SQLite przez `drift` **2.34.0** na `sqlite3` (^3.5.2), który dołącza własny SQLite. `drift` i `drift_dev` są przypięte **parą**, bo przypięty
  Flutter 3.41.1 trzyma `analyzer` na 10.x. To pomiar Grobinga na tym samym SDK (jego ADR-005), wzięty bez zmian.
- **Chwile jako tekst ISO-8601 w UTC z mikrosekundami, dzień spotkania jako data kalendarzowa** ([[ADR-002-meeting-day-and-instants]]).
- Klucze obce włączone przy każdym otwarciu. Usunięcie osoby, która ma spotkania, kończy się błędem, a nie cichym osieroceniem danych.
- Wartości z ustalonego zbioru (waga) są w kodzie, nie w `CHECK`: nowa wartość nie wymaga przebudowy tabeli (zasada Grobinga).

```mermaid
erDiagram
    MEETING ||--o{ NOTE : "has, in order"
    MEETING ||--o{ MEETING_PERSON : "who was there"
    PERSON ||--o{ MEETING_PERSON : "was at"
    MEETING ||--o{ MEETING_ACTIVITY : "what"
    ACTIVITY ||--o{ MEETING_ACTIVITY : "done at"
    ACTIVITY |o--o{ ACTIVITY : "parent of (two levels)"
    PERSON ||--o{ NICKNAME : "has, in order"
    PERSON |o--o| PAIR : "is in at most one"
    FRIEND_GROUP ||--o{ GROUP_MEMBER : has
    PERSON ||--o{ GROUP_MEMBER : "is in"
    TOPIC ||--|{ TOPIC_PERSON : "is for"
    PERSON ||--o{ TOPIC_PERSON : "has"
    MEDIA ||--o{ MEETING_MEDIA : "shown at"
    MEDIA ||--o{ PERSON_MEDIA : "shows"
    MEETING ||--o{ MEETING_MEDIA : has
    PERSON ||--o{ PERSON_MEDIA : has
    PERSON ||--o| AVATAR : "looks like"
```

## Entities

| Encja | Niesie | Dlaczego taki kształt |
|---|---|---|
| **Meeting** | nazwa · **dzień** (data kalendarzowa, bez godziny) · waga · utworzone · poprawione | dzień to nie chwila: zapisany jako chwila przesuwa się o dobę ze strefą czasu ([[ADR-002-meeting-day-and-instants]]) |
| **Note** | spotkanie · kolejność · tekst | osobny rekord, nie jeden długi tekst: notatki dopisuje się później (ISSUE-011) i po kolei |
| **Person** | imię · nazwisko (puste dozwolone) · urodziny jako miesiąc i dzień, **bez roku** · utworzona | stara aplikacja nie zna roku urodzenia |
| **Nickname** | osoba · kolejność · tekst | kilka ksywek na osobę, kolejność ze starej zostaje |
| **Pair** | dwie osoby · od kiedy razem | **jeden rekord na parę** — w starej ten sam fakt był zapisany dwa razy ([[ADR-003-pair-as-one-record]]) |
| **Activity** | nazwa · ikona (klucz ze starej aplikacji) · rodzic · czy do wyboru przy spotkaniu · utworzona | drzewo o dwóch poziomach; spotkanie może wskazać oba poziomy |
| **FriendGroup** | nazwa · ikona · członkowie po kolei · utworzona | `friend_groups`, bo `groups` jest słowem kluczowym SQLite |
| **Topic** | tekst · kiedy wrócić (`context_label`) · utworzony · zarchiwizowany kiedy | schemat pozwala na temat kilku osób (łącze `topic_persons`), ale **temat pary to dwie kopie, po jednej u każdej osoby** — jak w starej i jak po imporcie ([[ADR-004-pair-topic-as-copies]], ISSUE-015). Import v1 daje każdemu tematowi jedną osobę i niczego nie scala ([[ISSUE-003-data-model]] → *Technical Notes*) |
| **Media** | ścieżka pliku względem folderu zdjęć | zdjęcie jako rekord, a spotkanie i osoba mają do niego **łącza z kolejnością**. To kształt, do którego Grobing doszedł po przebudowie (jego ADR-009). [[ISSUE-017-photos]] obył się bez migracji: kadru i tła nie ma, bo kółko osoby to miejsce awatara ([[zdjecia]] F-f); data zdjęcia — najwcześniej z ISSUE-018 |
| **Avatar** (od v2) | osoba · wygląd: nazwane wybory w jednym tekście JSON | nowa fryzura albo kolor nie wymaga zmiany schematu; osoba bez wiersza zostaje z inicjałem ([[ADR-007-avatar-as-named-choices]]) |

Każdy rekord przeniesiony ze starej aplikacji ma `legacy_id` — identyfikator dokumentu Firestore ([[ADR-001-record-identity]]). Notatka
i ksywka nie miały własnego: ich stary adres to identyfikator rodzica i miejsce na liście (`position`).

## Tables in `friendsheet.db` — schema v2

> Dla kogoś, kto czyta kopię bez aplikacji. Kolumny i ograniczenia są w samej bazie (`SELECT sql FROM sqlite_master`), a wersja
> w `PRAGMA user_version`. Każde `id` to liczba nadawana przez bazę. Każde `position` liczy się od 0. Tekst wpisu (notatki, ksywki,
> tematu) jest w kolumnie `content`, nie `text`: generowany pomocnik testów `drift` nie kompiluje się z kolumną `text` ([[ISSUE-003-data-model]] → *Dev report*).

| Tabela | Kolumny | Ograniczenia |
|---|---|---|
| `meetings` | `id` · `legacy_id` · `name` · `day` (`RRRR-MM-DD`) · `weight` · `created_at` · `updated_at` | `legacy_id` unikalny · `day` to prawdziwa data |
| `notes` | `id` · `meeting_id` · `position` · `content` | jedno miejsce na liście na spotkanie |
| `persons` | `id` · `legacy_id` · `first_name` · `last_name` · `birth_month` · `birth_day` · `created_at` | miesiąc i dzień urodzin oba albo żaden, w zakresie kalendarza |
| `nicknames` | `person_id` · `position` · `content` | klucz: osoba + miejsce |
| `pairs` | `id` · `person_a_id` · `person_b_id` · `linked_at` | `person_a_id` < `person_b_id`; każda kolumna unikalna |
| `meeting_persons` | `meeting_id` · `person_id` · `position` | osoba raz na spotkaniu; indeks po osobie |
| `activities` | `id` · `legacy_id` · `name` · `icon` · `parent_id` · `is_selectable` · `created_at` | `parent_id` → `activities` |
| `meeting_activities` | `meeting_id` · `activity_id` · `position` | aktywność raz na spotkaniu |
| `friend_groups` | `id` · `legacy_id` · `name` · `icon` · `created_at` | |
| `group_members` | `group_id` · `person_id` · `position` | osoba raz w grupie |
| `topics` | `id` · `legacy_id` · `content` · `context_label` · `created_at` · `archived_at` | w archiwum ⇔ `archived_at` niepuste |
| `topic_persons` | `topic_id` · `person_id` | |
| `media` | `id` · `relative_path` | ścieżka unikalna |
| `meeting_media` · `person_media` | `meeting_id` / `person_id` · `media_id` · `position` | zdjęcie raz przy spotkaniu albo osobie |
| `avatars` (od v2) | `person_id` · `look` | jeden na osobę; `look` to obiekt JSON z kluczami w stałej kolejności, np. `"hair":"curly"` |

Indeksy: `meeting_persons(person_id)` (wspólna historia) i `meetings(day)` (lista spotkań). Następne dojdą razem z zapytaniami, które ich
potrzebują.

## Map — old field → new place

> Kopia z 2026-12-14 (`firebase-konto.json` w folderze danych) sprawdzona skryptem, który wypisuje tylko ścieżki pól, typy i liczby.
> **Każde pole z kopii jest w tej tabeli:** ma miejsce albo powód pominięcia. Import ([[ISSUE-004-import]]) zgłasza każde pole spoza niej.

**Zasady odczytu:** brak pola = `null` = pusta lista (kopia ma wszystkie trzy formy, znaczą to samo) · chwila to `seconds` + `nanoseconds`,
w kopii zawsze pełne mikrosekundy · stary identyfikator to ostatni człon `path` dokumentu · kolejność list zostaje w `position`.

| Źródło | Pole | Nowe miejsce |
|---|---|---|
| spotkanie | `name` · `weight` · `createdAt` · `updatedAt` | `meetings.name` · `weight` · `created_at` · `updated_at` |
| | `date` | `meetings.day`: **dzień w polskim kalendarzu** (CET/CEST). Godzina wypada ([[ADR-002-meeting-day-and-instants]], D1 w zadaniu) |
| | `participantIds[]` | `meeting_persons`, kolejność z listy; pusta lista = spotkanie bez uczestników, przyjęte |
| | `categoryIds[]` | `meeting_activities`, kolejność z listy |
| | `notes[]` | `notes`, po jednym wierszu na element, kolejność z listy |
| osoba | `firstName` · `lastName` · `createdAt` | `persons.first_name` · `last_name` · `created_at` |
| | `nicknames[]` | `nicknames`, kolejność z listy |
| | `birthDayMonth` (`MM-DD`) | `persons.birth_month` · `birth_day` |
| | `partnerId` · `partnerLinkedAt` | jeden wiersz `pairs` na parę wskazującą się nawzajem; `linked_at` (w kopii ta sama chwila po obu stronach) |
| temat (pod osobą) | `text` · `contextLabel` · `createdAt` | `topics.content` · `context_label` · `created_at` |
| | `isArchived` · `archivedAt` | `topics.archived_at`; w kopii jedno bez drugiego nie występuje |
| | osoba z `path` | `topic_persons` |
| aktywność | `name` · `iconIdentifier` · `parentCategoryId` · `isSelectableAsActivity` · `createdAt` | `activities.name` · `icon` · `parent_id` · `is_selectable` · `created_at` |
| grupa | `name` · `iconIdentifier` · `personIds[]` · `createdAt` | `friend_groups.name` · `icon` · `group_members` (kolejność) · `created_at` |
| każdy dokument | `path` | `legacy_id` |

**Pominięte, z powodem:**

| Pole | Powód |
|---|---|
| `userId` (wszędzie) · `linkedUserId` (osoba) | konta Firebase; nowa aplikacja nie ma kont ani logowania (brief → *Won't*) |
| `isGlobal` · `copiedFromId` (aktywność) | wspólne szablony aktywności dla wielu kont; `copiedFromId` wskazuje poza kopię, `isGlobal` jest wszędzie fałszem |
| `sharing_tokens` (cała kolekcja) | udostępnianie między kontami (brief → *Won't*) |
| pole dokumentu konta (data onboardingu) | ekran powitalny starej aplikacji |
| `createTime` · `updateTime` · `exists` · `collections` (każdy dokument) | stan techniczny chmury, nie wpis autora. „Poprawione” spotkania jest we własnym `updatedAt` i zostaje; tematy przechodzą przez `collections` osoby |
| godzina w `date` spotkania | stara aplikacja ma tylko wybór daty i nigdy nie pokazuje godziny ([[ADR-002-meeting-day-and-instants]]) |
| znacznik typu przy każdej chwili | format pliku kopii, nie dane |
| koperta pliku: `project` · `startedAt` · `finishedAt` · `counts` · `legacyRootDocuments` (pusty) | opis samej kopii; `counts` to liczby kontrolne dla importu |

Plik kopii zostaje nietknięty w folderze danych, więc nic z listy wyżej nie znika na dobre.

## Rules that are not tables

Pilnuje ich ścieżka zapisu i jej testy (ISSUE-009 i dalej), a import sprawdza je przed zapisem:
- waga z ciągu 1, 2, 3, 5, 8, 13, 21 · nazwa spotkania niepusta, najwyżej 50 znaków;
- drzewo aktywności ma dwa poziomy: rodzic nie ma rodzica, a aktywność z podrzędnymi nie dostaje rodzica (od ISSUE-014; stara pilnowała
  tylko pierwszego);
- **osoba jest w najwyżej jednej parze**, niezależnie od kolumny. `UNIQUE` pilnuje tylko jednej kolumny naraz ([[ADR-003-pair-as-one-record]]);
- `position` na każdej liście to 0, 1, 2… bez dziur.

**Wpis z ekranu „Nowe spotkanie”** ([[ISSUE-009-quick-add]], `lib/meetings/meeting_writer.dart`; od 2026-12-16):
- nazwa obcięta ze spacji na brzegach przed sprawdzeniem i zapisem; co najmniej jedna osoba i jedna aktywność (spotkanie bez osób z importu
  zostaje ważne);
- aktywność z drugiego poziomu zapisuje też rodzica, zaraz po sobie i bez powtórzeń — jak stara aplikacja, więc historia i nowe wpisy liczą
  się w statystykach tak samo;
- nowa osoba o imieniu i nazwisku innej (bez wielkości liter i polskich znaków) wymaga ksywki; nowa aktywność nie powtarza nazwy **żadnej**
  aktywności, także spoza „do wyboru” (od ISSUE-014 — ta sama reguła co w drzewie) i powstaje na pierwszym poziomie, z ikoną `category`;
- wszystko — nowe osoby, aktywności, spotkanie, łącza i notatka — w jednej transakcji: przerwany zapis nie zostawia nic. Ścieżka tylko dodaje
  wiersze; rekordy z importu zostają nietknięte. Rekordy z ekranu nie mają `legacy_id`, więc ponowny import odmawia, dopóki są w bazie (D4).

**Poprawka i usunięcie spotkania** ([[ISSUE-010-meeting-list]], `lib/meetings/meeting_writer.dart` → `updateMeeting`,
`lib/meetings/deletion.dart`; od 2026-12-16):
- poprawka to jedna transakcja i pisze **tylko zmienione części**: nazwa, dzień i waga z `updated_at` jednym zapisem; łącza osób przepisane
  tylko przy zmianie osób, łącza aktywności — tylko przy zmianie pokazanych aktywności (dziecko znów z rodzicem); `created_at`, `legacy_id`
  i notatki nigdy; bez zmian nic się nie zapisuje. Nazwa nietknięta zostaje co do znaku (stara nie obcinała spacji), wpisana jest obcinana.
  Osoby i aktywności są wymagane tylko, gdy spotkanie je miało; aktywność spoza „do wyboru” można zostawić, dodać nie;
- usunięcie to jedna transakcja: notatki, łącza do osób, aktywności i zdjęć, potem spotkanie (klucze obce bez kaskady). Zwraca migawkę
  wierszy z ich `id`, a „Cofnij” wstawia ją z powrotem — odcisk po „Cofnij” = odcisk przed usunięciem (wzór Grobinga ADR-022). Osoby
  i aktywności zostają; **od [[ISSUE-017-photos]] zdjęcie bez innego łącza znika razem ze spotkaniem** (w migawce; plik zostaje dla
  sprzątania, a „Cofnij” odmawia, gdy pliku już nie ma);
- **zapis po imporcie poza bazą:** `import.json` obok bazy (jak `backup.json`) trzyma odcisk danych tuż po imporcie. Następny import
  porównuje go z bazą i odmawia przy każdej różnicy (D4 = a); niepusta baza bez zapisu też odmawia. Zmiana schematu zmienia odcisk,
  więc zapis trzyma też wersję schematu, a porównanie pomija **puste** tabele dodane po niej ([[ADR-007-avatar-as-named-choices]]); migracja
  niczego w tym pliku nie zapisuje. Zapis bez wersji pochodzi z v1.

**Notatki dopisywane później** ([[ISSUE-011-notes]], `lib/meetings/notes.dart`; od 2026-12-17):
- dopisanie, poprawka, usunięcie i „Cofnij” to każde jedna transakcja: notatka, kolejność notatek spotkania i `meetings.updated_at`
  (= teraz; reguła starej aplikacji — zapis notatek był zmianą spotkania). Rusza tylko notatki jednego spotkania;
- dopisanie: tekst obcięty ze spacji na brzegach, pusty odrzucony, miejsce = najwyższe + 1. Poprawka: tekst jak zapisany → nic się nie
  zapisuje; pusty odrzucony (usuwa się osobno). Notatka zachowuje `id` i miejsce;
- usunięcie przenumerowuje dalsze notatki **wiersz po wierszu, rosnąco** (`UNIQUE (meeting_id, position)` nie zderza się po drodze);
  „Cofnij” przesuwa je z powrotem malejąco i wstawia notatkę z tym samym `id` i miejscem, a `updated_at` spotkania wraca, jeśli od usunięcia
  nikt go nie zmienił — **odcisk po „Cofnij” = odcisk przed usunięciem** (sprawdzone na prawdziwej kopii: 286 z 286);
- odcisk w `import.json` obejmuje `notes`, więc każda zmiana notatki zatrzymuje następne wczytanie kopii (D4 = a) bez zmian w imporcie.

**Osoby, ksywki i urodziny** ([[ISSUE-012-persons]], `lib/persons/person_writer.dart`; od 2026-12-17):
- każda operacja to jedna transakcja i rusza tylko wiersze jednej osoby (`persons`, jej `nicknames`); `updated_at` spotkań się nie
  zmienia (stara aplikacja też go nie ruszała przy zmianie osoby);
- **reguła bliźniaka jedna dla całej aplikacji** (`nicknameNeeded`): nowa osoba o imieniu i nazwisku innej (bez wielkości liter i polskich
  znaków) wymaga ksywki — przy „Nowym spotkaniu” i przy dodaniu z listy osób; poprawka imienia, która tworzy **nowego** bliźniaka u osoby
  bez ksywki, też jej wymaga i zapisuje ją w tej samej transakcji; bliźniak sprzed poprawki nie blokuje;
- dodanie: imię i nazwisko obcięte, puste nazwisko = `NULL`, bez `legacy_id`. Poprawka: pole zostawione jak zapisane zostaje **co do
  znaku** (spacje z importu też), wpisane jest obcinane; bez zmiany nic się nie zapisuje; `created_at`, `legacy_id`, urodziny i łącza nigdy;
- ksywki: dopisanie na koniec, pusta i powtórzona w tej osobie (bez wielkości liter i ogonków) odrzucone; poprawka w miejscu; usunięcie
  przenumerowuje dalsze **wiersz po wierszu, rosnąco**, „Cofnij” — malejąco (klucz `nicknames` to osoba + miejsce, ksywka nie ma `id`);
  „Ustaw jako pierwszą” odkłada przesuwaną na miejsce −1, przesuwa poprzedzające w dół malejąco i stawia ją na 0. Pierwsza ksywka jest
  etykietą na kafelkach „Nowego spotkania” (`shortName`);
- urodziny: miesiąc i dzień, luty 29 (31 kwietnia, 30 lutego odrzucone); usunięcie daty i „Cofnij” (data ustawiona w międzyczasie zostaje);
- **usunięcie osoby (D1 = b): tylko osoby, której nigdzie nie ma** — bez wierszy w `meeting_persons`, `group_members`, `pairs`,
  `topic_persons`, `person_media`; inaczej odmowa bez zapisu. Zabiera osobę z ksywkami i awatarem, „Cofnij” wstawia je z tym samym `id`;
- **odcisk po każdym „Cofnij” = odcisk przed usunięciem** (sprawdzone na prawdziwej kopii: 57 z 57 ksywek, 47 z 47 dat, 3 z 3 osób bez
  powiązań); odcisk w `import.json` liczy wszystkie tabele, więc każda zmiana osoby zatrzymuje następne wczytanie kopii (D4 = a), a osoba
  dodana tutaj — jako wpis spoza kopii.

**Pary i grupy** ([[ISSUE-013-pairs-groups]], `lib/persons/pair_writer.dart`, `lib/groups/group_writer.dart`; od 2026-12-17):
- każda operacja i każde „Cofnij” to jedna transakcja; `updated_at` spotkań się nie zmienia (stara też go nie ruszała);
- **para:** połączenie dopisuje jeden wiersz `pairs` — mniejsze `id` jako `person_a_id`, `linked_at` = teraz; odmowa bez zapisu, gdy
  któraś z dwóch osób jest już w parze **w dowolnej kolumnie** (reguła wyżej), gdy to ta sama osoba albo osoby nie ma. Rozłączenie usuwa
  wiersz pary — **od ISSUE-015 razem z tematami pary** (*Tematy do rozmowy* niżej). „Cofnij” rozłączenia wstawia wiersz z tym samym
  `id` i `linked_at` (odmowa, gdy osoba weszła w międzyczasie w inną parę); „Cofnij” połączenia usuwa wiersz, tylko gdy to wciąż ten sam;
- **grupa:** nazwa obcięta, niepusta, najwyżej 50 jednostek UTF-16 (jak nazwa spotkania), **różna od nazwy innej grupy** bez wielkości
  liter, ogonków i spacji na brzegach (D5 — dotyczy zakładania i poprawki; grupy z importu o jednej nazwie zostają, nietknięte pole nie
  jest powtórzeniem). Założona: `created_at` = teraz, bez `legacy_id`; ikona — klucz z mapy albo brak (od ISSUE-014, niżej).
  Poprawka: pole nietknięte co do znaku nic nie zapisuje; `created_at`, `legacy_id` i członkowie nigdy;
- **członkowie:** jedna ścieżka dla składu grupy i grup osoby — zabrani znikają, zostający zachowują kolejność między sobą, nowi dochodzą
  na koniec, `position` 0, 1, 2… bez dziur; grupa bez zmiany nie jest pisana. Klucz `group_members` to grupa + osoba, bez `UNIQUE` na
  miejscu, więc przenumerowanie nie zderza się po drodze. „Cofnij” przywraca wiersze dotkniętych grup dokładnie;
- **usunięcie grupy:** najpierw członkostwa, potem grupa (klucze obce bez kaskady); osoby i spotkania zostają. „Cofnij” wstawia grupę
  z tym samym `id`, `legacy_id`, ikoną, `created_at` i członkami w ich kolejności;
- **odcisk po każdym „Cofnij” = odcisk przed zmianą** (sprawdzone na prawdziwej kopii: 18 z 18 par, 117 ze 117 członkostw — z grupy
  i z osoby, 10 z 10 grup); każda zmiana pary i grupy zatrzymuje następne wczytanie kopii (D4 = a), a grupa założona tutaj — jako wpis
  spoza kopii.

**Aktywności i ikona grupy** ([[ISSUE-014-activities]], `lib/activities/activity_writer.dart`, `lib/groups/group_writer.dart`;
od 2026-12-18). Schemat bez zmian: ikona to klucz starej aplikacji w `icon`, a obrazek i kolor wylicza kod (`lib/app/activity_icons.dart`,
`theme.dart`):
- każda operacja i każde „Cofnij” to jedna transakcja;
- **nazwa:** obcięta, niepusta, najwyżej 50 jednostek UTF-16, **różna od nazwy każdej innej aktywności** (także spoza „do wyboru”) bez
  wielkości liter, ogonków i spacji na brzegach — jedna reguła dla drzewa i „Nowego spotkania”; powtórzenia z importu zostają nietknięte;
- **dodanie:** pierwszy poziom albo pod aktywnością pierwszego poziomu; ikona — klucz z mapy (domyślnie `category`); `is_selectable` =
  prawda, `created_at` = teraz, bez `legacy_id`;
- **poprawka:** nazwa, ikona, nadrzędna; pole nietknięte co do znaku nic nie zapisuje, a bez zmian nic się nie zapisuje; nowa ikona musi
  być z mapy (nieznana z importu może zostać); `created_at`, `legacy_id` i `is_selectable` nigdy. **Zmiana nadrzędnej nie rusza spotkań**
  (D3 = a) — spotkania zapisane przed nią mają dawną nadrzędną;
- **scalanie źródła w cel** (źródło bez podrzędnych, cel dowolny inny): w każdym spotkaniu ze źródłem cel staje na jego miejscu, a gdy
  spotkanie już ma cel, źródło tylko znika; cel z drugiego poziomu dopisuje swoją nadrzędną zaraz za sobą, jeśli spotkanie jej nie ma (D2 = a
  — reguła ścieżki zapisu wyżej); nadrzędna źródła zostaje. `position` 0, 1, 2… bez dziur, `updated_at` dotkniętych spotkań = teraz (jak
  stara), na końcu źródło usunięte. **Spotkania z celem po scaleniu = spotkania z celem ∪ spotkania ze źródłem.** „Cofnij” wstawia źródło
  z tym samym `id` i łącza dotkniętych spotkań jak były; `updated_at` wraca, jeśli od scalenia nikt spotkania nie zmienił;
- **usunięcie: tylko aktywności bez spotkań i bez podrzędnych** (D1 = a) — inną się scala; „Cofnij” wstawia wiersz z tym samym `id`,
  `legacy_id`, ikoną, nadrzędną i `created_at`;
- **ikona grupy:** przy zakładaniu i poprawce klucz z mapy albo brak (`NULL` — ikona grupy); nieznany klucz z importu może zostać.
  Usunięcie i „Cofnij” grupy jak wyżej, z ikoną;
- **odcisk po każdym „Cofnij” = odcisk przed zmianą** (sprawdzone na prawdziwej kopii: 112 ze 112 scaleń, 1 z 1 usunięcia; 43 klucze ikon,
  nieznanych mapie 0); każda zmiana aktywności i ikony grupy zatrzymuje następne wczytanie kopii (D4 = a), a aktywność dodana tutaj —
  jako wpis spoza kopii.

**Tematy do rozmowy** ([[ISSUE-015-topics]], `lib/topics/`, `lib/persons/pair_writer.dart`; od 2026-12-18; [[ADR-004-pair-topic-as-copies]]).
Schemat bez zmian:
- każda operacja i każde „Cofnij” to jedna transakcja; `updated_at` spotkań się nie zmienia (stara też go nie ruszała);
- **temat należy do jednej osoby** (`topic_persons` = jeden wiersz). **Kopia tematu u pary** to temat drugiej osoby o tym samym tekście —
  obciętym, bez wielkości liter, polskie znaki bez zwijania (reguła starej) — w tym samym stanie (otwarty albo omówiony); przy kilku
  najstarsza. W czasie bycia parą każda zmiana tematu dotyczy też kopii, w tej samej transakcji; bez pary albo bez kopii — tylko tematu;
- **dopisanie:** tekst obcięty, niepusty, bez limitu długości; `created_at` = teraz, bez `legacy_id`; u osoby w parze także kopia drugiej
  osobie z tym samym `created_at`. **„Kiedy wrócić”** w formacie starej („July 2026”: angielska nazwa miesiąca i rok, oba albo żaden);
  na ekranach zawsze po polsku („w lipcu 2026”), etykieta spoza formatu — jak zapisana;
- **poprawka:** pole nietknięte co do znaku nic nie zapisuje; kopia znaleziona po **dawnym** tekście dostaje to samo; `created_at`,
  `legacy_id`, osoby i chwila omówienia nigdy;
- **omówione** (z ekranu osoby i z pytania po spotkaniu — ta sama ścieżka): `archived_at` = teraz u tematu i kopii; „Cofnij” zeruje je, jeśli
  od odhaczenia nikt ich nie zmienił; **powrót do otwartych** zeruje `archived_at` z kopią, „Cofnij” przywraca chwilę;
- **usunięcie:** najpierw łącza, potem tematy (klucze obce bez kaskady), z kopią; „Cofnij” wstawia je z tymi samymi `id`, `legacy_id`,
  datami i osobami;
- **łączenie pary** z „Połącz tematy”: otwarte tematy, których tekstu druga osoba nie ma, kopiowane w obie strony (każdy tekst raz,
  z „kiedy” oryginału, `created_at` = `linked_at`); „Osobno” — sam wiersz pary. „Cofnij” połączenia zabiera kopie, tylko póki nietknięte;
- **rozłączenie pary** (reguła starej): tematy **z czasu pary** osoby, z której ekranu się rozłącza — otwarte, utworzone od `linked_at`
  i niebędące kopią tematu drugiej osoby sprzed połączenia — idą według wyboru: tylko ta osoba · oboje · tylko druga · żadna; **kopie
  z chwili łączenia** (otwarte tematy o tekście, który druga osoba miała przed połączeniem, a ta nie) znikają same po obu stronach;
  omówione nietknięte. „Cofnij” przywraca parę razem z usuniętymi tematami;
- **odcisk po każdym „Cofnij” = odcisk przed zmianą** (sprawdzone na prawdziwej kopii: 141 ze 141 tematów usuniętych, 123 ze 123
  odhaczonych, 18 z 18 przywróconych do otwartych, 144 ze 144 rozłączeń z każdym podziałem, 18 z 18 ponownych połączeń z kopiowaniem,
  195 ze 195 pytań po spotkaniu); każda zmiana tematu zatrzymuje następne wczytanie kopii (D4 = a), a temat i kopia dopisane tutaj — jako
  wpisy spoza kopii.

**Zdjęcia** ([[ISSUE-017-photos]], `lib/photos/`, [[ADR-005-photo-access-copy-and-consistency]]; od 2026-12-19). Schemat bez zmian:
- **plik:** kopia dostępowa — JPEG jakości 85, dłuższy bok ≤ 2048 px, obrót w pikselach, **bez EXIF** (bez daty, miejsca i modelu
  telefonu); robi ją kod natywny (`PhotoPreparation.kt`). Nazwa `zdjecia/<32 znaki hex>.jpg` względem `media/` — nic nie mówi
  o spotkaniu ani osobie. Przygotowane zdjęcie czeka w `photos-incoming/` obok `media/` (poza kopią, odciskiem i odtworzeniem; start
  aplikacji je czyści);
- **dodanie:** plik przeniesiony do `media/` z czasem „teraz” **przed** transakcją, w niej wiersz `media` i łącze na końcu listy
  (`position` 0, 1, 2…); zdjęcie należy do spotkania **albo** osoby ([[zdjecia]] F-i). Zdjęcia z „Nowego spotkania” — w transakcji spotkania;
- **usunięcie:** łącze, dalsze o miejsce w górę, wiersz `media` bez innego łącza — jedna transakcja; plik zostaje. „Cofnij” wstawia te
  same wiersze na to samo miejsce i **odmawia, gdy pliku nie ma**. Odcisk po „Cofnij” = odcisk przed usunięciem (prawdziwa kopia:
  1186 z 1186 zdjęć, 1029 z 1029 spotkań ze zdjęciem);
- **sprzątanie:** plik w `media/` bez wiersza, starszy niż godzina, znika — pod zamkiem danych, przed każdą kopią i przy starcie; potem
  puste katalogi. Plik z wierszem nigdy;
- **odcisk:** liczy SHA-256 każdego pliku zdjęcia (definicja bez zmian). W silniku aplikacji natywnie (`MessageDigest`; decyzja autora
  po kroku 0 — Dart 8,6 s, natywnie ok. 1 s przy 186 MB na emulatorze), w izolatach i kopii w tle — w Darcie; kopia czyta każde zdjęcie
  raz dla stanu bieżącego i wszystkich stanów dni;
- **import do przejścia (D1 = a):** zdjęcie liczy się raz jako wpis spoza kopii — wczytanie odmawia, dopóki wiersz albo jego plik jest;
- **usunięcie osoby** ze zdjęciem — odmowa jak dotąd (D1 = b z [[ISSUE-012-persons]]).

**Awatary** ([[ISSUE-033-avatars-in-app]], `lib/avatar/`, [[ADR-007-avatar-as-named-choices]]; od 2026-12-30, schemat v2):
- zapis, usunięcie i „Cofnij” to każde jedna transakcja na jednym wierszu; wiersz osoby i spotkania się nie zmieniają. Zapis tego samego wyglądu
  nic nie pisze; „Cofnij” nie nadpisuje awatara zrobionego w międzyczasie;
- **ten sam wygląd to zawsze ten sam tekst**, więc odcisk po „Cofnij” = odcisk przed usunięciem;
- **nazwa wyboru jest obietnicą wobec danych:** można dopisać nową, nie wolno zmienić ani użyć starej do innego rysunku. Nieznana nazwa → wartość
  domyślna; tekst, który nie jest obiektem JSON → inicjał;
- **awatar nie blokuje usunięcia osoby** (inaczej niż zdjęcie) i znika razem z nią;
- **import do przejścia:** awatar liczy się jako wpis spoza kopii, więc wczytanie odmawia, dopóki jakiś jest.

## Schema changes

- **Zmiana schematu = migracja, nigdy „usuń i stwórz od nowa”.** Każda wersja ma krok migracji testowany z poprzedniej i zapis schematu
  w `friendsheet-code/drift_schemas/`. Wersja bez kroku kończy się błędem przy otwarciu, zamiast skasować dane. Baza nowsza niż aplikacja
  też się nie otworzy.
- Kroki i `PRAGMA user_version` idą w jednej transakcji. Przerwana zmiana zostawia starą wersję w całości, a przerwane tworzenie — pusty plik.
- **Schemat v1 jest punktem odniesienia** dla testów każdej następnej wersji.
- **v1 → v2 (2026-12-30, [[ISSUE-033-avatars-in-app]]):** dochodzi pusta tabela `avatars`, żaden istniejący wiersz nie jest dotykany. Obie prawdziwe
  kopie: te same wiersze w 15 tabelach i ten sam odcisk sprzed zmiany. Odcisk całej bazy zmienia się raz, bo liczy także listę tabel.
- **Następna nowa tabela** trafia do listy `tablesAddedIn` (`lib/data/database.dart`), inaczej po aktualizacji następne wczytanie kopii odmówi; pilnuje
  tego test. Nowa kolumna w starej tabeli wymagałaby innego porównania, więc najpierw nowa decyzja.
- **Żadna zmiana schematu nie trafia na telefon z prawdziwymi danymi, zanim nie ma migawki sprzed zmiany** ([[ISSUE-007-restore]]).
  **2026-12-15:** mechanizm jest. Start aplikacji, zanim otworzy bazę w starszej wersji, zapisuje `pre-update/friendsheet-vN.db` obok bazy.
  Zostają 3 najnowsze; migawka jest poza kopią, odciskiem i odtworzeniem. Odtworzenie migruje kopię w katalogu tymczasowym, nigdy na
  żywej bazie.
