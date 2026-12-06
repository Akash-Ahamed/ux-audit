# 01 - UX Fundamentals

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 1.
Covers: What is UX, the UX process, components of UX.
Notes are paraphrased; component model credited to Frank Guo (UXmatters, 2012).

---

## 1. What is User Experience?

**Definition:** UX is the whole experience a person has with a product, not just the moment of using it. It spans:
choosing -> acquiring -> learning -> using -> getting help/fixing -> upgrading or replacing.

### Qualities of a good experience
Useful, easy to learn, helpful, accessible (works on the devices, places and abilities the user has), attractive, pleasant or fun, connecting (to people or the organization), delightful. **Net result: satisfying.**

### Qualities of a bad experience
Stressful, confusing, ugly or inelegant, distracting (forces features irrelevant to the goal), inefficient, tedious (re-entering known info), condescending (ignores the user's skill and knowledge), inconsiderate (forces the designer's way). **Net result: frustrating.**

### Why it matters (business + user)
- Users succeed -> product goals succeed (purchases, visits, service uptake, health outcomes).
- Success -> return visits -> recommendations (a virtuous cycle).
- Goals differ by product, so "good UX" is judged against the product's purpose:
  - Retail (Amazon): buy, then enjoy the purchase; supported by reviews, recommendations, product info.
  - Municipal site: help residents find info and use services without calling or visiting.
  - Medical device (glucometer): improve health and **do no harm**; when design goals conflict, err toward safety; also convince providers and insurers.

### Why UX is hard
- You are not the user; even as a potential user, you don't represent all users.
- Software "thinks" differently from people; translating machine logic into human sense takes effort.
- First attempts are usually wrong; many cycles are needed.
- Software makes adding features easy, so products grow complex and lose focus.

### What makes it manageable
1. Iterative prototyping (fail fast, learn).
2. User-centered research and design methods.
3. Basic knowledge of human behavior (perception, action, emotion).
4. A process that lets you apply common sense with real user input.

### Audit questions
- [ ] What is this product's goal, and what is the user's goal? Do they align?
- [ ] Does the experience hold up across the whole journey (find, start, learn, use, get help, upgrade), not only the main screen?
- [ ] Which good/bad qualities above are visibly present?
- [ ] Is the design built around the designer's or developer's logic instead of the user's?
- [ ] Is feature bloat hiding the core task?
- [ ] In high-stakes contexts (health, finance, safety), does the design err toward safety?

### Red flags
Forced re-entry of known data; mandatory steps unrelated to the user's goal; one fixed path with no flexibility; ornamental features competing with core tasks; no help when users get stuck.

---

## 2. The UX Process

### Iterative cycle: Assess -> Design -> Build -> (repeat)
| Phase | What happens |
|---|---|
| **Assess** | Learn what users do now and what they need; define the problem space. Later: evaluate prototypes (user testing, inspection). |
| **Design** | Generate many ideas for solving the identified problems. |
| **Build** | Turn some ideas into prototypes (any representation good enough to get feedback). |

Repeat until the product is ready. Think of it as a **spiral** that starts outside with assessment and tightens toward the final design. Research and design must stay balanced.

### UX research methods
- **Interviews:** learn needs and current practices.
- **Observation:** watch real behavior; reveals what people can't articulate.
- **Surveys:** reach large audiences for attitudes and behaviors.
- **User testing:** can people accomplish tasks with the prototype or system?
- **Inspection methods:** experts apply best practices and heuristics to judge a design (this is the basis for heuristic evaluation, Module 6).

### UX design methods
- Personas, scenarios, user stories (who the users are, what they need to do)
- Sketching and ideation (many options before choosing)
- Storyboarding (does the interaction flow make sense?)
- Mapping and navigation design (do all functions fit together?)
- Comparative research (competitors, best practices, pitfalls)
- Low-, mid- and high-fidelity prototypes

### Human-behavior knowledge to apply
Perception (how people extract info from screens), action (how people decide and judge results), emotion (how it shapes decisions and satisfaction). Covered in Modules 3-4.

### Audit questions
- [ ] Is there evidence the product was tested and iterated, or does it feel shipped from a first draft?
- [ ] Do design decisions trace to user needs (personas, research) or to assumptions?
- [ ] Which stage of the spiral is this design in? Calibrate feedback to the stage: early = concept and flow; late = polish and detail.
- [ ] Which method best fits the question being audited (inspection now, user testing next)?

---

## 3. Components of UX (Guo's four components)

*Note: the lecture transcript sometimes says "adaptability," but the component it defines and demonstrates is **adoptability**. Use adoptability.*

| Component | Core question | Example from the course |
|---|---|---|
| **Value** | Is it useful? Does it meet a real need, and beat the alternatives? | VisiCalc: first spreadsheet; instant recalculation was a new capability, so it succeeded despite weak usability by modern standards. Later rivals (Lotus 1-2-3, Excel) won on usability. |
| **Usability** | Can users actually do what they need to? | Motorola Rokr: music phone linked to iTunes; real demand, but confusing access and a hard cap on visible songs made it fail. |
| **Desirability** | Is it attractive, fun, pleasant? | The original iPod and its scroll wheel: intuitive, elegant, enjoyable. |
| **Adoptability** | How easy is it to find and start using? | Duolingo's first-use flow: few choices, no account or payment before learning begins; asks for a profile later, once the user is engaged. |

**Key insight:** UX is multi-faceted. Strength in one component does not rescue weakness in another (Rokr: value without usability; VisiCalc: value overcame usability only until better competitors appeared).

### Research questions per component

| Component | Understanding users (early) | Evaluating designs (later) |
|---|---|---|
| Value | What do users need? What must the system provide? | Does the design meet those needs? |
| Usability | How do they do these tasks today? | Can they complete the tasks with this design? |
| Desirability | What do they like and dislike? What attracts them? | Is the design appealing, fun, elegant? |
| Adoptability | Where do they look for things? How do they make sense of new things? | Can they find and start using it the way we deliver it? |

### Audit questions
**Value**
- [ ] What need does this solve, and is it clearly communicated?
- [ ] Is it meaningfully better than alternatives?

**Usability**
- [ ] Can a first-time user complete the top 3 tasks without help?
- [ ] Are there arbitrary limits or hidden functions (as with the Rokr)?

**Desirability**
- [ ] Is the visual and interaction design pleasant and appropriate for the audience?
- [ ] Does it add delight without adding friction?

**Adoptability**
- [ ] Can users discover and reach the product easily (store, search, web)?
- [ ] Is time-to-first-value short? Are sign-up, payment and account creation deferred until needed?
- [ ] Are the first-run instructions clear?

### Red flags by component
- **Value:** feature-rich but no clear core purpose; solves a problem users don't have.
- **Usability:** hidden primary features; unexplained limits; users must learn the system's logic.
- **Desirability:** cluttered or dated visuals; off-brand tone for the audience.
- **Adoptability:** forced registration or payment wall before any value; hard-to-find entry point.

### Recommendation patterns
- Weak value -> return to user research; cut features not tied to a need.
- Weak usability -> simplify the primary path, surface hidden functions, test with real tasks.
- Weak desirability -> refine visual hierarchy, consistency and tone; keep changes from harming usability.
- Weak adoptability -> let users try before signing up; cut onboarding steps; improve discoverability.

---

## Quick reference (use at the start of any audit)
1. State the product goal and user goal.
2. Score Value / Usability / Desirability / Adoptability (note evidence for each).
3. Check the full journey, not only the screen in front of you.
4. Note where the design sits in the iterative process and which method (inspection, testing) suits the next step.
5. Hand off to heuristics (file 05) for detailed issue finding.
