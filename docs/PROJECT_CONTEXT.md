<!-- doc-version: 0.1.0 -->
# Project Context - titus

## Vision
Titus is a high-performance secrets scanner that detects and validates leaked credentials, API keys, and tokens in source code, binary files, and git history. This fork (cdelalama/titus) adds LLM-assisted development workflows and may include custom rules, validators, or integrations tailored to the maintainer's security tooling needs.

## Objectives
- Maintain upstream compatibility with praetorian-inc/titus
- Add custom detection rules for internal infrastructure secrets
- Extend validation capabilities for services used in the maintainer's environment
- Integrate with existing security workflows and CI/CD pipelines

## Stakeholders
- Technical owner: cdelalama
- Primary users: Security engineers, penetration testers
- Upstream: Praetorian Security, Inc.

## Architectural Overview
Titus is written in Go 1.23+ with an optional C dependency (Hyperscan/Vectorscan) for accelerated pattern matching. It provides multiple interfaces: CLI tool, Go library, Burp Suite extension (Java JAR), and Chrome browser extension (WASM).

## Key Components
| Component | Purpose | Notes |
|-----------|---------|-------|
| cmd/titus/ | CLI application entry point | Cobra-based, subcommands: scan, report, rules, github, gitlab, serve |
| pkg/scanner/ | Core scanning engine | Orchestrates pattern matching + validation |
| pkg/matcher/ | Pattern matching | Hyperscan/Vectorscan accelerated (10-100x), pure-Go fallback |
| pkg/rule/ | Rule management | 459 built-in detection rules (YAML format) |
| pkg/validator/ | Secret validation | Live API checking to reduce false positives |
| pkg/explore/ | Discovery and exploration | Repository/org enumeration |
| pkg/datastore/ | Data persistence | Binary .titus.ds format for re-querying |
| pkg/sarif/ | SARIF output | CI/CD integration format |
| burp/ | Burp Suite extension | Java-based passive/active scanner |
| extension/ | Chrome browser extension | WASM-based JavaScript/storage scanning |

## Current Status (2026-03-01)
Fresh fork from praetorian-inc/titus. LLM-DocKit v4.4.0 scaffold adopted. No custom modifications to upstream code yet.

## Upcoming Milestones
1. Explore codebase and identify areas for custom rules - TBD
2. Add custom validators for internal services - TBD
3. Integrate with CI/CD pipeline - TBD

## References
- Upstream repo: https://github.com/praetorian-inc/titus
- Fork: https://github.com/cdelalama/titus
- Titus README: README.md
- Go library docs: docs/library-usage.md
- Attribution: NOTICE (NoseyParker, Kingfisher rule sources)
