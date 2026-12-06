# 04 - Action Model and Design Principles

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 4.
Covers: Seven Stages of Action, Gulfs of Execution and Evaluation, discoverability design principles.
Model credited to Don Norman (*The Design of Everyday Things*, first published 1986 as *The Psychology of Everyday Things*).
Notes are paraphrased.

---

## 1. Seven Stages of Action

How people act to pursue a goal, whether with a door, an espresso machine or a website.

| # | Stage | Side |
|---|---|---|
| 1 | Form a **goal** | Execution |
| 2 | Form an **intention** to act toward it | Execution |
| 3 | **Select** an action from those available | Execution |
| 4 | **Execute** the action | Execution |
| 5 | **Perceive** the new state of the world | Evaluation |
| 6 | **Interpret** that state | Evaluation |
| 7 | **Evaluate** the outcome: did it move me closer to the goal? | Evaluation |

After stage 7 the person updates the goal (next goal, or a new one). The cycle repeats many times inside any larger goal.

### Worked example (web)
Goal: buy a book as a gift. Immediate goal: find it. Intention: search. Select: use the search box. Execute: type the title. Perceive: results appear. Interpret/evaluate: the right book is listed, so progress. New goal: view the book and add to cart. Repeat.

### How to use it in an audit
Break any task into these stages and walk the user through each step. At the stage where the user would stall, you've found the problem:

| Where it breaks | What it looks like |
|---|---|
| Goal/intention | User doesn't know what the system can do for them |
| Select action | User can't tell which control or path serves the intention |
| Execute | Control is hard to find, reach or operate |
| Perceive | Result is not visible or not noticed |
| Interpret/evaluate | Result is visible but unclear, ambiguous or misleading |

### Audit questions
- [ ] For the top 3 tasks, can I list the user's goal, intention, chosen action, execution, perception and evaluation at each step?
- [ ] At which stage could a first-time user get stuck?
- [ ] Is each stage supported by what is on screen (not by what the user must already know)?

---

## 2. Gulfs of Execution and Evaluation

| Gulf | Stages | The user's question | Failure |
|---|---|---|---|
| **Execution** | 2-4 (the way in) | "How do I do what I want here?" | Can't map goals onto available actions |
| **Evaluation** | 5-7 (the way out) | "What happened? Did it work?" | Can't tell the state of the system or whether progress was made |

### Course examples
- **Gulf of execution:** a glass door that needs multiple signs ("Push this glass door", "do not push the black button", "push the door on the right"). Signs patch a design that doesn't show what to do. **Better:** a push bar that makes the action obvious in the object itself.
- **Gulf of evaluation:** crosswalk buttons with no sign that a press registered, so people press repeatedly. **Better:** a light that turns on when the input is received.

### Bridging the gulfs
- Understand users' goals and how they think about reaching them.
- Make likely actions **visible, expected, and clear**, named in language and imagery tied to the user's goals.
- Make results **visible and understandable**, with feedback showing whether the action worked and whether it moves toward or away from the goal.

### Audit questions
**Execution**
- [ ] Are the actions users need visible when needed?
- [ ] Do labels and icons match the way users think about the goal?
- [ ] Does the user know what will happen before acting?
- [ ] Does the design rely on instructions or help text to explain basic actions? (a sign the gulf is not bridged by the design itself)

**Evaluation**
- [ ] Does every action produce visible feedback that the input was received?
- [ ] Is it clear whether the action succeeded, failed or is in progress?
- [ ] Can the user tell if they are closer to the goal?

### Red flags
Instructions or signs patching a confusing control; repeated clicking because nothing seems to happen; hidden actions; status that must be inferred; messages that don't say what happened.

---

## 3. Discoverability design principles

Users need to discover **what the system can do** and **how to operate it**. Five tools support that (plus two for deeper understanding).

### 3.1 Affordances
A feature of an object or environment that indicates the **possibility of action** (a door knob fits the hand and suggests grasping; a raised button suggests pressing). In graphical interfaces they are **perceived**, not real: a raised or shadowed button *looks* pressable.
- **Audit:** do interactive things look interactive (buttons, links, inputs)? Do non-interactive things avoid looking interactive?

### 3.2 Signifiers
Explicit signs or cues telling users **what will happen** if they act (the words Start and Stop on a button; a worn path across a field).
- Affordances say *where* to act; signifiers say *what will result*. They work together, and signifiers matter most when many actions share the same affordance (a row of identical nav buttons needs labels).
- **Conventions can substitute:** users know to click plain nav text on familiar sites. In a **new domain** or with unfamiliar patterns, use both affordance **and** signifier. Amazon Dash is a lone pressable button; it works because the affordance is clear and the context is narrow.
- **Audit:** are labels, icons and states clear about the result? Is anything relying on convention that this audience doesn't share?

### 3.3 Feedback
Users must know the system **received** the input and **what it did** with it. Multiple levels help.
- Example: an iPhone password field briefly shows each typed character before cloaking it (confirms receipt, allows correction), and a failed sign-in explains the problem and offers fixes (reset, try another).
- **Audit:** is there immediate feedback for each input (press, hover, loading, success, error)? Do error messages say what happened and what to do?

### 3.4 Constraints
Guide users to correct actions by **disabling unavailable actions** and **limiting the number of options**.
- Examples: a Start button disabled while running, leaving only Stop; Google Docs' table menu allows only "Insert table" until a table exists; Google's home page offers almost one action (search), which makes errors hard, unlike a busier portal page where extra options distract.
- **Audit:** are impossible or invalid actions disabled (and is it clear why)? Can options be reduced on key screens? Is the primary path uncluttered?

### 3.5 Conceptual models
The user's mental picture of how the system works. The designer's model lives in their head; users only get the **system image** (what the interface shows) plus trial and error, so their model often differs.
- Good: a car A/C with a clear temperature slider and fan control. Poor: a four-button digital watch with no clear mapping from buttons to modes, so learning requires trial or a manual.
- Support models with **affordances, signifiers, feedback and constraints**, plus:
  - **Consistency:** what users learn in one place applies elsewhere.
  - **Metaphor:** build on known systems: file and folder, trash or recycle bin (discard, but recoverable), shopping cart (select separately from paying).
- **Audit:** after using it, could a user predict what an unused feature would do? Do controls map clearly to results? Are metaphors accurate (and not misleading where they break down)?

### Red flags (principles)
Flat, look-alike elements with no cue which are clickable; ambiguous icons without labels; actions that give no response; available actions that fail when used; extra choices crowding the primary action; controls whose mapping must be learned by trial and error; inconsistent behavior across the product.

### Recommendation patterns
Add affordance cues (shape, depth, color, cursor change) to interactive items; add labels or tooltips for ambiguous controls; add immediate state feedback (pressed, loading, saved); disable or hide invalid actions and explain why; trim options on key screens; make the first-time system image match a familiar model or metaphor; apply consistent patterns across screens.

---

## Quick reference (action-model pass)
1. Pick a key task. List the 7 stages at each step.
2. Mark the stage where users would stall, and whether it's an **execution** or **evaluation** gulf.
3. Check the five tools at that point: **affordance, signifier, feedback, constraint, conceptual model** (plus consistency and metaphor).
4. Recommend the smallest design change that bridges the gulf without needing instructions.
5. In testing, watch for repeated clicks (evaluation gulf) and hesitation or wrong-control clicks (execution gulf).
