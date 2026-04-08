# RagnarokOnline

## GitHub Agents & Automation

This repository is equipped with the following GitHub agents:

| Agent | Description | Trigger |
|-------|-------------|---------|
| **Dependabot** | Automatically opens PRs to keep GitHub Actions dependencies up to date | Weekly (Mondays) |
| **CodeQL Analysis** | Scans code for security vulnerabilities | Push/PR to main + weekly |
| **Stale Bot** | Marks and closes inactive issues (60d) and PRs (30d) | Daily |
| **Welcome Greeter** | Welcomes first-time contributors on issues and PRs | New issue/PR opened |
| **PR Auto-Labeler** | Labels PRs based on changed file paths | PR opened/updated |
| **PR Size Labeler** | Labels PRs by size (XS/S/M/L/XL) | PR opened/updated |
| **Auto-Merge Dependabot** | Auto-merges minor/patch dependency updates | Dependabot PRs |
| **Release Drafter** | Automatically drafts release notes from merged PRs | Push to main |
| **TODO to Issue** | Converts `TODO` comments in code to GitHub issues | Push to main |
| **Label Enforcer** | Ensures PRs have at least one category label before merge | PR opened/labeled |

### Issue Templates

- **Bug Report** - Structured form for reporting bugs
- **Feature Request** - Structured form for suggesting features
