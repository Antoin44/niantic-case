# Niantic case – research agents

Six Claude Code subagents, each researching one part of the Niantic / Pokémon GO teaching case.

## Setup

1. Unzip this folder somewhere on your computer (keep the hidden `.claude/` folder).
2. Open a terminal in the `niantic-case/` folder and start Claude Code (`claude`).
3. Type `/agents` to check that the six agents are listed.

## Agents

| Agent | Topic | Output file |
| --- | --- | --- |
| company-history | Niantic history, funding, revenue, layoffs, Hanke's vision (2010 to Feb 2025) | research/01-company-history.md |
| deal-researcher | Scopely deal terms, timeline, buyer ownership, The Pokémon Company's role | research/02-deal.md |
| data-tech | Player data, scans, VPS / LGM, terms of service, privacy law, comparable cases | research/03-data-tech.md |
| stakeholders | Players, The Pokémon Company, media, employees, investors, company communication (quotes) | research/04-stakeholders.md |
| epilogue | Niantic Spatial, Vantor, Trouw report, end of scanning, Pokémon GO under Scopely | research/05-epilogue.md |
| pedagogy | Existing cases, frameworks, learning objectives, discussion questions | research/06-pedagogy.md |

## Prompt to launch them

Paste this into Claude Code:

> Create a `research/` folder. Then launch these subagents in parallel: company-history, deal-researcher, data-tech, stakeholders, epilogue and pedagogy. Each one writes its output to its own file in `research/`. When they have all finished, read every file in `research/`, list any contradictions between them (dates, figures, quotes), and write a synthesis to `research/00-synthesis.md` with: the key facts known before the decision point (February 2025), the best quotes by speaker, the epilogue facts, and the open questions still to check.

## Before using the results in the case

- Check every quote in its original source before putting it in the case.
- Keep anything dated after February 2025 for the epilogue, not the body of the case.
