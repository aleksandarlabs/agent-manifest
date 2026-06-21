# Contributing

Thank you for your interest. This project has a narrow scope and a specific
methodology backed by empirical research, so contributions are reviewed carefully.

## Bug reports

If something in the skill produces a manifest that violates the 10-second rule
(includes information the agent can discover on its own), open an issue with:

1. The type of project you ran it against
2. The manifest line(s) that violate the rule
3. Why the agent can discover this in under 10 seconds

## Research contributions

If you have empirical data on agent performance with different manifest strategies,
open an issue with a link to the paper or dataset. This project is research-driven —
anecdotal preferences are not actionable.

## Pull requests

PRs are accepted only for:

- Fixes to issues that have been opened and accepted
- New examples (good or bad) with clear annotations explaining why each line helps or hurts
- Corrections to research citations

PRs are **not** accepted for:

- Adding content that violates the 10-second rule
- Feature requests without empirical justification
- Style-only changes
- Adding new agent integrations without documented skill format conventions

## Before submitting a PR

1. Read the [research basis](research/RESEARCH.md)
2. Ensure your changes align with the 10-second rule
3. If adding examples, annotate every line with why it passes or fails

## Code of conduct

Be constructive. This is a focused project, not a community forum.
