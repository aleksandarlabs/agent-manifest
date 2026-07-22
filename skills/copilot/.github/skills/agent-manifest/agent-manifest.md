# Agent Manifest — Copilot Skill

Generate high-quality agent manifest files by analyzing a project's actual structure and code, applying a practice-derived rule that avoids the common failure mode of generic, over-restrictive manifests.

## Core principle

Only include what the agent cannot discover by reading the code in under 10 seconds.

The rule comes from practice, not from a study. Research on repository context files (arXiv 2601.20404, arXiv 2602.11988) supports something narrower: these files are not free, and generic content is where the cost lands without a return.

## When to use this skill

- Setting up `copilot-instructions.md` for a project
- Creating `CLAUDE.md` or `AGENTS.md`
- Improving an existing agent manifest
- Configuring any AI coding agent for a repo

## Workflow

1. **Discover** — explore the repo: package manager, test framework, build tools, env vars, non-obvious directory structure
2. **Ask** — ask the user about gotcha commands, off-limits files, non-obvious conventions, intentional constraints that look like bugs
3. **Write** — generate the manifest using the filters below
4. **Validate** — check every line against "would the agent figure this out in 10 seconds?"

## Include (high-value)

- Exact CLI commands with correct flags and package manager (`uv run` vs `python -m` vs `poetry run`)
- Rate limits, token budgets, max sizes dispersed across config
- Required env vars + what happens without them
- Constraints: "never expose X", "this config value is intentional"
- Non-obvious structure: monorepo CWD requirements, folders that look like cache but aren't
- Deployment target quirks not visible in code

## Exclude (hurts performance)

- Project description / what it does (agent reads code)
- Tech stack list (agent reads package.json / pyproject.toml)
- Endpoint schemas (agent reads schema files)
- Standard conventions ("use meaningful names")
- Folder structure that mirrors the filesystem (agent can ls)
- Anything already in the README

## Output structure

Skip any section with nothing high-value to add:

```
# [Project Name]
## Setup — only non-obvious steps
## Commands — exact commands with correct package manager
## Project structure — only non-obvious things
## Constraints — what must never be changed, intentional values
## Environment — required env vars, deployment quirks
## Notes — anything else the agent can't infer
```

Target: 50–150 lines. Over 200 means you're including too much.

## Quality checklist

Before delivering, verify:

- Every item passes: "Agent cannot infer this from reading the code"
- No generic advice ("follow best practices", "write clean code")
- Commands include exact flags and working directory
- No redundant description of what the project does
- Length is under 150 lines

## For copilot-instructions.md specifically

- Place at `.github/copilot-instructions.md`
- Keep shorter than CLAUDE.md or AGENTS.md — Copilot has tighter context constraints
- Focus exclusively on coding conventions and project-specific patterns
