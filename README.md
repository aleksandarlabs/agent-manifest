# agent-manifest

A skill for generating agent context files where every line earns its place.

[![CI](https://github.com/aleksandarlabs/agent-manifest/actions/workflows/ci.yml/badge.svg)](https://github.com/aleksandarlabs/agent-manifest/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Maintained](https://img.shields.io/badge/maintained-yes-green.svg)

## The problem

Most `CLAUDE.md` and `AGENTS.md` files are mostly filler — content the agent would
have found on its own.

Two 2026 studies measured repository context files, and they disagree with each other.
Repositories with an existing `AGENTS.md` showed ~28.6% lower median runtime and ~16.6%
fewer output tokens, with comparable task completion — though that study did not
evaluate manifest quality ([arXiv 2601.20404](https://arxiv.org/abs/2601.20404)).
A second study found auto-generated context files reduced task success by ~3% and
developer-written ones improved it by ~4%, with both raising inference cost by over 20%
([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)).

Neither paper tests the rule below — it comes from practice. What the research does
support is narrower: context files are not free, and generic content is where the cost
lands without a return.

The rule:

> **Only include what the agent cannot discover by reading the code in under 10 seconds.**

A manifest that lists your tech stack, describes your folder structure, or tells the
agent to "follow best practices" is adding noise. The agent already reads `package.json`.
It already runs `ls`. It already knows what best practices are. What it *can't* know is
that your rate limit value is intentional, that `uv run` is required instead of `pip`,
or that the health endpoint returns 200 even when the database is down on purpose.

## What this project provides

A skill — installable in your coding agent — that applies this methodology automatically.
Instead of generating generic manifests, it analyzes the actual project, asks about
non-obvious constraints, and produces a manifest where every line earns its place.

Available for:

| Agent | Format | Location |
|-------|--------|----------|
| Claude Code | `.skill` package | [`skills/claude/`](skills/claude/) |
| GitHub Copilot | `.github/skills/` | [`skills/copilot/`](skills/copilot/) |
| OpenAI Codex | Integration guide | [`skills/codex/`](skills/codex/) |

## Install

### Claude Code

Download and install the `.skill` file:

```bash
curl -fsSL https://github.com/aleksandarlabs/agent-manifest/releases/latest/download/agent-manifest.skill -o agent-manifest.skill
```

Then in Claude Code: `/install-skill agent-manifest.skill`

Or install directly from the repo:

```bash
cd skills/claude && zip -r ../../agent-manifest.skill . && cd ../..
```

### GitHub Copilot

Copy the skill into your project:

```bash
mkdir -p .github/skills/agent-manifest
cp skills/copilot/.github/skills/agent-manifest/agent-manifest.md .github/skills/agent-manifest/
```

### OpenAI Codex

See [`skills/codex/README.md`](skills/codex/README.md) for integration instructions.

## Usage

Once installed, ask your agent:

- "Create a CLAUDE.md for this project"
- "Set up an agent manifest for this repo"
- "Improve my existing AGENTS.md"
- "Configure this project for Claude Code"

The skill will scan the project, ask about non-obvious constraints, and generate
a manifest that passes the quality checklist.

## What makes a good manifest

See [`examples/good/`](examples/good/) and [`examples/bad/`](examples/bad/) for
annotated examples showing exactly which lines help and which hurt.

The short version:

**Include** — commands with non-obvious flags, required env vars with behavioral effects,
intentional constraints that look like bugs, non-obvious project structure, deployment quirks.

**Exclude** — project description, tech stack list, folder structure, API schemas,
generic coding conventions, anything in the README.

**Target** — 50 to 150 lines. If your manifest is over 200 lines, it almost certainly
contains noise that's making your agent slower.

## Research

The methodology is documented in [`research/RESEARCH.md`](research/RESEARCH.md), along
with what the two cited papers do and do not establish.

## License

MIT — [AleksandarLabs](https://aleksandarlabs.com)
