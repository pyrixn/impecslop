---
name: impecslop
description: ImpecSlop, one workflow for designing or redesigning a web UI, landing page, shop, dashboard or brand direction, using impeccable for the direction and build, then unslop as the final polish pass. Use this whenever the user wants a new screen or page designed, a visual direction picked, a redesign, a "make this look less AI-generated" cleanup, a polish before shipping, or says "impecslop", "impeccable", "unslop", "design combo" or "design flow", even if they name only one of them. Do not use it for backend work, copy-only edits, or tiny one-line CSS fixes.
---

# ImpecSlop: impeccable then unslop

This skill chains two existing design skills so each does the job it is best at.

- **impeccable** decides the world (direction, palette, type, composition) and builds it with commitment. It is strong at ownable ideas, weak at restraint.
- **unslop** removes the habits that make a screen look machine-made: uneven spacing, shouty copy, decoration, motion for its own sake. It is strong at restraint, weak at inventing a direction.

A test on the Lootern brand (same brief, three skills, three iterations each) showed the pattern: impeccable produced the most distinctive idea, unslop produced the cleanest and most product-true detail, and ui-ux-pro-max returned stock palettes. This skill keeps the first two in sequence and uses the third only for lookup.

Credits: impeccable is by Paul Bakaus (Apache 2.0, github.com/pbakaus/impeccable). unslop is by Damir Sokolovsky, @heydamir (CC BY 4.0). This skill does not copy their content. It tells you when to load each one, so always load the real skill rather than working from memory.

## Before you start

1. **Project rules win.** Read `CLAUDE.md`, `AGENTS.md` and any handover or design docs first. If the project pins a look, a theme, a font, or rules such as "dark only" or "no commits without a yes", those override everything below. Ask before any remote action (install, push, deploy).
2. **Check both skills are available.**
   - unslop: look for the `unslop:unslop` skill in the skill list.
   - impeccable: look for `.claude/skills/impeccable/SKILL.md` in the project, or the `impeccable` skill in the list. If it is missing, tell the user, give the source and command (`npx impeccable install --providers=claude --scope=project`), and ask before running it. It downloads code and writes `.claude/` files plus one engine binary under `~/.impeccable/`. If the user prefers, install it in a scratch folder and keep the real repo clean.
   - If a skill is installed but not loaded in this session (a project skill in another folder), read its `SKILL.md` and the reference files it points to, and follow them as written.
3. **Collect the inputs the user actually gave** (logos, copy, mockups, an existing screen). Treat anything not given as undecided. Do not invent claims, prices, customers or numbers. Label demo content as sample.

## The flow

### 1. Direction (impeccable)

- Run impeccable's setup and product step so `PRODUCT.md` exists. If a person is available, let impeccable interview them; if not, infer only from the brief, label every inferred fact, and say so in your first reply.
- Use impeccable's new-work flow to pick the visual world. Take the direction its script assigns rather than your favourite. The point is to avoid the category default.
- Record impeccable's direction contract in its surface brief. This is the single source of design truth for the rest of the run.
- If the user has strong taste input (reference screens, a pinned palette), a pinned brief beats the roll.

### 2. Build (impeccable)

- Build the real page code-first, committed to the world. Read impeccable's craft-floor reference before editing any UI.
- Verify by rendering at 360 px and 1280 px, not by reading code. Use impeccable's `shot` or `first-viewport` command, or Playwright if the project has it. Open every state you can reach.
- Run impeccable's `detect` on the page once and fix what is mechanical.
- Check three things the test showed get missed: text in a script the display font lacks (it falls back and looks like squiggles), grids that collapse badly at 360 px, and CSS masks or fonts that fail over `file://`.

### 3. Critique and fix (impeccable)

- Run impeccable's critique or audit on the render. Fix the material findings in one batch, then re-render once. Do not keep hunting after that; the next pass does the finding better.

### 4. Polish (unslop)

Load unslop and run its passes on the result of step 3. Unslop is a fixer, so it works best with a real screen in front of it.

- **Skip unslop's own Direction step.** Derive its five lines (product, character, world, moments, signature) from impeccable's direction contract instead. One direction, never two.
- Audit against unslop's signs list, then run its nine passes in its order: spacing, color, icons, copy, type, layout, details, visuals, motion.
- **Conflicts: the world wins on identity, unslop wins on craft.** Use this table when the two disagree.

| Topic | Who decides |
|---|---|
| Palette hues, display face, composition, signature moment | impeccable's contract (the world) |
| Spacing on a 4 px grid, equal things equal size | unslop |
| Copy: no exclamation marks, no hype words, no unchecked claims, sentence case | unslop |
| Weight and tracking on small text | unslop |
| Weight and tracking on the display face | the world, if the contract pins it |
| Decoration, glows, gradient text, looping motion | unslop removes them unless the world truly needs one and the contract says so |
| Hover, focus, active, disabled states and reduced motion | both agree: build them |
| Neutral ramp tint and text roles | unslop's rule applies inside the world's palette |

- If unslop's audit finds the screen already clean, say so and stop. Do not change a good screen just to make it different.
- Keep the "moment": one rich, memorable thing per screen, with quiet chrome around it.

### 5. Gate and report

- Re-run `detect`, re-render at 360 px and 1280 px, and compare against the audit list.
- Report honestly: what was built, what each skill changed, anything skipped (for example a skipped interview or review agent), anything not verified, and any findings still open. Quote detector output rather than paraphrasing it.
- Hand the user screenshots at both widths. Do not call a screen finished; the user signs off. Do not commit, push or deploy unless the project rules and the user say so.

## Where the third skill fits

`ui-ux-pro-max` is a lookup table. Use it for UX rules, stack guidance or a font or icon check. Do not take its recommended palette, style or fonts as the direction: in testing it returned stock results (a green and orange system, then neon purple and rose) that clash with a real brand.

## Lean on the iterations

The test showed that second and third passes of the same skill often change little. Spend effort where it pays: a real direction roll in step 1, a real fix batch in step 3, and a real audit in step 4. If a pass would change nothing, say so and move on.
