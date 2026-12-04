# AI als partner in het programmeren

---

## Programmeren met AI

- Verbinden met Visual Studio Code en OpenCode
- Safety measures
- Genereren en fouten detecteren
- Demo – toepassing binnen datacenter
- `AGENTS.md` - zin of onzin?
- Skills, subagents en MCP
- Copilot NES versus Agentic programming
- Prompt injection attacks & HalluSquatting

---

## VIC

- Virtual IT company: https://www.vichogent.be
- Opgericht in 2021-2022, project DIT
- Biedt hosting en services aan collega's HOGENT voor experimenten
    - Werkcolleges
    - Projectvakken
    - Bachelorproeven
    - Research
    - AI-tools (https://ai.hogent.be)
- Volgens IaaS en SaaS model

---

- Volledig on-prem bij HOGENT 
- Zo goed als volledig gerund door studenten

<img src="images/vic-website.png" class="r-stretch" />

---

## VS code, OpenCode, Claude Code, ...

- AI agents die generative AI gebruiken en op een agentic manier werken.

<img src="images/ai-types.png" class="r-stretch" />

---

## VS Code

- Kan met eigen modellen:
    - F1 > "*Chat: Manage Language Models*"
    - Set `chat.byokUtilityModelDefault`
- 2 Use cases:
    - Model Agent Chat
    - Inline Chat

<div class="multicolumn">
    <div>
        <img src="images/model-agent-chat.png" width="900" />
    </div>
    <div>
        <img src="images/inline-chat.png" width="900" />
    </div>
</div>

---

## OpenCode

- AI coding agent - Open Source!
    - https://opencode.ai/
- Kan met eigen modellen
- Terminal (aangeraden) of web UI

<div class="multicolumn">
    <div>
        <img src="images/opencode-terminal.png" width="900" />
    </div>
    <div>
        <img src="images/opencode-web.png" width="900" />
    </div>
</div>

---

- Example [opencode.jsonc](files/opencode.jsonc)

<img src="images/opencode-config.png" class="r-stretch" />

---

## Gebruik

- Voorbeelden
    - > Generate slides in reveal.js that briefly explain lamba functions in python
    - > Generate a Python program that creates a maze in the terminal, and then solves it visually using depth-first search
    - > The test for pathfinding is failing, what could be the cause
    - > Review this codebase: report any bugs, refactor for readability

---

- *Plan* vs *build*
    - *Plan*: doe niets, geef me een plan van wat je gaat doen
    - *Build*: pas het plan effectief toe op mijn bestanden of remote infrastructuur
    - Toggle with `Shift` + `Tab`

<div class="multicolumn">
    <div>
        <img src="images/opencode-plan-mode.png" width="900" />
    </div>
    <div>
        <img src="images/opencode-build-mode.png" width="900" />
    </div>
</div>

---

## Safety measures bij AI-gebruik!

- Stel guard rails in
    - Limiteer toegang tot commando's: `sh`, `rm`, `git`, `ssh`, `gpg`, …
    - Limiteer toegang tot directories/files: `~/.ssh`, `.env`, ...
    - Tools: docker sandbox, VM, ...

<img src="images/opencode-permissions.png" class="r-stretch" />
```

---

- Gebruik `git`
    - `git diff`: wat is er aangepast?
    - Safety net bij onverwachte changes: `git checkout`, `git reset`, ...
        - Problemen? Revert naar vorige stabiele toestand!
    - Parallelle AI (sub)agents: gebruik `git worktrees`
        - Vaak ingebakken in tools als OpenCode, Claude Code, ...
- **Verifieer en controleer kritisch!**
    - Extra aandacht bij zeer recente (technische) topics
        - Kan zijn dat moderne features, code syntax, … nog niet in het model zitten
    - **Jij blijft owner** (en dus **verantwoordelijk**) over jouw resultaat/product!
        - "*AI heeft het gedaan*" komt over als een zeer slecht excuus voor onkunde!

---

## `AGENTS.md`

- File in codebase die agents kunnen lezen
    - MarkDown formaat, dus lees- en aanpasbaar door mensen
    - Hoe zit het project in elkaar? Wat mag wel/niet? Zijn er afspraken, richtlijnen gewoontes, ... die gevolgd moeten worden?
    - LLM moet niet telkens opnieuw alle bestanden in het project lezen en analyseren bij de start van een sessie
- Kan gegenereerd worden met `/init`
- https://agents.md
- Zijn dergelijke bestanden altijd een meerwaarde?
    - Op dit moment discussie rond: https://arxiv.org/html/2602.11988v1

---

- Example: https://github.com/anomalyco/opencode/blob/dev/AGENTS.md

<img src="images/example-agents-file.png" class="r-stretch" />

---

## Skills

- Een uitgebreide prompt voor een specifieke taak
    - Terug een Markdown bestand, leesbaar en aanpasbaar door mensen
        - https://github.com/VoltAgent/awesome-agent-skills
- Kan gegenereerd worden via LLM: `@skill-creator`
    - > @skill-creator I want to create a skill that whenever I ask what a cli command does, it parses the man page and gives me max 5 sentences that explain what it does and when I should use it. It should also handle errors like command not found etc. Gracefully. It should also state when the skill has been used. Name this skill the cli-command-explainer skill."

---

- Example: https://github.com/anthropics/skills/blob/main/skills/pdf/SKILL.md

<img src="images/example-skill-file.png" class="r-stretch" />

---

## MCP voor specifieke software

- Geeft LLMs mogelijkheid om software te "begrijpen" en aan te roepen
    - LLMs "praten" met bestaande software (Packet Tracer, AutoCAD, …)
    - https://github.com/punkpeye/awesome-mcp-servers
        - Overzicht bestaande MCP: Check of voor software voor jouw opleiding/vak al MCP servers bestaan, vermoedelijk wel!

---

## Interesting commands

- `/compact` of `/summarize`: Maakt een samenvatting van de huidige sessie, zodat die minder context inneemt
- `/fork`: Kopieert de sessie, zodat je een andere aanpak kan uitproberen zonder het origineel aan te passen
- `/undo` & `/redo`: `/undo` draait laatste prompt en al het werk terug, en zet prompt klaar om aan te passen
- `/timeline`: toon een doorzoekbare lijst van je prompts
- `/worktrees`: schakelt tussen git worktrees

---

## Programmeren met AI

- Fantastisch voor verkenning en experimentatie
    - Opzetten van basic software als proof of concept
    - (**Gecontroleerd**) assisteren bij productiewaardige producten
    - Detecteren van bugs, vulnerabilities, issues, ... bij reviews
- Blijf kritisch van de output
    - Heel verleidelijk om op autopilot te gaan programmeren
    - Bekijk outputs en inputs
    - Raadpleeg meerdere bronnen/locaties
    - Pas op voor prompt injection attacks, hallusquatting, ...
- Behoud ownership
    - **Begrijp** de gegenereerde code
        - Gebruik gerust AI als tutor hiervoor, maar wees waakzaam!
    - **Test** zo veel mogelijk, best automatisch met unit/integration tests

---
