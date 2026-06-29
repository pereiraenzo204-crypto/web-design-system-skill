# web-design-system (Claude Code skill)

Turns a brand kit into a distinctive, professional website design that **doesn't look AI-made**.
It reads a brand kit, runs a short interview, writes a `design-system.md` (color/type/layout tokens,
a signature element, and a build-specific "forbidden AI-tells" list), then verifies the build with
screenshots so the model can't drift back to default looks (Inter body, italic-serif heroes, indigo
gradients, card-grids, etc.).

## Install
Copy the `web-design-system/` folder into your skills directory:

```bash
cp -R web-design-system ~/.claude/skills/        # global, all projects
# or, per project:
cp -R web-design-system <your-project>/.claude/skills/
```

## Use
Run `/web-design-system [client]` in Claude Code, or just ask:
"make a professional website that doesn't look AI-made."

By default it reads a brand kit from `brand-assets/`. Point it at a client's kit instead when needed.

## Files
- `SKILL.md` — the 7-step workflow
- `reference.md` — catalog of AI design tells + self-critique checklist
- `templates/design-system.md` — the output skeleton

Made by Enzo · shared as-is.
