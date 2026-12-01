---
title: "Replace Static CI Secrets With OIDC Federation"
description: "Stop storing long-lived AWS/GCP/Azure JSON keys in GitLab CI or GitHub Actions variables. Use OpenID Connect (OIDC) federation so pipelines mint short-lived, job-scoped credentials that expire automatically."
pubDate: 2026-12-11
updatedDate: 2026-11-29
tags: ["security", "ci-cd", "cloud", "devsecops"]
series: "advent-2026"
adventDay: 11
draft: false
socialSummary: |
  Still storing static `AWS_SECRET_ACCESS_KEY` or `GCP_SA_KEY` JSON blobs inside GitHub Actions or GitLab CI variables?

  Nov 2026's Todoist breach and the `wfx-loot` GitHub Actions campaign proved how fast attackers turn a single tampered CI workflow into harvested cloud keys and production pivots.

  Day 11/24 of the 2026 DevSec Advent Calendar: replacing static CI cloud keys with environment-scoped, least-privilege OIDC federation.
---

If your GitHub Actions or GitLab CI deployment pipeline authenticates to AWS, Google Cloud, or Azure using a static `AWS_SECRET_ACCESS_KEY` or `GCP_SA_KEY` JSON blob stored in repository secrets, you are carrying unnecessary supply-chain risk.

Static CI secrets never expire unless someone remembers to rotate them. If a malicious dependency, tampered workflow, or compromised GitHub Action exfiltrates `process.env` during a build, that static key works from anywhere on the internet until you notice and revoke it.

> **Real-World Receipts (2025–2026):**
> - **Todoist CI/CD compromise (Nov 22–23, 2026):** Starting from a stolen employee version-control credential, an attacker modified automated CI/CD workflows across three repositories to harvest additional credentials, then escalated into production cloud infrastructure and databases (impacting ~6% of legacy user accounts and prompting targeted searches for secrets in user notes; see [Day 10](/blog/advent-day-10-secrets-in-docs-and-prompts)).
> - **`wfx-loot` GitHub Actions campaign (Nov 2026):** Attackers leveraged ~4,900 compromised GitHub accounts to probe 60,000+ repositories and inject a CI secret-stealer (`wfx`) harvesting AWS/GCP/Azure keys, npm/PyPI tokens, and AI API keys before deleting the workflow runs within minutes to erase traces. Where IAM roles were over-privileged, the payload even abused OIDC sessions to mint persistent AWS access keys and rewrite IAM trust policies.
> - **`tj-actions/changed-files` (`CVE-2025-30066`) & Codecov:** Compromised CI actions and upload scripts dumped runner memory and static `process.env` cloud keys straight into build logs. Teams using environment-scoped, least-privilege OIDC had no long-lived cloud keys in memory to steal.

---

## How OpenID Connect (OIDC) Eliminates Static Cloud Keys

With **OIDC federation**, you store **zero cloud secrets** in GitHub or GitLab:

1. Your CI runner requests a cryptographically signed OIDC JWT from GitHub or GitLab containing claims about the exact repository, branch, environment, and workflow (`repo:your-org/your-app:environment:production`).
2. Your cloud provider (AWS IAM, GCP Workload Identity Federation, Azure Entra ID) verifies that JWT against the CI provider's public keys and evaluates your trust policy condition.
3. The cloud provider issues a **short-lived credential (15 to 60 minutes)** scoped strictly to that single deployment job.

---

## Production GitHub Actions & GitLab CI OIDC Configuration

### 1. Lock Down the IAM Trust Policy Condition (`sub` Claim)

Never use `StringLike` with `repo:your-org/*` across all branches, or any pull request or dev branch can assume your production deploy role. Scope `StringEquals` strictly to a protected **GitHub Environment** (with required reviewers) or your protected `main` branch:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:your-org/your-app:environment:production"
        }
      }
    }
  ]
}
```

### 2. Request the Short-Lived Token in GitHub Actions (with SHA-Pinned Actions)

Pin every third-party action to a full 40-character commit SHA so a compromised mutable tag (like `@v4` in `CVE-2025-30066`) cannot inject code into your deploy job:

```yaml
# .github/workflows/deploy.yml
name: Deploy Production
on:
  push:
    branches: [main]

