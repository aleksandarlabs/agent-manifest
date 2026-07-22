# Changelog

## 0.1.1 (2026-07-22)

### Fixed

- Corrected a misreading of both cited papers. The ">20%" figure in arXiv 2602.11988
  is inference cost, not task success, and it applied to developer-written files as
  well as auto-generated ones; the actual task-success effects were ~3% worse and ~4%
  better respectively. arXiv 2601.20404 compared repositories with and without an
  existing AGENTS.md and did not evaluate manifest quality, so it cannot support the
  previous claim that well-crafted manifests cut runtime by ~28%.
- The ten-second rule is now presented as coming from practice rather than derived
  from these papers. The methodology and recommendations are unchanged.

## 0.1.0 (2026-06-21)

### Initial release

- Claude Code skill (`.skill` format)
- GitHub Copilot skill (`.github/skills/` format)
- OpenAI Codex integration guide
- Research documentation with paper citations
- Good and bad manifest examples with annotations
