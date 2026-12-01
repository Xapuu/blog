---
title: ".env in .gitignore Isn't Enough: Scanning Git History for Secrets"
description: "Adding .env to .gitignore does nothing if the file was already tracked, and deleting a secret in a follow-up commit leaves it intact in git history. Enforce pre-commit hooks and CI secret scanning."
pubDate: 2026-12-12
tags: ["security", "git", "ci-cd"]
series: "advent-2026"
adventDay: 12
draft: false
socialSummary: |
  Pushing a commit titled "fix: remove accidentally committed API key" does NOT delete the key. It actually highlights the exact commit hash for attackers scanning `git log -p`.

  Day 12/24 of the 2026 DevSec Advent Calendar: why `.gitignore` isn't enough, scanning full git history with `gitleaks`, and blocking secrets pre-commit.
---

Every developer knows the sinking feeling: you run `git push`, glance at the diff on GitHub or GitLab, and realize you accidentally committed a live API key or `.env` file.

Two seconds later, someone pushes a follow-up commit titled `"oops, remove .env and add to .gitignore"` and assumes the problem is solved.

**It isn't.**

> **Real-World Receipt:** Automated credential-harvesting bots continuously monitor public GitHub event streams and compromise exposed AWS, Stripe, and OpenAI keys in **under 60 seconds** after a push. Even after a force-push, deleted commits remain reachable via GitHub's Events API and direct commit SHA URLs until garbage-collected (or forever if scraped or forked).

---

## Why `"oops, remove secret"` Commits Fail

Git is an append-only content-addressable filesystem. Deleting a file in commit `B` does not erase the blob stored in commit `A`. Anyone who clones the repository can pull every historical secret in one command:

```bash
# List every commit across all branches and history that ever touched a .env file
git log --all --full-history --stat -- "**/.env*"
```

Even worse, if `.env` was already tracked by Git before you added it to `.gitignore`, Git will **keep tracking and committing every future edit to `.env`** until you explicitly untrack it (`git rm --cached .env`).

---

## Prevention: Block Secrets *Before* They Enter Git History

### 1. Run `gitleaks` Locally and in a `pre-commit` Hook

Install Gitleaks and scan staged changes before every commit so high-entropy secrets and known token prefixes (`ghp_`, `github_pat_`, `glpat-`, `sk_live_`, `AKIA`, `xoxb-`) never enter a commit object:

```bash
# Scan only staged changes before committing (Gitleaks v8.19+ syntax; --redact hides raw values)
gitleaks git --pre-commit --staged --redact --verbose

# Audit the entire historical git log of the current repository right now
gitleaks git --redact --verbose
```

### 2. Enforce Secret Scanning in CI on Every Push & PR (SHA-Pinned)

Follow [Day 11's action-pinning rule](/blog/advent-day-11-ci-oidc-over-static-keys) and pin CI actions to exact 40-character commit SHAs:

```yaml
# .github/workflows/secret-scan.yml
name: Secret Scan
on:
  pull_request:
  push:

permissions:
  contents: read

jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      # fetch-depth: 0 is mandatory so multi-commit PRs cannot hide a secret in commit 1
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@ff98106e84b2c5df1deeec5b383e8a42a6e8d8a6 # v2.3.9
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

> **Licensing & Native Alternative:** `gitleaks/gitleaks-action` is free for personal repositories, while GitHub Organizations require a `GITLEAKS_LICENSE` key. Alternatively, run the open-source `gitleaks` CLI binary directly in CI for free, and enable **GitHub Secret Scanning & Push Protection** (or GitLab Secret Push Protection) to block secret pushes at the Git server boundary.

### 3. What If a Secret Was Already Committed?

**Rotate the credential first.** Rewriting history with `git filter-repo` is good cleanup for private repos, but once a commit has hit a remote server, always treat that key as burned and revoke it at the provider immediately ([Day 07](/blog/advent-day-07-audit-personal-access-tokens)).

---

## Three Real-World Git Secret-Scanning Traps

1. **Shallow Clones (`fetch-depth: 1`) Miss Multi-Commit PR Leaks:** If someone commits a token in commit 1 of a PR and deletes it in commit 2, `actions/checkout` with default `fetch-depth: 1` only scans commit 2 and reports green while commit 1 merges into history. Always pass `fetch-depth: 0` in secret-scanning jobs.
2. **Force-Pushing Does Not Erase Public Leaks:** On GitHub, commits removed by `git filter-repo` + `git push --force` often remain accessible via direct `/commit/<sha>` URLs, pull request refs, and third-party archive bots. Never rely on history rewriting as a substitute for rotation.
3. **Secrets Hide in Non-`.env` Files Too:** Teams lock down `.env` while accidentally committing Firebase service-account JSONs, `.npmrc` auth tokens, `docker-compose.yml` passwords, or `.har` debug captures ([Day 10](/blog/advent-day-10-secrets-in-docs-and-prompts)). Use pattern + entropy scanners (`gitleaks` or `trufflehog`) rather than filename-only `.gitignore` checks.

---

## Verify It in 60 Seconds

Check whether any `.env` file is currently tracked in Git or ever existed in your repository's commit history:

```bash
# 1. Check if any .env files are currently tracked despite .gitignore
#    (if anything prints, run: git rm --cached <file> and rotate its contents!)
git ls-files "**/.env*"

# 2. Check if any .env file EVER appeared in git history across all branches
git log --all --full-history --oneline -- "**/.env*"
```

### Key Takeaway for Day 12

`.gitignore` only ignores untracked files, and `git rm` never erases history. Run `gitleaks git` across your full history today, enable GitHub/GitLab Push Protection plus pre-commit scanning with `fetch-depth: 0` in CI, and always rotate any key that ever touched a commit.

---

## References

- [Gitleaks Repository & CLI Documentation](https://github.com/gitleaks/gitleaks)
- [GitHub Docs: Push Protection for Repositories](https://docs.github.com/en/code-security/secret-scanning/working-with-secret-scanning-and-push-protection/working-with-push-protection-from-the-command-line)
