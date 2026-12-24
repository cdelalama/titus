# Changelog

All notable changes to this fork are documented in this file.

This project follows Semantic Versioning (SemVer): MAJOR.MINOR.PATCH.

## [0.1.1] - 2026-12-24

### Changed

- Adopt DocKit 4.34.4 for topic recovery and a choice before future upgrades.
  [Recovery procedure](docs/RESUMING_WORK.md). Preserve project-specific checks and earlier evidence.

## [0.1.0] - 2026-03-01

### Added
- LLM-DocKit v4.4.0 scaffold for LLM-assisted development
- Documentation: LLM_START_HERE.md, PROJECT_CONTEXT.md, ARCHITECTURE.md, STRUCTURE.md, VERSIONING_RULES.md
- LLM working memory: HANDOFF.md, HISTORY.md, DECISIONS.md, REVIEWS.md
- Version management: bump-version.sh, check-version-sync.sh, version-sync-manifest.yml
- Pre-commit hook with documentation enforcement
- Session validation: dockit-validate-session.sh
- Claude Code integration: settings.json (hooks), rules, skills
- GitHub Actions: doc-validation.yml for PR documentation checks
- D-001: Fork strategy decision (maintain upstream compatibility)
