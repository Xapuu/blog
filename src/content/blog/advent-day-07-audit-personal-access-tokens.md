---
title: "Audit Your Forgotten GitHub & GitLab PATs"
description: "Revoke personal access tokens created 'temporarily' two years ago. Replace classic broad-scope PATs with fine-grained, repository-scoped tokens with mandatory expiration dates."
pubDate: 2026-12-07
updatedDate: 2026-11-29
tags: ["security", "git", "credentials", "devsecops"]
series: "advent-2026"
adventDay: 7
draft: false
socialSummary: |
  Be honest: how many active GitHub PATs, old API keys, or "temporary" test credentials are sitting forgotten in your account or side projects right now?

  In Nov 2026 alone, compromised GitHub credentials hit SAP, 1Password, and Cursor's supply chain: turning a single developer identity or old token into private repo access, CI/CD pivots, and emergency key rotations.

  Day 07/24 of the 2026 DevSec Advent Calendar: auditing forgotten PATs and enforcing short-lived, repo-scoped tokens.
---

Be honest: how many active GitHub Personal Access Tokens (PATs), GitLab access tokens, or "temporary" test API keys are sitting forgotten in your account settings or old side projects right now?

For years, the fastest way to unblock a CLI tool, local script, or CI job was generating a **Classic GitHub PAT** with the `repo` checkbox ticked and expiration set to *"No expiration"*. Most developers create them in 30 seconds and never look at them again.

> **Real-World Receipts (Oct–Nov 2026):**
> - **SAP GitHub breach ("Project Granite", late Nov 2026):** Attackers leveraged stolen employee authentication tokens to enter SAP's GitHub development environment, where they reportedly copied and modified proprietary source code. SAP confirmed investigating suspicious activity and enacted emergency containment: locking down GitHub access, pausing automated build pipelines, and rotating code-signing keys (while reporting no evidence of unauthorized customer data access or tainted downstream updates).
> - **1Password employee GitHub compromise (Nov 19, 2026):** An attacker hijacked a single employee's corporate GitHub account, read private repositories, reached CI/CD pipelines holding infrastructure secrets, and pushed malicious code into backend services to download administrative user metadata (customer password vaults, master passwords, and Secret Keys remained encrypted and untouched, yet one compromised GitHub identity still forced full CI/CD secret rotation and GitHub hardening).
> - **Cursor / Fireworks AI post-mortem (Nov 13, 2026):** Attackers breached model provider **Fireworks AI**, stole a read-only storage key Cursor had issued to Fireworks, and pulled historical 2025 coding-agent traces (from sessions with Privacy Mode off). Unredacted API credentials sitting inside those 2025 traces enabled lateral movement into Cursor's internal SaaS tools and ultimately the injection of trojanized `anthropic.claude-code` (`2.1.312` and `2.1.313`) builds into the Cursor extension marketplace cache for ~11 hours on October 29, 2026.
>
> The lesson hits twice: stop leaking secrets into prompts and logs ([Day 10](/blog/advent-day-10-secrets-in-docs-and-prompts)), and make sure a single stolen or forgotten GitHub/GitLab token cannot reach every repository and CI pipeline in your organization.

---

## Why Classic PATs Are a Lateral Movement Goldmine

A classic GitHub PAT with the `repo` scope grants full read and write access to **every single private and public repository your user account can touch**, across your personal namespace and every organization that has not explicitly blocked classic tokens. Add `workflow` scope, and anyone holding that token can edit `.github/workflows/*.yml` to dump your production CI secrets.

Even on GitLab, where creating non-expiring personal tokens was removed in **GitLab 16.0**, the default expiration is still **365 days** (and up to 400 days since GitLab 17.6). A full-year personal token pasted into a debug log, a retired CI runner ([Day 11](/blog/advent-day-11-ci-oidc-over-static-keys)), or an old `.zsh_history` file still gives an attacker months of unattended access.

> **Human Tokens Do Not Belong in Shared Automation:** Never drop a personal PAT into a team CI pipeline, Docker build arg, or cron server. When you rotate it or leave the team, builds break; when it leaks, the attacker inherits your entire personal and org identity. Use **OIDC federation** ([Day 11](/blog/advent-day-11-ci-oidc-over-static-keys)), **GitHub Apps**, or **GitLab Project/Group Access Tokens** instead.

---

## The 3-Step Token Hygiene Protocol

### 1. Audit and Revoke Today

Open your active token dashboards right now and revoke every entry you cannot map to an active, locked-down workload:

- **GitHub:** `Settings -> Developer settings -> Personal access tokens` (check both **Tokens (classic)** and **Fine-grained tokens**), then also inspect `Settings -> Applications -> Authorized OAuth Apps` and `Settings -> SSH and GPG keys`.
- **GitLab:** `User Settings -> Access Tokens` (check active personal tokens and last-used timestamps), plus `Applications` and `SSH Keys`.

If a token shows *"Never used"* or has not been used in 60+ days, delete it. You can always mint a scoped replacement in 20 seconds if something legitimately breaks.

### 2. Switch Strictly to Fine-Grained or Project-Scoped Tokens

When you genuinely need a token for local tooling or a single repository workflow, avoid user-wide tokens altogether:

- **On GitHub (Fine-Grained PATs):**
  1. Restrict repository access to **Only select repositories** instead of *All repositories*.
  2. Grant the **minimum permission** needed (for example, `Contents: Read-only` instead of `Read and write`, and never grant `Workflows` unless required).
  3. Set a **short expiration** (7 to 30 days max).
