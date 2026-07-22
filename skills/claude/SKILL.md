---
name: agent-manifest
description: >
  Generates high-quality agent manifest files (CLAUDE.md, AGENTS.md, copilot-instructions.md)
  by analyzing a project's actual structure and code. Use this skill when the user wants to
  create or improve a CLAUDE.md, AGENTS.md, or copilot-instructions.md file for any project.
  Also trigger when the user asks how to configure an AI coding agent for their repo, wants
  to make their agent faster or more accurate, or says things like "set up Claude Code for
  my project" or "create an agent context file". This skill applies a practice-derived rule
  to avoid the common failure mode of generating generic, over-restrictive manifests that
  waste context.
---

# Agent Manifest

Generates CLAUDE.md, AGENTS.md, or copilot-instructions.md files using a rule drawn from
practice: include only what an agent cannot discover by reading the code in under ten
seconds. Everything else is noise that costs context without earning it back.

## Core principle

> Only include what the agent cannot discover by reading the code in under 10 seconds.

The failure mode of LLM-generated manifests: generic conventions, redundant descriptions,
over-restrictive rules. This causes agents to be timid and less effective.
The success mode: concrete commands, non-obvious constraints, project-specific shortcuts.

---

## Workflow

### Step 1 — Discover the project

Before writing anything, explore the repo to understand what's actually there:

```bash
# Get the lay of the land
ls -la
cat pyproject.toml 2>/dev/null || cat package.json 2>/dev/null || cat Cargo.toml 2>/dev/null || cat go.mod 2>/dev/null
ls src/ 2>/dev/null || ls app/ 2>/dev/null || ls lib/ 2>/dev/null || ls internal/ 2>/dev/null

# Detect test framework
grep -r "pytest\|jest\|vitest\|rspec\|go test" package.json pyproject.toml Makefile 2>/dev/null | head -5

# Check for existing scripts and build tools
cat Makefile 2>/dev/null | head -30
cat .env.example 2>/dev/null || cat .env.sample 2>/dev/null

# Check for existing manifests
cat CLAUDE.md 2>/dev/null || cat AGENTS.md 2>/dev/null || cat .github/copilot-instructions.md 2>/dev/null
```

Also read any existing README.md, but treat it as context only — don't copy its content into
the manifest (it's for humans, not agents).

### Step 2 — Ask what the user knows that the code doesn't show

After exploring, ask specifically about:

1. **The "gotcha" commands** — are there any `cd subdir` required before running things?
   Any env var that must be set or the app crashes silently? Any `uv` vs `pip` vs `pnpm` nuance?
2. **The off-limits files/areas** — what should the agent NEVER modify without asking?
3. **Non-obvious conventions** — naming patterns, folder ownership, anything that looks like
   one thing but is actually another
4. **Explicit constraints** — business rules baked into config that look like bugs but aren't

### Step 3 — Write the manifest

Use the format appropriate for the target agent:
- **CLAUDE.md** → Claude Code (repo root or subdirectory root)
- **AGENTS.md** → OpenAI Codex, multi-agent setups (repo root)
- **copilot-instructions.md** → GitHub Copilot (at `.github/copilot-instructions.md`)

Apply the filters below while writing.

---

## Content Filters

### INCLUDE — High-value content

| Category | What to include | Why |
|----------|----------------|-----|
| **Commands** | Exact CLI commands with flags, required `cd` paths, correct package manager | Agent can't reliably guess `uv run` vs `python -m` vs `poetry run` |
| **Limits/quotas** | Rate limits, token budgets, max sizes — especially if in config | Dispersed across code; agent wastes time finding them |
| **Env vars** | Required vars + brief purpose, especially non-obvious ones | `ENVIRONMENT=development\|production` behavior differences aren't in code |
| **Constraints** | "Never expose X", "This config value is intentional", "Don't change Y without asking" | Agent can't know intentional vs accidental |
| **Non-obvious structure** | Monorepo subdirectory that must be the CWD, a folder that looks like cache but isn't | Easy to get wrong, hard to recover |
| **External dependencies** | Deployment target quirks (e.g., "Railway sets PORT automatically") | Not in code |

### EXCLUDE — Noise that hurts performance

| What to avoid | Why |
|--------------|-----|
| Project description / what it does | Agent reads the code |
| Tech stack list | Agent reads `package.json` / `pyproject.toml` |
| Endpoint request/response schemas | Agent reads `schemas.py` / OpenAPI spec |
| Standard conventions ("use meaningful names") | Wastes context, makes agent overly cautious |
| Folder structure that mirrors the filesystem | Agent can `ls` |
| CORS origins, standard config values | Agent reads `main.py` / config files |
| Anything in the README that's already obvious | Redundant |

---

## Output format

Use this structure — skip any section that has nothing high-value to add:

```markdown
# [Project Name]

## Setup
[ONLY if there are non-obvious steps — e.g., required `cd`, env setup that fails silently]

## Commands
[Exact commands with correct package manager and flags]

## Project structure
[ONLY non-obvious things — monorepo layout, CWD requirements, folders that look like X but are Y]

## Constraints
[What must NEVER be changed/exposed, intentional values that look like bugs, files to never touch]

## Environment
[Required env vars + what happens without them, deployment target quirks]

## Notes
[Anything else the agent can't infer — active TODOs that affect behavior, known workarounds]
```

**Length target**: 50–150 lines. If you're approaching 200 lines, you're probably including too
much. Challenge every line: "Would the agent figure this out in 10 seconds without this?"

---

## Quality check before delivering

Before presenting the manifest, scan it with this checklist:

- [ ] Every item passes: "Agent cannot infer this from reading the code"
- [ ] No generic advice ("follow best practices", "write clean code")
- [ ] Commands include exact flags and working directory if non-standard
- [ ] Constraints section exists if there are any intentional limits/rules
- [ ] No redundant description of what the project does
- [ ] Length is under 150 lines

If the manifest fails more than 2 items, revise before presenting.

---

## Manifest formats by agent

### CLAUDE.md (Claude Code)
- Placed at repo root or subdirectory root
- Read at the start of every Claude Code session
- Supports nested `CLAUDE.md` files in subdirectories for monorepos

### AGENTS.md (OpenAI Codex / generic)
- Placed at repo root
- Same purpose, slightly different agent behavior
- Over 60,000 repos use this format

### copilot-instructions.md (GitHub Copilot)
- Must be at `.github/copilot-instructions.md`
- Shorter is better — Copilot has tighter context constraints
- Focus exclusively on coding conventions and project-specific patterns

---

## Research context

Two 2026 arXiv papers measured repository context files. They disagree,
and the disagreement is informative.

- **2601.20404** (Lulla et al.): repositories with an existing AGENTS.md
  showed ~28.6% lower median runtime and ~16.6% fewer output tokens, with
  comparable task completion. The study did not evaluate manifest quality.
- **2602.11988** (Gloaguen et al., ETH Zurich): auto-generated context
  files reduced task success by ~3%; developer-written ones improved it by
  ~4%. Both raised inference cost by over 20%. Value concentrated in
  instructions covering non-standard practices.

The two cost findings conflict because they count different things: one
includes the tokens spent reading the file, the other measures what the
agent saves after reading it.

Neither paper tests the ten-second rule. The rule comes from practice, not
from these results. What the papers do support is narrower and still
useful: context files are not free, and generic content is where the cost
lands without a return.
