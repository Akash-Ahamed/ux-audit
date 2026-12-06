# 02 - Design Process, Prototyping and Sketching

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 2.
Covers: UX design overview, prototypes, sketching, history of UX.
Notes are paraphrased. Quotes are attributed to the people named in the lectures.

---

## 1. What "design" means in UX

- Design is **how it works**, not only how it looks (Steve Jobs). It is a **plan** for arranging elements to achieve a purpose (Charles Eames, as given in the lecture).
- The elements in UX are text, icons, buttons, images, controls, and so on.
- The solution should look good too, but beauty is a check at the end, not the starting point (Buckminster Fuller).
- **Design is about solving problems, and finding them** (Bryan Lawson). Restating a vague problem until you can say what a solution must do is part of the work.

### Example: Zappos
"People need shoes" unpacks into: convenient, fast delivery, matches personal style, reliable, inspiring for people who don't know what they want, works across many tastes. The unpacked needs become the criteria a solution is judged against.

### General design process (5 steps)
| Step | What happens | UX equivalent |
|---|---|---|
| 1. Understand the problem | Know it well enough to picture what a solution needs | Assessment: study users, tasks, context |
| 2. Generate possible solutions | Produce many candidates | Sketching, storyboards, wireframes |
| 3. Analyze and select | Check candidates against the criteria; pick the promising ones | Apply the problem criteria **and** UX criteria |
| 4. Embody | Build a prototype | Prototypes (lo/mid/hi-fi) |
| 5. Assess and find new problems | Surface missed requirements and constraints, then loop back | User testing, inspection |

Example from the course: a designer's 50-problems-in-50-days project. At a hostel with language barriers he gathered staff questions on sticky notes, grouped them into themes, drew pictograms, prototyped rapidly, and ended with a pointing book for guests. It went from problem to prototype in one day.

### What is special about UX design
- **Interactive:** time-based, built on action-response rules. Design the commands users can issue **and** the response (what is shown, which new commands appear).
- **Complex system behavior** pushes usability to the front.
- **Context is critical:** other devices, people, and concurrent activities affect use.

### Audit questions
- [ ] What problem is this design solving, and is it stated clearly enough to judge the solution by?
- [ ] Does the design only decorate, or does the structure actually support the task?
- [ ] For each action, is the response clear (feedback, new options, state change)?
- [ ] Does the design fit the context of use (device, environment, interruptions, other people)?
- [ ] Is there evidence that multiple alternatives were considered, or only one?

### Red flags
"Make it pretty" applied to a function that was never worked out; unclear primary action or response; design only valid in ideal conditions; no sign of alternatives explored.

---

## 2. Prototypes

**Definition:** a representation of a design made before the final solution exists (Bill Moggridge). Many are built on the way to the final.

### Why prototype
| Purpose | Meaning |
|---|---|
| Reification | Make ideas concrete so they can be tested |
| Reflection | Judge whether the idea meets the goals |
| Communication | Bring stakeholders into the conversation |
| Assessment | Use in user testing, inspection and feedback |

Forms vary: verbal description, sketch, storyboard, flow diagram, physical model, video, spec. In UX, usually a representation of the system **as end users will experience it**.

### Fidelity ladder
| Level | Addresses | Ignores | Typical form |
|---|---|---|---|
| **Low-fi** | Functionality, organization of functions, task flow and coverage | Graphics, color, fonts, programming, real data | Paper; cheap, disposable |
| **Mid-fi** | All of low-fi, plus layout of fields and controls, some interactivity and navigation | Final graphics, fonts, color, images; little or no code; fake data | Wireframes, clickable mockups |
| **High-fi** | All the above, plus graphic design, interaction details (animation), realistic data | Back-end logic; may lack full coverage | Polished, near-final screens |

### Principles
- **Economic principle of prototyping (Lim, Stolterman, Tenenberg):** the best prototype is the simplest and most efficient one that makes a design idea's possibilities **visible and measurable**. Choose the fidelity that answers the question that matters at this stage.
- **Avoid premature commitment:** high-fidelity work early wastes resources and makes stakeholders emotionally and cognitively attached to ideas that may be dead ends.
- **Low-fi invites honest critique:** people give franker feedback on something that looks unfinished (Moggridge).
- Fidelity rises as the design stabilizes, because cost rises with it.

### Where prototyping fits
Assess needs -> set criteria and constraints (personas, scenarios, user stories, requirements) -> ideate, sketch, select, synthesize -> **prototype** -> assess (user testing, inspection, stakeholder feedback) -> repeat.

### Audit questions (what you are looking at)
- [ ] What fidelity is the thing I'm auditing? Is my feedback matched to it?
  - Low/mid-fi: comment on function, flow, task coverage, layout. Do **not** critique color, fonts or polish.
  - High-fi: comment on visual design, interaction detail, microcopy, realistic-data edge cases.
- [ ] Does the prototype cover the **tasks** users need (task coverage), not just the happy path?
- [ ] Is the prototype using placeholder data that could hide real-world problems (long names, empty states, errors)?
- [ ] Are feedback requests and decisions at the right stage, or is polish being added before the basics are validated?

