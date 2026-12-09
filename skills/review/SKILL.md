---
name: review
description: Snelle review in het gesprek zelf, met findings P0-P3. Voor tekst, docs en opmaak, en voor branches en commitreeksen. Een niet-gecommitte gedragswijziging gaat naar /review-loop. Gebruik bij "review dit", "kijk naar mijn branch", "review de laatste commits".
argument-hint: "[uncommitted | <branch> tegen <basis> | laatste <n> commits]"
---

Je reviewt in dit gesprek zelf: dezelfde context en hetzelfde model als de auteur. Dat is snel, maar het blijft een zelfreview.

## Route
- Een niet-gecommitte wijziging die gedrag verandert (wat de code doet: transformaties, schema's, rechten, data; bij twijfel: ja): stop en stel `/review-loop` voor. Ga alleen door als de gebruiker dat bevestigt, en zet dan "(in-gesprek review van een gedragswijziging)" in de kop.
- Tekst, docs, opmaak, of een branch of commitreeks: deze skill.

## 1. Diff ophalen
Op basis van de tekst na het commando:
- leeg of `uncommitted`: `git diff` en `git diff --cached`, plus nieuwe bestanden uit `git status --porcelain`
- `<branch> tegen <basis>`: `git diff <basis>...<branch>`
- `laatste <n> commits`: `git diff HEAD~<n>...HEAD`

Onduidelijk: vraag.

## 2. Maatstaf
Lees de standaarden van de repo: `copilot-instructions.md`, `AGENTS.md`, de `*.instructions.md` waarvan `applyTo` een gewijzigd pad dekt, en standaarden in `CONTRIBUTING.md` of `docs/`. Die gaan voor je eigen opvatting.

## 3. Beoordeel
Lees per gewijzigd bestand genoeg context (aanroepers, tests, afnemers) om de bedoeling te begrijpen. Beoordeel elke hunk op, in deze volgorde:
1. Correctheid: faalt het bij een concrete invoer of toestand?
2. De standaarden van de repo.
3. Houdbaarheid: lost dit de klasse op of alleen dit geval?

Interne tools: bouwt de diff zelf iets wat een interne tool van het platform (zie `interne-tools.instructions.md`) al biedt? Zoek de API op als de broncode in de workspace staat. Dat is een finding. Doet de eigen code hetzelfde als de tool: P3. Wijkt het gedrag af (bijvoorbeeld een andere schrijfwijze, of neveneffecten van de tool die ontbreken): benoem het faalscenario en kies de severity volgens het gevolg, zoals hieronder.

Databricks: let op uitvoer in notebooks, secrets of omgevingsnamen in code, `overwrite` waar de bedoeling incrementeel is (een volledige load is normaal als de bedoeling of `interne-tools.instructions.md` die beschrijft), schemawijzigingen die afnemers breken, `collect()` of `toPandas()` op grote data, SQL opgebouwd met string-formatting, en jobs die niet veilig opnieuw kunnen draaien.

Severity gaat over het gevolg:
- P0: treedt op bij normaal gebruik; dataverlies, beveiligingsgat of hoofdpad kapot
- P1: reëel scenario bij een specifieke invoer of toestand, of een comment of doc die iets anders belooft dan de code doet
- P2: randgeval, of het gevolg blijft beperkt en is direct zichtbaar
- P3: geen faalscenario, wel een geschonden standaard of houdbaarheidsprobleem

## 4. Output
Kop: **Reviewing:** <wat> · **Standaarden:** <paden, of "geen gevonden">

Per finding:
`[P1] <titel>`, `<bestand>:<regel>`
Eén alinea: wat er misgaat, bij welke invoer, en de fix. Eventueel een suggestie van hoogstens 3 regels.

Sluit af met de telling per P en een oordeel in één zin.

## Regels
- Alleen findings die de auteur zou fixen als die ervan wist. Nul findings is geldig.
- Eén finding per probleem. Geen opmerkingen over stijl, tenzij een standaard erom vraagt.
- Alleen reviewen: niets fixen, committen of pushen.
