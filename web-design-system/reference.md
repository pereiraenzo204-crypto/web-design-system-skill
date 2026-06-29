# Reference — AI Design Tells & How to Beat Them

Read this during Step 3–4 of `SKILL.md`. It's the catalog the self-critique runs against.

## Why AI sites look identical
The model is trained on enormous amounts of web UI, so it has strong priors about what a "good interface" looks like. Undirected, it returns the **median of all websites** every time. The fix is not "try harder" — it's removing the model's freedom to default by writing the choices down before any code exists. Source consensus (2026): typography is the single fastest escape, followed by color discipline and a signature element.

## The three default clusters (avoid unless the brief explicitly asks)
1. **Warm editorial** — cream background (~#F4F1EA), high-contrast serif display, terracotta accent.
2. **Dark + one acid accent** — near-black background, a single bright acid-green or vermilion.
3. **Broadsheet** — hairline rules, zero border-radius, dense newspaper columns.

All three are legitimate *choices* for some briefs, but they appear regardless of subject, which is what makes them tells. If an axis is left free, don't spend that freedom on one of these.

## Claude-specific tells (the "feels Claude-made" smell)
- **Italic serif headlines everywhere** — the #1 Claude Design slop signature. Kill it unless the brand truly calls for it.
- **Inter / system-sans body** by default, even when another font was specified.
- **Indigo/violet (Tailwind indigo-500) gradient** as the hero accent.
- **Rounded corners by default** — radius is one of the most brand-defining properties and the most silently inherited. Decide it on purpose.
- **3–4 card grid**, **big-number-with-small-label stat blocks**, **faint hover states**, evenly-spaced interchangeable sections.

## Fix table — ranked by impact
| Rank | Lever | Move |
|------|-------|------|
| 1 | Typography | Replace Inter; kill italic-serif hero. Pick a deliberate display+body pairing the brand owns. Make type scale/weight contrast the personality. |
| 2 | Color discipline | 4–6 named hex with explicit roles, derived from brand kit + subject's world. No indigo gradient, no cream+terracotta by reflex. |
| 3 | Signature element | One memorable, brand-tied moment. Everything around it stays quiet and disciplined. |
| 4 | Structure & radius | Decide radius intentionally (sharp reads very differently). Break the card-grid rhythm where content isn't actually a set of N. Structural devices (numbering, eyebrows, dividers) must encode something true, not decorate. |
| 5 | Restraint on motion | Motion only where it serves the subject; an orchestrated moment beats scattered effects. Excess animation = AI tell. |

## Self-critique checklist (Step 4)
- [ ] Would I produce this exact token for almost any brand? If yes → revise, state the change.
- [ ] Is the body font something other than Inter/system-sans?
- [ ] Is the hero free of italic-serif-by-default and free of a stat-block?
- [ ] Is the accent derived from the brand, not indigo/violet/acid-by-reflex?
- [ ] Is radius a decision, not an inheritance?
- [ ] Is there exactly one signature element, with everything else quiet?
- [ ] Do numbered/eyebrow/divider devices encode real information (a true sequence), or just decorate?
- [ ] Did I take at least one justifiable aesthetic risk?
- [ ] Quality floor: responsive to mobile, visible keyboard focus, reduced-motion respected?

## Writing / copy (a fast AI tell too)
- Write from the user's side of the screen: name things by what people control, not how the system is built.
- Active voice; an action keeps its name through the flow ("Publish" → toast "Published").
- Errors explain what went wrong and how to fix it; they don't apologize or stay vague. Empty states invite action.
- Sentence case, plain verbs, no filler. Specific beats clever.

## Durable practice (why the file matters)
Without a written design system, defaults creep back within ~15 messages. The `design-system.md` file is the "identity anchor." Pair it with screenshot iteration: never say "make it look better" — screenshot the section, name the violated token, and point.

## Sources
- Why Every AI-Built Website Looks the Same (Tailwind's Indigo-500) — dev.to/alanwest
- Claude Design: Avoid Generic AI Aesthetics — mindstudio.ai
- AI Slop Web Design Guide (2026) — 925studios.co
- Your AI-Built Websites Look Identical — These 10 Skills Fix That — Medium / Chirag T
- What fonts does Claude.ai use — wtfont.app
- frontend-design skill (Anthropic example-skills) — design principles & default-cluster calibration
