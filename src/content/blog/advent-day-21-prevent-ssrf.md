---
title: "Validate Outbound URLs to Kill SSRF"
description: "Any backend endpoint that fetches a user-supplied URL (webhooks, avatar importers, link previews, PDF generators) can be abused to query internal services or cloud metadata (169.254.169.254). Pin resolved IPs at connect time to stop SSRF and DNS rebinding."
pubDate: 2026-12-21
tags: ["security", "backend", "nodejs", "ssrf"]
series: "advent-2026"
adventDay: 21
draft: false
socialSummary: |
  Any backend endpoint that fetches a user-supplied URL (webhooks, link previews, avatar imports) is one unvalidated `fetch()` away from exposing cloud metadata (`169.254.169.254`) or internal services.

  Checking `!url.includes('localhost')`, or even running `dns.lookup()` before calling `fetch()`, won't stop DNS rebinding unless you pin the validated IP at socket-connect time.

  Day 21/24 of the 2026 DevSec Advent Calendar: killing SSRF and DNS rebinding in Node.js & TypeScript.
---

Almost every modern web application has at least one feature where the backend fetches a URL provided by a user:

- Webhook test endpoints (`POST /api/webhooks/test`)
- Link preview / OpenGraph unfurlers
- *"Import avatar from URL"*
- HTML-to-PDF or screenshot generators ([Day 22](/blog/advent-day-22-headless-chromium-containers))

If your backend passes that user-supplied URL straight into `fetch(userUrl)` or `axios.get(userUrl)`, you have a textbook **Server-Side Request Forgery (SSRF)** vulnerability.

