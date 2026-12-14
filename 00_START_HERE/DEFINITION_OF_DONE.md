---
title: "Friendsheet — Definition of Ready / Done"
type: contract
status: active
created: 2026-12-14
updated: 2026-12-14
---

# Definition of Ready / Done

> Na podstawie Grobinga (kolumna MVP), skrócone: bez warstwy historyjek, z osobną bramką dla danych.

| Typ | Gotowe do startu | Skończone |
|---|---|---|
| Zadanie | zakres, „gotowe, gdy", czego nie obejmuje; przy ekranie — makieta od `ui` | każdy warunek spełniony i ma test · sprawdzone na emulatorze · dokumentacja i tabela w `BACKLOG.md` zaktualizowane · commit po checkliście |
| Błąd | kroki odtworzenia | poprawka i test, który wcześniej nie przechodził |
| **Dotyka danych** (schemat, import, kopia, odtworzenie, usuwanie) | to samo plus: co się stanie przy przerwaniu w połowie | to samo **plus** przejście na prawdziwej kopii: liczby i odcisk zgodne. Bez tego zadanie nie jest zamknięte, niezależnie od testów |
| **Produkt** | zatwierdzony brief | trzy sygnały z `PROJECT_BRIEF.md` §1 prawdziwe trzy miesiące po przejściu. „Wszystkie zadania zamknięte" to nie to samo |

## Manual check — who does what
- **Autor:** najwyżej trzy kroki odczucia — przepływ, tempo, wygląd. „Ok", „pomiń" albo opis błędu; **cisza to nie zgoda**.
- **Agent:** wszystko, co da się sprawdzić bez człowieka, na emulatorze i przed stopem, ze zrzutami na **wymyślonych** danych.
- **Telefon autora** dostaje wyłącznie wersje z Google Play.
