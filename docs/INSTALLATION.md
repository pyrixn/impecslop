# Installation & Setup Guide

`impecslop` is an orchestration skill that chains **Impeccable** and **Unslop**. To run the complete workflow, install `impecslop` plus both upstream skills.

> **Important:** `impecslop` never ships copies of `impeccable` or `unslop`. Always install the official upstream packages from their authors' repositories.

---

## Step 1: Install ImpecSlop

### Option A — Skills CLI (Recommended)

Works across Claude Code, Codex, Google Antigravity, and other agents that read `~/.agents/skills/`:

**macOS / Linux / Windows PowerShell:**
```bash
npx skills add pyrixn/impecslop
```

### Option B — Manual Clone / Copy

Clone this repository and place `skills/impecslop/` into your target skill root:

**Windows PowerShell:**
```powershell
git clone https://github.com/pyrixn/impecslop.git "$env:TEMP\impecslop"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills\impecslop" | Out-Null
Copy-Item "$env:TEMP\impecslop\skills\impecslop\SKILL.md" "$env:USERPROFILE\.agents\skills\impecslop\SKILL.md" -Force
```

**macOS / Linux:**
```bash
git clone https://github.com/pyrixn/impecslop.git /tmp/impecslop
mkdir -p ~/.agents/skills/impecslop
cp /tmp/impecslop/skills/impecslop/SKILL.md ~/.agents/skills/impecslop/SKILL.md
```

---

## Step 2: Install Upstream Skills

### A. Impeccable (`pbakaus/impeccable`, Apache 2.0)

```bash
# Interactive installer (choose providers and global vs. project scope):
npx impeccable install

# Direct Claude Code project-scoped install:
npx impeccable install --providers=claude --scope=project

# Or via Skills CLI:
npx skills add pbakaus/impeccable
```

> **Note:** `npx impeccable install` writes provider skill files (such as `.claude/skills/impeccable/`) and downloads an engine binary under `~/.impeccable/` (or `%USERPROFILE%\.impeccable\` on Windows). If you want to keep a production repository clean, run the project-scoped install inside a temporary scratch directory instead.

### B. Unslop (`heydamir/unslop`, CC BY 4.0)

**Claude Code (recommended):**
```bash
# Global install (available in all projects):
claude plugin install unslop --marketplace heydamir/unslop

# Project-local install:
claude plugin install unslop --marketplace heydamir/unslop --scope local
```

*(On older Claude Code versions without `--marketplace`, run:)*
```bash
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

**Manual / Other Agents (Codex, Antigravity, `~/.agents/skills/`):**
```bash
git clone https://github.com/heydamir/unslop.git
```
Follow the upstream `README.md` in `heydamir/unslop` to link or copy its skill folder into your agent's skill directory.

---

## Platform-Specific Paths

| Tool | Global Skill Path | Project Skill Path | Notes |
|---|---|---|---|
| **Google Antigravity** | `~/.agents/skills/impecslop/SKILL.md` | `.agents/skills/impecslop/SKILL.md` | Automatically discovers skills in `~/.agents/skills/` |
| **Claude Code** | `~/.claude/skills/impecslop/SKILL.md` | `.claude/skills/impecslop/SKILL.md` | Also reads plugin skills (`unslop:unslop`) |
| **OpenAI Codex** | `~/.agents/skills/impecslop/SKILL.md` | `.agents/skills/impecslop/SKILL.md` | Reads `~/.agents/skills/` and repo `.agents/skills/` |

*(On Windows, `~` resolves to `%USERPROFILE%`, e.g., `C:\Users\<Name>`.)*

---

## Optional: Render Verification Dependencies

Stage 2 and Stage 5 verify builds by rendering screenshots at **360 px** and **1280 px** rather than reading source code.

- Impeccable provides `shot` / `first-viewport` commands through its installed binary.
- If your project uses Playwright (`npx playwright`), `impecslop` can also use Playwright to capture both viewports.

---

## Troubleshooting

### 1. Agent ignores `impecslop` or only runs one skill
- Verify `SKILL.md` exists at your agent's expected path and contains valid YAML frontmatter (`name: impecslop`).
- Trigger explicitly in your prompt: `"Run the impecslop workflow on this page."`

### 2. `impeccable` is installed in another project folder
- If `impeccable` isn't auto-loaded in your current workspace, point the agent to the installed `.claude/skills/impeccable/SKILL.md` path or run `npx impeccable install --providers=claude --scope=project` inside a scratch folder.

### 3. Windows PowerShell execution or path issues
- Use `$env:USERPROFILE` instead of `~` when scripting file copies in PowerShell.
- If `npx` fails due to PowerShell script policy, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` or invoke via `npx.cmd`.

### 4. `file://` preview looks broken (missing fonts or CSS masks)
- Local `file://` URLs block certain CORS font loads and `mask-image` asset requests in Chromium. Serve the build over a local HTTP server (e.g., `npx serve .` or `python -m http.server`) before taking Stage 2 / Stage 5 verification shots.
