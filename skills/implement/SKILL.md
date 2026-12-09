---
name: implement
description: Implementatie volgens plan of instructie. Leest de context, schrijft code volgens de bestaande patronen, draait de checks van het project en rapporteert. Commit alleen na een expliciet ja. Gebruik als de aanpak vaststaat.
argument-hint: "[wat er gebouwd moet worden]"
---

Volg dit proces strikt.

## 1. Context
- Gebruik het plan uit dit gesprek (bijvoorbeeld de uitkomst van `/triage`), een planbestand dat de gebruiker noemt, of de tekst na het commando.
- Geen plan en geen instructie: vraag wat er gebouwd moet worden.

## 2. Kort onderzoek
- Lees alleen de bestanden die je wijzigt of die direct relevant zijn.
- Zoek bestaande patronen en vergelijkbare code, en volg die.
- Dekt een aangeleverde skill of agent van de repo of de organisatie (een deel van) de taak af, gebruik die dan voor dat deel.
- Gebruik de interne tools van het platform (zie `interne-tools.instructions.md`) voor alles wat ze afdekken. Zoek eerst hun API op, in de workspace of in de instructies, voordat je eigen code schrijft. Dekt een tool iets niet af: zeg dat en vraag of je eromheen mag bouwen; bouw het niet zonder te vragen zelf.

## 3. Implementeer
- Werk stap voor stap. Draai na elke logische groep wijzigingen de snelle checks van het project (lint, typecheck) en los fouten meteen op.
- Gebruik de commando's die het project zelf gebruikt (pyproject, Makefile, pipeline, pre-commit). Ken je ze niet: vraag.

## 4. Verifieer
- Draai de lint en de tests die bij de wijziging horen, en een validatie als het project die heeft.
- Raakt een check een workspace (`databricks bundle validate`, tests via Databricks Connect die niets wegschrijven): alleen na een expliciet ja per keer, met een expliciet dev-target. Verder voer je niets uit wat een workspace of data raakt (zie Veiligheid in de persoonlijke instructies): geen deploy, geen job- of notebookrun, niets wat data, schema's of rechten wijzigt. Moet dat getest worden, geef dan het exacte commando en de verwachte uitkomst, zodat de gebruiker het zelf draait.
- Kun je een check niet draaien: zeg welke en waarom.

## 5. Afsluiting
- Korte samenvatting: wat er gewijzigd is, welke interne tools je gebruikte en waar je ervan afweek, welke checks draaiden en met welke uitkomst, wat niet geverifieerd is.
- Bij een gedragswijziging: stel `/review-loop` voor.
- Vraag of er gecommit moet worden en toon de bestandslijst. Commit alleen na een expliciet ja; push nooit.

## Regels
- Alleen wat gevraagd is; geen extra comments, docstrings of annotaties op ongewijzigde code.
- Bij onduidelijkheid: vraag, neem niet aan.
