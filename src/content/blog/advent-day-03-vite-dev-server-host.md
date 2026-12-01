---
title: "Dev Servers Belong on localhost: Why 0.0.0.0 Turns Into RCE"
description: "Hardcoding vite --host or server.host: true (0.0.0.0) in package.json or mapping -p 5173:5173 in Docker exposes your dev server to local networks and browser pivot attacks."
pubDate: 2026-12-03
tags: ["security", "vite", "docker", "frontend"]
series: "advent-2026"
adventDay: 3
draft: false
socialSummary: |
  Don't forget why every bundler warns against exposing dev servers to the network.

  With Vite's critical dev-server advisory (GHSA-p4f5-76q4-ffq7, CVSS 9.1), hardcoding `vite --host` (0.0.0.0) in package.json or `-p 5173:5173` in Docker exposes your laptop to LAN attackers on shared Wi-Fi.

  Day 03/24 of the 2026 DevSec Advent Calendar: locking dev servers and Docker port mappings strictly to 127.0.0.1.
---

How many times have you seen `"dev": "vite --host"` in `package.json`, `server: { host: true }` in `vite.config.ts`, or `-p 5173:5173` in a `docker-compose.yml` file?

Developers add `--host` (which binds the dev server to `0.0.0.0`, all network interfaces) so a container port forwards cleanly or to preview a page on their phone once, and then commit it to the repository for the entire engineering team.

> **Real-World Receipt (Nov 2026):** Vite published a critical security advisory (`GHSA-p4f5-76q4-ffq7`, CVSS 9.1) affecting the Vite dev server's `__vite-browser-external` and `__vite-optional-peer-dep` virtual modules. Whenever the dev server is reachable on the network, a crafted HTTP request can bypass `server.fs` restrictions to read arbitrary files and achieve Remote Code Execution (RCE).

---

## The Two Threat Vectors of `0.0.0.0` Dev Servers

Working from a coffee shop, hotel lobby, conference hall, or shared co-working space is normal engineering life today. You open your laptop, join the Wi-Fi, run `docker compose up` or `npm run dev`, and start shipping features.

When that dev server listens on `0.0.0.0:5173` (or `0.0.0.0:3000` / `0.0.0.0:4200`), you are exposed in two ways:

