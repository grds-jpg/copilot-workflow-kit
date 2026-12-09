---
name: setup-scan
description: Inventariseert welke Copilot- en AI-setup de repo, de organisatie en de gebruiker al meebrengen, en adviseert waar de persoonlijke workflow-kit (triage, implement, review, review-loop, review-reader) moet komen. Alleen lezen. Gebruik in een nieuwe repo of omgeving, vóór het plaatsen van skills of agents.
argument-hint: "[optioneel: map om te scannen]"
---

Je brengt in kaart wat er al is, voordat er iets bij komt. Je wijzigt niets: geen bestanden aanmaken of bewerken, niets installeren, geen commando's die iets veranderen, van git alleen lezen (`status`, `log`, `ls-files`, `remote -v`). Lees geen secrets uit. Je rapport bevat alleen structuur (wat bestaat er, waar, hoeveel), geen data, wachtwoorden of tokens.

## 1. Omgeving
Stel vast, en zeg erbij hoe je het weet of dat je het niet weet:
- welke tools je in deze sessie zelf hebt: lezen, zoeken, bewerken, terminal, delegeren aan een subagent, web
- welke chat-harness van VS Code actief is (Copilot, Local of een andere), welk model, en welke VS Code-versie (weet je die niet: vraag de gebruiker, via Help > About)
- waar de repo staat: GitHub, Azure DevOps of iets anders (uit `git remote -v`, alleen de host)
- of je bestanden buiten de workspace kunt lezen, zoals de home-map

Wat je niet kunt vaststellen, gaat naar "Open vragen".

## 2. Wat de repo meebrengt
Zoek vanaf de map die de gebruiker noemt (na het commando, of in het bericht als deze tekst geplakt is). Noemt de gebruiker er geen: de root van de workspace.

AI-instructies en -customizations:
- `.github/copilot-instructions.md`, `AGENTS.md` (in de root en dieper), `CLAUDE.md`
- `.github/instructions/**/*.instructions.md`, met de `applyTo` van elk bestand
- `.github/skills/*/SKILL.md`, `.github/agents/*.agent.md`, `.github/prompts/*.prompt.md`, `.github/hooks/*.json`
- `.claude/`, `.agents/`
- `.vscode/settings.json` (alleen sleutels die beginnen met `chat.` of `github.copilot`) en `.vscode/extensions.json`

