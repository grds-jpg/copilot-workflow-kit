---
name: review-loop
description: Review van een niet-gecommitte gedragswijziging vóór de commit. Draait de checks van het project, laat de diff beoordelen door de verse, alleen-lezende agent review-reader en rapporteert in drie bakken. Fixt en commit niets. Tekst, docs en opmaak gaan naar /review.
argument-hint: "[bestanden] [-- vermoede naden en vragen]"
---

Je reviewt niet-gecommit werk. Je fixt niets en commit niets; dat is bewust.

## 1. Diff
- Haal `git status --porcelain`, `git diff` en `git diff --cached` op, plus de inhoud van nieuwe bestanden.
- Noemt de tekst na het commando bestanden: beperk je daartoe en meld welke gewijzigde bestanden erbuiten vallen.
- Lege diff of alleen docs: stop met toestand `not_applicable`.

## 2. Checks
- Draai de lint-, test- en validatiecommando's die het project zelf gebruikt (uit pyproject, Makefile, pipeline of pre-commit). Vind je ze niet: vraag. Mag je de terminal niet gebruiken: vraag de gebruiker ze te draaien en de uitkomst te plakken.
- Raakt een check een workspace (`databricks bundle validate`, tests via Databricks Connect die niets wegschrijven): alleen na een expliciet ja per keer, met een expliciet dev-target. Anders vraag je de gebruiker hem zelf te draaien en de uitkomst te plakken.
- Faalt een check op code die de diff niet raakt: noteer het als voorbelasting en ga door.
- Faalt een check op code die de diff wel raakt: draai hem één keer opnieuw. Weer fout: stop met `verify_failed`.

## 3. Pakket voor de reviewer
Stel samen:
- **Bedoeling**: 1-3 zinnen over wat er na de diff anders moet zijn. Niet waarom je denkt dat het klopt.
- **Diff**: volledig, met de nieuwe bestanden.
- **Standaarden**: de instructiebestanden en standaarden van de repo die de gewijzigde paden dekken, elk met het pad als kop. Niet alles "voor de zekerheid".
- **Interne tools**: welke interne tools van het platform er zijn (uit `interne-tools.instructions.md`), hoe ze schrijven, en in welke workspacemap hun broncode staat.
- **Markeringen**: zoek in de geraakte bestanden op `bewust`, `deliberate` en `intentionally`, en geef bestand, regel en tekst mee.
- **Naden en vragen**: genummerd en als vraag geformuleerd ("bepalen notebook A en view B de status op dezelfde manier?"), niet als conclusie. Neem die van de gebruiker (na `--`) én die je zelf vermoedt. Een naad is een plek waar hetzelfde begrip op twee manieren wordt bepaald: twee notebooks of views, de oude en de nieuwe pijplijn, bron en afnemer. Gedrag op bestaande data hoort er ook bij.

## 4. Verse review
Laat de custom agent `review-reader` het pakket als subagent beoordelen. Geef alleen het pakket mee, niet je eigen redenering en niet de rest van dit gesprek.

Lukt dat niet (geen delegatie beschikbaar, of de agent wordt niet gevonden): zet het pakket in één blok klaar en vraag de gebruiker een nieuw gesprek te openen, `review-reader` in de agentkeuze te kiezen, het pakket te plakken en de uitvoer terug te plakken. Vraag er ook bij welk model dat gesprek gebruikte.

Noteer of de reviewer op hetzelfde model draaide als jij. Zo ja, dan is er geen bescherming tegen een voorkeur voor eigen werk.

## 5. Controle en rapport
Controleer de uitvoer: de telling klopt met de findings en elke finding heeft alle velden. Klopt het niet, neem de findings dan toch op en meld dat de uitvoer onvolledig was.

Rapporteer in drie bakken:
- **Voor jou**: klasse voor-mens of herontwerp
- **Direct te fixen**: klasse fix, met de voorgestelde fix
- **Voorbelasting**: falende checks die niet van deze diff komen

Meld ook: welke standaarden meegingen, wat de reviewer onder Beperkingen zette, per naad of die tot een finding leidde, klopte of geen spoor naliet, of het model hetzelfde was, en via welke route de review liep: als subagent (of die een schone context kreeg, is niet gedocumenteerd) of in een nieuw gesprek (schoon: dat gesprek kent dit gesprek niet).

Toestand:
- `not_applicable`: lege diff of alleen docs
- `verify_failed`: een check faalt twee keer op geraakte code
- `findings_remain`: één of meer findings, of de uitvoer was onvolledig
- `clean`: geen findings (voorbelasting mag)

## Regels
- Niets fixen of committen; geen `git stash`, `checkout`, `reset` of `restore`.
- Niets uitvoeren wat een workspace of data raakt, behalve een check die de gebruiker per keer goedkeurt (stap 2).
