# Conflict Resolution Guide

When chaining **Impeccable** and **Unslop**, the two skills will occasionally pull in opposite directions. Impeccable pushes for strong visual personality; Unslop pushes to strip clutter and AI clichés.

ImpecSlop resolves every conflict with one core principle:

> **The world wins on identity. Unslop wins on craft.**

---

## Quick Decision Matrix

| Domain | Winner | Rationale |
|---|---|---|
| Palette hues, display typeface, layout composition, signature moment | **Impeccable** (the world) | Defines *what* makes this product distinct |
| 4 px spacing grid & equal sizing for equal elements | **Unslop** | Eliminates sloppy rhythm and uneven card/button proportions |
| Copy tone, punctuation, sentence case, factual claims | **Unslop** | Removes robotic hype and exclamation-heavy filler |
| Small-text weight, tracking, and legibility | **Unslop** | Prevents unreadable light/wide micro-copy |
| Display-face weight and tracking | **Impeccable** (if pinned) | Preserves dramatic editorial or industrial display voice |
| Glows, gradient text, decorative badges, looping motion | **Unslop** (by default) | Removed unless the contract explicitly justifies one |
| Interactive states (`hover`, `focus`, `active`, `disabled`) & `prefers-reduced-motion` | **Both** | Mandatory accessibility and tactile feedback |
| Neutral ramp tint and text hierarchy roles | **Unslop inside World** | Applies clean contrast roles using the world's base hue |

---

## Concrete UI Examples

### 1. Palette & Neutrals
- **Conflict:** Impeccable picks a warm bone background (`#F5F0E6`), espresso ink (`#1C1714`), and burnt terracotta accent (`#C84B31`). Unslop flags muted secondary labels or wants standardized neutral steps.
- **Resolution:**
  - **Keep** Impeccable's warm bone, espresso, and terracotta hues—never swap them for generic cool slate or SaaS indigo.
  - **Apply** Unslop's neutral ramp tinting and text-role contrast rules *inside* that warm espresso-to-bone ramp so primary, secondary, and muted text hit reliable readability thresholds.

### 2. Typography (Display vs. Micro-Copy)
- **Conflict:** Impeccable pins an expressive serif or condensed display face with tight `-0.03em` tracking on the hero headline. Unslop also audits letter-spacing and font weights across the page.
- **Resolution:**
  - **Display headline:** Keep Impeccable's display face, weight, and tight tracking because the surface brief pins it as part of the brand identity.
  - **Body, captions, badges, table headers:** Unslop wins. Fix overly light weights (`300` on 13 px text), wide uppercase tracking that hurts scannability, and inconsistent type scales.
  - **Fallback check:** If the display font lacks glyphs for a non-Latin script or special symbol in the copy, fix or swap the fallback immediately (Stage 2 check).

### 3. Spacing & Component Sizing
- **Conflict:** Impeccable lays out an asymmetric feature grid where one card has `22px` padding, a sibling card has `28px`, and button heights vary slightly between sections.
- **Resolution:** **Unslop wins.** Snap padding, gaps, and margins onto a consistent `4px` grid (`16px`, `24px`, `32px`), and make peer cards, inputs, and buttons share uniform dimensions. Keep the macro composition (e.g., editorial split or asymmetric hero) from Impeccable, while normalizing the micro-geometry.

### 4. Copy & Claims
- **Conflict:** Impeccable generates energetic placeholder marketing lines like `"Supercharge Your Workflow Today!"` or `"Trusted by 10,000+ Teams!"`.
- **Resolution:** **Unslop wins.**
  - Remove exclamation marks and hype words (`Supercharge`, `Revolutionary`, `Seamless`, `Unlock`).
  - Normalize headings/labels to sentence case where appropriate.
  - Strip unverified metrics or customer claims—use only facts provided by the user, and mark any remaining placeholder text as sample content.

### 5. Motion & Looping Animations
- **Conflict:** Impeccable adds floating hero cards, pulsing status dots, and continuous gradient shimmers to feel alive.
- **Resolution:** **Unslop wins by default.** Strip decorative loops, bounce easings, and idle bobbing. Retain purposeful state transitions and honor `@media (prefers-reduced-motion: reduce)`. Only keep a continuous animation if the surface brief explicitly specifies it as the screen's signature "moment" (for example, a live audio waveform or real-time telemetry trace).

### 6. Decoration, Glows & Gradient Text
- **Conflict:** Impeccable adds soft radial backdrop blurs, glowing pill borders, and gradient-clipped `h1` text.
- **Resolution:** **Unslop wins by default.** Remove gratuitous radial glows, gradient text fills, and decorative pill clutter so the chrome stays quiet. If the brand world specifically centers on one deliberate focal effect documented in the surface brief, keep **at most that one** signature moment and strip the rest.