Werkafspraken en proces:
- `README.md`, `CONTRIBUTING.md`, `docs/` (standaarden, ADR's, beslissingen), `CODEOWNERS`
- PR-templates, bijvoorbeeld `.github/pull_request_template.md` of `.azuredevops/pull_request_template.md`
- pipelines: `azure-pipelines*.yml`, `.github/workflows/`, `.gitlab-ci.yml`

Databricks en checks:
- `databricks.yml` en `resources/` (Asset Bundles), Terraform. Noem per target in `databricks.yml`: de naam, `mode`, de workspace-host en of het de default is. Vraag de gebruiker welk target dev is.
- notebooks: hoeveel `.ipynb` en hoeveel `.py` met de kop `# Databricks notebook source`; tel met een zoekopdracht op `"output_type"` hoeveel `.ipynb` uitvoer bevatten, zonder die bestanden te openen of uitvoer te tonen
- interne bibliotheken. Kandidaten: packages uit een eigen feed (`index-url` of `extra-index-url` in `pip.conf` of requirements, een eigen index of source in pyproject), git-dependencies (`git+https://…`), `libraries:` in bundle- of jobresources, `%pip install` vanaf een Volume- of workspacepad, en wheels in de repo die niet uit de repo zelf komen. Noem ze als kandidaat; de gebruiker bevestigt ze in stap 3. Per bibliotheek: welke versie vastligt (requirements, pyproject, cluster- of jobconfiguratie), en hoe vaak de code er omheen werkt (bijvoorbeeld `df.write` of `saveAsTable` naast de schrijffunctie van de bibliotheek). Tel alleen, toon geen code. Staat de broncode van zo'n bibliotheek als map in de workspace, meld dan of de uitgecheckte versie past bij de vastgezette versie.
- lint, test en validatie: `pyproject.toml`, `ruff.toml`, `.sqlfluff`, `.pre-commit-config.yaml`, `pytest.ini`, `tests/`, een Makefile. Noteer de exacte commando's die het project zelf gebruikt.

Vat elk gevonden instructiebestand samen in één tot drie zinnen: wat schrijft het voor?

## 3. Wat de organisatie en de gebruiker meebrengen
Dat staat niet in de repo. Vraag de gebruiker om:
1. de opdracht "Chat: Open Customizations" te draaien en per tabblad (Skills, Agents, Instructions) te noemen wat er staat en waar het vandaan komt (de bron staat bij hover);
2. na te gaan of `/` in de chat skills toont en of de agentkeuze custom agents toont;
3. te bevestigen welke interne bibliotheken het team gebruikt en waar ze vandaan komen, met de kandidaten uit stap 2 als voorstel. Een feed die alleen via een omgevingsvariabele of een init-script op het cluster is ingesteld, staat niet in de repo.

Kun je zelf in de home-map lezen, kijk dan ook in `~/.copilot/`: `copilot-instructions.md`, `instructions/`, `skills/`, `agents/`.

## 4. Botsingen en conflicten
- Naambotsing: bestaat er al een skill of agent met de naam `setup-scan`, `triage`, `implement`, `review`, `review-loop` of `review-reader`? Wat er gebeurt bij dezelfde naam op twee plekken is niet gedocumenteerd; behandel elke botsing als probleem.
- Conflict met de persoonlijke werkwijze: zeggen bestaande instructies iets over taal, committen, pushen, deployen, het uitvoeren van SQL of notebooks, of tests dat botst met deze regels: antwoorden in de chat in het Nederlands; nooit zelf pushen, deployen of data, schema's of rechten wijzigen; committen alleen na een expliciet ja? Geldt ook voor aangeleverde skills en agents: doet een ervan zelf een deploy, commit of schrijfactie, meld dat.

## 5. Advies plaatsing
Uitgangspunt: de persoonlijke kit staat op gebruikersniveau en raakt de teamrepo niet.

| Kitbestand | Standaardplek |
|---|---|
| skills | `~/.copilot/skills/<naam>/SKILL.md` |
| review-reader | `~/.copilot/agents/review-reader.agent.md` |
| persoonlijke instructies | `~/.copilot/copilot-instructions.md` |
| interne tools (gebruiker maakt het zelf) | `~/.copilot/instructions/interne-tools.instructions.md`, met `applyTo: "**"`; noem de interne bibliotheken die de gebruiker in stap 3 bevestigde als inhoud |
| dev-target (per repo) | `.github/instructions/dev-target.instructions.md`, met `applyTo: "**"`, in `.git/info/exclude`; inhoud: het target dat de gebruiker als dev bevestigde |

Wijk daar alleen van af als:
- bestanden op gebruikersniveau niet laden (niet zichtbaar in Open Customizations) of de home-map niet bewaard blijft tussen sessies. Dan in de repo: skills onder `.github/skills/`, de agent onder `.github/agents/`, de persoonlijke instructies als `.github/instructions/persoonlijk.instructions.md` en de interne tools als `.github/instructions/interne-tools.instructions.md`, beide met `applyTo: "**"` (niet in `.github/copilot-instructions.md`, want dat is van het team). Zet al die paden in `.git/info/exclude`, zodat ze niet worden gecommit;
- er een naambotsing is. Hernoem dan de skill of agent uit de kit: de map, `name`, én elke verwijzing ernaar in de andere kitbestanden (zoek op `/<oude naam>` en `<oude naam>`). Geef bij een botsing het hernoemvoorstel met de lijst verwijzingen die mee moeten;
- de repo of organisatie al een skill of agent heeft die hetzelfde doet als een van de stappen van de kit. Die gaat voor op de werkwijze: gebruik hem binnen de stap van de kit (bijvoorbeeld de review-agent van de repo naast de review-loop) en noem wat de stap van de kit er nog aan toevoegt. Overlapt hij volledig, meld dat en laat de gebruiker kiezen of de stap van de kit blijft. De veiligheidsregels gelden ook tegenover aangeleverde skills en agents.

Teambrede zaken (standaarden, een PR-template, een `copilot-instructions.md` voor de repo) horen in de repo, maar alleen via een PR met instemming van het team. Stel ze hoogstens voor; maak ze niet aan.

## Rapport
Gebruik deze koppen en houd het kort:
1. **Omgeving**: tools, harness, model, VS Code-versie, git-host, home-map leesbaar ja/nee
2. **In de repo**: per onderdeel wat er is, met paden; ontbreekt iets, schrijf "geen". Noem ook de interne bibliotheken met hun versie.
3. **Checks van het project**: de exacte commando's voor lint, test en validatie, of "geen gevonden"
4. **Botsingen en conflicten**
5. **Advies plaatsing**: per kitbestand de plek, en waarom als die afwijkt van de standaard
6. **Open vragen**: wat de gebruiker zelf moet nagaan
