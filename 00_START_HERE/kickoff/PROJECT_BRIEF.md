---
title: "Friendsheet — Project Brief (nowa wersja)"
type: project-brief
status: approved
created: 2026-12-14
updated: 2026-12-19
---

# Friendsheet — Project Brief

> Po co powstaje nowa wersja, co w niej jest i jak ją budujemy. **Zatwierdzony przez autora 2026-12-14** („tak, zatwierdzam plan, zapisz go").
> Stan zastany: [[RECON]]. Słowa autora: `GOAL.md`, tylko na jego komputerze. Kolejność prac: `backlog/BACKLOG.md`.
> Treść po polsku, nagłówki po angielsku — jak w Grobingu.

## 1. Why — the vision changed

status: approved

**Było** (kwiecień 2026): produkt dla wielu osób, abonament, problem pozyskania użytkowników.
**Jest:**

> **Prywatny dziennik znajomości jednej osoby. Spotkanie zapisujesz w minutę, a po latach szybko wracasz do tego, kto był, co się działo
> i jak to wyglądało.**

- **Ile kosztuje brak zmiany:** notatki z 64 spotkań do 2026-12-14 nie miały kopii poza chmurą i telefonem · zdjęcia leżą osobno od spotkań ·
  materiał do życzeń trzeba składać z pamięci.
- **Co ma przeżyć ten produkt:** dane — spotkania, notatki, ludzie, zdjęcia — w otwartym formacie, czytelnym bez aplikacji.

**Signal — po czym poznamy, że działa** (trzy miesiące po przejściu):
1. wszystkie spotkania są wpisywane w nowej aplikacji;
2. co najmniej połowa ma notatkę albo zdjęcie (dziś notatkę ma 61 ze 172);
3. życzenia na następne święta autor przygotowuje z telefonu.

## 2. Decision: a new app next to the old one

status: approved

- **Osobna aplikacja** z własnym identyfikatorem, obok starej. Nie przebudowa starego repo.
- **Dlaczego:** ok. 1/3 kodu wypada, warstwa danych jest do wymiany (23 pliki i 62 pliki testów dotykają Firebase), wygląd powstaje od nowa.
  Grobing ma gotową lokalną bazę, kopię z odtwarzaniem, zdjęcia i cofanie usunięcia.
- **Co bierzemy ze starej:** reguły (pary, ksywki, drzewo aktywności, wagi, tematy), nie ekrany.
- **Stara aplikacja i Firebase zostają nietknięte** co najmniej trzy miesiące po przejściu. Stara zostaje w sklepie jako portfolio.

## 3. Scope

status: approved

| | Co |
|---|---|
| **Must — przed przejściem** | import z kontrolą liczb · kopia i odtwarzanie · szybkie dodawanie spotkania · notatki · osoby, ksywki, pary, grupy, aktywności · tematy do rozmowy z pytaniem po spotkaniu · statystyki: trzy karty starej aplikacji — rozkład interakcji (roczny i skumulowany), podział aktywności, kto przy aktywności (zmiana autora 2026-12-18, [[ISSUE-016-statistics]]: korzysta ze wszystkich trzech, najczęściej z rozkładu; było: „proste podsumowanie roku”, a „pełne wykresy” w *Could*) · zdjęcia przy spotkaniu i osobie · wspólna historia, także do pokazania bez notatek · **widget urodzin** · tryb ciemny |
| **Should — po przejściu** | awatary znajomych w statystykach i ludek-pianka — pixel art w stylu osadników (zmiana autora 2026-12-16, D-013; było: „ludek w pixel arcie”) · MCP do odczytu |
| **Could — zaparkowane** | „tego dnia" · własny rytm znajomości · spotkanie ze zdjęć (pełne wykresy przeszły do *Must*, 2026-12-18) |
| **Won't** | Buddy i klucz OpenAI · kalendarz · udostępnianie między kontami · logowanie i Firebase · Friends-Questy · wersja angielska · pisanie wiadomości za autora |

**Czy Must dowozi wartość:** „w minutę" → szybkie dodawanie i notatki · „po latach wracasz" → wspólna historia · „jak to wyglądało" → zdjęcia.

### 3a. Core user journey
1. Wieczorem, tego samego dnia, autor dodaje spotkanie: kto, co, nazwa.
2. Dopisuje kilka słów albo zdjęcie — od razu albo następnego dnia.
3. Aplikacja pyta, co z otwartych tematów omówiono.
4. Widget przypomina o urodzinach; dotknięcie otwiera osobę i wspólną historię.
5. Przed świętami autor wybiera osobę, parę albo grupę i widzi wspólny rok.
6. Pokazuje tę historię innym — bez notatek.

### 3b. Birthday widget (dodany przez autora 2026-12-14)
- Dziś · nadchodzące do 7 dni · minione do 2 dni. Dotknięcie otwiera osobę. „Złożone" chowa wpis.
- Gdy nikt nie ma urodzin: ludek i data najbliższych. Bez powiadomień, chyba że autor o nie poprosi.
- Zastępuje przypomnienia Buddy'ego, dlatego jest gotowy **przed** przejściem.

### 3c. Shared story — czego nauczył prototyp
Lokalna strona na komputerze (poza repozytoriami, 2026-12-14) sprawdziła pomysł na prawdziwych danych:
- wybór „co najmniej N z M osób" jest potrzebny, bo większe grupy rzadko są w komplecie;
- dla pary i grupy liczą się tylko spotkania, na których byli wszyscy wybrani — chyba że autor ustawi inaczej;
- powtarzające się spotkania trzeba zwijać w jedno, inaczej zasłaniają resztę;
- najwięcej mówią notatki, a część z nich to prywatne żarty — **w trybie pokazywania są ukryte**.

## 4. Hypotheses

| # | Hipoteza | Jak ją obalić najtaniej |
|---|---|---|
| H1 | Import przenosi wszystko | liczby kontrolne i porównanie pole po polu na prawdziwej kopii (etap 1) |
| H2 | Dodanie spotkania da się zrobić szybciej niż w starej aplikacji | policzyć dotknięcia i czas w starej i na makiecie, **przed** budową ekranu (etap 2) |
| H3 | Jeden plik kopii wystarczy także ze zdjęciami | zmierzyć kopię z 243 zdjęciami; szacunek 0,1–0,17 GB (etap 3) |
| H4 | Autor będzie wracał do historii poza świętami | sygnał po trzech miesiącach; jeśli nie — „tego dnia" wychodzi z parkingu |

## How we build

status: approved

- **Jak w Grobingu:** jedno zadanie = jedna sesja; agenci `pm` → `ui` → `planning` → `dev` → `qa` → `docs` przekazują sobie pracę sami.
- **Dwa stopy autora:** zgoda na plan przed budową · sprawdzenie ekranu po testach (najwyżej trzy kroki odczucia).
- **Commit i wysłanie na GitHub** po checkliście, bez pytania. „Go" zostaje dla wszystkiego poza zwykłym pushem.
- **Stop zawsze, niezależnie od trybu:** ryzyko utraty danych · dane osobowe w repo · rozszerzenie zakresu · decyzja należąca do autora.
- **Backlog:** etap → zadanie. Bez osobnej warstwy historyjek: przy jednym użytkowniku ścieżka z 3a wystarcza. Szczegóły zadania pisze
  `planning` tuż przed budową; z góry rozpisany jest tylko etap 1.
- **Etap dojrzałości:** MVP. **DoR/DoD:** `00_START_HERE/DEFINITION_OF_DONE.md`.

## Security

status: approved

- **Repozytoria są publiczne — aplikacja jest też portfolio** (autor, 2026-12-14). Dane nigdy: blokada i przegląd plików **przed** pierwszym pushem.
- **Dane osobowe nigdy w repozytorium:** imiona, nazwy spotkań, notatki, zdjęcia, pliki kopii, klucze. Pilnuje tego blokada przed commitem
  (wzór: `family-data-guard` z Grobinga). Testy i makiety używają wymyślonych osób.
- **Kopia szyfrowana w telefonie**, zanim trafi na Dysk autora. Plik klucza i hasło trzyma autor.
- **Bez dostępu do internetu:** kopię wysyła aplikacja Dysku, więc Friendsheet nie potrzebuje tego uprawnienia. Wyjątek = decyzja autora.
- **MCP tylko do odczytu** i tylko lokalnie. Autor wie, że to, co Claude przeczyta (imiona i notatki), trafia do Anthropic.
- **Klucze administratora Firebase** są potrzebne do ostatniego importu; potem do wyłączenia. Nigdy w żadnym repozytorium.

## Architecture

status: approved

- **Telefon jest jedynym źródłem prawdy.** Flutter 3.41.1 (przypięty, wspólny z Grobingiem), SQLite przez `drift`, zdjęcia w prywatnym folderze.
- **Telefon → komputer:** zaszyfrowana kopia na Dysku. Czyta ją MCP. **Nie ma synchronizacji na żywo.**
- **Komputer → telefon:** tylko paczki do zatwierdzenia w telefonie (zdjęcia ze spisem). Nigdy ciche zapisy.
- **Kopia:** jeden plik jak w Grobingu **plus stany bazy z ostatnich 30 dni w środku**, bo plik Grobinga nadpisuje się i błąd mógłby zastąpić dobrą wersję.
- **Zdjęcia:** w aplikacji zmniejszone (2048 px), oryginały zostają tam, gdzie są. Zdjęć Google nie da się podlinkować na stałe.
- **Import wielokrotny:** można go powtarzać od zera dowolną liczbę razy, aż do ostatniego przy przejściu.
- **Dystrybucja:** Google Play, testy wewnętrzne, jak Grobing. Telefon z prawdziwymi danymi nigdy nie dostaje buildu z innym podpisem.

## 6. Non-technical
- Drugie miejsce dla kopii z 2026-12-14 — zrobione przez autora 2026-12-14.
- Dysk Google na komputerze — przed etapem 5.
- Daty urodzin — autor uzupełnia w starej aplikacji, import je przeniesie.

## What this plan does not give
Synchronizacji na żywo · wersji na iPhone'a · dostępu dla innych osób · danych z ostatnich godzin, jeśli telefon zginie przed kopią.
