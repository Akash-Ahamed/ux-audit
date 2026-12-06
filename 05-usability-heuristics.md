# 05 - Usability Heuristics (Nielsen's 10)

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 5.
Heuristics credited to Jakob Nielsen. Notes are paraphrased.

**Status:** all 10 heuristics complete.

---

## 0. Heuristics vs. guidelines

- **Guidelines** are rules or advice for designing a specific type of system. Examples: the US government web guidelines (300+ items, each with rationale, examples, importance and strength of evidence, such as "show users where they are" with highlighted tabs and breadcrumbs); Android's recommendation of touch targets of at least about 9 mm per side for motor accessibility.
- **Drawbacks of detailed guidelines:** platform-specific (hard to reuse across web, e-commerce, Android, Windows) and numerous (overwhelming to apply).
- **Choosing a guideline set:** Is it user-experience focused (not just branding or aesthetics)? Does it cover the important best practices? Does it fit your platform? Is it small enough to use efficiently?
- **Heuristic = rule of thumb**, more general than a guideline, so a smaller set applies in more situations. Nielsen's 10 were derived from a systematic review of usability problems across many systems and tests, designed to be small, complete and teachable in a few hours. They are supported by the perception, memory and action theory in files 03 and 04.

### The ten
1. Visibility of system status
2. Match between system and the real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose and recover from errors
10. Help and documentation

### Severity scale for findings
Use the four-point scale from Module 6 (see file 06): 1 = cosmetic, 2 = minor, 3 = major (serious, not a showstopper), 4 = catastrophe (must fix).

---

## H1. Visibility of system status

**Statement:** The system should always keep users informed about what is going on, through appropriate feedback within a reasonable time.

**Why:** Showing available actions bridges the gulf of execution; showing how the system responded bridges the gulf of evaluation (files 03-04: feedback, constraints).

