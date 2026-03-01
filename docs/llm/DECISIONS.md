# Decision Log (Stable Rationale)

This file captures durable "why" decisions. Keep it stable and link to it from `docs/llm/HANDOFF.md`.

Format:
- Use IDs: `D-001`, `D-002`, ...
- Keep each decision self-contained.
- Prefer facts and tradeoffs over narration.

---

## D-001 - Fork strategy: maintain upstream compatibility

**Status:** accepted

### Decision
This fork (cdelalama/titus) maintains upstream compatibility with praetorian-inc/titus. Custom modifications are additive (new rules, validators, integrations) rather than modifying core scanning logic.

### Context
Titus is actively developed by Praetorian. Forking to customize requires a strategy for handling upstream updates.

### Options Considered
1. Hard fork - Diverge completely, maintain independently
2. Soft fork with upstream tracking - Keep upstream as remote, merge periodically, add custom layers
3. Plugin/extension approach - Only add custom rule files, no code changes

### Rationale
Option 2 chosen. Titus supports custom YAML rules (`--rules`) and has a clean Go library API, but some customizations (new validators, CI integration) may require code changes. Maintaining upstream as a remote allows periodic merges while keeping custom additions in clearly separated areas.

### Implications
- `upstream` remote points to praetorian-inc/titus
- Custom rules go in a dedicated directory (e.g., rules/custom/)
- Custom validators follow existing pkg/validator/ patterns
- Periodic `git fetch upstream && git merge upstream/main` to stay current
- Conflicts in custom areas are expected and managed manually

### Follow-ups
- Establish merge cadence (monthly? on upstream releases?)
- Document custom rule directory convention
