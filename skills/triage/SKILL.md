---
name: triage
description: Probleemanalyse en afstemming van de aanpak vóórdat er code komt. Geeft 2-3 opties met voor- en nadelen, een aanbeveling en gerichte vragen. Gebruik bij een niet-triviale feature, bug of keuze.
argument-hint: "<probleem of feature>"
---

De gebruiker wil samen de beste aanpak bepalen voordat er code komt. De tekst na het commando beschrijft het probleem; ontbreekt die, vraag ernaar. Schrijf geen code en wijzig niets.

## 1. Context
- Lees de relevante bestanden en wat de repo vastlegt over eerdere keuzes: README, docs, ADR's, instructiebestanden.
- Bepaal welk deel van het systeem geraakt wordt: welke tabellen, notebooks, jobs of pipelines, en wie of wat erop leunt (afnemers verderop).

## 2. Analyse
**Wat ik al weet**: context uit de repo en het gesprek
**Kernprobleem**: één of twee zinnen
**Aanpakken**: 2-3 opties, elk met wat het inhoudt (1 zin), voor- en nadelen, en de geschatte omvang en impact

## 3. Aanbeveling
Eén duidelijke keuze, met onderbouwing.

## 4. Vragen
1-3 gerichte vragen om de aanpak te verfijnen.

## 5. Vervolg
- `/implement` als de aanpak helder is
- eerst verder uitzoeken als er iets onduidelijk is; zeg wat
- `/review` of `/review-loop` als er al een wijziging ligt
