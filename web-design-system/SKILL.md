---
name: web-design-system
description: Use when someone asks to design a professional website that doesn't look AI-made, make a unique/non-templated site, turn a brand kit into a web design, or escape generic "Claude-made" design defaults. Reads a brand kit, runs a short interview, and writes a design-system file that forces deliberate, non-default design — then verifies the build with screenshots.
argument-hint: "[client/project name] (optional)"
---

# Web Design System — Brand → Distinctive Professional Site

Turns a brand kit into a concrete, opinionated **design-system file** the build agent reads before writing any code, so the result looks professionally designed for *this* brand — not like every other AI-generated site. Then verifies the built page against that system with screenshots.

The core problem this solves: left undirected, the model converges on the **median of all websites** — Inter body type, italic-serif heroes, indigo/violet gradients, cream+terracotta, rounded cards in a 3-grid. A logo doesn't fix that; the *type, color discipline, structure, and a signature move* do. This skill pins all of that down in writing so it can't drift back. The full catalog of AI tells and fixes lives in [reference.md](reference.md) — read it during Step 3.

## Context this skill uses

- **Brand kit** — default `brand-assets/` (the AIS kit: dark/tech, blue + orange, Montserrat + Roboto Mono, pill outline buttons). For a client project, point it at the client's kit instead. Read the image(s) with the Read tool to extract real colors, fonts, logo treatment, and button style.
- **Reference catalog** — [reference.md](reference.md): the three AI-default clusters, Claude-specific tells, the fix table, and the self-critique checklist.
- **Output template** — [templates/design-system.md](templates/design-system.md): the skeleton to fill in.
- **Verification** — the existing `/verify-ui` skill (headless Playwright screenshot) for Step 7.

## Workflow

### Step 1 — Locate and read the brand kit
- Default to `brand-assets/`. If the user named a client/project in `$ARGUMENTS`, look for that client's kit (e.g. `projects/<name>/brand/`) and ask which to use if ambiguous — do NOT guess across brand kits.
- **Read the brand image(s)** with the Read tool. Extract, verbatim where possible: exact hex values, the typefaces and their weights, logo variations + clearspace, button/shape style, iconography style. These are **fixed constraints** — the skill expresses the brand, it does not override it.

### Step 2 — Interview (3–5 questions, one round)
Use AskUserQuestion. Ask only what the brand kit doesn't already answer. Cover:
1. **Subject** — what does this business actually do, and who is the site for? (One concrete audience + the page's single job.)
2. **The subject's world** — what physical materials, artifacts, environments, or vernacular belong to it? (This is where distinctive, non-generic choices come from — not from a default palette.)
3. **Vibe / register** — where on the axes: minimal↔maximalist, corporate↔playful, calm↔energetic? Any sites they admire or want to avoid resembling?
4. **Scope** — one landing page, or a multi-page/app? Any must-have sections or content?
5. **Hard constraints** — anything fixed (existing copy, a required hero asset, accessibility needs, "must work on mobile first")?

Skip any question already answered by the brief or the kit. Don't pad to five.

### Step 3 — Draft the token system
Read [reference.md](reference.md) first. Then draft a compact system (this is a *plan*, not code yet):
- **Color** — 4–6 named hex values **derived from the brand kit + the subject's world**, with explicit roles (bg, surface, ink, accent, secondary). Note which are brand-fixed vs. chosen.
- **Type** — 2–3 roles: a characterful **display** face used with restraint, a clean **body** face, and a **utility/mono** face for data/captions if the brand has one. Set a deliberate type scale (sizes, weights, tracking). Respect the brand's fonts as the baseline; the *treatment* (scale, weight contrast, case) is where personality comes from.
- **Layout** — a one-sentence layout concept + a quick ASCII wireframe of the hero and one content section. The hero is a thesis: open with the most characteristic thing in this subject's world, not a big-number stat block.
- **Signature** — the single element this page is remembered by, tied to the brand. Spend boldness *here*; keep everything else quiet.
- **Shape & motion** — radius, border/divider style, and where (if anywhere) motion serves the subject. Default to restraint; excess animation reads as AI-made.

### Step 4 — Self-critique against the defaults (required, do not skip)
For each part of the draft, ask: *"Would I produce this for almost any brand?"* Work through the AI-tell catalog in [reference.md](reference.md). If any token reads like a default (Inter body, italic-serif hero, indigo gradient, cream+terracotta, card-grid-of-3, evenly-spaced generic sections) **revise it and state what changed and why.** A design that survives this pass unchanged probably wasn't specific enough — push at least one real, justifiable aesthetic risk.

### Step 5 — Write the design-system file
Fill in [templates/design-system.md](templates/design-system.md) and write it to **`projects/<name>/design-system.md`** (or `design-system.md` at the project root if no project folder). It must include: brand-fixed constraints, the chosen tokens with roles, the layout concept + wireframe, the signature element, and an explicit **"Forbidden — AI tells to avoid"** list specific to this build. This file is what the build agent reads before coding.

### Step 6 — Build guidance
If the user wants to build now, hand the design-system file to the implementer (per CLAUDE.md model routing, dispatch real coding to a Sonnet subagent) with the instruction: *"Derive every color, type, and spacing decision from `design-system.md`. Do not introduce values not in the token system. Honor the Forbidden list."* Watch CSS specificity (type-based `.section` vs element selectors cancel padding/margins — a common drift point).

### Step 7 — Verify with screenshots
After any build, run `/verify-ui` (or headless Playwright directly) to screenshot each page, then **grade the screenshot against `design-system.md`**: did any AI tell creep back in (fonts swapped to Inter, radius drifted, an unrequested gradient, a stat-block hero)? Flag drift specifically (point at the section, name the violated token) and iterate. Report honestly — "hero reverted to italic serif, fixing" beats "done."

## Output
- **`projects/<name>/design-system.md`** — the durable design contract (tokens + layout + signature + forbidden list).
- Optionally, the built page + screenshot proof it matches the system.

## Notes
- **Express the brand, don't overrule it.** Brand-kit colors, fonts, and logo are fixed constraints. Distinctiveness comes from *treatment, structure, and the signature element* — not from inventing a new palette.
- **One bold move, everything else quiet.** Chanel rule: remove one accessory before shipping. Spend boldness in a single place.
- **The file is the anti-drift mechanism.** Without it the model reverts to defaults within ~15 messages. Always write Step 5 even if building immediately.
- **Don't auto-start dev servers** for verification — check the port, ask before starting (per `/verify-ui`).
- **Quality floor, unannounced:** responsive to mobile, visible keyboard focus, reduced-motion respected.
- This skill plans and verifies; it delegates heavy coding to a Sonnet implementer per CLAUDE.md routing.
