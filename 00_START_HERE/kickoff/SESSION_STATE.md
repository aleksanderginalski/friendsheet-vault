---
title: "Friendsheet — Session State"
type: session-state
status: active
track: 2
lifecycle: done
created: 2026-12-14
updated: 2026-12-19
---

# Session State

> Zapis planowania nowej wersji (NPG, tor 2: recon → evolve). Co w toku, mówi `CURRENT_STATE.md`.

## Decisions log
- **D-001 (2026-12-14, autor):** nowy cel — prywatny dziennik znajomości jednej osoby. Zastępuje canvas z kwietnia 2026. Odpowiedź na pytanie
  o dopasowanie: pomysł mieści się w aplikacji, ale wizja musiała się zmienić, więc zmieniła się pierwsza.
- **D-002 (autor):** osobna aplikacja obok starej, na fundamencie Grobinga. Stara i Firebase nietknięte co najmniej trzy miesiące po przejściu.
- **D-003 (autor):** telefon jedynym źródłem prawdy, bez Firebase.
- **D-004 (autor):** postać przewodnia zostaje — głowa jak pianka, zielone ciało — przerysowana na pixel art.
- **D-005 (autor):** potrzebne jest zestawienie wspólnych spotkań, nie pisanie wiadomości. Życzenia autor pisze sam.
- **D-006 (autor):** Friends-Questy odpadają, bo prawie nieużywane.
- **D-007 (autor):** widget urodzin na pulpicie; gotowy przed przejściem, bo zastępuje przypomnienia Buddy'ego.
- **D-008 (autor):** zakres, kolejność i sposób pracy jak w `PROJECT_BRIEF.md` („tak, zatwierdzam plan, zapisz go").
- **D-009 (agent, do zmiany na życzenie):** backlog dwupoziomowy — etap i zadanie, bez historyjek; szczegóły dalszych zadań pisze `planning`.
- **D-010 (agent, do zmiany na życzenie):** na start kopia w jednym pliku, z historią 30 dni; kopia zdjęć plik po pliku dopiero powyżej 500 MB.
- **D-011 (2026-12-14, autor):** aplikacja zostaje na GitHubie publicznie, jako portfolio; dane nigdy. Blokada danych przeniesiona z ISSUE-002 do
  ISSUE-001, żeby działała przed pierwszą publikacją.
- **D-012 (2026-12-15, autor, przy ISSUE-008):** cel postaci przewodniej — **model wyjściowy awatarów znajomych**, „jak Steve z Minecrafta”
  (awatary robi autor), w stylu osadników z Settlers II, do wizualizacji statystyk. Najpierw prototyp ISSUE-031 (wymyśleni znajomi w jednej
  statystyce), potem decyzja o zakresie briefu (*Should*: „ludek w pixel arcie”) i o stylu aplikacji (ISSUE-008). Powód: osiem rund szkiców
  maskotki nie trafiło, bo pytanie dotyczyło systemu awatarów, nie jednej postaci ([[kierunki]] → *End goal of the figure*). D-004 bez zmian
  do wyniku prototypu.
- **D-013 (2026-12-16, autor, przy ISSUE-031):** awatary znajomych w statystykach — **tak** (*„no i to jest super”* po rundzie 3). Baza —
  **własna postać** ok. 11 × 19 px, rysowana przez agenta według specyfikacji zmierzonej na osadnikach z Settlers II (rozmiar, kilkanaście
  kolorów, bez konturu, strój jako plama koloru, ciało wspólne + warstwy); grafika w całości własna, z gry ani piksela ([[awatary]]).
  Postać przewodnia (D-004) zostaje, **w tym samym stylu**: głowa-pianka jako wariant głowy bazy. Brief *Should*: „ludek w pixel arcie” →
  „awatary znajomych i ludek-pianka w stylu osadników”. Dalej: ISSUE-032 (8 kierunków, wzrost, sylwetka, fryzury, dodatki). Powód: gotowe
  bazy LPC („bulky”) i Widelands („dalej to nie to”) nie trafiły; trafiła postać narysowana według pomiaru wzoru.
- **D-014 (2026-12-16, autor, przy ISSUE-008):** styl aplikacji — **D „Pianka”, w stronę Duolingo, z pikselowymi awatarami jako akcentem**;
  awatary jako **popiersia** w chipie osoby (nie scena stojących postaci). Wytyczne: `05_DESIGN/brand/style.md`, wybór:
  [[kierunki]] → *Choice*. Przy tym autor: w „Kto” i „Co robiliście” wpisuje osoby i aktywności z palca, bo ostatnio widziani i częste
  rzadko pasują — wejście do ISSUE-009 (H2 przeliczone: 11 · 7 wobec 15 · 7 w starej). Powód: pytany przed nową rundą makiet, czy UI ma
  iść za awatarami (piksel, B), czy zostać czysty; wybrał czysty z akcentem.
- **D-015 (2026-12-18, autor, przy ISSUE-016):** statystyki to trzy karty starej aplikacji na **własnym ekranie**, a ekran główny czeka na
  **mapę więzi**: awatary znajomych wokół autora, odległość = suma wag spotkań, gromadki według aktywności albo grupy, lata przewijane jak
  film — ISSUE-025 zamiast „ostatnio widzianych”, po awatarach w aplikacji (ISSUE-033). Powód (autor, w skrócie): ekran tytułowy ma
  pokazywać znajomych według siły więzi, z przewijaniem lat; „może poczekać, ale warto mieć to zapisane” ([[ISSUE-016-statistics]] →
  *Out of Scope*).

## Open questions
- [ ] Czy w projekcie Firebase są konta innych osób — przed wyłączaniem czegokolwiek.
- [x] Z których statystyk autor naprawdę korzysta — najpóźniej przy ISSUE-016. **Odpowiedź (autor, 2026-12-18):** ze wszystkich trzech kart
  starej aplikacji, najczęściej z rozkładu interakcji (roczny i skumulowany) — zbudowane w [[ISSUE-016-statistics]] ([[RECON]], [[PROJECT_BRIEF]] §3).
- [x] Identyfikator i nazwa aplikacji — przy ISSUE-002. **Odpowiedź (autor, 2026-12-15, ISSUE-002 D1 i D2):** identyfikator
  `com.friendsheet.journal`, nazwa pod ikoną „Friendsheet 2” ([[ISSUE-002-code-repo]]). Odhaczone przy retro 1 (2026-12-16) — pytanie wisiało otwarte po decyzji.

## How to resume
`CURRENT_STATE.md` → `backlog/BACKLOG.md`. Po ISSUE-001: otwórz `Friendsheet.code-workspace` i uruchom `/pm`.