permissions:
  id-token: write # Required to request the short-lived OIDC JWT
  contents: read  # Least-privilege repository read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      # Always pin third-party actions to immutable 40-char commit SHAs
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2

      # Exchanges the GitHub OIDC JWT for temporary AWS STS credentials (zero static keys)
      - name: Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@ececac1a45f3b08a01d2dd070d28d111c5fe6722 # v4.1.0
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeployRole
          aws-region: eu-central-1
```

### 3. Using GitLab CI? Declare `id_tokens` Native to the Job

```yaml
# .gitlab-ci.yml
deploy_prod:
  rules:
    # Restrict role assumption strictly to protected main branch pipelines
    - if: '$CI_COMMIT_BRANCH == "main"'
  id_tokens:
    AWS_OIDC_TOKEN:
      aud: https://sts.amazonaws.com
  script:
    # Mint a short-lived STS session using the job-scoped OIDC JWT
    - >
      aws sts assume-role-with-web-identity
      --role-arn "$AWS_DEPLOY_ROLE_ARN"
      --role-session-name "gitlab-${CI_JOB_ID}"
      --web-identity-token "$AWS_OIDC_TOKEN"
```

---

## Three Real-World OIDC Traps

1. **Overly Broad `sub` Wildcards (`repo:my-org/*`):** Using `StringLike` with `repo:my-org/*` lets any developer create a throwaway branch in any repo across the org and assume the production deploy role. Always pin both repository and environment/branch (`repo:org/app:environment:production`), and customize your org's OIDC `sub` claim if you deploy via reusable workflows.
2. **Over-Privileged OIDC Roles & Untrusted PR Workflows:** OIDC shrinks credential lifetime from forever to 15–60 minutes, not to zero. As `wfx-loot` demonstrated, if your OIDC deploy role holds IAM write rights (`iam:CreateAccessKey`, `iam:UpdateAssumeRolePolicy`), an attacker with a 15-minute session can mint a permanent backdoor key. Keep deploy roles strictly scoped to the target service (for example, one S3 bucket or Cloud Run service), require environment reviewers, and never grant `id-token: write` on `pull_request` / `pull_request_target` jobs.
3. **Migrating to OIDC Without Deleting the Old Static Keys:** Teams frequently switch a workflow to OIDC and leave the old `AWS_SECRET_ACCESS_KEY` or GCP service-account JSON key active in IAM "just in case". Disable and delete the static key in your cloud console on the same day you ship OIDC.

---

## Verify It in 60 Seconds

Audit your repositories and organizations for leftover static cloud keys stored in GitHub Actions secrets right now:

```bash
# 1. List repository-level secret names (watch for AWS_SECRET_ACCESS_KEY, GCP_SA_KEY, AZURE_CREDENTIALS)
gh secret list

# 2. Check organization-level secrets if you have org admin access
gh secret list --org <your-org> 2>/dev/null

# 3. Hunt for unpinned mutable GitHub Action tags (@v3 / @v4 / @main) in your workflows
grep -rnE 'uses:\s+[^@]+@v[0-9]|uses:\s+[^@]+@(main|master)' .github/workflows/ 2>/dev/null
```

### Key Takeaway for Day 11

The safest CI secret is the one that does not exist. Delete long-lived `AWS_SECRET_ACCESS_KEY` and `GCP_SA_KEY` variables from your CI/CD settings, replace them with environment-scoped OIDC federation, and pin third-party GitHub Actions to full 40-character commit SHAs.

---

## References

### Documentation
- [GitHub Docs: Security Hardening with OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [GitLab Docs: Configure OpenID Connect in AWS](https://docs.gitlab.com/ci/cloud_services/aws/)

### Real-World Incidents
- [Todoist: Security Incident in November 2026](https://www.todoist.com/help/articles/security-incident) — Official disclosure detailing how a stolen employee VCS credential was used to modify CI/CD workflows across three repositories, harvest additional credentials, and pivot into cloud infrastructure.
- [Aikido Security: Compromised GitHub Accounts Push CI Secret-Stealer (`wfx-loot`, Nov 2026)](https://www.aikido.dev/blog/compromised-github-accounts-push-ci-secret-stealer-to-tens-of-thousands-of-repositories) — Investigation into the campaign targeting 60,000+ repositories to steal GitHub Actions secrets, cloud keys, and abuse over-privileged OIDC roles.
- [CVE-2025-30066: `tj-actions/changed-files` Supply-Chain Compromise](https://www.cve.org/CVERecord?id=CVE-2025-30066) — Compromised GitHub Action tag that dumped CI runner memory and environment secrets across thousands of repositories.
