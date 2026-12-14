# ImpecSlop

**One AI design workflow that chains [Impeccable](https://github.com/pbakaus/impeccable) (bold direction & committed build) with [Unslop](https://github.com/heydamir/unslop) (restraint & anti-slop craft polish) so web UIs look deliberately designed rather than AI-generated.**

`impecslop` does not replace or copy either upstream skill. It orchestrates when to load each skill, keeps a single source of design truth, resolves conflicts between identity and restraint, and enforces render-verified sign-off.

---

## Why Chain Impeccable + Unslop?

Each design skill excels at one half of the problem and struggles at the other:

| Skill | Strength | Weakness | Role in ImpecSlop |
|---|---|---|---|
| **Impeccable** | Invents ownable visual worlds, palettes, typography, and committed compositions | Weak at restraint; can over-decorate or carry mechanical rough edges | **Stages 1–3**: Direction, code-first build, initial critique & batch fix |
| **Unslop** | Strips AI-slop habits (uneven spacing, shouty copy, gratuitous glows/motion, weak micro-type) | Weak at inventing an original creative direction from scratch | **Stage 4**: 9-pass craft polish on top of Impeccable's rendered screen |
| **ui-ux-pro-max** | Reliable reference lookup for UX heuristics, stack idioms, icons, and fonts | Returns generic stock palettes in creative generation | **Lookup only**: Consulted for rules/checks, never for brand direction |

In comparative testing on the **Lootern** brand (same brief, three skills, three iterations each), **ImpecSlop** emerged from a clear empirical pattern: **Impeccable** produced the most distinctive concept, **Unslop** produced the cleanest and most product-true detail, and `ui-ux-pro-max` returned clashing stock palettes. Running Impeccable first and Unslop second captures both strengths without letting either skill overwrite what the other does best.

---

## Workflow Overview

```mermaid
flowchart LR
    S0["0. Project Rules & Prereqs<br/>Read CLAUDE.md / AGENTS.md<br/>Verify impeccable & unslop"] --> S1
    S1["1. Direction (Impeccable)<br/>PRODUCT.md + Direction Roll<br/>or Pinned Brief -> Surface Brief"] --> S2
    S2["2. Build (Impeccable)<br/>Code-first UI + 360px/1280px Shots<br/>detect + Font/Grid/file:// Checks"] --> S3
    S3["3. Critique & Fix (Impeccable)<br/>Visual Audit -> 1 Fix Batch<br/>Single Re-render"] --> S4
    S4["4. Polish (Unslop)<br/>Inherit Direction Contract<br/>Audit + 9 Craft Passes<br/>Resolve Conflicts"] --> S5
    S5["5. Gate & Report<br/>Re-run detect + 360px/1280px Renders<br/>Quote Output -> User Sign-off"]
```

For full stage rules, pinned-brief precedence, and iteration discipline, see [docs/WORKFLOW.md](docs/WORKFLOW.md).

---

## Conflict Resolution Matrix

When Impeccable's visual world and Unslop's craft rules collide, **the world wins on identity, and Unslop wins on craft**:

| Topic | Decision Owner | Rule |
|---|---|---|
| Palette hues, display face, composition, signature moment | **Impeccable** (the world) | Preserve the direction contract's brand identity and focal "moment" |
| Spacing on a 4 px grid, equal things equal size | **Unslop** | Enforce strict rhythm and proportional symmetry |
| Copy (no `!`, no hype words, no unchecked claims, sentence case) | **Unslop** | Strip machine-sounding marketing fluff |
| Weight and tracking on small text | **Unslop** | Keep body, label, and meta copy crisp and legible |
| Weight and tracking on the display face | **Impeccable** (if pinned) | Honor the contract's display typography when explicitly specified |
| Decoration, glows, gradient text, looping motion | **Unslop** (default) | Remove unless the world truly needs one and the contract says so |
| Hover, focus, active, disabled states & `prefers-reduced-motion` | **Both** | Always required for interactive polish and accessibility |
| Neutral ramp tint and text roles | **Unslop inside World** | Apply Unslop's contrast/role hierarchy within Impeccable's palette |

See [docs/CONFLICT_RESOLUTION.md](docs/CONFLICT_RESOLUTION.md) for concrete UI examples across palette, typography, spacing, copy, motion, and decoration.

---

## Quick-Start Installation

`impecslop` orchestrates **Impeccable** and **Unslop**, so install both upstream skills alongside `impecslop`.

### 1. Install ImpecSlop

**Using the Skills CLI (Claude Code, Antigravity, Codex, etc.):**

```bash
npx skills add pyrixn/impecslop
```

Or copy [`skills/impecslop/SKILL.md`](skills/impecslop/SKILL.md) directly into your agent's skill directory (`~/.agents/skills/impecslop/SKILL.md`, `~/.claude/skills/impecslop/SKILL.md`, or `.claude/skills/impecslop/SKILL.md`).

### 2. Install Upstream Dependencies

- **Impeccable** ([`pbakaus/impeccable`](https://github.com/pbakaus/impeccable)):
  ```bash
  npx impeccable install
  # Or scoped for Claude Code in a single project:
  npx impeccable install --providers=claude --scope=project
  # Or via Skills CLI:
  npx skills add pbakaus/impeccable
  ```
- **Unslop** ([`heydamir/unslop`](https://github.com/heydamir/unslop)):
  ```bash
  # Claude Code (global):
  claude plugin install unslop --marketplace heydamir/unslop
  # Claude Code (project-local):
  claude plugin install unslop --marketplace heydamir/unslop --scope local
  ```

For full per-platform instructions across **Claude Code**, **Google Antigravity**, **Codex**, and `~/.agents/skills/` (including Windows PowerShell and macOS/Linux troubleshooting), see [docs/INSTALLATION.md](docs/INSTALLATION.md).

---

## Usage & Trigger Phrases

Invoke `impecslop` explicitly or naturally whenever designing, redesigning, or polishing a UI.

**Example triggers:**
- `"Use impecslop to design a landing page for..."`
- `"Run the design flow on our pricing screen."`
- `"Redesign this dashboard so it looks less AI-generated."`
- `"Polish this storefront page before shipping."`
- `"Use impeccable and unslop together on src/pages/Home.tsx."`

**When NOT to use `impecslop`:**
- Backend logic, API routes, or database migrations
- Copy-only edits with no layout or visual impact
- Tiny one-line CSS fixes

---

## Verification & Sign-Off Checklist

A screen is never declared "done" from code inspection alone. Before handing work back to the user, verify every item:

- [ ] **360 px mobile render** inspected (`shot` / `first-viewport` / Playwright) — no horizontal overflow, collapsed grids, or clipped CTAs
- [ ] **1280 px desktop render** inspected — clear hierarchy, quiet chrome around one signature "moment"
- [ ] **`detect` executed** after the final polish pass and raw detector output quoted verbatim
- [ ] **Font script fallback checked** — no missing glyphs or squiggly fallback rendering in the display font
- [ ] **`file://` compatibility checked** — CSS masks, SVGs, and local fonts do not break if previewed statically over `file://`
- [ ] **User sign-off requested** — screenshots at both 360 px and 1280 px presented; no unrequested commits, pushes, or deploys

---

## Attribution & Licensing

- **ImpecSlop** (`skills/impecslop/SKILL.md` and this repository's documentation) is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Nadif Hasan.
- **Impeccable** is created by **Paul Bakaus** and licensed under the **Apache License 2.0** — [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable).
- **Unslop** is created by **Damir Sokolovsky (`@heydamir`)** and licensed under **CC BY 4.0** — [github.com/heydamir/unslop](https://github.com/heydamir/unslop).

> **Clean-room boundary:** This repository contains **zero** copied code, prompts, or reference files from `impeccable` or `unslop`. `impecslop` only tells the agent when to load each upstream skill from its official installation and how to coordinate their outputs.