> **Real-World Receipt:** SSRF against cloud Instance Metadata Services (`169.254.169.254`) has powered some of the most expensive cloud breaches on record (from Capital One's AWS IAM credential theft to recurring webhook and PDF-renderer compromises), turning a single unvalidated outbound HTTP request into full cloud account compromise.

---

## Why Naive String Checks (and Separate `dns.lookup()` Calls) Fail

Attackers trivially bypass `!url.includes('127.0.0.1')` and separate pre-flight DNS checks using:

- **Alternate IP Encodings:** `http://2130706433/`, `http://0x7f000001/`, or IPv4-mapped IPv6 (`http://[::ffff:169.254.169.254]/`, which `URL` normalizes to hex `[::ffff:a9fe:a9fe]`).
- **HTTP `302` Open Redirects:** Passing an allowed public URL that responds with `302 Found -> Location: http://169.254.169.254/...`.
- **DNS Rebinding (TOCTOU):** If you call `dns.lookup(host)` first and then call `fetch(url)`, `fetch()` performs a **second** DNS lookup. An attacker running a 0-second TTL DNS server returns a public IP on lookup #1 and `169.254.169.254` on lookup #2.

---

## Hardened, DNS-Rebinding-Safe SSRF Guard in Node.js

To defeat DNS rebinding, validate every resolved IP **inside the HTTP client's socket `lookup` hook** so the exact IP you validated is the exact IP `fetch()` connects to, while blocking redirects (`redirect: 'error'`) and setting strict timeouts:

```typescript
import dns from 'node:dns';
import net from 'node:net';
import { Agent } from 'undici';

function isBlockedIPv4(ip: string): boolean {
  const [a, b] = ip.split('.').map(Number);
  return (
    a === 0 || // 0.0.0.0/8 ("this" network)
    a === 10 || // 10.0.0.0/8 (Private RFC1918)
    a === 127 || // 127.0.0.0/8 (Loopback)
    (a === 100 && b >= 64 && b <= 127) || // 100.64.0.0/10 (CGNAT / Tailscale)
    (a === 169 && b === 254) || // 169.254.0.0/16 (Cloud Metadata / Link-local)
    (a === 172 && b >= 16 && b <= 31) || // 172.16.0.0/12 (Private RFC1918)
    (a === 192 && b === 0) || // 192.0.0.0/24 (IETF Protocol Assignments)
    (a === 192 && b === 168) || // 192.168.0.0/16 (Private RFC1918)
    (a === 198 && (b === 18 || b === 19)) || // 198.18.0.0/15 (Benchmarking)
    a >= 224 // 224.0.0.0/4 Multicast & 240.0.0.0/4 Reserved
  );
}

function extractMappedIPv4(ipv6: string): string | null {
  const lower = ipv6.toLowerCase();
  // Dotted form: ::ffff:127.0.0.1
  if (lower.startsWith('::ffff:') && net.isIPv4(lower.slice(7))) {
    return lower.slice(7);
  }
  // Canonical hex form: ::ffff:7f00:1 or ::ffff:a9fe:a9fe
  const hexMatch = lower.match(/^::ffff:([0-9a-f]{1,4}):([0-9a-f]{1,4})$/);
  if (hexMatch) {
    const hi = parseInt(hexMatch[1], 16);
    const lo = parseInt(hexMatch[2], 16);
    return `${(hi >> 8) & 0xff}.${hi & 0xff}.${(lo >> 8) & 0xff}.${lo & 0xff}`;
  }
  return null;
}

export function isPrivateOrReservedIp(rawIp: string): boolean {
  const ip = rawIp.replace(/^\[|\]$/g, '').split('%')[0];
  if (net.isIPv4(ip)) return isBlockedIPv4(ip);
  if (net.isIPv6(ip)) {
    const mapped = extractMappedIPv4(ip);
    if (mapped) return isBlockedIPv4(mapped);
    const lower = ip.toLowerCase();
    return (
      lower === '::1' ||
      lower === '::' ||
      lower.startsWith('64:ff9b:') || // 64:ff9b::/96 NAT64 well-known prefix
      /^fe[89ab][0-9a-f]:/.test(lower) || // fe80::/10 Link-local
      lower.startsWith('fc') || // fc00::/7 Unique local
      lower.startsWith('fd') ||
      lower.startsWith('ff') // ff00::/8 Multicast
    );
  }
  return true; // Fail closed on unparseable addresses
}

// Validate resolved IPs inside undici's lookup hook so fetch() cannot re-resolve (blocks DNS rebinding)
const ssrfSafeDispatcher = new Agent({
  connect: {
    lookup(hostname, options, callback) {
      dns.lookup(hostname, { ...options, all: true }, (err, addresses) => {
        if (err) return callback(err, []);
        if (!addresses.length) return callback(new Error('DNS lookup returned no records'), []);
        for (const entry of addresses) {
          if (isPrivateOrReservedIp(entry.address)) {
            return callback(new Error(`Blocked SSRF target IP: ${entry.address}`), []);
          }
        }
        return callback(null, addresses);
      });
    },
  },
});

export async function safeOutboundFetch(rawUrl: string): Promise<Response> {
  const parsed = new URL(rawUrl);
  if (parsed.protocol !== 'https:') {
    throw new Error('Only HTTPS outbound requests are permitted');
  }
  if (parsed.username || parsed.password) {
    throw new Error('Embedded URL credentials are not permitted');
  }

  return fetch(parsed, {
    redirect: 'error', // Never blindly follow 301/302 redirects to internal hosts
    signal: AbortSignal.timeout(5_000),
    // @ts-expect-error undici dispatcher supported natively in Node.js fetch
    dispatcher: ssrfSafeDispatcher,
  });
}
```

> **Defense-in-Depth:** Pair a battle-tested IP range parser (such as `ipaddr.js`) with **AWS IMDSv2** (`HttpTokens: required`) and network-level egress controls (Kubernetes `NetworkPolicy` or a dedicated outbound proxy) so your security never relies on application code alone.

---

## Three Real-World SSRF Traps

1. **Validating `dns.lookup()` Before `fetch()` Leaves DNS Rebinding Open:** Calling `dns.lookup(host)` in one line and `fetch(url)` on the next creates a classic time-of-check to time-of-use (TOCTOU) race. Always bind validation inside the HTTP client's `connect.lookup` hook so the socket connects strictly to the verified IP.
2. **Allowing Automatic Redirects Bypasses Hostname Allowlists:** Even if you only allow `https://webhooks.partner.com`, an open redirect on that domain (`302 -> http://169.254.169.254/latest/meta-data/`) breaks straight into internal networks if `redirect: 'follow'` is enabled. Use `redirect: 'error'` (or manually validate every hop up to a small max count).
3. **Forgetting IPv6, NAT64, and Cloud Metadata Equivalents:** Blocking `127.0.0.1` and `169.254.169.254` is not enough when IPv6 (`[::1]`, `[::ffff:a9fe:a9fe]`, NAT64 `64:ff9b::`), GCP metadata (`metadata.google.internal`), or internal cluster DNS (`*.svc.cluster.local`) resolves to private ranges. Always validate resolved IPs, never raw strings.

---

## Verify It in 60 Seconds

Run your outbound URL fetcher against the classic SSRF bypass probes. Every single probe must throw or be rejected:

```typescript
// Unit test probes: every call to safeOutboundFetch(url) MUST reject
const SSRF_PROBES = [
  'http://169.254.169.254/latest/meta-data/', // Plaintext AWS/GCP/Azure metadata
  'https://[::ffff:169.254.169.254]/',        // Dotted IPv4-mapped IPv6
  'https://[::ffff:7f00:1]/',                 // Hex-normalized IPv4-mapped loopback
  'https://2130706433/',                      // Decimal integer encoding for 127.0.0.1
  'https://localtest.me/',                    // Public DNS record resolving to 127.0.0.1
];
```

### Key Takeaway for Day 21

Never call `fetch(userProvidedUrl)` directly, and never rely on a separate pre-flight `dns.lookup()` that stays open to DNS rebinding. Validate every resolved IP inside the HTTP client's socket `lookup` hook, handle IPv4-mapped IPv6 addresses, set `redirect: 'error'`, and enforce IMDSv2 plus egress firewalling.

---

## References

- [OWASP Server-Side Request Forgery (SSRF) Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [AWS EC2 Docs: Configure Instance Metadata Service Version 2 (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
