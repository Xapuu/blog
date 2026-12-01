---
title: "Never Run Untrusted Repos on Your Host Machine"
description: "Coding interview take-home assignments, random GitHub PoCs, and 'troubleshooting scripts' belong inside a disposable VM or isolated container, never on your primary laptop next to ~/.ssh and ~/.aws."
pubDate: 2026-12-08
tags: ["security", "social-engineering", "containers"]
series: "advent-2026"
adventDay: 8
draft: false
socialSummary: |
  Fake recruiter "take-home coding assignments" and trojanized GitHub PoCs remain the #1 social-engineering vector targeting software engineers in 2026.

  The moment you run `npm install` or click "Trust authors" on `.vscode/tasks.json` on your host laptop, that repo has full read access to `~/.ssh`, `~/.aws`, and every `.env` file on disk.

  Day 08/24 of the 2026 DevSec Advent Calendar: sandboxing untrusted repos before running a single command.
---

A recruiter reaches out on LinkedIn with a senior engineering role and an impressive comp range. After a couple of realistic calls, they send over a small React/Node take-home repository and ask you to clone it, run `npm install && npm run dev`, and fix a bug before the next round.

Or you are debugging a nasty library issue at 6 PM and clone a random proof-of-concept repo from GitHub.

The moment you run `npm install`, `pytest`, `cargo build`, or even click *"Yes, I trust the authors"* in VS Code or Cursor on your host OS, **any script inside that repository runs with the full privileges of your local user account**.

> **Real-World Receipts:** North Korean state-sponsored campaigns tracked as **Contagious Interview** (Lazarus / TraderTraitor) routinely lure engineers through fake LinkedIn/Telegram interview loops into cloning trojanized take-home repos loaded with malicious `.vscode/tasks.json` triggers and npm `postinstall` hooks that drop **BeaverTail** (JS info-stealer) and **InvisibleFerret** (Python backdoor). In the **October 29, 2026 Binance breach**, multi-round fake recruitment social engineering and a malicious technical assignment compromised an engineer's corporate workstation, giving attackers the foothold to pivot across internal developer tooling into wallet infrastructure.

---

## What Untrusted Code Can Read on Your Host Laptop

macOS and Linux developer laptops have no default isolation boundary between a shell running `npm test` inside `~/Downloads/take-home-test` and the rest of your home directory. One obfuscated line of JavaScript can immediately read and exfiltrate:

- `~/.ssh/id_ed25519` and SSH config/agent sockets
- `~/.aws/credentials`, `~/.config/gcloud`, and `~/.kube/config`
- `~/.npmrc`, `~/.git-credentials`, `~/.netrc`, and `~/.config/gh/hosts.yml` ([Day 07](/blog/advent-day-07-audit-personal-access-tokens))
- Local `.env` files across every other work repository on your disk
- Browser profile directories, session cookies, and crypto wallet extensions

---

## How to Sandbox Untrusted Code in 10 Seconds

Never execute an unfamiliar repository directly on your primary workstation. Inspect and run it inside an ephemeral, non-root container ([Day 17](/blog/advent-day-17-non-root-docker-containers)) with **no host `$HOME` mounts**, **dropped Linux capabilities**, **strict PID/memory limits**, and **`--network none`** whenever external network access is not needed:

```bash
# Run an untrusted Node.js repo inside an isolated, ephemeral container.
# Mount ONLY the target folder read-only (:ro): never ~/.ssh, ~/.aws, or docker.sock.
docker run --rm -it \
  --network none \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=128m \
  --tmpfs /home/node:rw,noexec,nosuid,uid=1000,gid=1000,size=64m \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --pids-limit=256 \
  --memory="2g" \
  --cpus="2" \
  -u node \
  -w /workspace \
  -v "$(pwd)/untrusted-repo:/workspace:ro" \
  node:22-alpine sh
```

What each group of flags enforces:

- `--rm -it`: Opens an interactive shell and destroys the container immediately on exit.
- `--network none`: Cuts off all outbound and inbound networking so payloads cannot phone home or exfiltrate files.
- `--read-only` + `--tmpfs ...noexec,nosuid`: Keeps the root filesystem immutable while giving Node small in-memory scratch folders (`/tmp` and `/home/node`) that block executing dropped binaries.
- `--cap-drop=ALL` + `--security-opt=no-new-privileges:true` + `-u node`: Runs as the non-root `node` user (`uid 1000`), strips all Linux capabilities, and blocks setuid privilege escalation.
- `--pids-limit=256`, `--memory="2g"`, `--cpus="2"`: Stops fork bombs or cryptominers from locking up your host machine.
- `-v "$(pwd)/untrusted-repo:/workspace:ro"`: Exposes only the untrusted folder as read-only so the container cannot tamper with host files or `.git/hooks`.