### How it shows up
1. **Feedback at multiple levels:** hover or underline on links, click response, explicit result messages (Gmail's "12 conversations marked as read" with an Undo).
2. **Showing which actions are available now:** PowerPoint grays out text formatting until text is selected.
3. **General availability:** busy cursor or indicator when the system can't accept input.
4. **Progress for long operations:** progress bars and time estimates (Windows update, Chrome download).

### Response-time rules of thumb
| Response time | User perception | What to show |
|---|---|---|
| <= 0.1 s | Instantaneous | Nothing needed; aim for this |
| 0.1-1 s | Noticeable but tolerable | No indicator needed |
| 1-10 s | Annoying but users will wait | Wait cursor or spinner |
| > 10 s | Users lose focus and leave | Run in background; show progress and an estimate; let users do something else |

### Audit questions
- [ ] Does every click, tap or input produce visible feedback?
- [ ] Is it clear what the system is doing right now (loading, saving, processing, idle)?
- [ ] Are unavailable actions visibly disabled?
- [ ] Do long operations show progress and estimated time?
- [ ] After a significant action, is the result confirmed (and undoable where appropriate)?

### Red flags
Buttons with no pressed or loading state; silent saves; spinners with no end or estimate; actions that appear to do nothing; no sign the system is busy.

### Fixes
Add hover, pressed and loading states; show success confirmations; gray out unavailable actions; use progress bars with estimates beyond 10 s; add background processing.

---

## H2. Match between the system and the real world

**Statement:** Speak the user's language with familiar words, phrases and concepts rather than system-oriented terms. Follow real-world conventions, presenting information in a natural and logical order.

**Why:** Leverages existing schemas, perceived affordances and signifiers, and users' existing conceptual models.

### How it shows up
- **Language:** avoid leaked implementation language. Course examples: "doesn't understand the event sysodisA message"; "Error: node was not found"; a research tool full of terms like "init file," "path mode," "define codes."
- **Order of operations:** mirror the real-world sequence. In the real world you write on paper first and decide later whether to keep it, so digital documents should let you create and write first, then save, name and place. Don't force naming and filing before the work exists.
- **Metaphor:** shopping cart (add, remove, abandon without buying) and document (create, save, delete, copy, share) let users infer further capabilities.

### Audit questions
- [ ] Would the target user know every label, term and message without technical knowledge?
- [ ] Does any text expose internal system terms, codes or database language?
- [ ] Does the workflow follow the order users would naturally follow?
- [ ] Do metaphors hold up, and do users correctly infer what else is possible?

### Red flags
Jargon labels; developer-written error text; forced up-front decisions (naming, categorizing) that real-world tasks defer; metaphors that mislead.

### Fixes
Rewrite copy in user terms (use card sorting or user vocabulary); reorder flows to the natural sequence; defer non-essential decisions; drop or fix broken metaphors.

---

## H3. User control and freedom

**Statement:** Users often choose functions by mistake and need a clearly marked emergency exit. Support undo and redo.

**Why:** Mistakes are inevitable; users must be able to reformulate goals and abandon what they started (seven stages, file 04); users learn by trial and error, trying things just to see what happens.

### How it shows up
- **Emergency exits:** cancel or stop (e.g., stop an update installation and return to what you were doing).
- **Undo and redo:** roll back a change and get back to a previous state. Redo matters because the undo itself can be the mistake. Works at many levels: text formatting, file deletion, etc.

### Audit questions
- [ ] Can users cancel or back out of every multi-step or time-consuming process?
- [ ] Is there undo (and redo) for destructive or significant actions?
- [ ] Can users go back without losing entered data?
- [ ] Is the exit visible and clearly labeled?

### Red flags
No cancel on wizards; destructive actions with no undo; back button wipes form data; modal dialogs with no escape.

### Fixes
Add Cancel and Back; implement undo and redo (or soft-delete with restore); keep user input when going back; make exits visible.

---

## H4. Consistency and standards

**Statement:** Users should not have to wonder whether different words, situations or actions mean the same thing. Follow platform conventions.

**Why:** Uses users' schemas; presents a coherent conceptual model that is easier to learn.

### How it shows up
- **Language, layout and behavior:** use one term for one thing (don't mix save and commit, or search and submit query, for the same function). If they mean different things they should behave differently.
- **Within a product:** Amazon product pages present the same information in the same order whatever the product (image, alternate views, zoom, ratings, price).
- **Across a suite:** Google Docs and Sheets share menu order and formatting bar; Word Online resembles them. Competitors benefit from borrowing patterns so switching is easy.
- **Platform conventions:** deviate only with a good reason. Course counter-example: a site with nonstandard, hover-only numbered navigation that made it hard to see where else to go.

### Audit questions
- [ ] Is each term, icon and control used for one meaning only?
- [ ] Do similar screens share structure and placement?
- [ ] Does the product follow platform and web conventions (nav placement, link styling, form behavior)?
- [ ] Across related products, are patterns shared?
- [ ] If a convention is broken, is there a clear benefit?

### Red flags
Same action called different names; same label doing different things; novel navigation hidden behind hover; patterns that differ screen to screen.

### Fixes
Create a terminology list and a UI pattern library; align with platform guidelines; reuse components; remove unjustified novelty.

---

## H5. Error prevention

**Statement:** Better than a good error message is a design that prevents the problem. Eliminate error-prone conditions, or check for them and ask for confirmation before committing.

**Why:** Mistakes are common and users don't read everything on screen; having given the information doesn't mean they noticed it.

### Techniques (weakest to strongest; the date-field example)
1. Bare field: users enter a wrong format, then get an error.
2. Format hint in the prompt: better, but many won't read it.
3. **Constraints in the structure:** separate, labeled, sized fields (month, day, year). Best of the three.
4. **In-process feedback:** validate as the user types (sign-up form flags invalid email or weak password before submit).
5. **Confirmation for risky or irreversible actions:** emptying the trash warns it can't be undone.
6. **Block actions likely to fail:** Android refuses a system update when the battery is too low, since a failure mid-update would corrupt the system.

### Audit questions
- [ ] Are inputs constrained (pickers, masked or split fields, limited choices) rather than free text?
- [ ] Is validation inline and immediate, not only after submission?
- [ ] Do irreversible or high-impact actions ask for confirmation, stating the consequence?
- [ ] Are known-failure conditions blocked up front?
- [ ] Are confirmations used sparingly (so they don't become habitual clicks)?

### Red flags
Free-text for structured data; errors only after submit; destructive buttons next to safe ones; no confirmation on irreversible actions; instructions as the only defense.

### Fixes
Use dropdowns, date pickers, structured fields; add inline validation; add confirm-and-explain on risky actions (or make them undoable); disable actions that cannot succeed.

---

## H6. Recognition rather than recall

**Statement:** Minimize memory load by making objects, actions and options visible. Users shouldn't need to remember information from one part of the dialogue to another. Instructions should be visible or easily retrievable.

**Why:** A familiar stimulus triggers retrieval from long-term memory. Recall requires rebuilding associations or rehearsing commands, and fails unless the item is frequent, recent or strongly associated.

### How it shows up
- **Direct manipulation interfaces** (most GUIs) show all objects and operations: e.g., PowerPoint's Animations tab with visible animation options.
- **Where recall still occurs:** command-line interfaces, passwords, speech interfaces (e.g., Siri: users must guess or recall commands; suggestions appear only after a wait).
- If recall is unavoidable: Is it realistic to expect users to remember? Are cues provided if recall fails?

### Audit questions
- [ ] Are options, commands and objects visible rather than hidden behind memory?
- [ ] Does any step depend on information from a previous screen?
- [ ] Are instructions visible or one click away at the point of use?
- [ ] Where recall is required (passwords, commands, voice), are there cues and support (hints, suggestions, autocomplete, password manager support)?

### Red flags
Hidden menus or gestures with no cue; typed commands with no suggestions; values to be remembered across screens; instructions shown once and gone.

### Fixes
Surface actions as labeled controls or menus; repeat needed context on later screens; add autocomplete, suggestions and examples; show voice-command hints.

---

## H7. Flexibility and efficiency of use

**Statement:** Accelerators, unseen by novices, speed up expert users, so the system serves both. Let users tailor frequent actions.

**Why:** Recall is bad for new and infrequent users but fast for experts. Users have different goals; allow customization but don't force it.

### How it shows up
- **Accelerators:** keyboard shortcuts (cut, copy, paste). Keep the visible menu for recognition and offer shortcuts for speed.
- **User-defined shortcuts:** bookmarks, favorites.
- **Personalization:** automatic shortcuts from past behavior (Amazon home page surfacing recent and related items).

### Audit questions
- [ ] Do novices have a clear visible path, and do experts have a faster one?
- [ ] Are shortcuts (keyboard, gestures, quick actions) available for frequent tasks?
- [ ] Can users save, favorite, pin or customize repeated items?
- [ ] Is personalization helpful, optional and not intrusive?

### Red flags
Only one slow path for everyone; repeated tasks requiring many steps every time; no shortcuts or bulk actions; customization forced on novices.

### Fixes
Add keyboard shortcuts with hints in menus; bulk and quick actions; favorites, recents and saved settings; sensible personalized defaults.

---

## H8. Aesthetic and minimalist design

**Statement:** Dialogues should not contain irrelevant or rarely needed information. Every extra unit of information competes with the relevant units and reduces their visibility.

**Why:** People don't read everything; the more on the screen, the more they miss. Clutter makes it harder to find and focus on desired actions. Color, shape, motion and Gestalt grouping guide the eye (file 03). Every extra element reduces how much of the rest gets noticed.

### How to apply
1. **Reduce clutter** (contrast: a chaotic, everything-flashing page vs. Google's home page).
2. When much information is valuable, **use Gestalt principles to support non-linear reading**: organize so users can skim, skip and go straight to what they want (a dense but well-structured product page).

### Audit questions
- [ ] Is each element needed for the user's task? What can be removed, merged or moved?
- [ ] Is there a clear visual hierarchy and a focal point?
- [ ] Is related content grouped, with clear separation between regions (proximity, similarity, common region)?
- [ ] Can users skim and skip effectively?
- [ ] Is rarely needed information tucked away (progressive disclosure)?

### Red flags
Competing banners, promos and calls to action; walls of text; equal visual weight for everything; decorative elements that distract from tasks.

### Fixes
Remove or demote low-value elements; apply progressive disclosure; strengthen hierarchy; standardize spacing and grouping.

---

## H9. Help users recognize, diagnose and recover from errors

**Statement:** Error messages in plain language, no codes or programmer-speak, that precisely indicate the problem and constructively suggest a solution.

**Why:** A special case of earlier heuristics: H1 (feedback about errors), H2 (user language), H3 (undo and escape), H5 (some errors can't be prevented, so users must detect them and recover).

### Good vs. bad (course examples)
- **Good:** Airbnb's 404 page says the page can't be found and offers helpful links. A "you're already registered" message tells the user the next step (verify email) and offers to resend the email. A "can't open this file" message says extra software may be needed and offers a Tell Me More button.
- **Bad:** a raw server 404 with technical text; "doesn't understand the event sysodisA message"; "Error: node was not found."

### Message checklist
1. Plain language, no codes.
2. States **what** went wrong, precisely.
3. States **why**, or what the user did, where helpful.
4. Suggests **how to fix it**, ideally with a direct action or link.
5. Preserves user input and context.

### Audit questions
- [ ] Do all error messages meet the five checks above?
- [ ] Is the error shown near the cause (e.g., beside the field)?
- [ ] Is the user's input preserved?
- [ ] Are dead ends (404s, empty results, failures) given a way forward?
- [ ] Are there non-obvious error paths (timeouts, permission failures, offline) with handled messages?

### Red flags
Codes only; generic "Something went wrong"; blames the user; no next step; form cleared after an error; unhandled dead-end pages.

### Fixes
Rewrite messages to the checklist; add recovery links and actions; keep and highlight the problem field; design useful 404 and empty states.

---

## H10. Help and documentation

**Statement:** It is better if the system needs no documentation, but if help is necessary it should be easy to search, focused on the user's task, list concrete steps, and not be too large.

**Why:** Interfaces are sometimes less self-explanatory than hoped, especially complex software. The structure rules support the gulf of execution (file 04): searchable so users can find help; focused on tasks to bridge the gap between goals and actions; concrete steps so users can apply it.

### How it shows up
- **Task-focused organization:** PowerPoint Help leads with tasks users want (creating a presentation, adding and organizing slides) and drills into task-named topics (change or remove a theme, create your own theme).
- **Step-by-step content:** help articles written as numbered steps (e.g., add text to a text box).
- **Contextual help:** help tied to what the user is doing now. Eclipse's dynamic help shows topics relevant to the focused part of the screen.
- **Searchable:** users can find help by searching in their own words.

### Audit questions
- [ ] Is the interface usable without help for core tasks? (If help is constantly needed, fix the design first.)
- [ ] Is help easy to find from where users get stuck?
- [ ] Is help searchable, and does search work with user vocabulary?
- [ ] Is it organized around user tasks, not product features or internal structure?
- [ ] Does each article give concrete numbered steps and stay short?
- [ ] Is contextual help available at the point of need (tooltips, inline hints, "learn more")?

### Red flags
Help as a long manual or feature list; no search; articles that explain concepts but give no steps; help in a separate place with no link from the relevant screen; instructions standing in for a confusing control.

### Fixes
Restructure help by task; write short step-by-step articles; add search with synonyms; add contextual links and inline hints; fix the underlying design so help is the exception.

---

## Quick reference (heuristic evaluation pass)
For each screen or flow, walk the ten heuristics and record, for each issue: **where** (screen or element), **which heuristic**, **what** is wrong (evidence), **severity** (1-4), and **recommendation**.

| # | One-line check |
|---|---|
| 1 | Does the system say what it's doing and what's possible now? |
| 2 | Does it speak the user's language, in the user's order? |
| 3 | Can users back out and undo? |
| 4 | Is it consistent inside, across products, and with platform norms? |
| 5 | Are errors prevented rather than merely reported? |
| 6 | Is everything needed visible rather than remembered? |
| 7 | Are there fast paths for experts and gentle paths for novices? |
| 8 | Is every element earning its place on the screen? |
| 9 | When errors happen, are they clear, specific and fixable? |
| 10 | If help is needed, is it searchable, task-focused, step-by-step and in context? |
