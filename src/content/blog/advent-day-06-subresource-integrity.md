---
title: "Subresource Integrity (SRI) for Static CDNs"
description: "If you load a versioned script or stylesheet from a public CDN without an integrity=\"sha384-...\" hash and crossorigin=\"anonymous\", a CDN compromise turns into arbitrary code execution."
pubDate: 2026-12-06
tags: ["security", "frontend", "supply-chain"]
series: "advent-2026"
adventDay: 6
draft: false
socialSummary: |
  Since browsers partitioned HTTP caches by top-level origin, loading JS from public CDNs doesn't even give you shared cache hits anymore. It just adds a supply-chain failure point.

  If you must load a static script from a 3rd-party CDN, never ship it without Subresource Integrity (`integrity="sha384-..."` + `crossorigin="anonymous"`).

  Day 06/24 of the 2026 DevSec Advent Calendar: enforcing cryptographic integrity on external assets.
---

Loading a pinned library version like `https://cdn.jsdelivr.net/npm/library@1.4.2/dist/lib.min.js` feels immutable. After all, `1.4.2` is a fixed version number. What could go wrong?

If the third-party CDN itself is compromised, a BGP/DNS hijack occurs, or an attacker poisons the edge cache, the file served at that exact URL can be modified to include a credential skimmer. Every browser visiting your site will execute it without hesitation.

> **Real-World Receipts:** In the **BrowseAloud** compromise (2018), attackers modified a static third-party script to inject a cryptominer across thousands of public-sector sites, and in October 2024 compromised `@lottiefiles/lottie-player` releases (`2.0.5`–`2.0.7`) pushed wallet-draining pop-ups through public CDNs: static asset compromises where exact version pinning plus SRI stops execution cold. Even worse, the **polyfill.io** takeover (June 2024) weaponized a trusted `<script>` tag across 100,000+ sites, and because `polyfill.min.js` was generated dynamically per `User-Agent`, you could not even pin it with SRI (which is why self-hosting comes first).

---

## How Subresource Integrity (SRI) Protects Your Users

**Subresource Integrity (`integrity="sha384-..."`)** lets you give the browser a cryptographic hash of the exact bytes you expect a `<script>` or `<link rel="stylesheet">` tag to return.

Before executing a single byte of the downloaded file, the browser computes its SHA-384 (or SHA-512) digest and compares it against the `integrity` attribute. If a single character differs, **the browser refuses to execute the script**.

> **Where SRI Doesn't Apply:** SRI only works for *immutable, versioned* static files. Evergreen vendor tags (like Google Tag Manager or Optimizely) change bytes continuously and will break if pinned with SRI. Those scripts require strict `connect-src` ([Day 01](/blog/advent-day-01-csp-connect-src)) and sensitive route isolation ([Day 02](/blog/advent-day-02-isolate-sensitive-routes)).

---

## Generating and Enforcing SRI Hashes

### 1. Generate a SHA-384 Integrity Hash via CLI

Always pass `-fsSL` (`--fail --silent --show-error --location`) to `curl` so redirects are followed and a `404` error page is never silently hashed:

```bash
curl -fsSL https://cdn.jsdelivr.net/npm/html-to-image@1.11.11/dist/html-to-image.js \
  | openssl dgst -sha384 -binary \
  | openssl base64 -A \
  | awk '{print "sha384-"$0}'
```

### 2. Add `integrity` and `crossorigin="anonymous"` to Your HTML

```html
<!-- Always pair integrity="..." with crossorigin="anonymous" -->
<script
  src="https://cdn.jsdelivr.net/npm/html-to-image@1.11.11/dist/html-to-image.js"
  integrity="sha384-REPLACE_WITH_ACTUAL_BASE64_SHA384_DIGEST"
  crossorigin="anonymous"
  referrerpolicy="no-referrer"
></script>
```

> **Note:** Never omit `crossorigin="anonymous"`. Without it, the browser sends a `no-cors` request and receives an opaque response whose bytes SRI is forbidden to inspect, causing the browser to **block the script completely**. It also stops cookies from being sent to the CDN, which must respond with an `Access-Control-Allow-Origin` header.

