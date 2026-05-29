# skills

A personal library of reusable skill files for use with Claude AI projects.

## What is a skill?

A skill is a structured instruction file (`SKILL.md`) that encodes a repeatable, multi-step workflow for Claude to follow. Skills capture hard-won process knowledge: sequencing, quality gates, error-checking rules, and output conventions. Claude uses skills to perform complex tasks consistently across sessions without needing to be re-instructed from scratch.

Skills are distinct from project data (documents, source files, taxpayer records). A skill defines *how* to do something; the project provides *what* to work on.

## How to use a skill

1. In your Claude project, add the relevant `SKILL.md` file as project knowledge, or paste its contents into your system prompt.
2. Claude will read the skill at the start of the session and follow its workflow.
3. For multi-session skills, Claude maintains a status file (specified in the skill) that persists state across sessions. Claude reads this file first at the start of every new session.

## Repository structure

Each skill lives in its own named folder. If a skill requires supporting files (templates, reference tables, example outputs), they are stored in the same folder as the `SKILL.md`.

## Skills

| Skill | Path | Description |
|---|---|---|
| US Tax Preparation | `us-tax-preparation/SKILL.md` | Multi-session workflow for preparing complex US individual income tax returns (Form 1040), including foreign income, capital transactions, multi-state filing, and treaty positions. |

## Design conventions

Skills in this library follow these conventions:

- **Process only.** Skills encode workflow and decision rules, not data. Taxpayer figures, rates, and year-specific amounts are always fetched or supplied at runtime — never hardcoded into the skill.
- **Gated steps.** Each step produces a named output file. Claude does not advance to the next step until the current step's file is complete.
- **Live research over recall.** Where rules or figures may change (tax law, API behavior, regulatory limits), skills instruct Claude to fetch current authoritative sources rather than rely on training-data memory.
- **Open questions are logged, never guessed.** Any unknown that would materially affect the output is written to a named log file and surfaced to the user before proceeding.
- **Annual or periodic review.** Each skill includes a maintenance section noting what should be verified before reuse in a new period or context.

## Credits

- The US tax preparation skill is copied from https://www.linkedin.com/pulse/yes-i-did-my-10000-taxes-20-ai-michael-todasco-zvqrc/ with a few revisions.
