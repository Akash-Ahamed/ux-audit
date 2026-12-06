# 03 - Perception and Memory

Source: Intro to User Experience (Univ. of Michigan, Coursera), Module 3.
Covers: visual perception (parts 1 and 2), memory (parts 1 and 2).
Notes are paraphrased.

---

## 1. Visual perception, part 1: where and how people look

### Key facts
- Most information in a GUI arrives visually.
- **Central vision** (about 5 degrees) is the only region where we read text, recognize faces and identify images. **Peripheral vision** gives mostly light/dark contrast.
- People take in a screen through a sequence of **fixations** (eye jumps, saccades). They do not see everything. In the lecture's eye-tracking example, a Cancel link and several options were never looked at.
- Text is read through learned fixation sequences (left to right in Western languages).
- **F-shaped reading pattern** (Jakob Nielsen's eye-tracking studies): on web pages, attention is heaviest across the top, then a shorter second sweep, then a scan down the left side. Search results drop off sharply by the fourth result. Right-hand and lower areas get little attention.

### Design and evaluation principles
1. **Make important information and actions visible.** What is not on screen can't be perceived. Content below the fold, or behind extra effort, is found by far fewer users.
2. **Leverage "the read."** Place the highest-value content and calls to action where eyes land first (top-left, then across, then down the left). Example from the course: edX puts a strong graphic and call to action top-left, a second call to action top-right, and preselected courses lower down.
3. **In testing, ask: did users actually see it?** A missed link can mean "didn't understand it" or "never looked at it." Diagnose which.

### Audit questions
- [ ] Is the primary task or action visible on first view, without scrolling?
- [ ] Is the most valuable content in the F-pattern hot zones?
- [ ] Are essential items buried below the fold, at the far right, or at the end of a long list?
- [ ] For each missed element, is the problem visibility (not seen) or comprehension (seen, not understood)?

### Red flags
Key task not reachable from the landing view; critical links in low-attention areas; important options after a long scroll; equal visual weight for everything.

---

## 2. Visual perception, part 2: how the eye makes sense of an image

### Three stages
| Stage | What happens |
|---|---|
| 1. **Feature detection** | The eye breaks the field into primitive features very fast: color, value (light to dark), edges, line angle, slope, length, texture, **motion**. |
| 2. **Pattern recognition** | Features are grouped into shapes and patterns using Gestalt principles. |
| 3. **Object recognition** | Patterns are matched to learned objects (fruit, a bowl, a product page). |

### Pop-out
A target that differs from its surroundings in **one primitive feature** (e.g., color alone, or shape alone) is found almost instantly, with no conscious effort. When the target differs in several combined features, users must do slow **visual search**. Adding motion brings pop-out back.

### Gestalt principles (grouping)
| Principle | Effect |
|---|---|
| **Proximity** | Things close together are seen as a group. |
| **Similarity** | Things that look alike are seen as related. |
| **Closure and continuation** | The eye completes gaps and follows lines through occlusion. |
| **Symmetry** | Symmetric shapes read as one object. |
| **Common region (containment)** | Things inside one boundary belong together. |
| **Common movement** | Things that move together are grouped; separate movement splits them. |

### Applying it to interfaces
- **Use pop-out selectively** to draw attention to things users might otherwise miss (e.g., a sign-in call to action in strong color and contrast; category icons). Keep navigation that skilled users already look for visually quiet.
- **Overuse kills pop-out.** If color, motion and contrast all compete, the eye has nowhere to land (the lecture's cluttered-page example).
- **Use Gestalt grouping to organize the page** and make it skippable. Example: Zappos product grid uses same-size images, same orientation and the same structure (image, brand, model, price, rating) per item (similarity and proximity), and separates the filter and navigation areas from the product area so users can skip what is irrelevant.

### Audit questions
- [ ] What is the first thing the eye is drawn to? Is that the right thing?
- [ ] Is pop-out reserved for what truly needs attention, or does everything compete?
- [ ] Do related items look and sit together; do unrelated items look and sit apart (proximity, similarity, common region)?
- [ ] Are repeated items (cards, rows, products) structured identically so they are easy to compare?
- [ ] Can users skip sections irrelevant to their task? Are zones clearly separated?
- [ ] Is motion (carousels, animation, blinking) justified, or does it distract from the task?

### Red flags
Everything bright, bold or animated; related controls separated by large gaps; unrelated items packed together; inconsistent item layouts in a list; a key button that looks the same as its neighbors; auto-rotating banners pulling attention from the main task.

### Recommendation patterns
Pick one dominant pop-out element per view; neutralize competing ones; tighten spacing within groups and widen it between groups; standardize the card or row template; use a container, background or border to define regions.

---

## 3. Memory, part 1: short-term memory

### Model
Senses -> **attention/perception** -> **short-term memory** (seconds, very limited) -> **long-term memory** (minutes to decades). Moving information from short- to long-term memory is **learning**. Most of what reaches the senses is never perceived, and most of what is perceived is lost unless it is committed to long-term memory.

### Capacity
Short-term memory is small. The classic figure is **7 plus or minus 2** items; later work suggests nearer **4 plus or minus 1**. The exact number matters less than the fact that it is small. (In the lecture's demo, about 6 fruit were easy to count; 13 animals were not.)

### Design principles
1. **Keep lists of options short.** By the end of a long list users have forgotten the start.
2. **Give tools to narrow or compare.** When many options are unavoidable, let users filter and select a few to compare side by side (Newegg's compare feature).
3. **Don't expect users to remember across screens.** Show needed information where it is needed. Example: a pizza-ordering checkout that asks for a percentage tip without showing the bill total.

### Audit questions
- [ ] Are menus, nav lists and option lists short enough to hold in mind at once, or grouped into chunks?
- [ ] Can users filter, sort or compare when there are many items?
- [ ] Does any step ask users to recall something from a previous screen (totals, codes, selections, instructions)?
- [ ] Is information needed for a decision visible at the point of decision?

### Red flags
Long flat menus of unfamiliar terms; multi-step flows where earlier values vanish; comparison requiring users to memorize details; instructions displayed once, then removed before the user acts on them.

### Recommendation patterns
Chunk and group lists; add filters and compare views; carry key data (order total, selected items, requirements) forward on every dependent screen; show instructions alongside the field.

---

## 4. Memory, part 2: long-term memory

### How information gets in
1. **Association:** new information attached to what the user already knows. Memory is a network; a connected set of related concepts is a **schema** (e.g., the farm schema: horse, donkey, cow... so "mule" is easy to learn).
2. **Repetition (elaborative rehearsal):** needed when nothing to associate with exists (a random phone number, arbitrary IDs, command syntax, multi-step directions). It is effortful and error-prone.

Association is far easier and more durable. Likelihood of remembering depends on **strength of association, recency, and frequency of recall**. Memories are also **primed** by cues (words, images, sounds).

### Design principles
1. **Fit new information into users' existing schemas:**
   - **Metaphors:** the shopping cart (add, remove, pay at checkout).
   - **Consistency:** same patterns across parts of one product (Google Docs and Sheets share a menu structure).
   - **Standards:** similarity across competing products (Word Online uses similar menus), so skills transfer.
2. **Avoid asking users to memorize.** Example: complex password rules (length plus mixed character types, varying by site) push people to write passwords down, which can weaken security.
3. **Prefer recognition over recall.** Showing options (menus, icons, visible objects) beats requiring users to retrieve them from memory. Search autocomplete converts recall into recognition: users start from a remembered fragment and recognize the full term.

### Audit questions
- [ ] Do labels, icons and metaphors match what users already know?
- [ ] Is the product internally consistent (terms, placement, behavior)?
- [ ] Does it follow platform and industry standards, or invent new patterns without good reason?
- [ ] Are users made to memorize codes, commands, IDs or complex rules?
- [ ] Are options visible and selectable instead of requiring typed or remembered input?
- [ ] Where recall is unavoidable (passwords, search), is there support (autocomplete, suggestions, show-password, reset)?

### Red flags
Invented jargon or unfamiliar icons; the same action named or placed differently in different screens; command-line-style input in a GUI; unexplained codes; hidden functions that must be remembered; restrictive password rules without guidance or support.

### Recommendation patterns
Adopt familiar metaphors and conventions; unify terminology and layout; replace free-text entry with pickers, suggestions or autocomplete; surface commands as visible menus or buttons; explain password requirements and allow password managers.

---

## Quick reference (perception and memory pass)
1. **First glance:** what draws the eye? Is it the primary task? Is key content in the F-pattern zones and above the fold?
2. **Pop-out and grouping:** one clear focal point; related things grouped (proximity, similarity, region); unrelated things separated.
3. **Memory load:** short lists; filters and compare; no cross-screen recall; needed info shown on the screen where it is used.
4. **Familiarity:** metaphors, internal consistency, external standards.
5. **Recognition over recall:** visible options, autocomplete, no memorization.
6. **In user testing:** separate "didn't see it," "didn't understand it," and "forgot it."
