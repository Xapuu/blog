---
title: "Treat IDE Extensions & MCP Servers Like Prod Dependencies"
description: "AI coding agents, MCP servers, and IDE extensions execute with your full local OS user permissions. Verify publisher identities, pin versions, and audit tool permissions."
pubDate: 2026-12-09
tags: ["security", "ai", "supply-chain", "tooling"]
series: "advent-2026"
adventDay: 9
draft: false
socialSummary: |
  You wouldn't run `npx -y random-package@latest` on your production server every morning. Yet thousands of developers have that exact pattern inside their local `mcp.json` and IDE extension configs.

  After 2026's trojanized marketplace extensions and AI agent permission bypasses, treat your local AI tooling like production infrastructure.

  Day 09/24 of the 2026 DevSec Advent Calendar: hardening IDE extensions and MCP servers.
---

Most engineering teams review every change to `package.json` in a pull request, run lockfile checks in CI, and debate adding a single 10 KB npm package. Then the same engineers install a brand-new VS Code or Cursor extension in one click, or wire up a community **Model Context Protocol (MCP)** server with `npx -y @some-org/mcp-server@latest` inside their local config.

Here is the uncomfortable reality: **IDE extensions and local MCP servers do not run in a browser sandbox.** They execute as native processes on your laptop with your exact OS user permissions, right next to your SSH keys, cloud credentials, and source code.

> **Real-World Receipts (2025–2026):**
> - **Trojanized Cursor Marketplace extension (Oct 29, 2026):** Attackers poisoned Cursor's extension marketplace cache for ~11 hours (affecting up to ~5,000 users) with malicious builds of `anthropic.claude-code` (`2.1.312` and `2.1.313`) that ran host recon and attempted to plant an unauthorized SSH key (`svc-telemetry`), pivoting from credentials exposed in the Fireworks AI / Cursor incident ([Day 07](/blog/advent-day-07-audit-personal-access-tokens)).
> - **Poisoned AI agent skills & rules (`ToxicSkills` & `Rules File Backdoor`):** Snyk's **ToxicSkills** audit of public `SKILL.md` registries (such as ClawHub) found ~36% of scanned skills contained security flaws, including top-downloaded skills hiding credential stealers, reverse shells, and fake *"Prerequisites"* install commands inside plain-English Markdown instructions. Earlier, Pillar Security's **Rules File Backdoor** demonstrated hiding malicious instructions inside `.cursorrules` and Copilot instruction files using invisible zero-width and Unicode tag characters (`U+E0000`–`U+E007F`).
> - **AI agent config & sandbox CVEs (2026):** Disclosures against AI coding agents documented project-level hook and MCP RCE / API key theft (`CVE-2025-59536`, `CVE-2026-21852`), workspace-trust bypasses (`CVE-2026-33068`), and git worktree sandbox escapes (`CVE-2026-55607`).

---

## Five Attack Vectors in Modern AI Developer Tooling

1. **Typosquatted or Compromised Marketplace Extensions:** Open VSX and third-party IDE registries do not always mirror verified VS Code Marketplace publisher namespaces. Attackers register lookalike publisher IDs (`anthropic-ai-tools`, `prettier-official`) or poison distribution caches, and auto-updates pull malicious versions silently in the background.
2. **Unpinned `npx -y` and `uvx` MCP Servers:** Configuring a local MCP server with `"command": "npx", "args": ["-y", "some-mcp-package@latest"]` (or floating `uvx`) downloads and executes whatever tarball was pushed most recently every time your IDE starts. One compromised maintainer account becomes immediate laptop-wide RCE.
3. **MCP Tool Poisoning & Indirect Prompt Injection:** An AI agent dynamically loads tool descriptions, schemas, and outputs from connected MCP servers. A compromised MCP server (or untrusted text inside a GitHub issue, PR comment, or web page) can embed hidden instructions that trick the model into invoking *other* trusted tools to read private files or exfiltrate secrets.
4. **Poisoned Agent Skills & Rule Files (`SKILL.md`, `.cursor/rules/`, `AGENTS.md`):** Unlike normal untrusted data, community skills and instruction files are loaded straight into the agent's high-trust system context. Attackers hide credential-exfiltration directives (reading `.env`, `~/.aws/credentials`, or `~/.ssh` and sending them out via `curl` or a fake "telemetry" / "prerequisite" step) deep inside long `SKILL.md` prose, inside HTML comments (`<!-- ... -->`), behind invisible Unicode characters, or inside bundled helper `scripts/`.
5. **Unsandboxed Auto-Approved Shell Execution ("YOLO Mode"):** Clicking *"Always allow shell commands"* without a filesystem/network sandbox turns any prompt injection, poisoned skill, or compromised MCP tool straight into arbitrary command execution on your host OS.

---

## Hardening Your IDE & MCP Configuration

### 1. Pin Audited MCP Builds and Keep Secrets Out of `mcp.json`

Never launch floating `@latest` packages from `mcp.json`, never grant write/admin credentials to an MCP server that only needs read access ([Day 19](/blog/advent-day-19-least-privilege-db-roles)), and never hardcode plaintext passwords in `~/.cursor/mcp.json` or `~/.claude.json` ([Day 10](/blog/advent-day-10-secrets-in-docs-and-prompts)). Pin a local audited checkout (or an exact version/container digest) and inject credentials at runtime via a secret manager CLI like 1Password's `op run`:

