# Audit Checklist

One-page pass/fail pass distilled from files 01-06. Work top to bottom. Mark each item Pass, Fail or N/A. Every Fail becomes a finding (format in `audit-report-template.md`, severity scale in file 06). Detail for each item is in the file named in brackets.

Before you start: state the product goal, the user goal, the target user, the platform, and the fidelity of what you are auditing (low/mid-fi: judge function and flow, not polish; see file 02).

---

## A. First glance (file 03)
- [ ] The primary task or action is visible on first view, without scrolling.
- [ ] The first thing the eye lands on is the right thing; there is one clear focal point.
- [ ] Pop-out (color, motion, contrast) is reserved for what needs attention; nothing else competes.
- [ ] Related items are grouped (proximity, similarity, common region); unrelated items are separated.
- [ ] Repeated items (cards, rows) share one structure, so they are easy to compare and skim.
- [ ] Lists are short or chunked; filters, sort or compare exist when there are many items.
- [ ] No step asks users to remember something from an earlier screen.
- [ ] Labels, icons and metaphors are familiar; the product is consistent inside and follows platform norms.

## B. Task walk-through (file 04)
Pick the top 3 tasks. For each, walk the 7 stages: goal, intention, select action, execute, perceive, interpret, evaluate.
- [ ] A first-time user can tell what the system can do for their goal (goal and intention).
- [ ] They can tell which control serves their intention (select action).
- [ ] The control is easy to find and operate (execute).
- [ ] The result is visible and noticed (perceive).
- [ ] The result is clear, and the user can tell whether they are closer to the goal (interpret, evaluate).
- [ ] Gulf of execution: no instructions or signs are needed to explain a basic action.
- [ ] Gulf of evaluation: every input gets visible feedback; no repeated clicking because nothing seems to happen.
- [ ] Affordance: interactive things look interactive, and non-interactive things don't.
- [ ] Signifier: labels, icons and states say what will happen.
- [ ] Constraint: invalid actions are disabled (with a visible reason) and options are limited on key screens.
- [ ] Conceptual model: the screen alone gives a correct picture of how the system works.

Note for each failure: which stage, and execution or evaluation gulf.

## C. The 10 heuristics (file 05)
Include error, empty, loading and help states, not just the happy path.
1. **Visibility of system status**
   - [ ] Every action gives feedback; busy, saving and idle states are clear.
   - [ ] Unavailable actions look disabled.
   - [ ] Operations over about 10 s show progress and an estimate.
2. **Match with the real world**
   - [ ] All wording is in the user's language, with no jargon, codes or internal terms.
   - [ ] The flow follows the order users would naturally follow.
3. **User control and freedom**
   - [ ] Every multi-step process has a visible Cancel or Back that keeps entered data.
   - [ ] Significant or destructive actions can be undone (and redone).
4. **Consistency and standards**
   - [ ] One term and one icon per meaning; similar screens share structure.
   - [ ] Platform and web conventions are followed, or any break has a clear benefit.
5. **Error prevention**
   - [ ] Structured input uses pickers or split fields, not free text.
   - [ ] Validation is inline, not only after submit.
   - [ ] Irreversible actions ask for confirmation and state the consequence; known-failure actions are blocked.
6. **Recognition rather than recall**
   - [ ] Options, commands and instructions are visible at the point of use.
   - [ ] Where recall is unavoidable (passwords, commands, voice), there are cues: autocomplete, hints, suggestions.
7. **Flexibility and efficiency**
   - [ ] Novices have a visible path and experts have a faster one (shortcuts, bulk or quick actions).
   - [ ] Frequent items can be saved, favorited or customized; personalization is optional.
8. **Aesthetic and minimalist design**
   - [ ] Every element earns its place; rarely needed information is tucked away.
   - [ ] There is a clear visual hierarchy and users can skim and skip.
9. **Error recovery**
   - [ ] Messages are plain language, say what went wrong, and say how to fix it.
   - [ ] They appear near the cause, and user input is preserved.
   - [ ] Dead ends (404, empty results, offline, timeout, permission failure) offer a way forward.
10. **Help and documentation**
    - [ ] Core tasks work without help.
    - [ ] Help is findable from where users get stuck, searchable, task-organized, and written as short numbered steps.
    - [ ] Contextual help (hints, tooltips, "learn more") exists at the point of need.

## D. The four UX components (files 01 and 06)
- [ ] **Value:** a real user need is solved and clearly communicated; it is meaningfully better than the alternatives; no feature bloat hides the core task.
- [ ] **Usability:** a first-time user can finish the top 3 tasks without help; no hidden features or arbitrary limits. (Mostly covered by sections B and C.)
- [ ] **Desirability:** the visual and interaction design is pleasant and fits the audience, and adds delight without adding friction.
- [ ] **Adoptability:** the product is easy to find and start; time to first value is short; sign-up and payment are deferred until needed; first-run guidance is clear.
- [ ] **Beyond the heuristics (file 06):** accessibility (motor, sensory, cognitive) is reviewed; the full journey and all touchpoints are consistent; high-stakes contexts (health, finance, safety) err toward safety.

---

## Close-out
- [ ] Every Fail is logged with heuristic or principle, severity 1-4, evidence and recommendation.
- [ ] The top 5-10 are ranked by severity, each with why it matters.
- [ ] Limits are stated: no real users were involved; recommend user testing to validate.
