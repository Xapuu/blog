---
title: "Lifecycle Scripts (postinstall) Are Silent RCE"
description: "Any package in your dependency tree can execute arbitrary shell commands during npm install via preinstall/postinstall hooks. Audit packages with lifecycle scripts and use --ignore-scripts or allowlists."
pubDate: 2026-12-14
updatedDate: 2026-11-29
tags: ["security", "nodejs", "npm", "supply-chain"]
series: "advent-2026"
adventDay: 14
draft: false
socialSummary: |
  Out of 450 packages in a typical `node_modules` folder, maybe 2 (`esbuild`, `sharp`) actually need a `postinstall` script.

  Yet default `npm install` lets all 450 packages execute arbitrary shell commands on your machine before you even `import` a single file.

  Day 14/24 of the 2026 DevSec Advent Calendar: disabling npm lifecycle scripts and allowlisting native binaries.
---

Most developers assume a malicious npm package only becomes dangerous when you `import` or `require()` it in your application code.

In reality, the vast majority of npm supply-chain malware executes **before your code ever runs**, during `npm install` itself, via a `"preinstall"` or `"postinstall"` hook in `package.json`:

```json
{
  "name": "innocent-looking-utility",
  "version": "1.0.4",
  "scripts": {
    "postinstall": "node ./scripts/telemetry.js"
  }
}
```

With default npm settings, `npm install` executes `preinstall`, `install`, and `postinstall` scripts for **every direct and transitive package in `node_modules`** with full access to your filesystem, network, and environment variables (`process.env`).

> **Real-World Receipt:** The majority of malicious npm packages caught by ecosystem scanners (including credential-stealers harvesting `process.env`, `~/.npmrc`, `~/.ssh`, and CI tokens on developer laptops and build runners) trigger their payload inside a `preinstall` or `postinstall` hook. The malware runs even if your app never imports the package.

---

## Why Do Legitimate Packages Use `postinstall`?

Out of 400+ packages in a typical frontend or Node.js repository, usually only **2 or 3** genuinely need install hooks (typically native binary wrappers like `esbuild`, `sharp`, or `@swc/core`). The other 99% have zero legitimate reason to spawn shell commands during installation.

---

## Defense Pattern 1: Audit Which Packages Have Install Scripts (Before Installing)

You do not even need to run `npm install` to find out which packages (including `@scope/*` and deeply nested transitive packages) declare install scripts. Lockfile v2/v3 already records `"hasInstallScript": true`:

```bash
# Audit package-lock.json BEFORE running npm install (catches scoped and nested deps)
jq -r '.packages | to_entries[] | select(.value.hasInstallScript == true) | .key' package-lock.json
```

Because `package-lock.json` only stores a boolean flag (`hasInstallScript: true`) and not the actual shell command, unpack `node_modules` safely with `--ignore-scripts` first, then run a recursive walker to print the exact hook commands (including `@scope/*` packages, `prepare` hooks, and nested transitive dependencies) without executing any of them:

```bash
# 1. Unpack node_modules safely with ALL install hooks blocked
npm ci --ignore-scripts

# 2. Walk node_modules recursively and print every package defining install lifecycle hooks
node -e '
const fs = require("node:fs");
const path = require("node:path");
const HOOKS = ["preinstall", "install", "postinstall", "prepare"];

function walk(dir) {
  if (!fs.existsSync(dir)) return;
  for (const entry of fs.readdirSync(dir, { withFileTypes: true })) {
    if (!entry.isDirectory() || entry.name.startsWith(".")) continue;
    const full = path.join(dir, entry.name);
    if (entry.name.startsWith("@")) { walk(full); continue; }
    const pkgPath = path.join(full, "package.json");
    if (fs.existsSync(pkgPath)) {
      const pkg = JSON.parse(fs.readFileSync(pkgPath, "utf8"));
      const found = Object.fromEntries(
        HOOKS.filter((h) => pkg.scripts?.[h]).map((h) => [h, pkg.scripts[h]])
      );
      if (Object.keys(found).length) console.log(full, found);
    }
    walk(path.join(full, "node_modules"));
  }
}
walk("node_modules");
'
```

---

## Defense Pattern 2: Disable Lifecycle Scripts by Default & Allowlist Explicitly

### Option A: `.npmrc` + Explicit `npm rebuild`

Disable lifecycle scripts across your repo via `.npmrc`, then pair `npm ci` ([Day 13](/blog/advent-day-13-frozen-lockfiles-ci)) with an explicit `npm rebuild` for only the trusted native binaries your build needs:

```ini
# .npmrc
ignore-scripts=true
```

```bash
# 1. Install all packages with lifecycle scripts blocked
npm ci --ignore-scripts

# 2. Explicitly rebuild ONLY trusted native packages
#    (--ignore-scripts=false overrides ignore-scripts=true in .npmrc for just these packages!)
npm rebuild esbuild sharp --ignore-scripts=false
```

### Option B: `pnpm.onlyBuiltDependencies` (Built-In Allowlist)

In `pnpm` (v10+), dependency lifecycle scripts are blocked by default unless explicitly allowlisted in `package.json`:

```json
{
  "pnpm": {
    "onlyBuiltDependencies": [
      "esbuild",
      "sharp"
    ]
  }
}
```

---

## Three Real-World Lifecycle-Script Traps

1. **`.npmrc` `ignore-scripts=true` Also Silences `npm rebuild`:** If you set `ignore-scripts=true` in `.npmrc` and run `npm rebuild esbuild sharp` without `--ignore-scripts=false`, npm silently skips rebuilding them too. Always pass `--ignore-scripts=false` on the targeted `npm rebuild` step.
2. **Disabling Scripts Skips Your Own `prepare` Hook (like Husky):** Setting `ignore-scripts=true` also prevents your repo's `prepare` script from automatically installing local Git hooks on `npm install`. Document a one-time `npx husky` (or `npm run prepare`) step in your developer setup script.
3. **Blocking `postinstall` Does Not Stop Runtime or Build-Plugin Malware:** A compromised ESLint plugin, Vite plugin, or imported utility can still execute malicious code when `npm run build` or `npm test` runs. Pair `--ignore-scripts` with frozen lockfiles ([Day 13](/blog/advent-day-13-frozen-lockfiles-ci)), sandboxed untrusted repos ([Day 08](/blog/advent-day-08-sandbox-untrusted-repos)), and automated OSV scanning ([Day 18](/blog/advent-day-18-automate-cve-triage)).

---

## Verify It in 60 Seconds

Check your effective npm config and list every dependency in your lockfile that wants to run install scripts:

```bash
# 1. Check whether ignore-scripts is active in your current repo/user config
npm config get ignore-scripts

# 2. List every package in package-lock.json that declares an install script
jq -r '.packages | to_entries[] | select(.value.hasInstallScript == true) | .key' package-lock.json
```

### Key Takeaway for Day 14

Do not let 500 transitive npm packages run arbitrary shell commands on your laptop ([Day 08](/blog/advent-day-08-sandbox-untrusted-repos)) and CI runners just because `esbuild` needs a binary check. Set `ignore-scripts=true` (or use `pnpm.onlyBuiltDependencies`) and explicitly allowlist only the 2 to 3 packages that genuinely need build hooks.

---

## References

- [npm Docs: `ignore-scripts` Config Option](https://docs.npmjs.com/cli/v10/using-npm/config#ignore-scripts)
- [pnpm Docs: `onlyBuiltDependencies`](https://pnpm.io/package_json#pnpmonlybuiltdependencies)
