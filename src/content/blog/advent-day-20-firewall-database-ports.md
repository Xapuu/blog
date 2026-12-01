---
title: "Firewall Internal Database Ports (5432, 1521, 6379)"
description: "Database wire protocols aren't designed to face untrusted networks. Pre-authentication bugs can crash or compromise database servers before a login handshake even finishes. Keep DB ports strictly inside private subnets."
pubDate: 2026-12-20
tags: ["security", "database", "networking", "ops"]
series: "advent-2026"
adventDay: 20
draft: false
socialSummary: |
  Oracle really looked at PostgreSQL dropping 52 CVEs (including a pre-auth spinlock DoS) and said: "Hold my database." Then it dropped 655 patches peaking at CVSS 9.9.

  Strong passwords don't stop pre-authentication wire-protocol bugs.

  Day 20/24 of the 2026 DevSec Advent Calendar: why database ports (5432, 1521, 6379) must never face the public internet.
---

*"Our database port is open to `0.0.0.0/0` so developers can connect from home, but it requires a strong 32-character password and TLS, so it's safe."*

If you have ever heard (or made) that argument, November 2026's database advisories are your wake-up call.

> **Real-World Receipt (Nov 2026):** PostgreSQL 18 (prior to `18.7`) patched a **pre-authentication** startup/cancel-request spinlock Denial of Service (`CVE-2026-116322`, CVSS 5.3) as part of its 52-CVE November 12 release, while Oracle's November Critical Security Patch Update shipped **655 security patches** peaking at **CVSS 9.9** across Oracle Database Server and enterprise middleware (including remotely exploitable network flaws). Pre-auth wire-protocol bugs trigger *before* a password is ever checked.

---

## Why Strong Passwords Don't Protect Exposed Wire Protocols

When TCP port `5432` (PostgreSQL), `1521` (Oracle), `3306` (MySQL), or `6379` (Redis) is reachable from the public internet:

1. **Pre-Authentication Parser Bugs:** Before the database server ever verifies your credentials, it parses the raw TCP startup packet, TLS handshake, or cancel-request header in C/C++. Any memory corruption, resource exhaustion, or spinlock bug in that pre-auth code path can be triggered by an unauthenticated attacker with crafted packets.
2. **Docker Silently Bypasses `ufw` on Linux VPS Hosts:** Just like exposing Vite dev ports on [Day 03](/blog/advent-day-03-vite-dev-server-host), running Postgres or Redis in Docker with `-p 5432:5432` inserts `iptables` `PREROUTING` rules directly, **bypassing `ufw` (Uncomplicated Firewall)** and exposing port `5432` to the entire internet.

---

## How to Lock Down Database Network Exposure

### 1. Omit `ports:` Entirely in Production `docker-compose.yml`

If your API and database run on the same Docker network, you **do not need `ports:` on the database service at all**. Containers talk privately over an internal bridge network. Only publish `127.0.0.1:5432:5432` on a non-internal bridge (for local dev or an SSH bastion host) when loopback access is strictly needed:

```yaml
# docker-compose.prod.yml
services:
  api:
    image: my-org/api:1.14.2@sha256:<REPLACE_WITH_API_DIGEST>
    networks:
      - public_edge
      - backend_internal

  postgres:
    # Pin by @sha256 digest in production (see Day 16)
    image: postgres:18.7-alpine@sha256:<REPLACE_WITH_POSTGRES_DIGEST>
    restart: unless-stopped
    # NO `ports:` published to the host at all!
    expose:
      - "5432"
    networks:
      - backend_internal

networks:
  public_edge:
  backend_internal:
    internal: true # Blocks outbound/external routing from the DB network
```

### 2. Use Private VPC Subnets + `pg_hba.conf` Defense-in-Depth

In cloud environments (AWS RDS, GCP Cloud SQL, Azure), place database instances in a **private subnet with no public IP**, restrict the Security Group so port `5432` accepts traffic **only from the application tier's security group**, and reach the DB from developer laptops via SSH bastion, AWS SSM, Cloud SQL Auth Proxy, or WireGuard/Tailscale.

As a second layer inside PostgreSQL, enforce TLS (`hostssl`) plus `scram-sha-256` restricted strictly to your private VPC CIDR in `pg_hba.conf`:

```text
# pg_hba.conf: reject plaintext TCP and any client outside the private app subnet
hostssl prod_db app_runtime 10.0.10.0/24 scram-sha-256
```

---

## Three Real-World Database Networking Traps

1. **Docker `-p 5432:5432` Bypasses `ufw`:** Running `ufw deny 5432` on an Ubuntu VPS gives a false sense of safety if Docker publishes `-p 5432:5432`. Either omit `ports:` completely (using an internal Docker network) or bind explicitly to `127.0.0.1:5432:5432`.
2. **"Temporary" Developer Home-IP Allowlists Never Expire:** Opening port `5432` to a developer's home IP quickly snowballs into dozens of stale ISP CIDRs left open indefinitely ([Day 24](/blog/advent-day-24-holiday-freeze-checklist)). Route admin access through an authenticated tunnel (SSM / IAP / Tailscale) instead.
3. **Managed Cloud Wizards Defaulting to Public Endpoints in Staging:** Quick-start RDS or Cloud SQL setups often toggle *"Public access: Yes"* during prototyping and get copied into production Terraform modules. Assert `publicly_accessible = false` in IaC and verify with an external port check.

---

## Verify It in 60 Seconds

Check which database ports are bound to `0.0.0.0` or `::` on your server, and confirm from an external network that the port is unreachable:

```bash
# 1. On your host server: list any DB ports bound to 0.0.0.0 or [::] (expected: empty or 127.0.0.1 only)
ss -tulnp | grep -E ':(5432|6379|3306|1521|27017)\b'

# 2. From a machine outside your VPC: must time out or refuse connection
nc -zv -w 3 <your-public-ip> 5432
```

### Key Takeaway for Day 20

Password authentication runs *after* packet parsing. Never expose database wire protocols (`5432`, `1521`, `3306`, `6379`) to `0.0.0.0/0`, watch out for Docker `-p` flags silently bypassing `ufw`, and pair private VPC isolation with least-privilege DB roles ([Day 19](/blog/advent-day-19-least-privilege-db-roles)).

---

## References

### Documentation
- [PostgreSQL Docs: The `pg_hba.conf` File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [Docker Docs: Packet Filtering and Firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

### Real-World Incident
- [CVE-2026-116322: PostgreSQL 18 Pre-Authentication Startup Spinlock DoS](https://www.cve.org/CVERecord?id=CVE-2026-116322) — Unauthenticated startup cancel-request locking flaw fixed in PostgreSQL `18.7`.
