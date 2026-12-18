---
title: "ISSUE-014 — Aktywności: drzewo, ikony, scalanie"
type: issue
stage: 2
priority: MUST
created: 2026-12-18
updated: 2026-12-18
---

# ISSUE-014 — Aktywności: drzewo, ikony, scalanie

## Scope
Część Must z [[PROJECT_BRIEF]] §3 („osoby, ksywki, pary, grupy, aktywności”) — tutaj **aktywności**. „Gotowe, gdy” z tabeli: **dwa poziomy
i scalanie bez utraty przypisań**. Dziś aktywności widać tylko przy spotkaniu: na „Nowym spotkaniu” (wybór i wpisanie nowej —
[[ISSUE-009-quick-add]]) i na szczegółach spotkania ([[spotkanie]]), zawsze jako kółko z pierwszą literą w jednym z ośmiu kolorów branych
po kolei. Grupy mają jedną ikonę `groups_rounded` ([[nowe-spotkanie]] N12, [[grupa]] #G2). Drzewa, poprawki, scalania i usuwania aktywności
nie ma nigdzie.

Na drodze z [[PROJECT_BRIEF]] §3a stoi krok 1 („kto, co, nazwa”): aktywność to „co”. Drzewo i scalanie porządkują listę, z której autor wybiera
co wieczór, a ikony skracają szukanie wzrokiem.

Zadanie dokłada:
- **miejsce, w którym widać drzewo aktywności** — dwa poziomy, liczba dzieci, szukanie; ekran i wejście ustala `ui` (O6);
- **dodawanie i poprawkę** nazwy, ikony i rodzica;
- **scalanie** jednej aktywności w drugą: spotkania źródła dostają cel, źródło znika;
- **usuwanie** według O1;
- **ikony:** klucze ikon ze starej aplikacji (`activities.icon`, `friend_groups.icon`) dostają ikony z rodziny stylu D — pełne, zaokrąglone
  ikony Material, białe na kolorowym kółku ([[style]] → *Icons*). Zastępują pierwszą literę wszędzie, gdzie dziś stoi aktywność, i ikonę
  grupy tam, gdzie grupa ma klucz z importu;
- **kolory aktywności** — pełna paleta zamiast ośmiu kolorów po kolei ([[kierunki]], [[style]]: rola i pomiar; wartości w kodzie);
- **wybór ikony grupy** według O5.

**Dotyka danych:** scalanie przepisuje łącza spotkań z aktywnościami (`meeting_activities`), a usuwanie i zmiana rodzica zmieniają rekordy
z importu — obowiązuje bramka „Dotyka danych” ([[DEFINITION_OF_DONE]]) z przejściem na prawdziwej kopii. **Schemat v1 bez zmian**, jeśli
kolor nie trafia do bazy (O4): klucz ikony ma już miejsce, a ikona i kolor są wyliczane w kodzie.

**Do ISSUE-023 aktywności dalej zmienia się w starej aplikacji.** Odcisk w `import.json` liczy wszystkie tabele (`lib/data/data_state.dart`),
więc każda zmiana aktywności zrobiona tutaj zatrzyma następne wczytanie kopii (D4 = a z [[ISSUE-010-meeting-list]]) bez zmiany w importerze —
tak jak już dziś aktywność wpisana na „Nowym spotkaniu”. Lista *Until the switch* w [[CURRENT_STATE]] i ograniczenie w `pm` dostają aktywności
(`docs` przy zamknięciu). Ekrany powstają teraz, a na telefon trafiają w ISSUE-022.

## Acceptance Criteria
> Punkt wyjścia z tabeli; układ, wejścia, teksty i zabezpieczenia ustala specyfikacja `ui`, rozstrzygnięcia `⚠️ OPEN` — stop #1.

- [x] **Drzewo:** wszystkie aktywności w dwóch poziomach — pierwszy poziom alfabetycznie w polskiej kolejności liter (jak lista osób), pod
      rodzicem jego dzieci tak samo; przy rodzicu liczba dzieci. Aktywności spoza „do wyboru” (`is_selectable` = fałsz, tylko z importu) też
      są na liście. Szukanie bez wielkości liter i polskich znaków: trafiony rodzic → sam rodzic, trafione dziecko → rodzic i trafione dzieci
      (reguła starej).
- [x] **Dodawanie:** nazwa wymagana, obcięta ze spacji na brzegach, najwyżej 50 znaków (stara: pole z limitem 50); rodzic opcjonalny — tylko
      aktywność pierwszego poziomu; ikona z zestawu (domyślna według `ui`); `is_selectable` = prawda, `created_at` = teraz, bez `legacy_id`
      (jak stara i jak „Nowe spotkanie”). **Powtórzona nazwa — odmowa** wobec wszystkich aktywności, bez wielkości liter, polskich znaków
      i spacji na brzegach; ta sama reguła na „Nowym spotkaniu” (dziś sprawdza tylko aktywności do wyboru). Powtórzenia z importu zostają
      nietknięte (jak D5 grup).
- [x] **Poprawka:** nazwa, ikona, rodzic. Pole nietknięte zostaje co do znaku, a bez zmiany nic się nie zapisuje; `created_at`, `legacy_id`
      i `is_selectable` nigdy, łącza spotkań według O3. Rodzic: tylko aktywność pierwszego poziomu i nie ona sama; **aktywność, która ma
      dzieci, nie dostaje rodzica** (stara tego nie pilnowała i mogła zrobić trzeci poziom).
- [x] **Scalanie:** źródło to dziecko albo aktywność pierwszego poziomu bez dzieci (stara); cel — każda inna aktywność. Jedna transakcja:
      w każdym spotkaniu ze źródłem cel zastępuje źródło, a gdy cel już tam jest, źródło tylko znika; `position` 0, 1, 2… bez dziur; rodzic
      celu według O2; na końcu źródło usunięte. Spotkania bez źródła nietknięte. **Spotkania z celem po scaleniu = spotkania z celem
      ∪ spotkania ze źródłem** — żadne spotkanie nie traci aktywności (test i bramka). Zabezpieczenie według `ui` (stara: okno, bez cofania);
      po „Cofnij” (jeśli jest) odcisk danych ten sam co przed scaleniem.
- [x] **Usuwanie:** według O1; po „Cofnij” (jeśli jest) ten sam odcisk.
- [x] **Ikony:** każdy klucz ze starej aplikacji (51 kluczy i `category`) ma ikonę, a klucz nieznany albo pusty — ikonę zastępczą (test na
      pełnej liście kluczy). Kółko z ikoną zastępuje kółko z literą przy aktywności na „Nowym spotkaniu” (wybrane, częste, podpowiedzi) i na
      szczegółach spotkania. Grupa z kluczem z importu pokazuje jego ikonę ([[nowe-spotkanie]] N12, [[grupa]] #G2, [[lista-grup]], [[osoba]]
      #R8), grupa bez klucza — `groups_rounded` jak dziś.
- [x] **Kolory:** według `ui` (O4); każdy kolor palety ≥ 4,5:1 z białą ikoną w obu trybach (test na całej palecie).
- [x] **Ponowny import:** po dodaniu, poprawce, scaleniu i usunięciu aktywności (i zmianie ikony grupy, jeśli O5 = a) następne wczytanie
      kopii odmawia i niczego nie zmienia — test dla każdej zmiany. Zmiana cofnięta „Cofnij” zmianą nie jest.
- [x] **Bramka „Dotyka danych”:** przejście na prawdziwej kopii — każda aktywność, którą da się scalić, scalona i przywrócona, każda, którą
      da się usunąć, usunięta i przywrócona — za każdym razem ten sam odcisk; przy scaleniu sprawdzona suma spotkań celu. Dodawanie
      i poprawka zmieniają tylko swój wiersz. Skrypt wypisuje same liczby i odcisk (`personal-data.md`).
- [x] **Wygląd i dostępność:** styl D w jasnym i ciemnym według specyfikacji `ui` · kontrast ≥ 4,5 / 3 · cele ≥ 48 dp · czytnik czyta
      aktywności po polsku (nazwa, rodzic, liczba dzieci), a ikona nigdy nie jest jedynym nośnikiem nazwy · tekst 200 % bez ucinania · pasek
      „Cofnij” (jeśli jest) nie znika sam przy czytniku (SC 2.2.1).

## Out of Scope
- **Statystyki aktywności** — rozkład, „kto przy jakiej aktywności”, ukrywanie aktywności na wykresie (stara: `activity_visibility_dialog`)
  → ISSUE-016.
- **Przełącznik „do wyboru przy spotkaniu”** (`is_selectable`) — stara nie miała go na ekranie; nowe aktywności są do wyboru, te z importu
  zostają, jak są.
- **Obrazy ikon ze starej aplikacji** (PNG w `assets/icons/activities/`) — styl D to ikony Material z SDK, bez nowych plików obrazów, więc
  bez wyjątku w strażniku danych.
- **Ręczna kolejność aktywności** (stara: alfabet) · **trzeci poziom drzewa**.
- **Zmiana schematu bazy** (np. kolor zapisany przy aktywności) · **ekran na telefonie autora** → ISSUE-022 · **tematy** → ISSUE-015 ·
  **odświeżenie zrzutów w README** ([[ISSUE-034-readme-screenshots]]).

## Technical Notes
- **Reguły ze starej aplikacji** (`{old_app}`, tylko do odczytu; przeczytane 2026-12-18 — `activity_category.dart`,
  `activity_category_repository.dart`, `meeting_repository.dart` → `replaceCategoryInMeetings`, `activities_list_provider.dart`,
  `activities_list_screen.dart`, `add_edit_activity_dialog.dart`, `merge_category_picker_screen.dart`, `activity_icons.dart`,
  `app_pl.arb`). Własnymi słowami:
  - **Lista:** drzewo — rodzice jako rozwijane sekcje (ikona, nazwa, liczba dzieci, „+” dodaje dziecko), pod nimi dzieci z linią drzewa;
    alfabet bez polskiej kolejności liter. Przytrzymanie → arkusz: popraw · usuń · „Połącz z…” (u rodzica tylko wtedy, gdy nie ma dzieci).
    „+” w pasku dodaje aktywność pierwszego poziomu. Przy szukaniu wszystkie sekcje rozwinięte.
  - **Dodawanie i poprawka** w jednym oknie: nazwa (wymagana, obcięta, pole do 50), rodzic z listy aktywności pierwszego poziomu albo „brak”,
    ikona z siatki 51 obrazów (domyślnie pierwsza). Powtórzona nazwa — bez wielkości liter, po obcięciu, wśród **wszystkich** aktywności
    poza poprawianą — odmowa. Nowa zawsze ma `isSelectableAsActivity` = prawda, a poprawka go nie zmienia. Sprawdzenie głębokości patrzy
    tylko na rodzica rodzica, więc aktywność z dziećmi dało się wsunąć pod inną (trzeci poziom — luka starej).
  - **Scalanie:** wybór celu na pełnym ekranie (drzewo; przy szukaniu płaska lista z nazwą rodzica), cel = każda aktywność poza źródłem;
    okno „Połączyć „…” z „…”? Wszystkie spotkania zostaną zaktualizowane. „…” zostanie usunięta.”. Zapis jednym wsadem: w każdym spotkaniu
    ze źródłem źródło wypada, a cel dochodzi **na koniec** listy, jeśli go nie było; `updatedAt` spotkania = teraz; potem źródło usunięte.
    **Rodzica celu nie dopisuje, rodzica źródła nie zabiera.** Bez cofania.
  - **Usuwanie:** okno „Usunąć „…”? Tej operacji nie można cofnąć.”; usuwa aktywność **razem z dziećmi** i **nie rusza spotkań** — zostają
    w nich identyfikatory, które nigdzie nie prowadzą. W nowej bazie klucze obce bez kaskady na to nie pozwolą ([[data-model]] → *Stack*).
  - **Ikony:** 51 kluczy (`backpack` … `walk`, w tym pary `drink`/`drink2`, `fire`/`fire2`, `house`/`house2`, `map`/`map2`,
    `mountain`/`mountain2`, `plant`/`plant2`) prowadzi do obrazów PNG; klucz nieznany albo pusty — ikona `category`. Aktywność wpisana przy
    spotkaniu dostaje klucz `category`. Grupy biorą ikony z tego samego zestawu.
- **Nowa baza** (`lib/data/database.dart`): `activities.icon` to niepusty tekst, `parent_id` → `activities`; `meeting_activities` ma klucz
  spotkanie + aktywność i `position` bez `UNIQUE` na miejscu (przenumerowanie nie zderza się po drodze, jak `group_members`);
  `friend_groups.icon` może być pusty. Klucze obce bez kaskady: scalanie i usuwanie muszą najpierw przepisać albo zabrać łącza.
- **Reguła ścieżki zapisu** ([[data-model]] → *Wpis z ekranu „Nowe spotkanie”*): aktywność z drugiego poziomu zapisuje się razem z rodzicem,
  zaraz po sobie, a szczegóły spotkania chowają rodzica zapisanego razem z własnym dzieckiem (`shownActivities` w
  `lib/meetings/meeting_details.dart`). Scalanie i zmiana rodzica mogą to rozjechać — O2, O3.
- **Nazwa:** „Nowe spotkanie” odmawia nowej aktywności o nazwie aktywności do wyboru (`activityNamed` w `lib/meetings/search.dart`, bez
  wielkości liter i polskich znaków). Ekran aktywności potrzebuje jednej reguły dla obu miejsc.
- **`updated_at` spotkania przy scaleniu:** stara go zmieniała (scalanie było zmianą spotkania, jak zapis notatek w [[ISSUE-011-notes]]);
  „Cofnij” musi go wtedy przywrócić, jak przy notatkach.
- **Ponowny import:** odcisk liczy wszystkie tabele, więc wystarczą testy (jak w [[ISSUE-012-persons]] i [[ISSUE-013-pairs-groups]]);
  aktywność dodana tutaj nie ma `legacy_id` — import zgłosi ją jako wpis spoza kopii.
- **Ile:** [[RECON]] — 67 aktywności w dwóch poziomach; [[ISSUE-003-data-model]] — 43 różne klucze ikon w aktywnościach i grupach. Ilu jest
  rodziców i dzieci, ile aktywności spoza „do wyboru”, ile bez spotkań, ile nieznanych kluczy i powtórzonych nazw, policzy skrypt z samymi
  liczbami (`personal-data.md`).
- **Przykłady wyłącznie z wymyślonymi** aktywnościami, osobami i grupami (rdzenie Wymyśl-, Zmyśl-, Testow-, Przykład-).

### Rozstrzygnięte na stopie #1 (2026-12-18) — było `⚠️ OPEN` (O1 → D1 = a, O2 → D2 = a, O3 → D3 = a, O4 → D4 = K-b, O5 → D5 = a, O6 → D6 = W-a)
- **O1 — usuwanie aktywności.** (a) **tylko aktywność bez spotkań i bez dzieci** — aktywność ze spotkaniami najpierw się scala (jak D1 = b
  osób) · (b) **jak stara, z łączami:** usuwa aktywność z dziećmi i zabiera je ze spotkań, z „Cofnij” — spotkanie może zostać bez
  aktywności · (c) **bez usuwania**, tylko scalanie.
- **O2 — scalanie a rodzic celu.** Gdy cel jest dzieckiem: czy spotkanie dostaje też jego rodzica (reguła ścieżki zapisu — statystyki liczą
  się jak przy nowym wpisie), czy jak w starej tylko cel? Cel na miejscu źródła czy na końcu listy (stara: na końcu)? Rodzic źródła zostaje
  w obu wariantach — nie da się odróżnić, czy autor wybrał go sam.
- **O3 — zmiana rodzica a spotkania.** (a) jak stara: spotkania bez zmian · (b) w spotkaniach z tym dzieckiem stary rodzic zamieniony na
  nowego.
- **O4 — kolor aktywności** (`ui`): po kolei według `id`, jeden kolor na ikonę czy dzieci w kolorze rodzica? Warianty na makiecie. Kolor
  zapisany w bazie = zmiana schematu (*Out of Scope*).
- **O5 — wybór ikony grupy** (decyzja autora: zakres). (a) **tutaj:** ten sam wybór ikon w arkuszu „Nowa grupa” / „Popraw grupę”
  ([[grupa]] #G8; [[ISSUE-013-pairs-groups]] odłożyło go do ISSUE-014) · (b) **później:** tutaj tylko pokazanie ikony z importu.
- **O6 — gdzie żyją aktywności** (`ui`): wejście i liczba dotknięć; zabezpieczenia scalania i usuwania (wzór aplikacji: okno i „Cofnij” 4 s).

## Implementation plan
> `planning`, 2026-12-18 (auto-flow, po `ui`). Specyfikacja: [[aktywnosci]] (#A1–#A11, *Icons*, pomiar palety) — nowa; zmiany
> w [[nowe-spotkanie]] (#7, #9, N12, kółko aktywności), [[spotkanie]] #P5, [[grupa]] #G2 i nowe #G8a, [[lista-grup]] #GL3, [[osoba]] #R8,
> [[ekran-startowy]] (menu ⋮). Makieta (od razu w trwałym miejscu poza gitem):
> `file:///C:/Programowanie/Friendsheet/_prototypy/aktywnosci/makieta-aktywnosci.html`.
> **Schemat v1 bez zmian** (przy K-b i K-c; K-a też — kolor z klucza ikony). Zadanie **dotyka danych** (scalanie przepisuje łącza spotkań,
> usuwanie, zmiany rekordów z importu) — obowiązuje bramka „Dotyka danych” (*When the task touches data* niżej).

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz i zrobisz | Rekomendacja |
|---|---|---|---|
| D1 | **Usuwanie aktywności** (O1). *Przed czym się chronimy:* przed spotkaniem, które po cichu traci „co robiliście” — stara zostawiała w spotkaniach odwołania donikąd | **(a)** „Usuń” tylko przy aktywności bez spotkań i bez podrzędnych; przy innych wyłączone z powodem „Jest w 12 spotkaniach — połącz ją z inną.” · **(b)** jak stara: usuwasz każdą, razem z podrzędnymi, a spotkania ją tracą; okno mówi, ile spotkań, i jest „Cofnij” · **(c)** bez usuwania — tylko scalanie | **(a).** Aktywność ze spotkaniami ma dokąd odejść: scalenie zachowuje „co robiliście”. Usunięcie zostaje dla pomyłek i pustych gałęzi. W (b) spotkanie może zostać bez żadnej aktywności, a tego nowa aplikacja nigdzie nie pozwala (jak D1 = b osób) |
| D2 | **Scalanie, gdy cel jest podrzędną** (O2) | **(a)** spotkanie dostaje cel **na miejscu** źródła i — gdy go nie ma — **rodzica celu** zaraz za nim; na szczegółach spotkania rodzica nie widać (ukryty przy dziecku, jak dziś) · **(b)** jak stara: sam cel, na końcu listy | **(a).** Nowy wpis zapisuje dziecko z rodzicem ([[data-model]] → *Wpis z ekranu*), więc po scaleniu historia liczy się tak samo jak nowe spotkania (ISSUE-016). Miejsce źródła zostawia kolejność, którą wpisałeś. Rodzic źródła zostaje w obu — nie wiadomo, czy wybrałeś go sam |
| D3 | **Zmiana nadrzędnej a stare spotkania** (O3) | **(a)** spotkania bez zmian: po przeniesieniu „Rower” ze „Sport” do „Podróże” dawne spotkania z rowerem pokażą „Rower · Podróże” **i osobno „Sport”** (był zapisany jako rodzic) · **(b)** w spotkaniach z „Rower” stary rodzic zamieniony na nowego — zmiana nadrzędnej przepisuje te spotkania, z „Cofnij” | **(a).** Przeniesienie jest rzadkie, a (b) przepisywałoby setki spotkań przy zwykłej poprawce nazwy-ikony-rodzica, której dziś nic nie cofa. „Sport” obok to prawda z dnia spotkania; scalenie albo poprawka spotkania usuwa go, gdy przeszkadza |
| D4 | **Kolor aktywności** (O4) — warianty na makiecie, sekcja „Kolory” | **K-a:** według ikony — kawa w kolorze kawy wszędzie, a wszystkie nowe z „Nowego spotkania” (ikona „inna”) w jednym kolorze · **K-b:** podrzędne w kolorze nadrzędnej — kawa i piwo jednym kolorem, bieganie i basen drugim · **K-c:** po kolei według numeru, jak dziś | **K-b.** Kolor coś mówi (rodzina), a ikona mówi, co w niej. Nowa aktywność pierwszego poziomu bierze kolejny kolor i nikogo nie przestawia. Przy więcej niż 12 nadrzędnych kolory się powtórzą (liczbę poda bramka) — nazwa i ikona i tak stoją obok |
| D5 | **Wybór ikony grupy** (O5) — zakres | **(a) tutaj:** w „Nowa grupa” / „Popraw grupę” pod nazwą ta sama siatka ikon; pierwsza pozycja „bez ikony” · **(b) później:** grupa pokazuje tylko ikonę z importu | **(a).** To ta sama siatka co przy aktywności (jeden widżet) i jedno pole więcej w istniejącym arkuszu; [[ISSUE-013-pairs-groups]] odłożyło wybór właśnie tutaj |
| D6 | **Wejście** (O6) — warianty na makiecie, sekcja „Wejście” | **W-a:** start → ⋮ → „Aktywności” (2 dotknięcia) · **W-b:** „Aktywności” w pasku startu obok „Osoby” (1 dotknięcie; przy tekście 200 % zostają same ikony) · **W-c:** „Wszystkie aktywności” pod „Częste” na „Nowym spotkaniu” | **W-a.** Porządki w drzewie są rzadkie; pasek startu zostaje z jednym słowem. Stara miała zakładkę — tu o jedno dotknięcie więcej |

**Stop #1 — 2026-12-18, autor: „bierzemy rekomendacje”** → D1 = (a) (usuwanie tylko bez spotkań i bez podrzędnych), D2 = (a) (cel na
miejscu źródła, z rodzicem celu), D3 = (a) (zmiana nadrzędnej nie rusza spotkań), D4 = K-b (podrzędne w kolorze nadrzędnej), D5 = (a) (wybór
ikony grupy tutaj), D6 = W-a (menu ⋮ → „Aktywności”).

Bez decyzji, do wiadomości:
- **Do ISSUE-023 aktywności dalej zmieniasz w starej aplikacji.** Każda zmiana tutaj — także sama ikona albo kolor grupy przez ikonę —
  zatrzyma następne wczytanie kopii. Ten ekran przyda się naprawdę po przejściu; na telefon trafi w ISSUE-022.
- **Powtórzona nazwa** — odmowa wobec **wszystkich** aktywności, także na „Nowym spotkaniu” (dziś tam: tylko wśród aktywności do wyboru).
  Wpisanie nazwy aktywności spoza „do wyboru” pokaże nieaktywny wiersz „„…” jest już w drzewie, ale nie do wyboru”. Powtórzenia z importu
  zostają (jak grupy).
- **Scalenie zmienia „poprawione” spotkań**, które dostały cel (stara robiła tak samo); „Cofnij” je przywraca.
- **Ikony:** każdy z 51 kluczy starej i `category` ma własną ikonę ([[aktywnosci]] → *Icons*, mapa na makiecie). Obrazków starej nie
  bierzemy — to generowane postacie poza stylem D. Klucz, którego mapa nie zna, pokaże „inna” (ile takich, poda bramka).
- **Osoby zostają przy ośmiu kolorach** — popiersia zastąpią inicjały w etapie 4.

### What you will see after this task
Przy rekomendacjach: na starcie w menu ⋮ nad „Stan danych” stoi „Aktywności”. Dotykasz — „67 aktywności”, szukanie i całe drzewo: nadrzędne
alfabetycznie, pod każdą jej podrzędne z linią drzewa, przy każdej liczba spotkań. Wiersz otwiera arkusz: „Popraw” (nazwa, „Należy do”,
siatka ikon w grupach), „Dodaj podrzędną”, „Połącz z inną…” i „Usuń” — czego nie można, jest wyłączone z powodem. „Połącz z inną…” → wybierasz
cel z szukaniem → „„Kawa na mieście” zniknie. Jej 12 spotkań dostanie „Kawa”.” → „Połącz” → pasek z „Cofnij”. Na „Nowym spotkaniu”
i na szczegółach spotkania aktywności mają ikony zamiast liter, a rodzina — wspólny kolor; grupy z importu pokazują swoją ikonę, a w „Popraw
grupę” ikonę wybierasz z tej samej siatki. **Do ISSUE-023 prawdziwe aktywności dalej zmieniasz w starej aplikacji.**

### Technical choices (not for decision)
- **Ikony i kolory** — `lib/activities/activity_icons.dart` (bez Fluttera poza `IconData`): mapa klucz → `Icons.*_rounded`, etykieta
  czytnika po polsku i grupa w siatce (tabela [[aktywnosci]] → *Icons*); `iconFor(key)` → ikona „inna” dla nieznanego i pustego;
  `groupIconFor(key)` → `groups_rounded` dla pustego. Paleta: `FriendsheetPalette.activityDiscs` (12 kolorów z pomiaru w [[aktywnosci]])
  i `activityDiscOf(id, parentId)` według D4 (K-b: `parentId ?? id`); osoby i grupy zostają przy `discs` i `discOf`. Kółko —
  istniejący `IconDisc` (16/28).
- **Odczyt** — bez Fluttera (używa go skrypt bramki): `lib/activities/activity_tree.dart` → `readActivityTree(db)`: każda aktywność (`id`,
  nazwa, klucz ikony, `parent_id`, `is_selectable`), liczba spotkań (jedno zapytanie z `COUNT` po `meeting_activities`) i liczba
  podrzędnych; kolejność — `polishSortKey` nazwy, przy remisie `id`; podrzędne pod rodzicem. `searchActivityTree(tree, query)` — reguła
  starej (trafiony rodzic → sam; trafione dziecko → rodzic jako nagłówek i trafione dzieci), dopasowanie `foldPolish` jak lista osób.
  `ActivityOption`, `StoredActivity` i `GroupOption` dostają klucz ikony (i `parentId`, gdzie go brak) — z tych samych zapytań.
- **Zapis** — `lib/activities/activity_writer.dart`, każda operacja i każde „Cofnij” to **jedna transakcja**, z `now` i `afterStep` do testów,
  jak `group_writer.dart`; odmowa = `ActivityRejected` bez nazwy w powodzie, nic nie zapisane:
  - `createActivity(db, name, icon, parentId)` → `id`: nazwa obcięta, niepusta, ≤ 50 jednostek UTF-16, **inna niż każdej aktywności**
    (`foldPolish`, bez wielkości liter i spacji na brzegach); rodzic istnieje i nie ma rodzica; klucz z mapy; `is_selectable` = prawda,
    `created_at` = teraz, `legacy_id` pusty.
  - `updateActivity(db, id, name, icon, parentId)` → czy coś zapisano: pole równe zapisanemu co do znaku → bez zmiany; rodzic — pierwszy
    poziom, nie ona sama; **aktywność z podrzędnymi nie dostaje rodzica**; `created_at`, `legacy_id`, `is_selectable` i łącza spotkań
    nigdy (D3 = a).
  - `mergeActivity(db, sourceId, targetId)` → `MergeSnapshot`: odmowa przy tej samej, nieistniejącej i przy źródle z podrzędnymi. Dla
    każdego spotkania ze źródłem nowa lista: cel w miejscu źródła albo — gdy cel już jest — źródło wypada; przy D2 = a rodzic celu zaraz za
    celem, jeśli go nie ma; `position` 0, 1, 2… bez dziur; wiersze spotkania przepisane (klucz spotkanie + aktywność, bez `UNIQUE` na
    miejscu); `meetings.updated_at` = teraz; na końcu wiersz źródła usunięty. Migawka: wiersz źródła (z `legacy_id`, ikoną, rodzicem,
    `is_selectable`, `created_at`), poprzednie łącza każdego dotkniętego spotkania i jego `updated_at`. `restoreMerge(snapshot)` wstawia je
    dokładnie (ten sam `id`); `updated_at` wraca, jeśli od scalenia nikt go nie zmienił (wzór `notes.dart`); odmowa bez zapisu, gdy cel
    albo spotkanie zniknęły.
  - `deleteActivity(db, id)` → `ActivitySnapshot` (D1 = a: odmowa przy łączach ze spotkaniami i przy podrzędnych) · `restoreActivity` —
    ten sam `id`.
  - **Odcisk po każdym „Cofnij” = odcisk przed zmianą** (wzór `deletion.dart`, `group_writer.dart`; ADR-022 Grobinga).
- **Nazwa na „Nowym spotkaniu”** — `_checkAgainstJournal` w `meeting_writer.dart` i `activityNamed` sprawdzają wszystkie aktywności;
  `suggestions.dart` czyta nazwy spoza „do wyboru” tylko do tego sprawdzenia (podpowiedzi bez zmian).
- **Grupa** — `renameGroup` w `group_writer.dart` staje się `updateGroup(db, id, name, icon)` (D5 = a): ikona nietknięta → bez zmiany;
  wybór „bez ikony” = pusta kolumna; reszta reguł #G8 bez zmian. `createGroup` przyjmuje ikonę.
- **Ekrany** — `lib/app/activities_screen.dart` (#A1–#A5, #A11), `lib/app/activity_sheets.dart` (#A6, #A7, #A9, okno #A10),
  `lib/app/activity_merge_screen.dart` (#A8), `lib/app/icon_grid.dart` (siatka w grupach dla #A7 i #G8a; 6 w rzędzie, 4 przy dużym
  tekście); zmiany: `start_screen.dart` (pozycja menu, D6), `friendsheet_app.dart` (wejście `activitiesScreen`), `new_meeting_screen.dart`
  (kółka aktywności i grup), `meeting_screen.dart` (#P5), `group_screen.dart` (#G2), `groups_screen.dart` (#GL3), `person_screen.dart`
  (#R8), `group_sheets.dart` (#G8a). Okna, pasek „Cofnij” — istniejący `undo_bar.dart`.
- **Wymyślona kopia** (`tool/write_fake_copy.dart`, także `--showcase`) dostaje **klucze ikon starej** zamiast nazw ikon Material (dziś
  `park`, `sports_soccer`… — mapa ich nie zna), drzewo z rodzinami, aktywność bez spotkań i grupę z kluczem ikony. Nazwy tylko z rdzeni
  Wymyśl-, Zmyśl-, Testow-, Przykład- albo zwykłe słowa („Kawa”, „Spacer”).
- **Strażnik importu** — kod bez zmian: odcisk w `import.json` liczy wszystkie tabele; dochodzą testy.
- **Bez nowych bibliotek, uprawnień, plików obrazów i zmiany schematu.** D1 = (b) albo D3 = (b) dokładają przepisywanie spotkań przy usuwaniu
  i przy zmianie nadrzędnej — wtedy plan wraca na stop z tą częścią.

### Steps
0. **Falsyfikator** (`dev`, przed resztą): (1) test `mergeActivity` na bazie z sześcioma spotkaniami: cel już jest · celu nie ma · cel
   podrzędny bez rodzica w spotkaniu (D2) · dziecko scalone w swojego rodzica · spotkanie z jedną aktywnością — po scaleniu: spotkania celu
   = suma, żadne spotkanie bez aktywności, miejsca bez dziur, źródło znika; „Cofnij” → **ten sam odcisk**; (2) test mapy: 52 klucze → 52
   różne ikony, każda z polską etykietą; (3) emulator: kafelki „Nowego spotkania” z ikoną 16 dp na kółku 28 dp i siatka ikon w arkuszu na
   360 dp przy tekście 100 % i 200 % — zrzuty. Ikona nieczytelna na kafelku → `ui` decyduje o rozmiarze, zanim reszta.
1. **`dev`:** `lib/activities/` (ikony, drzewo, szukanie, zapis), paleta w `theme.dart`, nazwa na „Nowym spotkaniu”, `updateGroup`.
2. **`dev`:** ekrany [[aktywnosci]] i siatka ikon; zmiany w „Nowym spotkaniu”, szczegółach spotkania, grupie, liście grup, osobie, arkuszu
   grupy, menu startu; `write_fake_copy.dart`.
3. **`dev`:** `tool/activity_check.dart` — bramka na prawdziwej kopii (niżej) i jego test na wymyślonej kopii w `test/tool/`.
4. **`qa`:** testy, emulator, przegląd `ui` jako subagent, bramka na prawdziwej kopii, stop #2.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 drzewo | testy `readActivityTree`: kolejność polska z remisem po `id`, dzieci pod rodzicem, liczby spotkań i podrzędnych, aktywność spoza „do wyboru” obecna · testy `searchActivityTree` (rodzic trafiony → bez dzieci; dziecko → rodzic i trafione; ogonki i wielkość liter; nic) · test widżetu #A2–#A5 |
| 2 dodawanie | testy `createActivity`: obcięcie, pusta i 51 znaków odrzucone, powtórzona (wielkość liter, ogonki, także spoza „do wyboru”) odrzucona, rodzic podrzędny odrzucony, `is_selectable` = prawda, bez `legacy_id`; **każdy inny wiersz bez zmian** · test „Nowego spotkania”: nowa aktywność o nazwie aktywności spoza „do wyboru” odrzucona, wiersz nieaktywny · test widżetu #A7: „Taka aktywność już jest.”, przycisk wyłączony |
| 3 poprawka | testy `updateActivity`: bez zmiany nic nie pisze, nietknięta nazwa z importu (spacje) zostaje, aktywność z podrzędnymi bez rodzica, ona sama jako rodzic odrzucona, spotkania i ich `updated_at` nietknięte (D3 = a) · test widżetu: #A7 bez „Należy do” przy aktywności z podrzędnymi |
| 4 scalanie | testy z kroku 0 i: odmowa przy źródle z podrzędnymi, przy tej samej; błąd w połowie (`afterStep`) → ten sam odcisk; „Cofnij” po zmianie spotkania w międzyczasie nie cofa jego `updated_at` · test widżetu: #A8 bez źródła, #A9 liczby („12 spotkań”, „3 z nich już mają”), pasek z „Cofnij” |
| 5 usuwanie | testy `deleteActivity`/`restoreActivity` (D1 = a): odmowa przy spotkaniach i podrzędnych, aktywność z importu wraca z `legacy_id`, ikoną, rodzicem i `created_at` — **ten sam odcisk** · test widżetu: #A6 wyłączone „Usuń” z powodem, okno #A10 |
| 6 ikony | test mapy (krok 0) · test: klucz nieznany i pusty → „inna”, grupa bez klucza → `groups_rounded` · testy widżetów „Nowego spotkania”, szczegółów spotkania, grupy, listy grup i osoby: ikona z klucza zamiast litery |
| 7 kolory | `theme_test`: każdy kolor `activityDiscs` ≥ 4,5:1 z bielą · test `activityDiscOf` według D4 (K-b: dziecko = kolor rodzica) |
| 8 ponowny import | testy: po dodaniu, poprawce (nazwa, ikona, rodzic), scaleniu, usunięciu aktywności i zmianie ikony grupy import odmawia i nic nie zmienia; po „Cofnij” scalenia i usunięcia przechodzi |
| 9 bramka „Dotyka danych” | `tool/activity_check.dart` na prawdziwej kopii — niżej |
| 10 wygląd i dostępność | `expectTouchAndContrast` na drzewie, arkuszach #A6, #A7, #A9, ekranie #A8 i arkuszu grupy w obu trybach · emulator: tekst 200 % (siatka 4 w rzędzie), drzewo dostępności („Bieganie, w: Sport, 48 spotkań, przycisk”, „Ikona: rower, wybrana”), pasek „Cofnij” przy TalkBacku |

### When the task touches data
- **Przerwanie w połowie** (zabicie aplikacji, błąd bazy): każda operacja i każde „Cofnij” to **jedna transakcja SQLite** — scalenie
  przepisuje łącza wszystkich spotkań źródła i usuwa źródło razem albo wcale. **Zabicie aplikacji w czasie paska „Cofnij”** gubi migawkę (jest
  w pamięci) — scalenie zostaje; odzysk przez „Odtwórz z kopii” (30 dni, [[ISSUE-007-restore]]). Arkusz przed zapisem nie przeżywa
  zabicia — nic się nie zapisało.
- **Schemat:** bez zmian — bez migracji i migawki.
- **Prawdziwa kopia** (bramka): `tool/activity_check.dart <kopia>` na tym komputerze, kodem aplikacji, z bazą **w pamięci** (jak
  `tool/pair_group_check.dart`) — żaden plik z danymi nie powstaje. Sprawdza: import → odcisk zgodny z oczekiwanym · **każda aktywność,
  którą da się scalić, scalona w dwa cele** (aktywność obecna w części jej spotkań i podrzędna innej rodziny, D2) → za każdym razem spotkania
  celu = suma, żadne spotkanie bez aktywności, miejsca bez dziur, reszta tabel bez zmian, a po „Cofnij” **ten sam odcisk** · **każda, którą
  da się usunąć, usunięta i przywrócona → ten sam odcisk** · na próbce: dodanie nadrzędnej i podrzędnej, poprawka nazwy, ikony i rodzica,
  ikona grupy → tylko własny wiersz; powtórzona nazwa i rodzic dla aktywności z podrzędnymi odrzucone bez zmian · strażnik: po każdym
  rodzaju zmiany import tej samej kopii odmawia, a baza zostaje bez zmian; po „Cofnij” przechodzi · **liczby:** nadrzędne, podrzędne,
  spoza „do wyboru”, bez spotkań, klucze ikon nieznane mapie (aktywności i grupy), powtórzone nazwy. **Wypisuje tylko liczby, odciski
  i „OK / NIEZGODNE”** (`personal-data.md`) — wynik trafia do *Verification*. Bez emulatora z prawdziwymi danymi.

### Verification steps
**Agent na emulatorze** (wymyślona kopia `--showcase` wczytana przez „Stan danych”): `flutter test`, `flutter analyze`, `dart format` ·
krok 0 · start → ⋮ → „Aktywności”, z licznikiem dotknięć · szukanie · nowa podrzędna z ikoną, powtórzona nazwa · poprawka nazwy, ikony
i nadrzędnej · scalenie z podsumowaniem i „Cofnij” · usunięcie aktywności bez spotkań z „Cofnij”, wyłączone „Usuń” przy innej · „Nowe
spotkanie”: ikony, kolor rodziny, nowa aktywność o zajętej nazwie · szczegóły spotkania · grupa: ikona z importu, zmiana ikony · import po
zmianie: odmowa, liczby bez zmian · zrzuty drzewa, arkuszy, scalania, okna, „Nowego spotkania”, szczegółów i grupy — w jasnym i ciemnym ·
tekst 200 % · drzewo dostępności · `aapt` na wydaniu: bez `INTERNET` · `logcat`: bez danych · przegląd `ui` jako subagent ·
**`tool/activity_check.dart` na prawdziwej kopii** — same liczby.

**Autor: odczucie** (stop #2, najwyżej trzy):
1. **Przepływ:** na emulatorze połącz wymyśloną „Kawa na mieście” z „Kawa”, sprawdź podsumowanie i cofnij.
2. **Tempo:** dodaj podrzędną z ikoną — czy ikonę znajdujesz w siatce bez szukania po całej?
3. **Wygląd:** „Nowe spotkanie” i drzewo z ikonami w jasnym i ciemnym — czy każda ikona mówi to, co stara?

### Closing (docs)
- **Kod:** `lib/activities/`, `lib/app/` (`activities_screen.dart`, `activity_sheets.dart`, `activity_merge_screen.dart`, `icon_grid.dart`,
  `theme.dart`, `choice_tile.dart`, `start_screen.dart`, `friendsheet_app.dart`, `new_meeting_screen.dart`, `meeting_screen.dart`,
  `group_screen.dart`, `groups_screen.dart`, `group_sheets.dart`, `person_screen.dart`), `lib/meetings/` (`meeting_writer.dart`,
  `search.dart`, `suggestions.dart`, `meeting_details.dart`), `lib/groups/group_writer.dart`, `tool/activity_check.dart`,
  `tool/write_fake_copy.dart`, testy.
- **Vault:** ten plik · `BACKLOG.md` (status) · `CURRENT_STATE.md` (*Until the switch*: aktywności i ikona grupy też zatrzymują wczytanie
  kopii) · [[aktywnosci]] (nowy; warianty po stopie #1 jako zapis), [[nowe-spotkanie]], [[spotkanie]], [[grupa]], [[lista-grup]], [[osoba]],
  [[ekran-startowy]] · [[style]] (*kolory aktywności* w kodzie: 12 kolorów i pomiar; *Icons*: aktywności i grupy z mapy) · [[data-model]]
  (*Rules that are not tables*: ścieżka zapisu aktywności, scalanie, usuwanie, ikona grupy, nazwa na „Nowym spotkaniu”) · `DOC_MAP.md`
  (nowy plik w `05_DESIGN/`).
- **Poza gitem:** makieta już w `_prototypy/aktywnosci/` — nic do przenoszenia.
- **`friendsheet-agents`:** skill `pm` — w zdaniu o odmowie wczytania kopii dopisać aktywności i ikonę grupy.

### What this plan does not give
Statystyk aktywności (ISSUE-016) · przełącznika „do wyboru przy spotkaniu” · obrazków ikon ze starej · ręcznej kolejności i trzeciego
poziomu · przepisywania spotkań przy zmianie nadrzędnej (D3 = a) · ekranu jednej aktywności z jej spotkaniami · nowych kolorów osób ·
odświeżenia zrzutów w README · ekranu na Twoim telefonie (ISSUE-022).

## Dev report
> `dev`, 2026-12-18 (auto-flow, po stopie #1). Flutter 3.41.1 (przypięty, zgodny). `flutter analyze` — czysto; `dart format` — bez zmian;
> istniejący `flutter test` — wszystkie przechodzą (pełny przebieg: 796 + 1 test twardych spacji złapał moją zmienną `a` — poprawione,
> przechodzi). **Nowych testów nie pisałem** — to `qa` (także test narzędzia bramki w `test/tool/`).

### Step 0 — falsyfikator
1. **Scalanie** (jednorazowy skrypt na wymyślonej bazie w pamięci, skasowany po przebiegu): cel już jest · celu nie ma · cel podrzędny
   bez rodzica w spotkaniu (rodzic dopisany zaraz za celem) · dziecko w swojego rodzica · spotkanie z jedną aktywnością — spotkania celu =
   suma, żadne bez aktywności, miejsca bez dziur, źródło znika, `updated_at` = teraz tylko w dotkniętych; odmowy (rodzic z podrzędnymi,
   ta sama, nieistniejąca) i przerwanie w połowie → ten sam odcisk; „Cofnij” → **ten sam odcisk**; „Cofnij” po zmianie spotkania
   w międzyczasie nie cofa nowszego `updated_at`. **26 z 26.**
2. **Mapa:** 52 klucze, 52 różne nazwy ikon, każda z polską etykietą.
3. **Emulator (Medium Phone API 36.1, 411 dp):** ikony 16 dp na kółku 28 dp na kafelkach „Nowego spotkania” czytelne (zrzut); siatka
   w arkuszu: 6 w rzędzie przy 100 %, 4 w rzędzie przy 200 %, nagłówki grup się mieszczą. **Przy okazji wyszło:** `terrain` i `landscape`
   w kroju zaokrąglonym wyglądają prawie tak samo → odstępstwo 1 niżej.

### What was built
- **Dane, bez Fluttera:** `lib/activities/activity_keys.dart` (52 klucze, etykiety czytnika, grupy siatki) · `activity_tree.dart`
  (`readActivityTree`, `searchActivityTree` — reguła starej, `previewMerge` dla #A9) · `activity_writer.dart` (`createActivity`,
  `updateActivity`, `mergeActivity`/`restoreMerge`, `deleteActivity`/`restoreActivity`, `activityNameTaken`; każda operacja jedna
  transakcja, `afterStep` do testów).
- **Nazwa na „Nowym spotkaniu”:** `_checkAgainstJournal` sprawdza wszystkie aktywności; `SuggestionData.otherActivityNames` (nazwy spoza
  „do wyboru”) → nieaktywny wiersz „„…” jest już w drzewie, ale nie do wyboru”.
- **Klucz ikony w odczytach:** `ActivityOption`, `StoredActivity`, `GroupOption`, `GroupRow`, `GroupDetails`, `PersonGroup` (+ zapytania).
- **Grupa (D5 = a):** `createGroup(…, icon:)`, nowe `updateGroup(db, id, name, icon:)`; `renameGroup` zostaje jako nakładka (odstępstwo 5).
- **Wygląd:** `FriendsheetPalette.activityDiscs` (12 kolorów z pomiaru) i `activityDiscOf(id, parentId)` (K-b); `IconDisc` przyjmuje
  kolor; `lib/app/activity_icons.dart` (klucz → `Icons.*_rounded`, `ActivityDisc`, `GroupDisc`); `icon_grid.dart` (#A7, #G8a).
- **Ekrany:** `activities_screen.dart` (#A1–#A5, #A10, #A11), `activity_sheets.dart` (#A6, #A7), `activity_merge_screen.dart` (#A8, #A9);
  menu ⋮ startu (D6), wejście w `friendsheet_app.dart`; ikony zamiast liter w `new_meeting_screen.dart` (#7, #9, skróty grup) i
  `meeting_screen.dart` (#P5); ikona grupy w `group_screen.dart`, `groups_screen.dart`, `person_screen.dart`; #G8a w `group_sheets.dart`.
- **Bramka:** `tool/activity_check.dart` (*When the task touches data*). Na wymyślonych kopiach: pokazowa — 13 scaleń, 1 usunięcie,
  wszystko OK; pełna (rozmiar prawdziwej: 67 aktywności, 1029 spotkań) — 108 scaleń w 13,5 s, wszystko OK. **Na prawdziwej kopii nie
  uruchamiałem** — to `qa`.
- **Wymyślona kopia** (`tool/write_fake_copy.dart`): klucze ikon starej zamiast nazw Material; pokazowa — rodziny „Jedzenie i picie”,
  „Sport”, „Wyjścia” (nie do wyboru), „Kawa na mieście” do scalenia, „Wymyślona gra” do usunięcia; grupy z kluczem `party` i bez klucza.

### Deviations from the plan and the spec
1. **`mountain2` → `hiking` (wędrówka), nie `landscape`** — na emulatorze `landscape` i `terrain` wyglądały prawie tak samo; etykieta
   zostaje „góry”. Tabela w [[aktywnosci]] → *Icons* i makieta mówią `landscape` — do poprawki przez `ui` w przeglądzie.
2. **Grupa z kluczem nieznanym mapie → ikona grupy**, nie „inna” (#G2, #GL3): „inna” to zastępstwo dla aktywności; stara pokazywała ikonę
   grupy przy grupie bez ikony.
3. **Okno #A10: „Zostaw” · „Usuń” w akcencie**, nie „Anuluj” · „Usuń” w kolorze błędu — wzór okien usunięcia spotkania i grupy (P-e).
4. **„Aktywności” w menu ⋮ bez ikony** — pozostałe pozycje menu nie mają ikon (ekran startowy → *Navigation* mówi `category_rounded`).
5. **`renameGroup` zostaje** jako nakładka na `updateGroup` (używa jej bramka ISSUE-013 i jej testy) — zamiast zmiany nazwy funkcji.
6. **Rodzic-nagłówek przy szukaniu** (#A5, Search rules) też otwiera swój arkusz po dotknięciu — bez liczb, ale nie martwy wiersz.
7. **Kolor podglądu nowej rzeczy:** aktywność — według następnego numeru (największy + 1; po usunięciach baza może dać inny); nowa grupa —
   kolor pierwszy z ośmiu, bo jej numeru jeszcze nie ma. Po zapisie kolor może się różnić od podglądu.
8. **Gramatyka #A9:** „Jej 2 spotkania dostaną”, „Jej 12 spotkań dostanie” (odmiana czasownika jak rzeczownika).
9. **Linia drzewa** (#A5) rozciąga się na całą wysokość wiersza — przy 200 % miała przerwy (zrzut przed i po).

### Checked on the emulator (made-up copy `--showcase`, wczytana przez „Stan danych”: 17 z 17 liczb zgodnych)
Start → ⋮ → „Aktywności” (2 dotknięcia) · drzewo: rodziny w jednym kolorze, linia drzewa, „Wyjścia” z dopiskiem · arkusz #A6: wyłączone
„Usuń” z powodem („Jest w 2 spotkaniach — połącz ją z inną.”), rodzic bez „Połącz” · scalenie „Kawa na mieście” → „Kawa”: podsumowanie
(„1 z nich już ma „Kawa””), po zapisie „Kawa” 4 spotkania (3 + 2 − 1), „Cofnij” → 3 i 2 · poprawka ikony → „Zapisano zmiany.” · „Nowa” z
„KAWA” → „Taka aktywność już jest.”, przycisk wyłączony · usunięcie „Wymyślona gra” z oknem, „Cofnij” · „Dodaj podrzędną” pod „Sport” →
„Dodano „Rolki”.” · „Nowe spotkanie”: ikony na kafelkach „Częste”, wpisanie nazwy aktywności spoza „do wyboru” → nieaktywny wiersz ·
grupa z ikoną z importu (impreza), grupa bez klucza (ikona grupy), „Popraw grupę” z siatką, zapis samej ikony → „Zapisano zmiany.” ·
tryb ciemny (drzewo, lista grup, grupa, arkusz) · tekst 200 % (drzewo, siatka 4 w rzędzie). Zrzuty w katalogu sesji (poza repo).

### Not done — for `qa`
- **Testy** każdego warunku według *AC → evidence* i test `tool/activity_check.dart` na wymyślonej kopii.
- **Bramka na prawdziwej kopii** (`dart run tool/activity_check.dart <kopia>`) — same liczby.
- **Pomiar czasu klatki w buildzie profile** — nie robiłem: zmienione listy mają ok. 70 wierszy, lista spotkań bez zmian.
- **Fokus z klawiatury na ikonach siatki** — komórka ma nakładkę `InkResponse`, bez ramki 3 dp jak kafelek wyboru ([[style]] → *Known
  gaps*); do oceny w przeglądzie `ui`.
- **TalkBack na głos** i drzewo dostępności (etykiety są: „Kawa, w: Jedzenie i picie, 3 spotkania”, „Ikona: kawa”).
- Odmowa wczytania kopii po zmianie na emulatorze (w narzędziu bramki — sprawdzona kodem aplikacji).

## Verification
> `qa`, 2026-12-18. Flutter 3.41.1. **`flutter test` — 858 z 858** (przed zadaniem 797; doszło 61); `flutter analyze` — czysto;
> `dart format` — bez zmian. Przegląd `ui` (subagent bez historii) przed stopem #2: 6 usterek → `dev` poprawił → testy na każdą.
> Odstępstwa 1–9 z *Dev report* przyjęte i dopisane przez `ui` do [[aktywnosci]], [[ekran-startowy]], [[grupa]].

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 drzewo | `test/activities/activity_tree_test.dart`: polska kolejność („Lody” < „Lody ” < „Łowy”, „Żagle” na końcu, remis po `id`), dzieci pod rodzicem, liczby spotkań i podrzędnych, aktywność spoza „do wyboru” na liście, trzeci poziom z importu nie ginie · szukanie według reguły starej (rodzic sam; dziecko pod rodzicem-nagłówkiem; ogonki i wielkość liter; nic) · `activities_screen_test`: etykiety czytnika wierszy, „1 wynik”, „Nic nie pasuje do „…”.”, pusty stan |
| 2 dodawanie | `activity_writer_test`: obcięcie, `is_selectable` = prawda, bez `legacy_id`, `created_at` = teraz, domyślnie „inna” i pierwszy poziom, **tylko własny wiersz**; odrzucone bez zapisu: puste, 51 jednostek, powtórzona nazwa (także spoza „do wyboru”, inna wielkość liter i ogonki), podrzędna jako rodzic, brak rodzica, nieznana ikona · „Nowe spotkanie”: nazwa aktywności spoza „do wyboru” odrzucona przy zapisie (`saveNewMeeting`), wiersz nieaktywny „„Jedzenie” jest już w drzewie, ale nie do wyboru” (nazwa z drzewa, U6) · `activities_screen_test`: „Taka aktywność już jest.”, przycisk wyłączony; dodanie podrzędnej z ikoną → wiersz w bazie |
| 3 poprawka | `activity_writer_test`: bez zmiany nic nie pisze; nazwa z importu ze spacjami zostaje co do znaku; zmiana nadrzędnej → tylko `parent_id`, łącza i `updated_at` spotkań bez zmian (D3 = a); odrzucone bez zapisu: cudza nazwa, rodzic dla aktywności z podrzędnymi, ona sama i podrzędna jako rodzic, nowa nieznana ikona · ekran: „Ma podrzędne, więc zostaje na pierwszym poziomie.”, „Jej spotkania zostaną, jak są.”, pole aktywne od razu (U4) |
| 4 scalanie | `activity_writer_test` (krok 0 jako testy): cel na miejscu źródła; gdzie cel już jest, źródło znika; rodzic celu zaraz za nim (D2 = a); dziecko w swojego rodzica; źródło samo w spotkaniu → spotkanie zostaje z aktywnością; **spotkania celu = suma**, miejsca 0, 1, 2…, `updated_at` = teraz tylko w dotkniętych; odmowy bez zapisu; przerwanie w połowie (dwa miejsca) → ten sam odcisk; **„Cofnij” → ten sam odcisk**; „Cofnij” nie cofa nowszego `updated_at`; zajęte `id` → odmowa bez zapisu · `previewMerge` = to, co robi scalenie · ekran: wybór celu bez źródła, podsumowanie („dostaną / dostanie”, „1 z nich już ma”, „Spotkanie dostanie też „Gry”, jeśli jej nie ma.” — U5), pasek, „Cofnij” → ten sam odcisk |
| 5 usuwanie | `activity_writer_test`: tylko bez spotkań i podrzędnych (D1 = a); „Cofnij” → to samo `id`, `legacy_id`, ikona, rodzic, `created_at`, **ten sam odcisk**; odmowy bez zapisu; zajęte `id` → odmowa · ekran: wyłączone „Usuń” z powodem („Jest w 2 spotkaniach — połącz ją z inną.”, „Jest w 3 spotkaniach i ma podrzędne.”), okno #A10, pasek, „Cofnij” → ten sam odcisk |
| 6 ikony | `activity_icons_test`: 52 klucze = 51 starej + `category`, 52 różne ikony (także sześć par), etykiety po polsku, nieznany i pusty → „inna”, grupa bez klucza i z nieznanym → ikona grupy · `activity_icons_on_screens_test`: ikona na „Częstych” i w podpowiedziach „Nowego spotkania”, w szczegółach spotkania (#P5), na liście grup, w grupie, przy osobie (#R8); #G8a zapisuje ikonę grupy; grupa bez klucza — ikona grupy · `group_icon_test`: `createGroup`/`updateGroup` z ikoną, „bez ikony” = pusto, nieznana nowa odrzucona, nieznana z importu może zostać |
| 7 kolory | `activity_icons_test`: 12 kolorów, każdy ≥ 4,5:1 z bielą (najciaśniej 4,64), bez `#B85A0B`; K-b — dziecko w kolorze rodzica, 12 kolejnych rodziców = 12 kolorów · przegląd `ui`: kontrast z tokenów (obrys wybranego 3,57 / 7,30; ✓ na plakietce 3,57 / 7,30) |
| 8 ponowny import | `activity_writer_test` na zaimportowanej kopii pokazowej: odmowa i nic się nie zmienia po dodaniu (wpis spoza kopii), poprawce nazwy, ikony, nadrzędnej, scaleniu, usunięciu i zmianie ikony grupy; po „Cofnij” scalenia i usunięcia import przechodzi |
| 9 bramka „Dotyka danych” | `tool/activity_check.dart` na prawdziwej kopii — niżej; test skryptu na dwóch wymyślonych kopiach: wszystkie „OK” i **w wyniku nie ma ani jednego tekstu kopii** (`test/tool/activity_check_test.dart`) |
| 10 wygląd i dostępność | `expectTouchAndContrast` (cele ≥ 48 dp, etykiety, kontrast, każdy przycisk ma akcję) na drzewie (jasny, ciemny), arkuszu #A6, arkuszu #A7 z siatką, ekranie #A8 i podsumowaniu #A9 · 200 %: drzewo i arkusz z siatką bez przelania · obrys wybranej ikony 3 dp, 2 dp od kółka (U1) i ramka fokusu z klawiatury w kolorze tekstu (U2) — test · etykieta czytnika „nie do wyboru” także przy podrzędnej (U3) · emulator: jasny, ciemny, 200 % (zrzuty) · pasek „Cofnij” przy usłudze dostępności nie znika sam (emulator) |

### Data gate — real copy
`dart run tool/activity_check.dart <kopia z 2026-12-14>` na tym komputerze, baza w pamięci, wynik **exit 0**; skrypt wypisuje same liczby:
- odcisk po imporcie **`a27902c2d1f15ef1`** — zgodny z odciskiem tej kopii; aktywności **67** (jak RECON): pierwszy poziom 13, podrzędne
  54, nadrzędne z podrzędnymi 9, nie do wyboru 0, bez spotkań 1; drzewo ma dwa poziomy; spotkań bez aktywności 0; miejsca bez dziur;
- **klucze ikon: 43 różne, nieznanych mapie 0** (aktywności i grupy) — żadna nie pokaże „inna”; powtórzonych nazw 0;
- **112 scaleń** (58 źródeł, każde w dwa cele; 1082 spotkania dostały rodzica celu — D2): spotkania celu = suma 112 z 112, żadne spotkanie
  bez aktywności 112 z 112, miejsca bez dziur 112 z 112, źródło znika i reszta bez zmian 112 z 112, **„Cofnij” → ten sam odcisk 112 z 112**
  (15,1 s);
- **usunięte i przywrócone: 1** (jedyna bez spotkań i podrzędnych) — tylko ten wiersz, ten sam odcisk; aktywność ze spotkaniami odrzucona;
- próbki: poprawka bez zmiany nic nie pisze; nazwa, ikona, nadrzędna i ikona grupy — każda tylko swoja kolumna; powtórzona nazwa
  i nadrzędna dla aktywności z podrzędnymi odrzucone bez zmian; dodanie nadrzędnej i podrzędnej — tylko ich wiersze;
- strażnik: import odmawia po scaleniu, usunięciu, poprawce nazwy, zmianie ikony grupy i dodaniu (wpisy spoza kopii) i niczego nie
  zmienia; po „Cofnij” scalenia i usunięcia przechodzi;
- **plik kopii nietknięty** (SHA-256 przed i po).
- Przerwanie w połowie: każda operacja to jedna transakcja — test z przerwaniem po zapisie spotkania i przed usunięciem źródła → ten sam
  odcisk. Schemat bez zmian (bez migracji). Kopia zapasowa i odtworzenie — bez zmian w formacie.
- `qa` poprawił samo narzędzie (nie aplikację): próbka „aktywność z podrzędnymi nie dostaje nadrzędnej” brała listę sprzed próbki „zmiana
  nadrzędnej” i na małej kopii trafiała w aktywność, która już nie miała dzieci. Przebieg na prawdziwej kopii — po tej poprawce. Poprawki
  z przeglądu `ui` nie ruszają zapisu (`activityNameTaken` → wspólne `activityNameMatch`, ta sama reguła).
- Do wiadomości autora: **13 nadrzędnych przy 12 kolorach** — przy K-b dwie rodziny będą miały ten sam kolor (nazwa i ikona obok).

### Privacy and safety
- W zmianach tylko wymyślone osoby, grupy i zwykłe słowa jako aktywności; zrzuty z wymyślonej kopii.
- `aapt` na wydaniu: **bez `INTERNET`** — `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` (WorkManager,
  jak wcześniej); rozmiar wydania 59,8 MB (przy ISSUE-013 59,4 MB).
- `adb logcat -d` po przejściu wszystkich ekranów: 82 054 linii, wymyślone imiona i nazwy aktywności 0 razy (jedno trafienie „Kawa”
  to „Kawase” w linii systemowego SurfaceFlingera).

### Review `ui` — fixed before stop #2
U1 obrys wybranej ikony 1 → 2 dp od kółka · U2 fokus z klawiatury na ikonie: ramka 3 dp w kolorze tekstu (było: sama nakładka 1,11:1) ·
U3 „nie do wyboru” w etykiecie czytnika podrzędnej · U4 pole nazwy aktywne od razu przy poprawce · U5 „5 z nich już ma”, „Spotkanie
dostanie też „…”, jeśli jej nie ma.” · U6 wiersz „jest już w drzewie” podaje nazwę z drzewa, nie wpisany tekst.

### Stop #2 — author (2026-12-18)
Emulator, wymyślona kopia `--showcase`. Odpowiedź autora na trzy kroki: **„ok”**.
1. Przepływ (scalenie „Kawa na mieście” → „Kawa”, podsumowanie, „Cofnij”) — ok.
2. Tempo (podrzędna pod „Sport” z ikoną z grupy w siatce) — ok.
3. Wygląd (drzewo i „Nowe spotkanie” z ikonami, w tym pięć najsłabszych: taniec, święta, superbohater, elegancko, sauna) — ok.

### Not checked live
- TalkBack na głos (sprawdzone drzewo dostępności i etykiety w testach, nie mowa) — do sprawdzenia po instalacji (ISSUE-022).
- Klawiatura fizyczna na telefonie (ramka fokusu sprawdzona testem) — ISSUE-022.
- Ekran 360 dp i tekst 200 % na 360 dp (zrzuty z 411 dp; testy na szerokości telefonu testowego) — ISSUE-022.
- Długa nazwa źródła w tytule #A8 (jedna linia, ucina się razem z „z…”) — nie mierzone; uwaga z przeglądu `ui`.
- Pomiar czasu klatki w buildzie profile — drzewo ma ok. 70 wierszy, lista spotkań bez zmian.
- Wygląd na telefonie autora — ISSUE-022.
