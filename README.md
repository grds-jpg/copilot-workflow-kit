# Copilot-kit: persoonlijke workflow

Een kit om een workflow (triage, implement, review) in GitHub Copilot in VS Code te zetten, gericht op data-engineering op Databricks (Asset Bundles, Spark, notebooks). Alleen Markdown: instructies, skills en één agent, in het Nederlands. Taal en voorkeuren in `instructions/copilot-instructions.md` pas je zelf aan.

**Status:** nog niet getest in een echte omgeving; gebaseerd op de VS Code-documentatie van november 2026.

**Uitgangspunt:** wat je team en je organisatie aanleveren (skills, agents, instructies, interne tools en bibliotheken) gaat voor op de werkwijze. Deze kit vervangt niets. Hij legt er een werkproces overheen: triage vooraf, implement volgens plan, review achteraf. Zo krijgt opgeleverd werk een extra kwaliteitscontrole. De veiligheidsregels van de kit gelden ook tegenover aangeleverde skills en agents.

## Volgorde
1. **Eerst kijken wat er is.** Open de repo in VS Code, kies de agent-modus en plak de inhoud van `skills/setup-scan/SKILL.md` als chatbericht; de frontmatter bovenaan mag mee. Daarvoor hoeft er nog niets geplaatst te zijn.
2. **Plaats daarna de scan als skill** (`~/.copilot/skills/setup-scan/SKILL.md`). Dat is meteen de test of skills op gebruikersniveau werken: zie je `/setup-scan` in het `/`-menu en in "Chat: Open Customizations"?
3. **Lees het advies.** Het rapport beschrijft alleen structuur: wat er is, waar, en wat botst.
4. **Plaats de kit** volgens het advies: eerst de minimale set, daarna de review-onderdelen.
5. **Leer Copilot de interne bibliotheken kennen.** Heeft je dataplatform eigen bibliotheken (bijvoorbeeld om tabellen te schrijven), dan kent Copilot die niet en schrijft hij anders eigen Spark-code.
   - Clone de repo van zo'n bibliotheek en check de tag uit die past bij de versie die het project vastzet. Anders stelt Copilot functies voor die jouw versie niet heeft.
   - Voeg de map toe aan dezelfde VS Code-workspace (File > Add Folder to Workspace, opslaan als `.code-workspace`). Alleen dan kan Copilot erin zoeken vanuit de teamrepo.
   - Clonen maakt de broncode vindbaar, maar Copilot gaat er niet vanzelf in zoeken. Maak daarom `~/.copilot/instructions/interne-tools.instructions.md` met frontmatter `applyTo: "**"` en per interne tool één blok: wat de tool afdekt, hoe hij schrijft (bijvoorbeeld volledig of incrementeel), in welke workspacemap de broncode staat, welke versie vastligt, en "niets wijzigen in die map; aanpassingen via een PR bij de eigenaar". Begin met de bibliotheek die het team het meest gebruikt, en voeg een tool toe zodra je hem tegenkomt.
   - implement, review, review-loop en de persoonlijke instructies verwijzen naar dit bestand. Zonder dit bestand weten ze niet welke tools er zijn en hoe die schrijven.
6. **Leg per repo het dev-target vast**: het target uit `databricks.yml` dat naar je ontwikkelomgeving wijst. De scan noemt de targets. Zet het target dat jij als dev bevestigt in `.github/instructions/dev-target.instructions.md` (frontmatter `applyTo: "**"`), en dat pad in `.git/info/exclude`. Zonder dit bestand vraagt Copilot het target elke keer.
7. **Test**: `/triage` op een kleine vraag, en `/review-loop` op een kleine wijziging die je daarna weggooit.

## Bestanden en standaardplek
Standaard op gebruikersniveau; `~` is op Windows `%USERPROFILE%`. Met de kolom Regels controleer je na het overnemen of er niets is weggevallen.

| Bestand in de kit | Plek | Regels | Set |
|---|---|---|---|
| `skills/setup-scan/SKILL.md` | `~/.copilot/skills/setup-scan/SKILL.md` | 78 | minimaal |
| `instructions/copilot-instructions.md` | `~/.copilot/copilot-instructions.md` | 29 | minimaal |
| `skills/triage/SKILL.md` | `~/.copilot/skills/triage/SKILL.md` | 27 | minimaal |
| `skills/implement/SKILL.md` | `~/.copilot/skills/implement/SKILL.md` | 35 | minimaal |
| `skills/review/SKILL.md` | `~/.copilot/skills/review/SKILL.md` | 52 | review |
| `skills/review-loop/SKILL.md` | `~/.copilot/skills/review-loop/SKILL.md` | 54 | review |
| `agents/review-reader.agent.md` | `~/.copilot/agents/review-reader.agent.md` | 76 | review |
| zelf maken (stap 5) | `~/.copilot/instructions/interne-tools.instructions.md` | n.v.t. | minimaal |
| zelf maken per repo (stap 6) | `.github/instructions/dev-target.instructions.md` (in `.git/info/exclude`) | n.v.t. | minimaal |

