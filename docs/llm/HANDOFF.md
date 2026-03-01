<!-- doc-version: 0.1.0 -->
# LLM Work Handoff

This file is the current operational snapshot. Long-form rationale lives in `docs/llm/DECISIONS.md`.

## Current Status
- Last Updated: 2026-03-01 - Claude Opus 4.6
- Session Focus: Initial LLM-DocKit adoption
- Status: Fresh fork from praetorian-inc/titus. LLM-DocKit v4.4.0 scaffold applied. No custom code changes yet.

## Project Summary

**titus** is a high-performance secrets scanner (Go 1.23+) that detects and validates leaked credentials, API keys, and tokens in source code, binary files, and git history. Forked from [praetorian-inc/titus](https://github.com/praetorian-inc/titus).

**Key capabilities:**
- 459 built-in detection rules (YAML format)
- Hyperscan/Vectorscan acceleration (10-100x) with pure-Go fallback
- Live secret validation (reduces false positives)
- Multiple interfaces: CLI, Go library, Burp Suite extension, Chrome extension
- Output formats: human-readable, JSON, SARIF, binary datastore
- Binary file support: Office docs, PDFs, archives, SQLite, mobile apps

**Repository:** https://github.com/cdelalama/titus
**Upstream:** https://github.com/praetorian-inc/titus
**Current version:** 0.1.0

## Next Steps
1. Explore upstream codebase in depth (rule engine, validator architecture)
2. Identify areas for custom rules targeting internal infrastructure
3. Set up local build environment (Go 1.23+, optional Vectorscan)
4. Run existing test suite to establish baseline
5. Plan custom validators for internal services

## Key Decisions (Links)
- D-001: Fork strategy (maintain upstream compatibility) - see docs/llm/DECISIONS.md

## Do Not Touch
- Upstream Go source code (cmd/, pkg/, burp/, extension/, wasm/) - no modifications without explicit approval
- go.mod / go.sum - do not change dependencies without approval
- Makefile - upstream build system
- LICENSE, NOTICE - legal files
