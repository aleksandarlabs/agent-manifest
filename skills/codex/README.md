# Agent Manifest — Codex Integration

This directory contains the agent-manifest methodology adapted for OpenAI Codex.

## How to use

Codex reads `AGENTS.md` at the repo root. The methodology in this project helps you write an effective one.

### Option 1: Use with Codex directly

Copy the methodology below into your Codex session as context when generating an `AGENTS.md` for a project.

### Option 2: Reference while writing manually

Use the filters and checklist below to audit your existing `AGENTS.md`.

---

## The methodology

### Core principle

> Only include what the agent cannot discover by reading the code in under 10 seconds.

### What to include

- **Commands**: exact CLI commands with flags, required `cd` paths, correct package manager
- **Limits/quotas**: rate limits, token budgets, max sizes dispersed in config
- **Env vars**: required vars + brief purpose, especially non-obvious ones
- **Constraints**: "never expose X", "this config value is intentional", "don't change Y without asking"
- **Non-obvious structure**: monorepo CWD requirements, folders that look like one thing but are another
- **External dependencies**: deployment target quirks not visible in code

### What to exclude

- Project description (agent reads the code)
- Tech stack list (agent reads package.json / pyproject.toml / go.mod)
- Endpoint schemas (agent reads schema files)
- Standard conventions ("use meaningful names", "follow best practices")
- Folder structure that mirrors the filesystem (agent can ls)
- Anything already obvious from the README

### Output structure

```markdown
# [Project Name]

## Setup
[ONLY non-obvious steps]

## Commands
[Exact commands with correct package manager and flags]

## Project structure
[ONLY non-obvious things]

## Constraints
[What must NEVER be changed/exposed, intentional values that look like bugs]

## Environment
[Required env vars + what happens without them]

## Notes
[Anything else the agent can't infer]
```

### Quality checklist

- [ ] Every item passes: "Agent cannot infer this from reading the code"
- [ ] No generic advice
- [ ] Commands include exact flags and working directory
- [ ] No redundant description of what the project does
- [ ] Length is 50–150 lines

### Research basis

- arXiv 2601.20404: AGENTS.md reduces agent runtime by ~28% and token use by ~16%
- arXiv 2602.11988: LLM-generated context files reduce task success rates by >20%