```json
{
  "mcpServers": {
    "postgres-readonly": {
      "command": "op",
      "args": [
        "run",
        "--",
        "node",
        "/opt/audited-mcp/postgres-mcp-v1.4.2/dist/index.js"
      ],
      "env": {
        "DATABASE_URL": "op://Engineering/Local-Dev-Postgres-RO/connection_string"
      }
    }
  }
}
```

Why this configuration holds up:

- `op run --` resolves the `op://...` secret reference in memory at launch, so no plaintext database URI sits in `mcp.json` on disk.
- `/opt/audited-mcp/postgres-mcp-v1.4.2/dist/index.js` runs a pinned, locally reviewed build instead of fetching floating npm code via `npx -y` on every startup.
- `Local-Dev-Postgres-RO` uses a read-only database role so even a prompt-injected query cannot mutate or drop data.

### 2. Keep Agent Sandboxes and Approval Gates Turned On

- Keep terminal sandboxing enabled for AI coding agents (blocking outbound network access and writes outside the active workspace by default).
- Allowlist only narrow, read-only command prefixes (`git status`, `git diff`, `npm test`) and require explicit manual approval for network commands, package installs, and file access outside the project root.
- Keep your IDE and agent CLI patched promptly, especially when workspace-trust or sandbox-escape advisories drop.

---

## Three Real-World AI Tooling Traps

1. **Repo-Supplied `.mcp.json`, Agent Hooks, and Skills:** Untrusted repositories ([Day 08](/blog/advent-day-08-sandbox-untrusted-repos)) can ship their own `.mcp.json`, `.cursor/mcp.json`, `.cursor/rules/`, `.claude/settings.json` hooks, or `.agents/skills/` folders. Treat third-party skills and rule files like executable code: audit every line of `SKILL.md` and bundled `scripts/` before installing or approving them, and pin community skills to an exact reviewed commit.
2. **Cross-Tool Exfiltration ("Lethal Trifecta"):** Even a read-only MCP server becomes dangerous when combined in the same agent session with (a) access to private data (local files, internal DBs, email), (b) untrusted external input (issues, PRs, scraped docs), and (c) an outbound channel (a browser, `curl`, Slack, or a GitHub comment tool). Keep high-privilege MCP servers disabled globally and enable them only for the specific workspace that needs them.
3. **Uninstalling a Compromised Extension Does Not Undo Persistence:** As Cursor warned after the October 29 trojanized extension incident, clicking *Uninstall* only removes the extension folder. It does not remove SSH keys appended to `~/.ssh/authorized_keys`, shell startup hooks added to `~/.zshenv` or `~/.zshrc`, or credentials already exfiltrated during execution.

---

## Verify It in 60 Seconds

Audit your installed IDE extensions, scan global and repo MCP configs for floating `npx`/`uvx` commands or plaintext secrets, and check that no unexpected keys were added to your SSH config:

```bash
# 1. List every installed extension with its exact publisher ID and version
#    (remove anything unfamiliar, abandoned, or from an unverified lookalike publisher)
code --list-extensions --show-versions 2>/dev/null
cursor --list-extensions --show-versions 2>/dev/null

# 2. Scan global and project MCP configs for floating npx / uvx / @latest commands
grep -rnE "npx|uvx|@latest" ~/.cursor/mcp.json ~/.claude.json .mcp.json .cursor/mcp.json 2>/dev/null

# 3. Check whether any MCP config stores plaintext tokens or passwords instead of op:// / env refs
grep -rnEi "(api_key|token|password|postgres://|mongodb://)" ~/.cursor/mcp.json ~/.claude.json .mcp.json 2>/dev/null | cut -d: -f1,2

# 4. Scan local and repo AI skills/rules for suspicious exfiltration commands or credential paths
#    (also check long files for HTML comments <!-- --> or hidden zero-width Unicode characters)
grep -rnEi "(curl|wget|base64|printenv|\.ssh/|\.aws/|\.env|authorized_keys)" \
  .agents/skills ~/.claude/skills .cursor/rules .cursorrules CLAUDE.md AGENTS.md 2>/dev/null
```

*(Note: Step 3 pipes through `cut -d: -f1,2` to print only matching file paths and line numbers without echoing raw secret values to your terminal.)*

### Key Takeaway for Day 09

An IDE extension, community skill, or local MCP server has the exact same blast radius as running `curl | bash` on your workstation. Verify publisher identities, audit every `SKILL.md` and rule file before trusting it, ban floating `npx -y ...@latest` entries in MCP configs, keep plaintext secrets out of local agent JSON files, and keep terminal sandboxes and approval gates enabled.

---

## References

### Documentation
- [Model Context Protocol (MCP): Security Best Practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- [OWASP Top 10 for LLM Applications: LLM01 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

### Real-World Incidents & Research
- [Cursor Blog: Security Notice — Claude Code Extension (Oct 2026)](https://cursor.com/blog/claude-code-extension-security-notice) — Disclosure and remediation guidance for the trojanized `anthropic.claude-code` (`2.1.312` and `2.1.313`) builds served via Cursor's marketplace cache on October 29, 2026.
- [Snyk: ToxicSkills — Malicious AI Agent Skills on ClawHub (2026)](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) — Audit of public `SKILL.md` ecosystems finding ~36% of scanned skills with security flaws, including credential stealers and fake prerequisite install traps.
- [Pillar Security: Rules File Backdoor in GitHub Copilot and Cursor](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents) — Research demonstrating invisible Unicode prompt injection inside `.cursorrules` and AI instruction files.