1. **Coffee Shop & Co-Working LAN Attacks:** On any shared Wi-Fi network without strict AP client isolation (common in independent cafés, hotels, conferences, and shared offices), another laptop on the same subnet only needs a 5-second `nmap` scan to spot open dev ports. From there, exploiting an unpatched dev server does not even require a heavy exploit framework: a single crafted `curl` request or an off-the-shelf `nuclei` template is enough. If you run Vite inside Docker with `-p 5173:5173`, an attacker can land inside the container and read `process.env` plus any bind-mounted repo secrets (`.env`, local API keys, `.git`). If you run `vite --host` directly on your laptop (where macOS's firewall is off by default), they get access to your host user account (`~/.ssh`, `~/.aws/credentials`, `~/.npmrc`).
2. **Drive-By Browser Pivot & DNS Rebinding:** Even at home behind NAT, your browser sits inside your local network and can act as a bridge to `127.0.0.1:5173`. If `server.cors: true` is enabled, a malicious site or ad open in another tab can `fetch()` your local dev server and read the response directly. Even with CORS disabled, an attacker can use **DNS rebinding**: their domain (`evil.example`) first resolves to their own server to load malicious JavaScript, then switches its DNS record seconds later to `127.0.0.1`. Because the page origin never changes, the browser treats follow-up requests to your local Vite server as same-origin and bypasses CORS completely. Vite blocks this by checking the HTTP `Host` header (which still reads `evil.example:5173`), unless someone silences a tunnel or Docker warning by setting `allowedHosts: true`, which turns off that guard for every domain.

---

## How to Lock Down Vite & Docker Dev Servers

### 1. Never Commit `--host` or `host: true` in `vite.config.ts`

Keep Vite bound strictly to loopback (`127.0.0.1` / `localhost`) by default, and upgrade to patched Vite versions (`>=8.3.7`, `>=8.2.5`, `>=8.1.7`, `>=7.3.8`, `>=6.4.6`; Vite `4.x`/`5.x` are also affected and EOL, and `vite-plus` is patched in `>=1.5.1`).<!-- TODO: uncomment once Day 15 is live: Also verify nested transitive copies as covered in [Day 15](/blog/advent-day-15-transitive-dependencies). -->

```typescript
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    // Bind strictly to loopback interface
    host: '127.0.0.1',
    port: 5173,
    strictPort: true,
    // Keep Vite's default DNS-rebinding & CORS guards intact:
    // NEVER set allowedHosts: true or cors: true to silence proxy/tunnel errors
    allowedHosts: [],
    cors: false,
    // Restrict filesystem serving strictly to workspace root
    fs: {
      strict: true,
      deny: ['.env', '.env.*', '*.{crt,pem}', '**/.git/**'],
    },
  },
});
```

### 2. Bind Docker Compose Dev Ports to `127.0.0.1`

When running a dev server inside Docker, the container process itself must listen on `0.0.0.0` inside the container namespace so Docker's bridge network can reach it. However, **your host port mapping in `docker-compose.yml` must bind to `127.0.0.1`**, never `0.0.0.0`:

```yaml
# docker-compose.yml
services:
  frontend-dev:
    build: .
    command: npx vite --host 0.0.0.0 --port 5173
    ports:
      # BAD: Exposes 5173 on 0.0.0.0 (all host network interfaces, bypassing ufw!)
      # - "5173:5173"

      # GOOD: Binds strictly to host loopback (127.0.0.1)
      - "127.0.0.1:5173:5173"
```

> **Linux Firewall Gotcha (Docker vs. UFW):** Don't assume `ufw deny 5173` protects you. By default, Docker inserts its own `iptables`/`nftables` NAT rules ahead of UFW's `INPUT` chain, so `"5173:5173"` silently exposes your dev server to the entire LAN even with UFW enabled. Always prefix local dev ports with `127.0.0.1:`.

### 3. Safe Alternatives for Phone & Cross-Device Previews

If you genuinely need to preview a local dev server on a phone or another machine, avoid committing `--host`:

- **Android via USB:** Run `adb reverse tcp:5173 tcp:5173`, then open `http://localhost:5173` on the phone while Vite stays bound to `127.0.0.1`.
- **Private VPN interface:** Bind Vite to your private Tailscale or WireGuard IP (e.g., `vite --host 100.x.y.z`) instead of `0.0.0.0`, so only your own authenticated devices can reach it.
- **One-off CLI flag on trusted networks only:** If you must test over a trusted home LAN, pass `--host` on the command line for that single session and never commit it to `package.json` or `vite.config.ts`.

---

## Verify It in 60 Seconds

Check which local dev ports on your workstation are accidentally bound to `0.0.0.0` or `::` right now:

```bash
# Linux
ss -tulnp | grep -E ':(3000|4200|4321|5173|8080)\b'

# macOS
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(3000|4200|4321|5173|8080)\b'
```

You should see `127.0.0.1:<port>` or `[::1]:<port>`, never `0.0.0.0:<port>` or `*:<port>`.

### Key Takeaway for Day 03

Dev bundlers prioritize fast Hot Module Replacement (HMR) and source transformation, not production-grade network isolation. Never run a dev server in production, remove `--host` from shared `package.json` scripts, and prefix Docker dev port mappings with `127.0.0.1:`.

---

## References

### Documentation
- [Vite Server Options (`server.host`, `server.allowedHosts`, & `server.fs`)](https://vite.dev/config/server-options.html)

### Real-World Advisories & Incidents
- [Vite Security Advisory: GHSA-p4f5-76q4-ffq7 (Nov 2026)](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) — Critical (CVSS 9.1) arbitrary file read and RCE in Vite dev server virtual modules when exposed to the network.
- [Vite Security Advisory: CVE-2025-30208 / GHSA-x574-m823-4x7w (Mar 2025)](https://github.com/vitejs/vite/security/advisories/GHSA-x574-m823-4x7w) — `server.fs.deny` bypass allowing arbitrary file read via `?raw??` on network-exposed Vite dev servers.
- [Oligo Security: 0.0.0.0 Day — Exploiting Localhost APIs From the Browser (Aug 2024)](https://www.oligo.security/blog/0-0-0-0-day-exploiting-localhost-apis-from-the-browser) — Cross-browser vulnerability allowing malicious websites to pivot into local dev servers and achieve RCE on developer machines.
