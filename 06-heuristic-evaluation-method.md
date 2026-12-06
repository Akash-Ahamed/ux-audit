# 06 - Heuristic Evaluation Method and Next Steps

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 6.
Covers: heuristic evaluation, course wrap-up and further reading.
Notes are paraphrased.

---

## 1. What heuristic evaluation is

- A **discount UX research method**: cheaper and faster than usability testing (usually the gold standard) because **no users are needed**.
- An **inspection method**: a systematic, close read of the interface, applying Nielsen's 10 heuristics (file 05) to find and explain problems.
- Usable right now on any interface you are working on.

## 2. Procedure

1. **Scope:** choose the screens or interactions to evaluate (a whole system or a focused subset).
2. **Step through** each screen and interaction, applying the heuristics.
3. **Test error cases** (heuristics 5 and 9 depend on them) and inspect the **help system** and how it is reached (heuristic 10).
4. **Record every violation**, big or small, in the first pass. Note which heuristic each violates.
5. **Rate severity** for each problem: does it block task completion or only annoy?
6. **Prioritize:** pick the top 5-10, rank by severity (most severe first), and explain why each matters, using the heuristics, especially when communicating to a team or decision makers.

A long list is less useful for deciding what to fix than a short, ranked one.

## 3. Severity scale (four points)

| Rating | Meaning |
|---|---|
| 1 | Cosmetic; no real usability impact, maybe just annoying |
| 2 | Minor usability problem |
| 3 | Major problem; serious but not a showstopper |
| 4 | Usability catastrophe; imperative to fix, users can't succeed without it |

*(The lecture defines the endpoints, 1 = cosmetic and 4 = catastrophe, and gives 3 as "serious but not a showstopper." The label for 2 is the standard intermediate step.)*

## 4. Finding format (use in every report)

Each finding has:
1. **Finding:** a short statement of the problem.
2. **Severity:** 1-4.
3. **Heuristic violated:** by name.
4. **Description:** detail, including why it violates that heuristic and what the user impact is.
5. **Evidence:** screenshot marking where it occurs.
6. **Recommendation:** how to fix it.

### Example from the course
- **Finding:** total duration or time remaining isn't shown in the embedded video player.
- **Severity:** 3 of 4.
- **Heuristic:** visibility of system status.
- **Description:** videos lack total duration. Some progress is shown, but not enough for users to plan their time.
- **Evidence:** screenshot showing the player.
- **Recommendation:** add the total or remaining time.

## 5. How many evaluators

| Evaluators | Share of real problems found (vs. a full usability test) |
|---|---|
| 1 | about 35% |
| 5 | about 75% |
| 10 | about 85% |

- Sweet spot: **3-5 evaluators**, each working **independently**, then pooling findings and agreeing on severity and priority.
- Going past five brings diminishing returns (doubling from 5 to 10 adds about 10 points).
- A solo evaluation is still valuable: it finds about a third of problems, usually the most important ones.

## 6. Heuristic evaluation vs. user testing

| | Heuristic evaluation | User testing |
|---|---|---|
| Cost and speed | Cheaper, faster | Slower, costlier |
| Users needed | No (saves participants for later) | Yes (recruiting can be hard) |
| Realism | Lower | More realistic |
| Problems found | Fewer | More |
| Scope | Mainly usability | Also usefulness, desirability and other UX qualities |

Use them **together, iteratively**: user test early to confirm direction and functionality, heuristic evaluation on a refined prototype to shake out design bugs, then user test again to verify the fixes.

## 7. Audit checklist (heuristic evaluation)

- [ ] Scope defined (screens, flows, user type, platform)
- [ ] Each screen and state inspected, including **errors, empty states, loading states**
- [ ] **Help system** reviewed and how users reach it
- [ ] Every violation logged with heuristic, severity, evidence and recommendation
- [ ] Multiple evaluators used if possible (3-5), findings pooled
- [ ] Top 5-10 prioritized, ranked by severity, each with a "why it matters"
- [ ] Limits noted: no real users involved; recommend user testing for validation

---

## 8. Course wrap-up: scope and further reading

**Scope of the course:** mostly **usability** (one of the four UX components from file 01). Value, desirability and adoptability get lighter coverage.

### Suggested reading (as recommended in the wrap-up)
| Topic | Resource |
|---|---|
| Stages of action, gulfs, discoverability in depth | Don Norman, *The Design of Everyday Things* |
| Psychology mapped to concrete design dos and don'ts | Jeff Johnson, *Designing with the Mind in Mind* |
| Practical web and mobile usability principles | Steve Krug, *Don't Make Me Think* |
| Understanding user needs (value) | Goodman, Kuniavsky and Moed, *Observing the User Experience* |
| Emotional design (desirability) | Don Norman's follow-up book on emotion and design |
| Aesthetics and experience | Marc Hassenzahl, article in the *Encyclopedia of Human-Computer Interaction* (Interaction Design Foundation) |
| Web accessibility | University of Washington accessibility video |

### Extension ideas to apply in audits
- **Value:** no general rule; needs vary by user and system, so understand the specific users' needs through research methods.
- **Desirability, three levels of emotional response (Norman):** **visceral** (fast, primitive reactions to color, motion), **behavioral** (use and usability), **reflective** (associations with values, identity and other systems).
- **Experience as a whole (Hassenzahl):** experience is a meaningful whole made sense of through remembered stories; there is more to it than features or usability.
- **Service design:** designing the relationship between provider and user. Map the **customer journey** (start, progress, end) and design **multiple touchpoints** to be consistent with each other.
- **Adoptability and accessibility:** can users with different motor, sensory and cognitive abilities find, access and begin using the product? A large field, but audit for it.

### Audit questions (beyond the heuristics)
- [ ] Is accessibility reviewed (motor, sensory, cognitive)?
- [ ] Does the emotional experience fit the product (visceral, behavioral, reflective)?
- [ ] Is the full service journey and every touchpoint consistent, not just one interface?
- [ ] Are findings validated against real user needs (value), not just heuristics?

---

## Quick reference (running an evaluation)
1. Scope -> 2. Inspect every state (incl. errors and help) -> 3. Log all violations -> 4. Rate severity 1-4 -> 5. Rank the top 5-10 -> 6. Write each in the finding format -> 7. Pool with other evaluators (3-5) -> 8. Recommend user testing to validate.
