---
title: "Split Your DB Migration User From Your Runtime App User"
description: "Your runtime application role only needs SELECT, INSERT, UPDATE, DELETE, never CREATE or ALTER TABLE rights. Separating DDL migration users from runtime users blocks privilege escalation and host RCE chains."
pubDate: 2026-12-19
tags: ["security", "postgresql", "database", "backend"]
series: "advent-2026"
adventDay: 19
draft: false
socialSummary: |
  Does your live production API connect to PostgreSQL using the same database user that runs `CREATE TABLE` and `DROP TABLE` migrations?

  PostgreSQL's type-confusion RCE (CVE-2026-6460, CVSS 8.8) targeted authenticated users holding object creation or alteration privileges.

  Day 19/24 of the 2026 DevSec Advent Calendar: splitting DDL migration roles from least-privilege runtime DB users.
---

In 90% of Node.js, NestJS, and Spring Boot projects, the `DATABASE_URL` environment variable passed to the live production API uses the exact same database user that runs schema migrations (`prisma migrate deploy`, `typeorm migration:run`, or `flyway migrate`).

Even worse, that single database user is frequently the database owner or `postgres` superuser.

> **Real-World Receipt (Nov 12, 2026):** In a landmark 52-CVE security release (fixed in PostgreSQL `18.7`, `17.12`, `16.16`, `15.20`, and `14.25`, the final EOL release for PostgreSQL 14), PostgreSQL patched a ~20-year-old type-confusion Remote Code Execution vulnerability (`CVE-2026-6460`, CVSS 8.8). Triggered via composite types and `ALTER ... SET DATA TYPE` DDL sequences, it allowed an authenticated database user with object-creation privileges (including default temporary object rights on unhardened databases) to execute arbitrary code as the OS user running PostgreSQL.

---

## Why Runtime Applications Should Never Hold DDL Privileges

During normal operation, your production API only needs **Data Manipulation Language (DML)** queries: `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.

It has zero legitimate reason to execute **Data Definition Language (DDL)** statements like `CREATE TABLE`, `DROP TABLE`, `ALTER TYPE`, `CREATE EXTENSION`, or `COPY ... FROM PROGRAM`.

If an attacker discovers a SQL injection bug (or compromises an app container and extracts `DATABASE_URL`) and that connection belongs to a DDL-capable or superuser role:

1. They can `DROP` or `TRUNCATE` production tables in a single query.
2. They can create malicious functions/triggers or exploit DDL-dependent engine flaws (like `CVE-2026-6460`) to achieve arbitrary code execution on the database host.

---

## Production Role Separation in PostgreSQL

Split your database access into two distinct, non-superuser roles:

1. **`app_migrator`:** Owns the application schema/tables and is used **strictly inside CI/CD migration jobs** to apply schema DDL.
2. **`app_runtime`:** Used by your running API containers, restricted strictly to `SELECT, INSERT, UPDATE, DELETE` (with zero `CREATE` or `TEMP` rights).

```sql
-- 1. Lock down default PUBLIC privileges (crucial: revokes default TEMP table creation!)
REVOKE ALL ON DATABASE prod_db FROM PUBLIC;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- 2. Create the migration role (used ONLY in CI/CD deployment steps)
CREATE ROLE app_migrator WITH
  LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT
  PASSWORD 'replace-with-vault-secret-1';

GRANT CONNECT ON DATABASE prod_db TO app_migrator;
GRANT USAGE, CREATE ON SCHEMA public TO app_migrator;

-- For existing databases, transfer table/sequence ownership to app_migrator
-- so future ALTER TABLE migrations succeed:
-- REASSIGN OWNED BY legacy_owner TO app_migrator;

-- 3. Create the least-privilege runtime role (used by live API containers)
CREATE ROLE app_runtime WITH
  LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT
  PASSWORD 'replace-with-vault-secret-2';

GRANT CONNECT ON DATABASE prod_db TO app_runtime;
GRANT USAGE ON SCHEMA public TO app_runtime;

-- Grant strictly DML permissions on existing tables and sequences
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_runtime;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_runtime;

-- Ensure future tables created by app_migrator automatically grant DML to app_runtime
ALTER DEFAULT PRIVILEGES FOR ROLE app_migrator IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_runtime;

ALTER DEFAULT PRIVILEGES FOR ROLE app_migrator IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO app_runtime;
```

Pair role separation with network-level isolation ([Day 20](/blog/advent-day-20-firewall-database-ports)) and PostgreSQL Row-Level Security for multi-tenant isolation ([Day 23](/blog/advent-day-23-server-side-rbac-idor)).

---

## Three Real-World PostgreSQL Role Traps

1. **Forgetting to Revoke Default `PUBLIC` `TEMPORARY` Rights:** Revoking `CREATE ON SCHEMA public` alone still leaves `PUBLIC` holding `TEMPORARY` on the database, which lets a low-privilege runtime role run `CREATE TEMP TABLE` and create temporary types. Always run `REVOKE ALL ON DATABASE prod_db FROM PUBLIC;` first.
2. **Omitting `FOR ROLE app_migrator` in `ALTER DEFAULT PRIVILEGES`:** Running `ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ... TO app_runtime;` while connected as `postgres` only applies to tables created by `postgres`. The very next migration executed by `app_migrator` will create tables that `app_runtime` cannot read unless you explicitly specify `FOR ROLE app_migrator`.
3. **Forgetting `USAGE, SELECT` on Sequences:** Granting table DML without sequence grants causes every `INSERT` into a `SERIAL` or `IDENTITY` primary-key table to fail immediately with `permission denied for sequence`. Always grant sequence permissions on both existing objects and default privileges.

---

## Verify It in 60 Seconds

Connect using your production runtime connection string (`app_runtime`) and confirm PostgreSQL rejects both persistent and temporary DDL statements:

```bash
# 1. Confirm permanent DDL is blocked (expected: ERROR: permission denied for schema public)
psql "$DATABASE_RUNTIME_URL" -c "CREATE TABLE _perm_test (id int);"

# 2. Confirm temporary object creation is also blocked (expected: ERROR: permission denied for database)
psql "$DATABASE_RUNTIME_URL" -c "CREATE TEMP TABLE _temp_test (id int);"
```

### Key Takeaway for Day 19

Your live API should not be able to run `DROP TABLE users`, `ALTER TYPE`, `CREATE TEMP TABLE`, or `CREATE FUNCTION` even if an attacker gets a raw SQL prompt. Split `DATABASE_MIGRATION_URL` from `DATABASE_RUNTIME_URL` and revoke default `PUBLIC` database privileges today.

---

## References

### Documentation
- [PostgreSQL Docs: `ALTER DEFAULT PRIVILEGES`](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)

### Real-World Incident
- [CVE-2026-6460: PostgreSQL Type-Confusion RCE](https://www.cve.org/CVERecord?id=CVE-2026-6460) — CVSS 8.8 type-confusion vulnerability fixed in the November 12, 2026 52-CVE PostgreSQL release (`18.7` / `17.12` / `16.16` / `15.20` / `14.25`).