Minimale set: 169 regels, plus de twee bestanden die je zelf maakt. Review-set: 182 regels.

Waarom gebruikersniveau de standaard is: het werkt in elke repo en verandert niets in de teamrepo. Uitzonderingen, die de scan beoordeelt:
- Laden bestanden op gebruikersniveau niet, of blijft de home-map niet bewaard? Zet ze dan in de repo: skills in `.github/skills/`, de agent in `.github/agents/`, de persoonlijke instructies als `.github/instructions/persoonlijk.instructions.md` en de interne tools als `.github/instructions/interne-tools.instructions.md`, beide met bovenaan `applyTo: "**"` als frontmatter. Gebruik niet `.github/copilot-instructions.md`; dat bestand is van het team. Zet al die paden in `.git/info/exclude`.
- Botst een naam met een bestaande skill of agent? Hernoem dan de map, `name`, én elke verwijzing ernaar in de andere kitbestanden (zoek op `/<oude naam>` en `<oude naam>`). Wat er bij gelijke namen gebeurt, is niet gedocumenteerd.
- Teambrede afspraken (standaarden, PR-template, repo-instructies) gaan alleen via een PR met het team.

Bij het overnemen:
- `name` in een SKILL.md moet gelijk zijn aan de mapnaam: kleine letters, cijfers en koppeltekens.
- Prompt files (`.prompt.md`) zijn bewust niet gebruikt: volgens de VS Code-docs (november 2026) werken ze alleen in de Local-harness, die deprecated is (zie Prompt files onder Bronnen).
- Argumenten typ je na het commando: `/triage waarom loopt job X dubbel`.

## Bewuste keuzes en beperkingen
| Onderdeel | In deze kit |
|---|---|
| Veiligheidsregels | Staan als instructie, niet als hook: VS Code ondersteunt hooks maar deels. "Nooit zelf pushen, deployen of data wijzigen; committen alleen na een ja" is dus een afspraak met het model; het blokkeert niets. Hard maken kan alleen buiten Copilot, met branch policies en rechten in de workspace. |
| Verse reviewer | review-reader is een custom agent met alleen `read` en `search`; volgens de docs krijgt hij geen andere tools. Of een subagent in de Copilot-harness met een schone context start, is niet gedocumenteerd. Terugval: nieuw gesprek, review-reader kiezen, het pakket plakken. Dat gesprek kent het werkgesprek niet. |
| Controle en meting | De uitvoer is platte tekst met vaste velden, en de review-loop controleert die zelf. Wil je meten: houd per run een regel bij met datum, toestand, findings per P en hoeveel er tot een fix leidden. Het aantal findings zegt weinig; het aantal fixes wel. |
| Model | review-reader heeft geen vast model. Voeg als het kan een `model:` toe uit een andere modelfamilie dan je hoofdmodel. |

## Als je team in de browser werkt (Databricks)
In de Databricks-workspace zit geen Copilot maar de Assistant (in de docs soms Genie Code). Volgens de Databricks-docs, niet geverifieerd:
- persoonlijke skills komen in `/Users/<gebruiker>/.assistant/skills/<naam>/SKILL.md` en werken alleen in de agent-modus
- persoonlijke instructies staan in `.assistant_instructions.md` in je eigen workspace-map
- de Assistant leest ook `AGENTS.md` en `CLAUDE.md`

Hetzelfde SKILL.md-formaat werkt daar dus waarschijnlijk grotendeels. Tools en subagents verschillen.

## Uitgangspunten
- Maker en reviewer gescheiden houden; de reviewer kan alleen lezen.
- De reviewer krijgt naden mee als vraag: plekken waar hetzelfde begrip op twee manieren wordt bepaald, zoals twee notebooks of de oude en de nieuwe pijplijn. Daar zitten vaak de fouten.
- Elke nieuwe controle bewijzen door de fix terug te zetten.
- Reviews per fix missen de naden ertussen: vóór een release één review over de hele reeks.
- Data: voorbereiden mag; uitvoeren doet de gebruiker zelf.

## Bronnen
- VS Code: [Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills), [Custom agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents), [Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions), [Prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files), [Subagents](https://code.visualstudio.com/docs/agents/run/subagents)
- GitHub: [Customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet), [Enterprise policies](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-enterprise-policies)
- Databricks: [Assistant-instructies](https://docs.databricks.com/aws/en/assistant/instructions), [Agent skills](https://docs.databricks.com/aws/en/genie-code/skills)
