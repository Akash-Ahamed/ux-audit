---
name: ux-audit
description: Audit a UI, screen, flow, prototype or app for UX problems and give ranked recommendations, using the framework from the Coursera course "Introduction to User Experience Principles and Processes" (Nielsen's 10 heuristics, Norman's action model, Gestalt, memory). Use when asked to "audit this screen/flow/app", "give UX feedback", "heuristic evaluation", "review this design", or when given a screenshot, mockup or URL to critique for usability.
---

# UX Audit

Run a heuristic evaluation and write a ranked report. This file is the entry point; the detail lives in the reference files in this folder.

## Steps

1. **Scope.** Confirm what is being audited (screens, flow, user, platform) and its fidelity. If the user gave only a screenshot, say so in the report. For low or mid-fidelity work judge function and flow, not visual polish (file 02).
2. **Set the frame.** State the product goal and user goal; note the four UX components (file 01).
3. **First glance.** What does the eye hit first, and is it the primary task? Use file 03.
4. **Walk the top 3 tasks** through the 7 stages of action and mark any gulf of execution or evaluation (file 04).
5. **Apply the 10 heuristics** to every screen and state, including errors, empty, loading and help (file 05). Use `audit-checklist.md` as the working list.
6. **Log every violation, rate severity 1-4, rank the top 5-10.** Procedure, severity scale and finding format are in file 06.
7. **Write the report** with `audit-report-template.md`.

## Rules

- Only report what you can see or were told. If a state (error, help, empty) was not provided, list it under "Not covered" instead of guessing.
- Every finding needs evidence, a named heuristic or principle, a severity and a concrete recommendation.
- Keep the final report to a ranked short list. A long unranked list is not useful.
- You are the only evaluator and no real users were involved, so state that limit and recommend user testing to validate.
- Recommend the smallest design change that fixes the problem.

## Files

| File | Use for |
|---|---|
| `audit-checklist.md` | Working pass/fail list |
| `audit-report-template.md` | Output format |
| `01-ux-fundamentals.md` | Goals, four UX components |
| `02-design-process-and-prototyping.md` | Fidelity, what feedback fits which stage |
| `03-perception-and-memory.md` | Visual hierarchy, grouping, memory load |
| `04-action-and-design-principles.md` | 7 stages, gulfs, affordance, signifier, feedback, constraints |
| `05-usability-heuristics.md` | The 10 heuristics with checks, red flags, fixes |
| `06-heuristic-evaluation-method.md` | Procedure, severity scale, finding format |
