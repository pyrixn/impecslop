# ImpecSlop Workflow Guide

This document details every stage of the **ImpecSlop** 5-stage workflow, how design truth flows from **Impeccable** into **Unslop**, and where to spend—or save—iteration budget.

---

## Stage 0: Pre-Flight Rules & Inputs

Before invoking either design skill:

1. **Project rules win.** Read `CLAUDE.md`, `AGENTS.md`, and any existing design docs or handoff notes in the repository. Project-pinned themes, fonts, dark-only constraints, or git policies ("no commits without approval") override skill defaults.
2. **Verify both upstream skills are present.**
   - Look for `unslop:unslop` in the active skill list.
   - Look for `.claude/skills/impeccable/SKILL.md` in the project or `impeccable` in the skill list.
   - If either is missing, **stop and ask** before running remote install commands (`npx impeccable install ...`). Offer to install into a scratch directory if the user wants to keep the target repository untouched.
   - If a skill exists on disk in another folder without being auto-loaded, read its `SKILL.md` and referenced files directly rather than guessing from memory.
3. **Lock down real inputs.** Gather user-supplied logos, copy, screenshots, or existing pages. Mark anything missing as undecided. Never fabricate pricing, customer testimonials, metrics, or brand claims—explicitly label any placeholder copy as sample data.

---

## Stage 1: Direction (Impeccable)

**Goal:** Establish one bold, non-generic visual world as the single source of truth.

1. **Product brief (`PRODUCT.md`):** Run Impeccable's setup/product discovery step.
   - If the user is interactive, let Impeccable ask its discovery questions.
   - If running unattended from a written brief, infer only what is strictly grounded in the brief, label every inferred detail explicitly, and state those inferences in your first response.
2. **Direction roll vs. Pinned brief:**
   - **No pinned direction:** Run Impeccable's new-work direction flow and **commit to the visual world its script assigns** rather than picking your personal favorite. The randomness breaks category defaults (e.g., yet another purple-gradient SaaS hero).
   - **User-pinned taste:** If the user provides reference screenshots, a brand palette, or strict art direction, **the pinned brief beats the roll**.
3. **Record the surface brief:** Save Impeccable's direction contract (palette hues, display/body typography, composition structure, and signature "moment") in its surface brief. Everything downstream treats this contract as canonical.

---

## Stage 2: Build (Impeccable)

**Goal:** Build the real screen code-first with full commitment to the chosen world.

1. Read Impeccable's craft-floor reference before writing or editing UI files.
2. Implement the screen in code, committing cleanly to the surface brief's palette, composition, and focal moment.
3. **Render-first verification (not code reading):**
   - Capture renders at **360 px** (mobile) and **1280 px** (desktop) via Impeccable's `shot` or `first-viewport` command, or Playwright if configured.
   - Open and inspect interactive states (menus, tabs, modals, hover/focus states) where reachable.
4. **Run `detect` once** and resolve purely mechanical issues immediately.
5. **Check the three recurring blind spots:**
   - **Display font script coverage:** Characters or punctuation in a script unsupported by the display font silently fall back to system fonts and look like broken squiggles.
   - **360 px grid collapse:** Multi-column grids or bento layouts that look sharp at 1280 px frequently crush text, clip cards, or cause horizontal scroll at 360 px.
   - **`file://` breakage:** CSS `mask-image`, relative SVG sprites, or local font loads can fail when an HTML prototype is opened directly over `file://`.

---

## Stage 3: Critique & Fix (Impeccable)

**Goal:** Catch macro composition and world-fidelity flaws in one focused pass.

1. Run Impeccable's critique or audit against the rendered screenshots from Stage 2.
2. **Batch all material fixes into a single edit pass**, then **re-render once**.
3. **Stop hunting after one batch.** Do not run 2nd or 3rd Impeccable critique loops trying to micro-polish details—Unslop is specifically built for that and handles restraint far better in Stage 4.

---

## Stage 4: Polish (Unslop)

**Goal:** Strip AI-generated habits while keeping Impeccable's creative identity intact.

1. **Load the real `unslop` skill** and feed it the rendered result of Stage 3. Unslop performs best as a fixer with concrete UI in front of it.
2. **Skip Unslop's own Direction step.** Translate Impeccable's surface brief directly into Unslop's five-line framing (`product`, `character`, `world`, `moments`, `signature`). Never invent a second direction.
3. **Audit & 9-pass sequence:** Audit against Unslop's signs list, then run its nine passes in order:
   1. `spacing`
   2. `color`
   3. `icons`
   4. `copy`
   5. `type`
   6. `layout`
   7. `details`
   8. `visuals`
   9. `motion`
4. **Apply the conflict rule:** *The world wins on identity; Unslop wins on craft.* (See [CONFLICT_RESOLUTION.md](CONFLICT_RESOLUTION.md).)
5. **Preserve the signature "moment":** Keep one rich, memorable focal element per screen and quiet the surrounding chrome.
6. **Early-stop rule:** If Unslop's audit shows the screen is already clean, **say so and stop**. Never mutate a clean screen just to prove a pass ran.

---

## Stage 5: Gate & Report

**Goal:** Prove quality with fresh artifacts and transparent reporting.

1. **Re-run `detect`** on the post-Unslop build.
2. **Re-render at 360 px and 1280 px** and verify against the audit checklist.
3. **Report honestly:**
   - Summarize what was built and what each skill changed (Impeccable vs. Unslop).
   - List anything skipped (e.g., skipped discovery interview or review agent), anything unverified, and any open findings.
   - **Quote detector output verbatim** rather than paraphrasing it.
4. **Hand off for user sign-off:** Present both 360 px and 1280 px screenshots. Never mark a screen finished on the user's behalf, and never commit, push, or deploy unless project rules and the user explicitly approve.

---

## Iteration Discipline: Where Effort Pays

Empirical runs showed that second and third iterations of the *same* skill yield diminishing returns or churn. Invest tokens where they actually move the needle:

- **High ROI:** A genuine direction roll (or pinned brief) in **Stage 1** + one batched critique fix in **Stage 3** + one full 9-pass audit in **Stage 4**.
- **Low ROI:** Repeating Impeccable's critique loop multiple times or forcing Unslop edits onto an already clean screen.
