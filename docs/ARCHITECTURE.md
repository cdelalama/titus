<!-- doc-version: 0.1.0 -->
# titus Architecture

> Version: 0.1.0
> Last Updated: 2026-03-01
> Status: Stable (upstream)
> Authors: Praetorian Security, Inc. (upstream), cdelalama (fork)

## Overview

Titus is a secrets scanner written in Go that detects leaked credentials in source code, binary files, and git history. It provides multiple interfaces (CLI, Go library, Burp Suite extension, Chrome extension) and supports live validation of discovered secrets.

Primary users: security engineers, penetration testers, DevSecOps teams.

## Non-negotiables

- Zero false negatives on high-confidence patterns (AWS keys, GitHub tokens)
- Pure-Go fallback must always work (Vectorscan is optional acceleration)
- Detection rules are declarative YAML (no compiled-in patterns)

## High-Level Architecture

```
                    Interfaces
                   /    |    \
                CLI  Library  Extensions (Burp/Chrome)
                  \    |    /
                   Scanner
                  /    |    \
           Matcher  Rules  Prefilter
              |        |
         Hyperscan  459 YAML
         (or Go)    patterns
              \      /
               Results
              /      \
        Validator  Datastore
           |          |
      Live API    .titus.ds
      checking    (re-queryable)
              \      /
               Output
            /    |    \
         JSON  SARIF  Human
```

## Key Flows

### Flow 1: File/Directory Scan
1. CLI parses arguments (path, options, rule filters)
2. Scanner enumerates files (respects .gitignore, binary detection)
3. For archives/binaries: extract content (zip, PDF, Office, SQLite, 7z)
4. Matcher applies 459 regex patterns via Hyperscan or pure-Go engine
5. Prefilter reduces false positives (entropy checks, context analysis)
6. If --validate: Validator checks secrets against source APIs concurrently
7. Results stored in datastore (.titus.ds) and formatted for output

### Flow 2: GitHub/GitLab Org Scan
1. CLI authenticates with token
2. Explore module enumerates repos in org/group
3. Each repo cloned to temp directory
4. Standard scan flow applied per repo
5. Aggregated results across all repos

## Contracts

- CLI interface: Cobra subcommands (scan, report, rules, github, gitlab, serve)
- Go library API: `titus.NewScanner()`, `scanner.ScanString()`, `scanner.ScanFile()`, `scanner.ScanBytes()`
- Rule format: YAML with regex patterns, metadata, and severity
- Output: JSON, SARIF (for CI/CD), human-readable, binary datastore

## Storage & Data Layout

- `.titus.ds` - Binary datastore for scan results (re-queryable with `titus report`)
- Rules embedded in Go binary at build time
- Custom rules loaded from YAML files at runtime

## Security & Privacy Notes

- Secrets management: Titus itself discovers secrets; handle output with care
- API tokens for GitHub/GitLab scanning stored as environment variables
- Validation feature sends discovered secrets to source APIs (only with --validate flag)
