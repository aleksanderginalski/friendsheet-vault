---
title: "Recon — Friendsheet (stara aplikacja)"
type: recon
status: complete
scope: product
intent: evolve
created: 2026-12-14
updated: 2026-12-19
---

# Recon — stara aplikacja Friendsheet

> Stan zastany 2026-12-14, z dowodami. Fakty, nie oceny. Stare repo `Friendsheet-App` zostało tylko odczytane.
> **Bez imion, nazw spotkań i treści notatek** — ten vault będzie publiczny.

## Inventory
- `Friendsheet-App/`: Flutter + Firebase, 520 commitów, ostatni 2026-09-25, repo publiczne. Dokumentacja w `docs/`, bez osobnego vaulta.
- Kod: 27 856 linii pisanych ręcznie (bez tłumaczeń i plików generowanych), 155 plików testów.
- Wydana w Google Play; podpis trzyma Google (Play App Signing).

## Type & stage
Typ A (kod). Etap: PRODUKCJA, dowód: wydanie w sklepie i codzienne użycie przez autora. Jedyny użytkownik: autor (jego słowa).

## Why-layer
- `docs/business_model_canvas.md` (kwiecień 2026): „Quantified Self" dla życia towarzyskiego, abonament za 1 dolara, wąskie gardło: pozyskanie
  użytkowników. **Nieaktualne od decyzji autora 2026-12-14**: aplikacja jest dla jednej osoby.
- Dryf: ok. 8 miesięcy. Funkcje dołożone po canvasie (tematy do rozmowy, pary, Friends-Questy) nie mają w nim miejsca.

## SoT — gdzie są dane

| Dane | Gdzie | W eksporcie JSON starej aplikacji? |
|---|---|---|
| spotkania z notatkami, osoby, aktywności | Firestore + pamięć podręczna w telefonie | tak |
| tematy do rozmowy, grupy | Firestore | **nie** |
| Friends-Questy | tylko telefon | **nie** (autor prawie nie używał — nic do ratowania) |

**Kopia z 2026-12-14** leży poza repozytoriami, w folderze wskazanym w lokalnej konfiguracji agentów. Liczby kontrolne:

| Rekord | Liczba |
|---|---|
| spotkania | 1029 (2006-03-21 → 2027-04-17, jedno zaplanowane) |
| notatki | 286, w 64 spotkaniach |
| osoby | 157 (47 z datą urodzin, 43 z ksywką, 18 par) |
| aktywności | 67 (dwa poziomy) |
| tematy do rozmowy | 141, w tym 18 w archiwum |
| grupy | 10, razem 117 przypisań |

- Telefon i chmura: **zero różnic** w każdym polu spotkań, osób i aktywności.
- Arkusz z pierwszej migracji: wszystkie 857 spotkań odnalezione; 172 dodane później w aplikacji.
- 17 spotkań nie ma uczestników. Tak było już w arkuszu; import ma je przyjąć, nie odrzucić.
- Pięć eksportów z całego roku: zniknęły tylko rekordy testowe, żadna notatka.

## How the app is really used (172 spotkania dodane od marca 2026)
- 105 wpisanych tego samego dnia, 27 następnego; po jednym na raz.
- Mediana 3 osoby na spotkanie (najwięcej 80); 2 aktywności.
- Notatkę ma 61 spotkań; jedna notatka to zwykle kilka słów (mediana 18 znaków). 37 spotkań poprawianych później.
- Tematy do rozmowy: 120 ze 141 dodanych kwiecień–lipiec, 19 od września.
- Statystyki: użycia nie da się zmierzyć z danych.

## Agent layer
Dziewięć skilli, proces z ręcznymi przejściami: każde przejście do następnego agenta i każdy commit robi autor.
Cała warstwa zostaje wymieniona na wzór Grobinga, dlatego **sprawdzenie odwołań w starym repo świadomie pominięte**.

## Observations
- Przypomnienia o urodzinach żyją dziś w Buddym (US-104). Usunięcie Buddy'ego bez zamiennika zabrałoby je po cichu.
- Zapis do chmury połyka błędy (`meeting_repository.dart`), a synchronizacja nadpisuje pamięć telefonu stanem chmury.
- Plik eksportu ląduje w folderze aplikacji, który Android usuwa przy odinstalowaniu.
- Zainstalowaną aplikację można zaktualizować tylko przez Google Play: lokalny build ma inny podpis.
- Folder zdjęć autora: 243 pliki, 589 MB. Dzień znany dla 222 (169 z nazwy, 53 z aparatu). Szkic dopasowania: 89 pewnych,
  53 prawdopodobne, 52 do sprawdzenia, 28 bez spotkania, 21 bez dnia.

## Open questions
- ⚠️ OPEN — czy w projekcie Firebase są konta innych osób. Do wyjaśnienia **przed** jakimkolwiek wyłączaniem Firebase.
- ~~⚠️ OPEN — czy autor korzysta ze statystyk i z których. Założenie: proste podsumowanie roku wystarczy na start.~~ **Rozstrzygnięte
  2026-12-18** (autor, przy [[ISSUE-016-statistics]]): korzysta ze wszystkich trzech kart starej aplikacji — podziału aktywności, „kto przy
  aktywności” i rozkładu interakcji — najczęściej z rozkładu, rocznego i skumulowanego. Założenie się nie trzymało; zakres ISSUE-016 urósł
  do trzech kart ([[PROJECT_BRIEF]] §3).
- ⚠️ OPEN — gdzie są oryginały zdjęć spoza folderu do druku i ile ich jest.
