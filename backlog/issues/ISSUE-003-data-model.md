---
title: "ISSUE-003 — Model danych i schemat v1"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-14
---

# ISSUE-003 — Model danych i schemat v1

## Scope
Relacyjny model w SQLite (`drift`) i mapa „stare pole → nowe miejsce". Dom modelu: `04_ARCHITECTURE/data-model.md`.

## Source fields (z kopii, komplet)

| Źródło | Pola | Uwaga |
|---|---|---|
| spotkanie | `name` `date` `weight` `participantIds` `categoryIds` `notes[]` `createdAt` `updatedAt` | waga z ciągu 1, 2, 3, 5, 8, 13, 21; uczestników może nie być |
| osoba | `firstName` `lastName` `nicknames[]` `birthDayMonth` `partnerId` `partnerLinkedAt` `createdAt` | urodziny bez roku (miesiąc-dzień); para wskazuje się nawzajem |
| aktywność | `name` `iconIdentifier` `parentCategoryId` `isSelectableAsActivity` `createdAt` | dwa poziomy |
| temat | `text` `contextLabel` `createdAt` `isArchived` `archivedAt` | wisi pod osobą |
| grupa | `name` `iconIdentifier` `personIds` `createdAt` | |

**Do pominięcia, z powodem zapisanym w modelu:** `userId`, `linkedUserId`, `isGlobal`, `copiedFromId`, token udostępniania, data onboardingu.

## Acceptance Criteria
- [ ] Każde pole z tabeli ma miejsce w schemacie albo zapisany powód pominięcia.
- [ ] Każdy przeniesiony rekord pamięta stary identyfikator — potrzebuje go powtarzalny import i spis zdjęć.
- [ ] Notatka jest osobnym rekordem z kolejnością, nie jednym długim tekstem.
- [ ] Zdjęcia mają miejsce w modelu (przy spotkaniu i przy osobie), choć ekran powstaje w etapie 3.
- [ ] Schemat v1 zapisany jako punkt odniesienia dla testów przyszłych zmian bazy.

## Out of Scope
- Samo przeniesienie danych → [[ISSUE-004-import]].

## Technical Notes
- **Ten sam temat jest dziś zapisany dwa razy, gdy osoby są parą.** Schemat ma pozwalać na temat wspólny dla kilku osób, ale import v1
  przenosi wszystkie rekordy, bez scalania: liczby kontrolne mają się zgodzić. Scalanie to osobna, widoczna decyzja w ISSUE-015.
- Dzień spotkania jest datą **lokalną**. Zapis w UTC bez przeliczenia przesunie spotkania o dzień.
