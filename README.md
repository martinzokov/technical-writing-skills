# Technical Writing Agent Skills

Reusable AI agent skills for technical writing, combining two proven frameworks:

- **Diátaxis** — Document structure and organization
- **ASD-STE100 Simplified Technical English** — Sentence-level clarity

## Skills

| Skill | Purpose |
|-------|---------|
| `technical-writing` | Umbrella skill combining Diátaxis + STE |
| `diataxis-classify` | Classify content into tutorial/how-to/reference/explanation |
| `diataxis-tutorial` | Write learning-oriented tutorials |
| `diataxis-how-to` | Write goal-oriented how-to guides |
| `diataxis-reference` | Write information-oriented reference |
| `diataxis-explanation` | Write understanding-oriented explanation |
| `diataxis-restructure` | Audit and reorganize existing documentation |
| `ste-write` | Write procedures and descriptions in STE |
| `ste-review` | Review/rewrite text for STE compliance |

## Installation

### Cursor / Claude Code

Add the skills directory to your agent configuration:

```json
{
  "skills": ["./path/to/skills"]
}
```

Or copy individual skill folders to `~/.cursor/skills/`.

### Other Agents

Each skill is a standalone `SKILL.md` file with YAML frontmatter (`name`, `description`) followed by instructions. Adapt to your agent's skill format as needed.

## Usage

Reference skills by name in your prompts:

> "Using the diataxis-classify skill, determine what type of documentation this content should be."

> "Review this procedure using the ste-review skill."

> "Write a tutorial for user authentication following the diataxis-tutorial skill."

## Sources

### Diátaxis

- **Author:** Daniele Procida
- **Website:** https://diataxis.fr
- **License:** CC-BY-SA 4.0

The Diátaxis skills paraphrase and adapt concepts from the Diátaxis website. Per the CC-BY-SA license, derivative content is attributed and shared under compatible terms.

### ASD-STE100 Simplified Technical English

- **Owner:** ASD (Aerospace, Security and Defence Industries Association of Europe)
- **Website:** https://www.asd-ste100.org/
- **Current Issue:** Issue 9, January 2025

The STE skills paraphrase the publicly available writing rules. They do not reproduce the copyrighted dictionary or specification text. Rule descriptions are based on:

1. Official ASD-STE100 website (https://www.asd-ste100.org/)
2. Wikipedia article "Simplified Technical English" (https://en.wikipedia.org/wiki/Simplified_Technical_English)
3. Original examples created for this project

The full ASD-STE100 specification is available free of charge by request from the STEMG at stemg@asd-ste100.org.

## Credits

- **Diátaxis framework:** Daniele Procida — https://diataxis.fr
- **ASD-STE100 standard:** ASD Simplified Technical English Maintenance Group (STEMG) — https://www.asd-ste100.org/

## License

This repository contains original content (skill instructions, examples, checklists) under the MIT license. See [LICENSE](./LICENSE).

**Note on Diátaxis content:** The Diátaxis framework is published under CC-BY-SA 4.0. The skills in this repository paraphrase and adapt those concepts. Per the ShareAlike requirement, any redistribution of Diátaxis-derived content should maintain attribution and compatible licensing.

**Note on STE content:** ASD-STE100 is a copyrighted standard owned by ASD. These skills describe the publicly known writing rules in paraphrased form and use original examples. They do not reproduce the controlled dictionary or specification text. For the authoritative specification, obtain a copy from the STEMG.
