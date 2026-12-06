# UX Audit

A Claude skill and Markdown knowledge base for auditing user interfaces, screens, flows and apps, and giving ranked UX recommendations. It turns the topics of a UX course into a repeatable heuristic evaluation: a checklist, a method, and a report template.

Based on notes (paraphrased, not transcripts) from *Introduction to User Experience Principles and Processes* (University of Michigan, on Coursera). This project is not affiliated with or endorsed by the university or Coursera.

## What's inside

| File | Contents |
|---|---|
| `SKILL.md` | Skill entry point: when to use it and the 7-step audit procedure |
| `audit-checklist.md` | One-page pass/fail checklist |
| `audit-report-template.md` | Report format: scope, ranked priorities, findings, limits, next steps |
| `01-ux-fundamentals.md` | What UX is; the four components (value, usability, desirability, adoptability) |
| `02-design-process-and-prototyping.md` | Design process, prototype fidelity, sketching |
| `03-perception-and-memory.md` | Visual perception, Gestalt grouping, short- and long-term memory |
| `04-action-and-design-principles.md` | Seven stages of action, gulfs, affordances, signifiers, feedback, constraints |
| `05-usability-heuristics.md` | Nielsen's 10 heuristics with checks, red flags and fixes |
| `06-heuristic-evaluation-method.md` | Procedure, severity scale (1-4), finding format |

## Install as a Claude Code skill

Personal (all projects):

```bash
git clone https://github.com/Akash-Ahamed/ux-audit.git ~/.claude/skills/ux-audit
```

Single project: clone into `.claude/skills/ux-audit` inside that project.

Then ask Claude something like: "Audit this screen" with a screenshot, mockup or URL.

## Use without Claude Code

- **Claude Project (claude.ai):** upload the Markdown files as project knowledge and ask for an audit.
- **Any other tool or by hand:** the files are plain Markdown. Start with `audit-checklist.md`, and write the result with `audit-report-template.md`.

## Limits

A heuristic evaluation involves no real users. It finds fewer problems than user testing and judges mainly usability, not usefulness or desirability. Use the report to decide what to fix, then validate with user testing.

## Credits

- Heuristics: Jakob Nielsen
- Action model, gulfs, affordances and signifiers: Don Norman, *The Design of Everyday Things*
- Four components of UX: Frank Guo (UXmatters, 2012)
- Course: University of Michigan, via Coursera

## License

MIT for the files in this repository (see `LICENSE`). The ideas credited above belong to their authors.
