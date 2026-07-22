# Research Context

Two 2026 arXiv papers measured how repository context files affect coding agents. They
disagree, and the disagreement is informative. Neither one establishes the methodology
this project recommends — that comes from practice. This page records what the papers
actually found, so the distinction stays visible.

## Key papers

### arXiv 2601.20404 (Lulla et al.) — AGENTS.md presence

**Finding**: Repositories with an existing `AGENTS.md` showed ~28.6% lower median
runtime and ~16.6% fewer output tokens, with comparable task completion.

**What it does not show**: The study compared repositories that had an `AGENTS.md`
against those that did not. It did not evaluate manifest quality, so it cannot support
any claim about well-crafted files outperforming generic ones.

**Mechanism (proposed, not tested here)**: Agents spend time on project discovery —
exploring directory structure, reading config files, identifying build commands. A
manifest that front-loads non-obvious information may let the agent skip part of that
phase.

### arXiv 2602.11988 (Gloaguen et al., ETH Zurich) — generated vs. developer-written

**Finding**: Auto-generated context files reduced task success by ~3%; developer-written
ones improved it by ~4%. Both kinds raised inference cost by over 20%. Value
concentrated in instructions covering non-standard practices.

**What it does not show**: The >20% figure is inference cost, not task success, and it
applied to developer-written files too. The task-success effects are small in both
directions.

**Implication**: The gap between generated and developer-written files is real but
modest, and it sits alongside a cost increase that neither kind avoids.

## Reconciling the two

The cost findings conflict because they count different things: 2601.20404 measures what
the agent saves after reading the file, while 2602.11988 includes the tokens spent
reading it. A file can pay for itself on one measure and not the other.

## The 10-second rule

Neither paper tests this rule. It comes from practice, not from these results:

> Only include what the agent cannot discover by reading the code in under 10 seconds.

This is the single filter that separates useful manifests from harmful ones. Before
including any line, ask: "If I dropped an experienced developer into this repo with no
context, would they figure this out in 10 seconds by looking at the code?"

If yes — exclude it. The agent is at least as fast as that developer at reading code.

## Impact by content type

These are the project's working judgments, not measurements from the papers above. The
one point the research does reinforce is the last group: 2602.11988 found value
concentrated in instructions covering non-standard practices, which is the opposite end
of the same axis.

| Content type | Judgment |
|---|---|
| Exact build/test commands with non-obvious flags | Positive — saves discovery |
| Required env vars with behavioral effects | Positive — prevents silent failures |
| Intentional constraints ("this looks like a bug but isn't") | Positive — prevents harmful "fixes" |
| Non-obvious project structure (monorepo CWD, hidden deps) | Positive — saves exploration |
| Project description / what it does | Negative — redundant with code |
| Tech stack listing | Negative — redundant with package files |
| Filesystem structure | Negative — redundant with `ls` |
| Generic coding conventions | Negative — makes agent cautious |
| API endpoint documentation | Negative — redundant with route files, goes stale |

## Adoption data

As of 2026, over 60,000 repositories on GitHub include an AGENTS.md file. The format
has become a de facto standard across multiple coding agents including Claude Code,
OpenAI Codex, GitHub Copilot, and others.

However, the majority of these files are auto-generated and fall into the anti-patterns
described above. This project exists to close that gap.
