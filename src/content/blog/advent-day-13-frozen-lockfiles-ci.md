---
title: "Commit Lockfiles & Enforce --frozen-lockfile (npm ci)"
description: "Running npm install or pnpm install without --frozen-lockfile in CI can silently pull unreviewed minor/patch versions into production builds. Always use npm ci or pnpm install --frozen-lockfile."
pubDate: 2026-12-13
updatedDate: 2026-11-29
tags: ["security", "npm", "ci-cd", "supply-chain"]
series: "advent-2026"
adventDay: 13
draft: false
socialSummary: |
  If your Dockerfile or CI pipeline runs `npm install` instead of `npm ci`, your production build isn't deterministic.

  A compromised transitive dependency publishing a patch release (`1.2.4` -> `1.2.5`) can slip straight into your build without a single line of code changing in your repo.

  Day 13/24 of the 2026 DevSec Advent Calendar: enforcing `npm ci` and `--frozen-lockfile`.
---

In almost every `package.json`, dependencies are declared with caret (`^1.4.0`) or tilde (`~1.4.0`) ranges. That range tells the package manager: *"Any compatible minor or patch version published in the future is fine."*

What actually locks your build to the exact tarball and SHA-512 integrity hash you tested locally is your lockfile (`package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`).

Yet countless `Dockerfile` and CI/CD pipelines still run `npm install` instead of `npm ci`.

> **Real-World Receipt:** In repeated npm maintainer account takeovers (including `ua-parser-js`, `coa`, `rc`, and malicious patch releases on widely used linters and CLI utilities), attackers published a trojanized patch version (`x.y.z+1`). Teams enforcing frozen lockfiles in CI stayed untouched. Teams running `npm install` silently pulled the compromised tarball straight into production builds.

---

## Why `npm install` in CI or Docker Is Dangerous

When you run `npm install` instead of `npm ci`:

1. If `package.json` and `package-lock.json` drift out of sync, or if a lockfile is missing from the Docker build context (for example, excluded by `.dockerignore`), `npm install` **resolves fresh versions from the registry on the fly**.
2. If an attacker hijacks a maintainer's npm account at 02:00 UTC and publishes `some-transitive-pkg@1.4.9` with a credential stealer, the very next CI build running `npm install` can ship that compromised version into production with zero changes to your Git history.

---

## Enforce Deterministic Builds Everywhere

### 1. Replace `npm install` with Frozen Installs in `Dockerfile` and CI

| Package Manager | Unsafe CI Command | Hardened Deterministic Command |
| :--- | :--- | :--- |
| **npm** | `npm install` | `npm ci` |
| **pnpm** | `pnpm install` | `pnpm install --frozen-lockfile` |
| **Yarn (Berry)** | `yarn install` | `yarn install --immutable` |
| **Bun** | `bun install` | `bun install --frozen-lockfile` |

Pair `npm ci` with `--ignore-scripts` ([Day 14](/blog/advent-day-14-npm-lifecycle-scripts)) and digest-pinned base images ([Day 16](/blog/advent-day-16-pin-docker-digests)):

```dockerfile
# Hardened multi-stage Dockerfile dependency layer
FROM node:22-alpine AS builder
WORKDIR /app

# Copy BOTH package.json AND package-lock.json before installing
COPY package.json package-lock.json ./

# Fails immediately if package-lock.json is missing, out of sync, or fails SHA-512 integrity verification
RUN npm ci --ignore-scripts
```

### 2. Audit Lockfile `resolved` URLs in Pull Requests

Every entry in `package-lock.json` v3 stores a `resolved` URL and a cryptographic `integrity: "sha512-..."` digest. Never auto-collapse lockfile diffs without verifying that all `resolved` URLs point to your trusted registry (`https://registry.npmjs.org/` or your private registry) rather than an arbitrary third-party host.

### 3. Enforce a Dependency Cooldown (`min-release-age`) in `.npmrc`

Frozen lockfiles stop silent drift in CI, but they do not stop a freshly hijacked package from entering your lockfile when a developer runs `npm update` or adds a new package 20 minutes after a maintainer account takeover.

Most malicious npm releases are detected and unpublished within hours. Enforcing a **3-to-7-day minimum release age** in `.npmrc` (supported natively in **npm v11.10.0+**) blocks brand-new tarballs from being resolved until they have survived community scrutiny:

```ini
# .npmrc (requires npm v11.10.0+)
# Refuse any package version published less than 3 days ago (unit is DAYS)
min-release-age=3

# Optional: exempt your own internal org scope or an urgent security hotfix
min-release-age-exclude[]=@myorg/*
```

Using another package manager? Watch the **time units**, because every tool uses a different one:

| Package Manager | Config File | Key & Unit | 3-Day Cooldown Example |
| :--- | :--- | :--- | :--- |
| **npm** (v11.10.0+) | `.npmrc` | `min-release-age` (**days**) | `min-release-age=3` |
| **pnpm** (v10.16.0+, defaults to `1440` in v11+) | `pnpm-workspace.yaml` | `minimumReleaseAge` (**minutes**) | `minimumReleaseAge: 4320` |
| **Yarn** (v4.11.0+) | `.yarnrc.yml` | `npmMinimalAgeGate` (**duration**) | `npmMinimalAgeGate: "3d"` |
| **Bun** (v1.3.0+) | `bunfig.toml` (`[install]`) | `minimumReleaseAge` (**seconds**) | `minimumReleaseAge = 259200` |

> **Watch Out for Emergency CVE Patches:** When a legitimate zero-day fix drops (like Vite's `GHSA-p4f5-76q4-ffq7` from [Day 03](/blog/advent-day-03-vite-dev-server-host)), temporarily exempt just that package (`min-release-age-exclude[]=vite`) rather than disabling the cooldown globally.

---

## Three Real-World Lockfile Traps

1. **Deleting `package-lock.json` to Fix Merge Conflicts:** When a PR hits a lockfile merge conflict, deleting `package-lock.json` and running `npm install` silently upgrades dozens of transitive packages without review. Instead, resolve `package.json` first, then run `git checkout --theirs package-lock.json && npm install --package-lock-only --ignore-scripts` and review the diff.
2. **Lockfile Poisoning in Contributor PRs:** Because `npm ci` trusts the `resolved` URL and `integrity` hash inside `package-lock.json`, a malicious PR can point a single nested package at an attacker-hosted `.tgz` with a matching SHA-512 hash. Always verify `resolved` hostnames automatically in CI.
3. **Mixing Up Cooldown Units Across Package Managers:** Setting `min-release-age=4320` in npm's `.npmrc` (copying pnpm's minutes value) asks npm for packages published at least **4,320 days (nearly 12 years) ago**. Always verify your package manager's exact unit and pair cooldowns with `--ignore-scripts` ([Day 14](/blog/advent-day-14-npm-lifecycle-scripts)).

---

## Verify It in 60 Seconds

Hunt for non-deterministic `install` commands across your Dockerfiles and CI workflows, confirm no unexpected tarball hosts exist in `package-lock.json`, and check your active release-age cooldown:

```bash
# 1. Find unsafe 'install' calls in Dockerfiles and CI configs (verify each uses ci / --frozen-lockfile / --immutable)
grep -rnE "(npm|pnpm|yarn|bun) install" Dockerfile* .github/workflows/ .gitlab-ci.yml 2>/dev/null

# 2. Verify every resolved tarball in package-lock.json comes from the official npm registry
#    (expected output: empty)
jq -r '.packages[].resolved // empty' package-lock.json | grep -v '^https://registry\.npmjs\.org/'

# 3. Check your active npm cooldown policy (requires npm v11.10.0+; expected: 3 or higher)
npm config get min-release-age
```

### Key Takeaway for Day 13

Commit your lockfile (`package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`) to Git, replace every `npm install` in `Dockerfile` and CI/CD pipelines with `npm ci` (or `--frozen-lockfile`), verify `resolved` registry origins, and set a 3-to-7-day `min-release-age` cooldown in `.npmrc` so freshly hijacked releases cannot slip into lockfile updates.

---

## References

- [npm Docs: `npm ci` Clean Install](https://docs.npmjs.com/cli/v10/commands/npm-ci)
- [npm Docs: `min-release-age` Config Option](https://docs.npmjs.com/cli/v11/using-npm/config#min-release-age)
- [pnpm Docs: `pnpm install --frozen-lockfile`](https://pnpm.io/cli/install#--frozen-lockfile)
- [pnpm Docs: `minimumReleaseAge` Setting](https://pnpm.io/settings#minimumreleaseage)