### 3. Even Better: Self-Host Critical Assets

Whenever possible, bundle and self-host your JavaScript and font files under `'self'` rather than relying on public CDNs. Browser HTTP cache partitioning (keyed by top-level site across Chrome, Firefox, and Safari) eliminated the old "shared cross-site CDN cache hit" advantage, so loading from a public CDN now pays an extra DNS and TLS handshake with zero cross-site cache reuse.

---

## Three Real-World SRI Traps

1. **Google Fonts and `User-Agent`-Varying CSS:** Never add `integrity` to a `fonts.googleapis.com/css2?...` stylesheet. Google serves different CSS (`woff2` vs. `ttf` and different subset rules) depending on the visitor's `User-Agent` header, so a hash generated with `curl` or Chrome will break styling in Safari or Firefox. Self-host fonts instead (for example, via `@fontsource` or local `.woff2` files).
2. **SRI Only Covers the Top-Level File:** An `integrity` hash only verifies the exact file referenced by that `<script>` or `<link>` tag. If a CDN script dynamically appends another `<script>` tag or calls dynamic `import()`, or if a CDN stylesheet pulls extra files via `@import` or `url(...)`, the parent tag's hash does not verify those secondary requests. (Import map `integrity` metadata helps for ES modules, but bundling and self-hosting stays simpler.)
3. **Do Not Rely on CSP `require-sri-for`:** You will still see older guides recommending `Content-Security-Policy: require-sri-for script style;`. That directive was deprecated and removed from Chromium without ever shipping across major browsers. Enforce SRI with build-time plugins (`vite-plugin-sri` or `webpack-subresource-integrity`) or a CI check against your built HTML instead.

---

## Verify It in 60 Seconds

Check your built HTML for any external `<script>` or `<link>` tags missing `integrity` or `crossorigin`:

```javascript
// Run in Browser DevTools Console on your production page
[...document.querySelectorAll('script[src], link[rel="stylesheet"][href], link[rel="modulepreload"][href]')]
  .filter((el) => new URL(el.src || el.href).origin !== location.origin)
  .filter((el) => !el.integrity || (el.type !== 'module' && el.rel !== 'modulepreload' && !el.crossOrigin))
  .map((el) => ({ url: el.src || el.href, integrity: !!el.integrity, crossOrigin: el.crossOrigin }));
// Goal: [] (or only audited evergreen tags on non-sensitive routes)
```

### Key Takeaway for Day 06

Self-host critical dependencies under `'self'`. For any external static script or stylesheet you must load from a CDN, pin an immutable version and enforce `integrity="sha384-..."` with `crossorigin="anonymous"`.

---

## References

### Documentation
- [MDN: Subresource Integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)
- [W3C Specification: Subresource Integrity](https://www.w3.org/TR/sri/)
- [MDN: `<script type="importmap">` (`integrity` metadata)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap)
- [Chrome for Developers: Gaining Security and Privacy by Partitioning the Cache](https://developer.chrome.com/blog/http-cache-partitioning/)

### Real-World Incidents
- [Sansec Research: Polyfill.io Supply-Chain Attack (Jun 2024)](https://sansec.io/research/polyfill-supply-chain-attack) — Domain ownership transfer weaponizing `cdn.polyfill.io` across 100,000+ websites.
- [LottieFiles: Resolution of Security Incident With `@lottiefiles/lottie-player` (Oct 2024)](https://lottiefiles.com/blog/inside-lottiefiles/resolution-of-security-incident-with-lottiefiles-lottie-player-package) — Compromised npm versions (`2.0.5`–`2.0.7`) pulled via public CDNs injecting Web3 wallet-draining pop-ups.
- [Scott Helme: Protect Your Site From Cryptojacking With CSP + SRI (Feb 2018)](https://scotthelme.co.uk/protect-site-from-cryptojacking-csp-sri/) — Post-mortem of the BrowseAloud third-party script compromise that injected a cryptominer across thousands of government and public-sector websites.
