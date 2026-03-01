# Repository Structure Guide - titus

## Top-Level Layout
```
titus/
+- README.md                    (project introduction and quick start)
+- LLM_START_HERE.md            (mandatory reading for LLM contributors)
+- VERSION                      (project version, source of truth)
+- CHANGELOG.md                 (user-visible change log)
+- .dockit-enabled              (opt-in marker for LLM-DocKit sync)
+- .dockit-config.yml           (LLM-DocKit sync config)
+- titus.go                     (main library entry - Scanner API)
+- titus_test.go                (library tests)
+- go.mod / go.sum              (Go module dependencies)
+- Makefile                     (build automation)
+- LICENSE                      (Apache 2.0)
+- NOTICE                       (attribution: NoseyParker, Kingfisher)
+- CONTRIBUTING.md              (contribution guidelines)
+- CODE_OF_CONDUCT.md           (community standards)
+- cmd/
|  +- titus/                    (CLI application entry point, Cobra-based)
+- pkg/
|  +- datastore/                (data persistence layer, .titus.ds binary format)
|  +- enum/                     (enumeration definitions)
|  +- explore/                  (discovery and repository exploration)
|  +- matcher/                  (pattern matching: Hyperscan/Vectorscan + pure-Go)
|  +- prefilter/                (preliminary filtering to reduce false positives)
|  +- rule/                     (rule management, 459 built-in YAML rules)
|  +- sarif/                    (SARIF output format for CI/CD)
|  +- scanner/                  (core scanning engine)
|  +- serve/                    (server/API endpoints for Burp integration)
|  +- store/                    (storage abstraction)
|  +- types/                    (shared type definitions)
|  +- validator/                (secret validation: live API checking)
+- burp/                        (Burp Suite extension source, Java)
+- extension/                   (Chrome browser extension source)
+- wasm/                        (WebAssembly build for browser extension)
+- scripts/                     (build scripts + LLM-DocKit scripts)
|  +- bump-version.sh           (updates version markers in all tracked files)
|  +- check-version-sync.sh     (validates version markers match VERSION)
|  +- pre-commit-hook.sh        (git pre-commit hook template)
|  +- dockit-validate-session.sh (validates LLM documentation state)
|  +- dockit-generate-external-context.sh (generates External Context section)
+- testdata/                    (test fixtures)
+- tests/                       (integration tests)
+- docs/
|  +- PROJECT_CONTEXT.md        (vision, objectives, current status)
|  +- ARCHITECTURE.md           (technical architecture)
|  +- STRUCTURE.md              (this file)
|  +- VERSIONING_RULES.md       (version management policy)
|  +- version-sync-manifest.yml (files tracked for version sync)
|  +- library-usage.md          (Go library API documentation, upstream)
|  +- images/                   (documentation images, upstream)
|  +- llm/                      (LLM working memory)
|  |  +- README.md              (LLM docs index)
|  |  +- HANDOFF.md             (current operational snapshot)
|  |  +- HISTORY.md             (append-only change log)
|  |  +- DECISIONS.md           (stable decision rationale)
|  |  +- REVIEWS.md             (optional: quality gates, feedback)
|  +- operations/               (runbooks)
|     +- README.md              (operations index)
|     +- API_CONTRACT.md        (API contracts/specs)
|     +- DEPLOY_PLAYBOOK.md     (deployment runbooks)
+- .claude/
|  +- settings.json             (Claude Code hook configuration)
|  +- rules/
|  |  +- require-docs-on-code-change.md (path-triggered doc reminder)
|  +- skills/
|     +- update-docs/
|     |  +- SKILL.md             (/update-docs convenience command)
|     +- adopt-dockit/
|        +- SKILL.md             (/adopt-dockit: add scaffold to existing repo)
+- .github/
   +- workflows/
   |  +- ci.yml                  (upstream CI: build, test, vet)
   |  +- doc-validation.yml      (LLM-DocKit documentation validation)
   +- ISSUE_TEMPLATE/
   +- PULL_REQUEST_TEMPLATE.md
```

## Directory Descriptions
| Path | Purpose | Notes |
|------|---------|-------|
| cmd/titus/ | CLI entry point | Cobra subcommands: scan, report, rules, github, gitlab, serve |
| pkg/ | Core Go packages | All scanner logic, rules, validators |
| pkg/matcher/ | Pattern matching engine | Hyperscan/Vectorscan (optional C) or pure-Go fallback |
| pkg/rule/ | Detection rules | 459 built-in rules in YAML format |
| pkg/validator/ | Secret validation | Live API checks for AWS, GCP, GitHub, etc. |
| pkg/scanner/ | Scanning orchestration | Coordinates matcher + validator + output |
| burp/ | Burp Suite extension | Java source, builds to JAR |
| extension/ | Chrome extension | Uses WASM for in-browser scanning |
| wasm/ | WebAssembly build | Compiled Go for browser extension |
| scripts/ | Build + LLM-DocKit scripts | Makefile targets + version management |
| testdata/ | Test fixtures | Sample files for unit/integration tests |
| tests/ | Integration tests | End-to-end scanning tests |
| docs/ | Documentation | Project docs + LLM working memory |
| docs/llm/ | LLM working memory | HANDOFF, HISTORY, DECISIONS |
| .claude/ | Claude Code config | Hooks, rules, skills for LLM enforcement |

## Build Targets (Makefile)
- `make build` - Optimized binary with Vectorscan (if available)
- `make build-pure` - Pure Go binary (no CGO)
- `make build-static` - Statically linked binary
- `make build-burp` - Burp extension JAR
- `make build-extension` - Chrome extension
- `make build-wasm` - WebAssembly for browser
- `make test` - Unit tests
- `make integration-test` - Integration tests
- `make vet` - Static analysis

## Naming Conventions
- Go packages: lowercase, short names (Go convention)
- Detection rules: YAML files in pkg/rule/
- Custom rules: `--rules path/to/custom-rules.yaml` at CLI
- Branches: feature/*, fix/*, feat/* (upstream convention)
