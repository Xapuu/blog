---
title: "Audit Transitive Dependencies, Not Just package.json"
description: "Your top-level package.json can look spotless while a nested dependency three levels deep carries a CVSS 9.1 flaw. Use npm ls and version-scoped lockfile overrides to patch deep dependency trees."
pubDate: 2026-12-15
tags: ["security", "npm", "vulnerabilities"]
series: "advent-2026"
adventDay: 15
draft: false
socialSummary: |
  Your top-level `package.json` is less than 10% of your actual dependency tree.

  You can bump a direct dependency on line 12 of `package.json` and still ship a vulnerable copy nested three levels deep inside a plugin or test runner.

  Day 15/24 of the 2026 DevSec Advent Calendar: tracing transitive dependencies with `npm ls` and surgical lockfile `overrides`.
---

When a critical vulnerability drops (like November 2026's Vite dev server RCE `GHSA-p4f5-76q4-ffq7` from [Day 03](/blog/advent-day-03-vite-dev-server-host), or a ReDoS or prototype pollution bug in a core utility), many engineers check their top-level `package.json`, see that they already bumped their direct dependency, and assume they are patched.

Then they run `npm ls vite` and discover **three different versions of Vite** nested inside `@storybook/*`, `vitest`, or an older framework plugin.

> **Real-World Receipt (Nov 2026):** During remediation of Vite's CVSS 9.1 dev-server advisory (`GHSA-p4f5-76q4-ffq7`), teams that upgraded their top-level `vite` dependency still remained vulnerable whenever older `vite@6.x` or `vite@7.x` copies stayed pinned inside transitive framework and test-runner subtrees.

---

## Why Top-Level `package.json` Lies About Your Real Attack Surface

Your direct dependencies in `package.json` represent less than **5% to 10%** of the packages actually installed in `node_modules`.

If `framework-plugin-a@2.1.0` pins `"vite": "^6.0.0"` and your lockfile froze that subtree six months ago at `vite@6.1.0`, bumping your top-level `"vite"` dependency to `8.3.7` will **not** deduplicate or upgrade the older major copy nested under `node_modules/framework-plugin-a/node_modules/vite`.

---

## How to Inspect and Force-Patch Transitive Dependencies

### 1. Trace Every Installed Copy of a Package with `npm ls`

Never guess which version of a library is actually on disk. Inspect the full dependency tree directly:

```bash
# Show every installed copy of vite across your entire tree and which parent pulled it in
npm ls vite
npm explain vite
```

### 2. Force a Patched Transitive Version with Version-Scoped `overrides`

If an upstream package has not yet released an update bumping its vulnerable sub-dependency, you do not have to wait. Use `"overrides"` in `package.json` (`"pnpm.overrides"` in pnpm, `"resolutions"` in Yarn) to force transitive consumers onto the patched release.

Prefer **version-scoped overrides** (for example, `"vite@6": ">=6.4.6"`) whenever multiple major lines exist so you do not force Vite 8 onto a plugin built for Vite 6:

```json
{
  "name": "my-secure-app",
  "dependencies": {
    "astro": "^5.5.0"
  },
  "overrides": {
    "vite@6": ">=6.4.6",
    "esbuild": "^0.27.7",
    "cookie": "^0.7.2"
  }
}
```

### 3. Reinstall Before Verifying With `npm ls`

> **Common CLI Pitfall:** `npm ls` inspects the installed `node_modules` directory on disk. If you only run `npm install --package-lock-only`, `npm ls` will still report the *old* version on disk. Update both the lockfile and `node_modules`, then run your full test suite:

```bash
# 1. Apply the override to both package-lock.json and node_modules (keeping scripts blocked)
npm install --ignore-scripts

# 2. Confirm every remaining instance matches the patched version
npm ls vite esbuild

# 3. Run tests to verify the overridden transitive version didn't introduce regressions
npm test
```

---

## Three Real-World Transitive-Patching Traps

1. **Unscoped Global Overrides Break Older Major Lines:** Writing `"vite": "^8.3.7"` instead of `"vite@6": ">=6.4.6"` forces a major version jump onto every plugin expecting Vite 6 APIs and breaks builds. Always scope overrides to the affected major version (`pkg@major`) whenever multiple majors coexist.
2. **Forgotten Exact Overrides Block Future Security Patches:** Pinning an exact version like `"cookie": "0.7.2"` fixes today's CVE, then silently prevents future patches (`0.7.3`) months later if nobody removes it. Prefer `>=` or `^` ranges and delete the override once `npm explain <pkg>` shows upstream caught up.
3. **Filtering Out `devDependencies` Hides Real RCEs:** Running only `npm audit --omit=dev` ignores critical vulnerabilities in `vite`, `vitest`, `eslint`, and build plugins that execute on every engineer's laptop and CI runner ([Day 03](/blog/advent-day-03-vite-dev-server-host)). Audit full lockfiles, not just production runtime bundles.

---

## Verify It in 60 Seconds

Check how many distinct copies of core transitive packages (`vite`, `esbuild`, `tar`, `lodash`) are hiding in your project right now, and automate ongoing lockfile tracking with [Day 18's OSV scanner](/blog/advent-day-18-automate-cve-triage):

```bash
# List every distinct installed version of vite, esbuild, or tar across all nesting levels
npm ls --all | grep -E '(vite|esbuild|tar)@' | sort -u
```

### Key Takeaway for Day 15

Attackers exploit what lives inside `node_modules`, not what is written in the top 20 lines of `package.json`. Always verify security patches across every branch of your dependency tree with `npm ls <pkg>`, use version-scoped `overrides` when upstream lags behind, and re-run `npm install` plus tests before closing a CVE ticket.

---

## References

- [Vite Security Advisory: GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [npm Docs: `overrides` in `package.json`](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#overrides)
