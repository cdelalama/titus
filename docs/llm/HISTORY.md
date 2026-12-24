- 2026-12-24 - Codex - Source 0.1.1. Adopt DocKit 4.34.4 for [topic recovery](RESUME.md) and the upgrade choice. See [scope and ownership](DOCKIT_ADOPTION.md). Prior evidence and product work retained. Trace: role=executor; state=dockit-source-adoption; validation=compare-managed-files-and-cold-retrieval; next=verify-published-checkout. Dossier=no_change.

# LLM Change History

Append new entries at the top so the most recent activity is easiest to find. Follow the required format:

YYYY-MM-DD - <LLM_NAME> - <Brief summary> - Files: [list of touched files] - Version impact: <yes/no + details>

## Log

### Your Project History

- 2026-03-01 - Claude Opus 4.6 - Documented build, deploy, and usage instructions. Wrote DEPLOY_PLAYBOOK.md with pure-Go and Vectorscan build options, install steps, usage examples, infrastructure notes (dev-vm ready with Go 1.25.4, Vectorscan not installed), upstream sync procedure, and verification steps. Updated HANDOFF.md next steps. - Files: [docs/operations/DEPLOY_PLAYBOOK.md, docs/llm/HANDOFF.md, docs/llm/HISTORY.md] - Version impact: no (documentation only)
- 2026-03-01 - Claude Opus 4.6 - Initial LLM-DocKit v4.4.0 adoption. Forked praetorian-inc/titus to cdelalama/titus. Added complete LLM-DocKit scaffold: scripts (bump-version, check-version-sync, pre-commit-hook, dockit-validate-session, dockit-generate-external-context), documentation (LLM_START_HERE.md, PROJECT_CONTEXT.md, ARCHITECTURE.md, STRUCTURE.md, VERSIONING_RULES.md, version-sync-manifest.yml), LLM working memory (HANDOFF.md, HISTORY.md, DECISIONS.md, REVIEWS.md), Claude Code config (settings.json, rules, skills), GitHub workflows. All docs personalized with real Titus project context. - Files: [LLM_START_HERE.md, VERSION, CHANGELOG.md, .dockit-enabled, .dockit-config.yml, docs/*, docs/llm/*, docs/operations/*, scripts/*.sh, .claude/*, .github/*] - Version impact: yes (0.0.0 -> 0.1.0, initial version for fork)
