---
title: "Friendsheet — Current State"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-18
---

# Current State

> Jedyne miejsce, które mówi, co jest w toku. Krótkie i zmienne.

## Maturity stage
MVP.

## In progress
Nic.

## Next
ISSUE-015 — tematy do rozmowy i pytanie po spotkaniu (z nim scalanie i podział tematów pary — D1 z [[ISSUE-013-pairs-groups]]). Bez
własnego pliku i zmienia ekrany, więc łańcuch zaczyna `planning` (plik zadania), potem `ui`.

## Recently done
- [[ISSUE-014-activities]] (2026-12-18) — aktywności: drzewo w dwóch poziomach z szukaniem (start → ⋮ → „Aktywności”), dodawanie
  i poprawka nazwy, ikony i nadrzędnej, scalanie z podsumowaniem i „Cofnij”, usuwanie tylko aktywności bez spotkań i podrzędnych (D1 = a).
  Ikony zamiast liter przy aktywnościach (52 klucze starej), 12 kolorów, podrzędne w kolorze nadrzędnej (K-b); ikona grupy z importu
  i do wyboru przy poprawce grupy. Bramka na prawdziwej kopii: 112 scaleń i 1 usunięcie przywrócone — ten sam odcisk; nieznanych kluczy
  ikon 0. 13 nadrzędnych przy 12 kolorach — dwie rodziny mają ten sam kolor.
- [[ISSUE-013-pairs-groups]] (2026-12-17) — pary i grupy: na ekranie osoby „Połącz w parę” (najpierw „Najczęściej razem”) i „Rozłącz
  parę” z „Cofnij”, wiersze grup prowadzą do grupy, „Zmień grupy”; lista grup z wiersza „Grupy” na liście osób, grupa z „Zmień skład”,
  poprawką nazwy i usuwaniem z „Cofnij”. Tematy pary bez zmian (D1 = a → ISSUE-015). Bramka na prawdziwej kopii: 18 par, 117 członkostw
  i 10 grup zmienionych i przywróconych — ten sam odcisk; powtórzonych nazw grup 0.
- [[ISSUE-012-persons]] (2026-12-17) — osoby: lista z literami i szukaniem („Osoby” w pasku startu), ekran osoby (spotkania, urodziny,
  ksywki, para i grupy do odczytu), ksywki z poprawianiem i „Ustaw jako pierwszą”, urodziny kafelkami, usuwanie tylko osoby, której
  nigdzie nie ma (D1 = b); osoba na szczegółach spotkania otwiera jej ekran. Bramka na prawdziwej kopii: 57 ksywek, 47 dat urodzin
  i 3 osoby usunięte i przywrócone — ten sam odcisk; bliźniaków bez ksywki 0.
- [[ISSUE-011-notes]] (2026-12-17) — notatki później: „Dopisz” w wierszu listy przy spotkaniach bez notatki z 7 dni (2 · 1 od otwarcia
  aplikacji, stara 4 · 1), arkusz dopisywania i poprawiania, usuwanie z oknem i „Cofnij” 4 s. Bramka na prawdziwej kopii: 286 notatek
  usuniętych i przywróconych — ten sam odcisk.

## Waiting for the author
Nic blokującego. Kopia klucza przesyłania — w BACKLOG → *Non-code — author*, przed ISSUE-022. W *Parked* dwa pomysły obudzone przez
ISSUE-008: twarde spacje w komunikatach kopii (komunikaty odmowy importu zrobione w ISSUE-010, reszta czeka) i etykieta nieaktywnej
strzałki — do decyzji, czy wchodzą do zadania.

## Retro
**7 z 10.** Ostatnie: [[2026-12-16-retro-01]] (po ISSUE-001–008, 030, 031).

## Until the switch (ISSUE-023)
Spotkania, notatki, osoby (także ksywki i daty urodzin), pary, grupy **oraz aktywności** wpisuje się i poprawia **tylko w starej
aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie odinstalowywać. Każda zmiana w nowej aplikacji —
spotkanie, notatka albo osoba dodana, poprawiona albo usunięta, ksywka, data urodzin, para połączona albo rozłączona, grupa założona,
poprawiona (także jej ikona) albo usunięta, ktoś dodany do grupy albo z niej zabrany, aktywność dodana, poprawiona, połączona z inną
albo usunięta — zatrzymuje następne wczytanie kopii (D4 w [[ISSUE-009-quick-add]], [[ISSUE-010-meeting-list]], [[ISSUE-011-notes]],
[[ISSUE-012-persons]], [[ISSUE-013-pairs-groups]], [[ISSUE-014-activities]]); zmiana cofnięta „Cofnij” zmianą nie jest. Start, ekran
osoby i ekran grupy mówią to jednym zdaniem: „wpisuj i poprawiaj wszystko w starej aplikacji” (D5); ekran aktywności tego zdania nie ma.
