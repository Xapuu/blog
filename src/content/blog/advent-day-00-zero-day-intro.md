---
title: "Day 00 (Zero-Day): Why I Built a 24-Day DevSec Advent Calendar"
description: "Launching December 1: 24 daily, practical web security briefs written from a developer's perspective. Here is my security journey, why I challenged myself to prepare the full calendar, and what is inside."
pubDate: 2026-11-19
tags: ["security", "advent-2026", "frontend", "devsecops"]
series: "advent-2026"
adventDay: 0
draft: false
socialSummary: |
  For years, I treated application security as someone else's job: backend handles auth, DevOps handles the firewall, and frontend ships features.

  Then I started looking closely at real breaches: compromised third-party scripts, exposed local dev servers, forgotten PATs, and silent postinstall scripts. Most of them live right in our day-to-day engineering stack.

  To force myself to level up, I challenged myself to research, test, and write a full 24-day DevSec Advent Calendar. Launching December 1.
---

For a long time, I treated application security the way most frontend and full-stack engineers do: as somebody else's department.

Backend owns authentication. DevOps owns the firewalls and containers. A security team runs a quarterly scan, opens a few Jira tickets, and the rest of us go back to shipping features.

That mental model stopped working the moment I started paying closer attention to how modern web applications actually get compromised.

The biggest incidents over the past few years rarely needed a Hollywood-style server exploit. They happened in places working developers touch every single day: a trusted third-party script turning hostile overnight, a `vite --host` flag committed to `package.json`, a forgotten GitHub token sitting in an old CI pipeline, an npm `postinstall` script running unchallenged, or a database port accidentally exposed past a host firewall.

Those are not abstract SecOps problems. They are everyday engineering defaults.

---

## Why I Challenged Myself to Build the Full Calendar

I have always learned best by forcing myself to explain a concept clearly enough that another engineer can verify and ship it in production.

Reading security advisories passively gives you the illusion of competence. You nod at a headline about Content Security Policy or Subresource Integrity, think "good to know," and never touch your own Nginx config or CI workflow.

So I gave myself a concrete challenge: **explore 24 real-world security topics across the entire modern web stack, test every fix and verification command myself, and prepare a complete 24-day DevSec Advent Calendar before December 1.**

Building it pushed me well outside my frontend comfort zone. Along the way, I spent weeks digging through primary specs, post-mortems, and advisories, catching subtle gotchas I used to overlook:

- Why `script-src` alone does nothing once an already-trusted vendor script is compromised, and why `connect-src` and `form-action` are what stop exfiltration.
- Why even a closed Shadow DOM Web Component is not a security boundary against a compromised script on the same page.
- Why Docker's `"5173:5173"` port mapping silently bypasses UFW on Linux unless you bind it to `127.0.0.1`.
- Why running `npm ci` without disabling lifecycle scripts or pinning transitive fixes still leaves CI wide open.
- Why database passwords do not protect an exposed wire port when packet parsing runs before authentication.

Every single door in this calendar started as something I wanted to understand at a deeper, hands-on level.

---

## Launching December 1: What Is Inside the 24 Days

Starting **December 1, 2026**, one new brief unlocks every morning through December 24. The series is organized into four focused weeks covering the full lifecycle of a web app:

### Week 1 (Days 01 to 06): Frontend & Browser Traps
Hardening the browser layer where users actually enter credentials and card numbers: strict CSP `connect-src` boundaries, keeping third-party tags off `/login` and `/checkout`, locking dev servers to `localhost`, `HttpOnly` cookie sessions over `localStorage`, validating `window.postMessage` origins, and Subresource Integrity (SRI) for static CDNs.

### Week 2 (Days 07 to 12): Secrets, Tokens & AI Tooling
Closing the quiet credential leaks on developer machines and in CI: auditing forgotten GitHub/GitLab PATs, sandboxing untrusted repos, hardening IDE extensions and MCP servers, keeping raw secrets out of tickets and AI prompts, replacing static CI keys with OIDC federation, and scanning Git history properly.

### Week 3 (Days 13 to 18): Dependencies & Supply Chain
Locking down everything you pull from npm and container registries: frozen lockfiles in CI, killing silent `postinstall` RCE, patching transitive dependency trees, pinning Docker base images by SHA256 digest, running web containers as non-root, and automating CVE triage against your actual stack.

### Week 4 (Days 19 to 24): Backend, Databases & Ops
Defense-in-depth behind the frontend: splitting DB migration users from runtime app roles, firewalling database wire ports (`5432`, `1521`, `6379`), blocking SSRF on outbound fetches, rebuilding headless Chromium containers on browser CVEs, enforcing server-side tenant RBAC to kill IDOR, and wrapping up with a 5-minute holiday freeze checklist on December 24.

---

## The Ground Rules for Every Post

I built this blog (`xapu.dev`) with zero client-side bloat and strict security headers, and I set four strict rules for every article in the calendar:

1. **Real-world receipts, not theory:** Every topic ties back to documented incidents, CVEs, or primary specifications.
2. **Copy-pasteable fixes:** Real Nginx blocks, TypeScript guards, Dockerfiles, SQL grants, and CI configs you can actually drop into a repo.
3. **Verify it in 60 seconds:** Every post ends with a short terminal command or DevTools check so you can audit your own app immediately.
4. **Short enough to read with your morning coffee:** Three to five minutes per door, zero filler.

---

## Join Me on December 1

Door 01 ([CSP `connect-src` Isn't Optional](/blog/advent-day-01-csp-connect-src)) opens on **December 1, 2026**.

- Bookmark the [2026 DevSec Advent Calendar Hub](/advent-2026) to track all 24 doors as they unlock.
- Subscribe via [RSS](/rss.xml) if you prefer reading in your feed reader.
- Follow along on social media where I will be sharing a short daily takeaway card for each door, and feel free to push back, share edge cases, or drop your own war stories in the replies.

That is the best part of learning in public: if one of these 24 checks saves your team from a Friday-night incident, or if you teach me a cleaner hardening pattern in the comments, the challenge was worth every hour.

See you on December 1.
