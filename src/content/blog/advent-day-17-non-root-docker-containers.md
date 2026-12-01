---
title: "Don't Run Node & Web Containers as root"
description: "Docker containers run as UID 0 (root) by default. Adding USER node or running unprivileged nginx restricts filesystem writes and drastically reduces blast radius if an attacker achieves RCE."
pubDate: 2026-12-17
tags: ["security", "docker", "nodejs", "hardening"]
series: "advent-2026"
adventDay: 17
draft: false
socialSummary: |
  If your Dockerfile doesn't have a `USER` instruction before `CMD`, your Node.js app is running as `UID 0 (root)`.

  When an RCE hits a root container with a writable filesystem, the attacker can `apk add` tools, modify your JS bundle on disk, and probe kernel escapes.

  Day 17/24 of the 2026 DevSec Advent Calendar: non-root containers, read-only root filesystems, and dropping Linux capabilities.
---

Quick quiz: if you build a Node.js microservice with a standard `Dockerfile` and omit a `USER` instruction, what Linux user does `node dist/main.js` run as inside the container?

**`root` (UID `0`).**

By default, Docker containers do not enable user namespace remapping. That means `UID 0` inside the container is the exact same `UID 0` as `root` on the underlying Linux host kernel, separated only by Linux namespaces, cgroups, and seccomp filters.

> **Real-World Receipt:** High-impact container escape flaws like `runc`'s Leaky Vessels vulnerability (`CVE-2024-21626`) and Linux kernel escapes repeatedly show why running as `UID 0` with default capabilities escalates an app RCE from "compromised container process" to "compromised host node."

---

## Why Running Containers as `root` Multiplies RCE Impact

If an attacker exploits a deserialization bug, SSRF-to-RCE chain, or template injection inside your Node.js app when it runs as `root`:

1. **Full Container Filesystem Tampering:** The attacker can overwrite application source files (`dist/main.js`), install reconnaissance tools via `apk add` / `apt-get`, modify `/etc/passwd`, or plant persistent backdoors on disk.
2. **Container Escape Amplification:** Exploiting kernel or container-runtime flaws is significantly easier when the compromised process holds `UID 0` and default Linux capabilities (`CAP_NET_RAW`, `CAP_CHOWN`, `CAP_SETUID`).

---

## Hardening Your `Dockerfile` and Runtime Flags

### 1. Switch to `USER node` (or `nginxinc/nginx-unprivileged`)

Official `node` images already include a built-in unprivileged user (`node`, UID `1000`). Keep compiled app artifacts owned by `root:root` (default `0755` directories / `0644` files, readable by `node` and writable by nobody at runtime) so the `node` process cannot modify its own `.js` bundle even if compromised:

```dockerfile
# Pin by @sha256 digest in production (see Day 16)
FROM node:22-alpine@sha256:<REPLACE_WITH_NODE_22_ALPINE_DIGEST> AS runner
WORKDIR /app

ENV NODE_ENV=production

# Copy production-only artifacts owned by root:root (read-only to the node user)
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

# Drop privileges from root (UID 0) to node (UID 1000) before starting the app
USER node

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

For static Nginx containers, use `nginxinc/nginx-unprivileged:alpine` (which listens on unprivileged port `8080` as UID `101` without ever requiring `root` at startup).

### 2. Enforce `--read-only` Root Filesystem and Drop Capabilities at Runtime

Never use mutable `:latest` tags here either ([Day 16](/blog/advent-day-16-pin-docker-digests)). Reference an immutable release tag or `@sha256` digest:

```yaml
# docker-compose.prod.yml (mirror these fields in Kubernetes securityContext)
services:
  api:
    image: my-org/api:1.14.2@sha256:<REPLACE_WITH_IMAGE_DIGEST>
    user: "1000:1000"
    read_only: true
    tmpfs:
      # Small in-memory scratch dir that blocks executing dropped binaries
      - /tmp:rw,noexec,nosuid,size=64m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

---

## Three Real-World Non-Root Container Traps

1. **`COPY --chown=node:node` Lets an Attacker Overwrite Your App Bundle:** Many guides tell you to `chown` `/app` to `node:node`. Unless `read_only: true` is also enforced, that hands a compromised `node` process write permission over `dist/main.js` and `node_modules`. Keep application code owned by `root:root` and give `node` write access only to a size-capped `tmpfs` `/tmp` if needed.
2. **Binding Port `80` or `443` Fails as Non-Root:** Unprivileged processes cannot bind ports below `1024` without `CAP_NET_BIND_SERVICE`. Listen on `3000` or `8080` inside the container and terminate TLS / map port `443` at your reverse proxy, ingress controller, or cloud load balancer.
3. **Read-Only Root Filesystems Break Local Log Files and Cache Dirs:** Turning on `read_only: true` will immediately crash apps trying to write logs, PID files, or upload buffers into `/app` or `/var/cache/nginx`. Stream logs to `stdout`/`stderr` and mount explicit `tmpfs` directories for any required scratch paths.

---

## Verify It in 60 Seconds

Check what UID your built container image actually executes as before deploying it:

```bash
# Override the entrypoint to print the active runtime user inside the image
# Expected: uid=1000(node) gid=1000(node) (NEVER uid=0(root)!)
docker run --rm --entrypoint id my-org/api:1.14.2

# Also check if any Dockerfile in your repo is missing a USER directive
grep -L '^USER ' Dockerfile* 2>/dev/null
```

### Key Takeaway for Day 17

Check every `Dockerfile` in your organization for a `USER` instruction before `CMD` / `ENTRYPOINT`. Pair non-root execution (`USER node` or `nginxinc/nginx-unprivileged`) with `read_only: true`, `cap_drop: [ALL]`, and `no-new-privileges:true` so post-exploitation hits a brick wall.

---

## References

### Documentation
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

### Real-World Incident
- [CVE-2024-21626: `runc` Container Breakout (Leaky Vessels)](https://www.cve.org/CVERecord?id=CVE-2024-21626) — Container runtime breakout vulnerability showing why running containers as `UID 0` dramatically raises host compromise risk.