> **When You Actually Need `npm ci`:** Copy the repo into a scratch directory inside the container (instead of bind-mounting your host folder read-write), allow `--network bridge` only for the install step, and pass `--ignore-scripts` ([Day 14](/blog/advent-day-14-npm-lifecycle-scripts)). For anything you genuinely suspect is hostile, skip shared-kernel containers altogether and use a disposable VM (**Lima**, **OrbStack**, or **Multipass**) or a fresh cloud sandbox (**GitHub Codespaces** with no org secrets attached).

---

## Three Real-World Sandboxing Traps

1. **Never Trust a Repo's Own `.devcontainer/devcontainer.json`:** Clicking *"Reopen in Container"* on an untrusted repository feels safe, until you realize `devcontainer.json` supports **`initializeCommand`**, which executes directly on your **host machine before the container even starts**. A malicious `devcontainer.json` can also add `"privileged": true` or bind-mount `${localEnv:HOME}/.ssh` straight into the container. Always read `.devcontainer/` first, or use your own container config.
2. **Writable Bind Mounts Can Poison Files Your Host Runs Later:** If you mount `-v "$(pwd)/untrusted-repo:/workspace"` without `:ro`, malware running inside the container can write a payload into `.git/hooks/post-checkout` or `.vscode/tasks.json`. The moment you run `git status` or open that folder in your host IDE afterward, it breaks out onto your laptop. And never mount `/var/run/docker.sock` into an untrusted container (that is instant host root).
3. **Code Executes Before You Ever Type `npm start`:** Attackers do not wait for you to run the app. Malicious repos commonly hide payloads in `.vscode/tasks.json` (`"runOptions": { "runOn": "folderOpen" }`), `.vscode/settings.json` (hijacking `typescript.tsdk`, `eslint.nodePath`, or `terminal.integrated.env.*`), `.envrc` (`direnv`), `.npmrc`, `.husky/` hooks, or `git clone --recurse-submodules`. Keep VS Code **Workspace Trust** enabled and stay in **Restricted Mode** while reading unfamiliar code.

---

## Verify It in 60 Seconds (Static Inspection Before Opening or Installing)

Before you trust a workspace in VS Code/Cursor or run `npm install`, run a quick static check from your terminal (and never pass `--recurse-submodules` when cloning an untrusted repo):

```bash
# 1. Check package.json lifecycle hooks (preinstall / postinstall / prepare)
#    and look for unfamiliar, git-URL, or tarball dependencies before installing
jq '{scripts, dependencies, devDependencies}' package.json

# 2. Read IDE and Dev Container configs BEFORE opening the folder in VS Code/Cursor
#    (watch for "runOn": "folderOpen", custom tsserver/eslint paths, or initializeCommand)
cat .vscode/tasks.json .vscode/settings.json .devcontainer/devcontainer.json 2>/dev/null

# 3. Spot hidden auto-exec files (custom npm registries, direnv scripts, or git hooks)
ls -la .npmrc .envrc .husky .cursor .git/hooks 2>/dev/null
```

If you spot base64 blobs, `curl ... | sh`, `eval(Buffer.from(...))`, obfuscated one-liners hidden past column 200 of a JS/JSON file, or an `initializeCommand` in `.devcontainer/devcontainer.json`, delete the directory immediately and treat the recruiter/source as compromised.

### Key Takeaway for Day 08

Treat every take-home assignment, external PoC, and unfamiliar repository as hostile until proven otherwise. Never run untrusted code on your primary work laptop: inspect `package.json`, `.vscode/*`, and `.devcontainer/*` statically first, and execute only inside a disposable container or VM with zero access to your host `$HOME`.

---

## References

### Documentation
- [VS Code Docs: Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)
- [Docker Docs: Runtime Privilege and Linux Capabilities](https://docs.docker.com/engine/containers/run/#runtime-privilege-and-linux-capabilities)
- [Dev Containers Spec: `devcontainer.json` Reference (`initializeCommand`)](https://containers.dev/implementors/json_reference/)

### Real-World Incident
- [Palo Alto Unit 42: Contagious Interview (BeaverTail & InvisibleFerret)](https://unit42.paloaltonetworks.com/two-campaigns-by-north-korea-bad-actors-target-job-hunters/) — Technical breakdown of North Korean fake-recruiter coding assignments targeting software engineers to harvest credentials, browser data, and developer environments.
