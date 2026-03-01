# Deploy Playbook - titus

Titus is a standalone CLI binary (not a service). "Deploy" means building and installing the binary.

## Prerequisites
- Go 1.23+ (dev-vm has 1.25.4 at /usr/local/go/bin/go)
- Optional: `libhyperscan-dev` for Vectorscan acceleration (not installed on dev-vm)
- Git (to clone/pull the repo)

## Build Options

### Option A: Pure Go (recommended to start)

No external dependencies. Works on any platform with Go installed.

```bash
cd ~/src/titus
make build-pure
# Output: dist/titus
```

### Option B: With Vectorscan (10-100x faster regex matching)

Requires `libhyperscan-dev` (Debian/Ubuntu) or `hyperscan-devel` (Fedora/RHEL).

```bash
# Install dependency (one-time)
sudo apt-get install libhyperscan-dev

# Build
cd ~/src/titus
make build
# Output: dist/titus
```

Startup will show `[vectorscan] N/N rules compiled for Hyperscan` when acceleration is active.

### Option C: Static binary (for distribution)

```bash
cd ~/src/titus
make build-static
# Output: dist/titus-static
```

## Install

Copy the binary to PATH:

```bash
# System-wide
sudo cp ~/src/titus/dist/titus /usr/local/bin/titus

# Or user-local
mkdir -p ~/.local/bin
cp ~/src/titus/dist/titus ~/.local/bin/titus
```

## Usage Examples

```bash
# Scan a local directory for secrets
titus scan ~/src/my-project

# Scan with live validation (checks if secrets are active)
titus scan ~/src/my-project --validate

# Scan git history (finds deleted secrets in past commits)
titus scan --git ~/src/my-project

# Scan a public GitHub repo directly (no token needed)
titus scan github.com/org/repo

# Scan all repos in a GitHub org
titus github --org my-org --token $GITHUB_TOKEN

# Scan a GitLab group
titus gitlab scan --group mygroup --token $GITLAB_TOKEN

# Output as JSON
titus scan ~/src/my-project --format json

# Output as SARIF (for CI/CD integration)
titus scan ~/src/my-project --format sarif

# Filter rules (only AWS and GCP)
titus scan ~/src/my-project --rules-include "aws,gcp"

# Scan binary files (Office docs, PDFs, archives)
titus scan ~/src/my-project --extract=all

# Re-read results from a previous scan
titus report
titus report --format json
```

## Infrastructure Notes

| Machine | Go | Vectorscan | Status |
|---------|-----|-----------|--------|
| dev-vm (10.0.0.110) | 1.25.4 | Not installed | Ready for build-pure |
| NAS (10.0.0.220) | N/A | N/A | Not applicable (QNAP, no Go) |
| RPi (10.0.1.10) | N/A | N/A | Not applicable |

Titus runs on dev-vm only. It is a CLI tool invoked on-demand, not a persistent service.

## Syncing with Upstream

```bash
cd ~/src/titus
git fetch upstream
git merge upstream/main
# Resolve conflicts if any, then push
git push origin main
```

## Verification

```bash
# Check binary works
titus --help

# Check version
titus --version

# Quick smoke test: scan titus's own source for secrets
titus scan ~/src/titus
```