- **On GitLab (Project / Group Access Tokens):**
  1. Scope automation to a **Project Access Token** (single repo) rather than your personal account token.
  2. Assign the lowest role that works (such as `Reporter` for read-only pulls, not `Maintainer`) and only the exact scopes required (`read_repository`, `read_registry`).
  3. Override the 365-day default down to **30–90 days** and calendar-schedule rotation (GitLab tokens expire at midnight UTC and cannot be extended in place).

### 3. Enforce Token Policies at the Organization Level

Personal discipline does not scale across a 20-person engineering org. Lock it down centrally:

- **GitHub Organization** (`Organization Settings -> Personal access tokens -> Settings`):
  - Under **Tokens (classic)**: restrict access via classic personal access tokens so broad `repo` tokens cannot touch organization repositories.
  - Under **Fine-grained tokens**: require administrator approval before a member's token can access private organization resources.
  - Enable **Set maximum lifetimes for personal access tokens** (for example, 30 or 90 days) across both tabs.
- **GitLab (Self-Managed / Dedicated):**
  - Under `Admin Area -> Settings -> General -> Account and limit`, enforce an instance-wide maximum lifetime for personal, project, and group access tokens rather than relying on the 365-day default.

---

## Three Real-World Token Hygiene Traps

1. **GitHub Org Policies Block Requests, Not the Token Itself:** When an organization restricts classic PATs or enforces a 30-day maximum lifetime, GitHub rejects API calls from non-compliant tokens targeting **that organization's** repositories. It does **not** revoke the token. That classic PAT remains completely valid against personal repos and any other organization without a policy until the user deletes it.
2. **OAuth Apps and Forgotten SSH Keys Bypass Your PAT Audit:** Teams often purge classic PATs while leaving 15 third-party **Authorized OAuth Apps** connected from 2022–2024 (many holding full `repo` scope) and unencrypted SSH keys from old laptops still authorized on their account. Audit OAuth apps and SSH keys in the same pass.
3. **Plaintext Credential Helpers Silently Persist Tokens on Disk:** Running `git config --global credential.helper store` saves your GitHub or GitLab PAT in plain text inside `~/.git-credentials` forever. Any trojanized IDE extension ([Day 09](/blog/advent-day-09-ide-extensions-mcp-security)) or `postinstall` script ([Day 14](/blog/advent-day-14-npm-lifecycle-scripts)) can read `~/.git-credentials`, `~/.netrc`, and `~/.npmrc` in one `fs.readFileSync()` call. Switch to an OS keychain helper (`osxkeychain` on macOS, `manager` / Git Credential Manager, or `libsecret` on Linux) or `gh auth login`.

---

## Verify It in 60 Seconds

Audit your local Git credential helpers, inspect GitHub CLI scopes, and check for plaintext token files or leaked prefixes in shell history (using `-c` so raw secrets are never echoed back to your terminal):

```bash
# 1. Inspect which scopes your current GitHub CLI token holds
gh auth status

# 2. Check if Git is storing credentials in plaintext ("store" is a red flag)
git config --show-origin --get-all credential.helper

# 3. Check for common plaintext credential files on disk
ls -la ~/.git-credentials ~/.netrc ~/.npmrc ~/.config/gh/hosts.yml 2>/dev/null

# 4. Count (without printing) any GitHub/GitLab PAT prefixes in shell history
grep -E -c '(ghp_|github_pat_|gho_|glpat-)[A-Za-z0-9_-]{10,}' ~/.zsh_history ~/.bash_history 2>/dev/null
```

If any count in step 4 is greater than `0`, or if you find tokens inside `~/.git-credentials` or `.npmrc`, **revoke those tokens in GitHub/GitLab first**, remove the local plaintext entries, and then scan your repositories with [Day 12's Git history scanner](/blog/advent-day-12-git-history-secret-scanning).

### Key Takeaway for Day 07

A leaked log, prompt trace, or old laptop from last year should never contain a working token today. Audit your GitHub and GitLab PATs, OAuth apps, and local credential files right now, revoke every forgotten credential, and enforce short-lived, repository-scoped tokens across your organization.

---

## References

### Documentation
- [GitHub Docs: Managing Your Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [GitLab Docs: Personal Access Tokens](https://docs.gitlab.com/user/profile/personal_access_tokens/)

### Real-World Incidents
- [SOCRadar: SAP Security Incident — GitHub Tokens & Source Code Exposure (Nov 2026)](https://socradar.io/blog/sap-security-incident-github-tokens-source-code/) — Breakdown of the late-November 2026 "Project Granite" intrusion where stolen employee authentication tokens enabled access to SAP's GitHub repositories, triggering emergency GitHub restrictions, pipeline pauses, and code-signing key rotation.
- [SOCRadar: 1Password Breach via Compromised Employee GitHub Account (Nov 2026)](https://socradar.io/blog/1password-breach-employee-github-account/) — Coverage of the November 19, 2026 incident where a compromised corporate GitHub account allowed private repository access, malicious backend pushes, and CI/CD secret exposure (while customer vaults stayed encrypted and untouched).
- [Cursor Blog: An Update on Our Recent Security Incident (Nov 13, 2026)](https://cursor.com/blog/security-incident-update) — Post-mortem detailing how a stolen Fireworks AI vendor key exposed 2025 non-Privacy Mode agent traces containing unredacted API credentials, enabling lateral movement into internal SaaS tools and the October 29, 2026 marketplace cache poisoning.