### Red flags
High-fidelity polish on an unvalidated concept; stakeholders defending a design because of sunk cost; prototype has only one path; feedback concentrated on visual details of a rough draft.

---

## 3. Sketching

**Definition:** a cheap, fast representation of an idea. Qualities: quick, timely, inexpensive, disposable, plentiful, minimal detail, ambiguous (leaves room for alternatives).

Sketching is an **activity**, not only an output. The thinking matters more than the drawings (Bill Buxton). Aims: reflect, explore the design space rapidly, communicate at the right level for the stage.

### How
- Use pencil and paper or a whiteboard; software forces premature decisions on color, font and layout.
- Aim for **quantity over quality**. You don't need drawing skill.
- Sketch the **problem** (storyboards of someone experiencing it), the **solution** (what solved looks like) and the **system** that would deliver it.

### Sketch vs. prototype (Buxton's contrast)
| Sketch | Prototype |
|---|---|
| Evocative, suggests possibilities | Didactic, explains an idea |
| Explores | Refines |
| Raises questions | Answers them |
| Proposes | Tests |
| Tentative, noncommittal | Specific, committed |

A sketch can be a prototype and vice versa. Think of a spectrum.

### Generation vs. convergence
| Phase | Focus | Mode |
|---|---|---|
| **Generation** (sketching) | Quantity, expand the design space | Defer judgment; lateral thinking |
| **Convergence** (prototyping) | Synthesize, critique, eliminate, promote | Apply criteria from user needs and requirements |

The two alternate repeatedly through a project.

### When stuck
- **Brainstorming** (group, structured).
- **Matrix / morphological analysis:** grid of ideas vs. criteria; force every cell to be filled.
- **Worst idea:** list the worst possible solutions, then ask what makes them bad and invert it.

### Audit questions
- [ ] Is there evidence a range of options was explored before this solution was chosen?
- [ ] Is the team converging (critiquing against criteria) or still generating? Is my feedback suited to that phase?
- [ ] When recommending, can I offer 2-3 alternatives (sketches), not just one prescribed fix?

### Recommendation patterns
Suggest quick paper sketches of alternatives before changing the build; recommend a lower-fidelity prototype to test a risky idea cheaply.

---

## 4. A brief (incomplete) history of UX

Why it matters for audits: the **terms** you hear in the field come from different eras. Knowing them helps you read job descriptions, standards and legacy documents.

| Era | What happened | Terms and takeaways |
|---|---|---|
| Early 1980s | Personal computing: non-programmers start using computers | **HCI** (human-computer interaction): the academic field. Landmarks: *The Psychology of Human-Computer Interaction* (Card, Moran, Newell, 1983); first CHI conference (1982). |
| Late 1980s | Practice emerges | *User Centered System Design* (Norman and Draper, 1986): user-centered design. *Designing the User Interface* (Shneiderman, 1987): first HCI textbook. *The Psychology of Everyday Things*, later *The Design of Everyday Things* (Norman, 1988). |
| 1980s-90s practice | Usability as a software-engineering concern | **Usability testing** done late, only to validate. **UI design** often a late "pretty face" on settled functionality. |
| 1990s-2000s | Web: first page 1991; Mosaic browser 1993; commerce allowed 1995; Amazon; dot-com bubble | Huge growth in web design and users. Old usability/UI approaches proved insufficient. |
| Web design era | **Interaction design** (term from the mid-1980s, Verplank and Moggridge) adopted by web designers | Moves past late-stage UI polish and late testing; involved earlier in deciding what the interaction should be; separates professional practice from academic HCI and from software engineering. |
| 2000s-2010s | Computing leaves the workplace (households 13% in 1985, 44% in 2000, near-universal by 2014); mobile phones exceed one per person | Computing as a way of life; ongoing customer relationships across sites, apps and services. |
| Today | UX merges with marketing, branding, market research, product strategy, physical design (mobile, wearables, IoT) | UX is strategically central, not an afterthought. |

### Specializations
- **Research:** qualitative (interviews, ethnography) vs. quantitative (analytics, clickstream).
- **Design:** visual, interaction, information architecture.
- **Overarching:** project management, UX strategy.

**Core message:** the history of UX is the history of **user-centered design**: terms change, the user stays at the center. Know the big picture even if you specialize.

### Audit questions
- [ ] Is UX involved early (strategy, requirements) or only at the end (polish, validation)?
- [ ] Are research and design both present, and balanced?
- [ ] Does the product treat the experience as an ongoing relationship (across channels and over time)?

### Red flags
Usability testing scheduled only at release; UI design handed a finished feature list; no cross-channel consistency; UX excluded from product-strategy decisions.

---

## Quick reference
1. Identify the **fidelity and phase** of what you're auditing; tailor feedback to it.
2. State the **problem** the design is supposed to solve; judge the solution against it.
3. Check for **evidence of exploration** (alternatives, sketches) and **iteration**.
4. Check the **action-response** pairs and the **context of use**.
5. Recommend **cheap next steps** (sketch, paper prototype, quick test) before expensive rework.
