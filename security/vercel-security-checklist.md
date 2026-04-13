# Vercel + Next.js Security Checklist

A practical security checklist for modern web apps (especially Web3/trading apps). Use this as a pre-flight list before shipping and as a weekly maintenance guide.

## 0) Mindset (Before You Ship)

- Decide custody: non-custodial only (preferred) vs. any custodial features. If any custodial: you need KYC/AML, money-transmitter counsel, and full key-management controls.
- Threat model (quick STRIDE): user funds, private data, contract integrity, quote/oracle manipulation, MEV, phishing, supply chain.
- Kill switch: define what disables trading UI and contract interactions (feature flag + banner + route middleware).

## 1) Vercel Config Hardening

- Env vars: keep all secrets in Project → Settings → Environment Variables (never in git). Use separate vars for `development` | `preview` | `production`.
- Least privilege: separate projects for staging vs prod; unique API keys per env; rotate quarterly.
- Build isolation: lock Node version, use `npm ci` or `pnpm install --frozen-lockfile` for deterministic deps.
- Protect previews: password-protect preview deploys or restrict by org SSO.
- Edge vs Node: keep secrets off the Edge Runtime if they must remain server-side (Edge is great for headers/rate-limit, not for crown-jewel secrets).
- Images: restrict `images.remotePatterns` to trusted hostnames only (avoid wildcards).
- Custom domains: enforce HTTPS only, HSTS (see headers below).

## 2) Next.js Headers / Middleware

Add strict security headers in `next.config.js` or middleware.

```ts
// middleware.ts
import { NextResponse } from "next/server";

export const config = { matcher: ["/((?!_next|static|api/health).*)"] };

export default function middleware(req: Request) {
  const res = NextResponse.next();

  // Basic hardening
  res.headers.set("X-Frame-Options", "DENY");
  res.headers.set("X-Content-Type-Options", "nosniff");
  res.headers.set("Referrer-Policy", "no-referrer");
  res.headers.set(
    "Permissions-Policy",
    "camera=(), microphone=(), geolocation=(), payment=()"
  );
  res.headers.set(
    "Strict-Transport-Security",
    "max-age=63072000; includeSubDomains; preload"
  );

  // CSP (tighten host lists for your app)
  res.headers.set(
    "Content-Security-Policy",
    [
      "default-src 'self'",
      "base-uri 'none'",
      "frame-ancestors 'none'",
      "img-src 'self' data: https:",
      "font-src 'self' https:",
      "style-src 'self' 'unsafe-inline' https:",
      "script-src 'self' 'strict-dynamic' 'nonce-{{RUNTIME_NONCE}}'",
      "connect-src 'self' https://*.yourrpc.com https://*.walletconnect.com wss://*.walletconnect.com",
      "object-src 'none'",
      "form-action 'self'"
    ].join("; ")
  );

  return res;
}
```

Notes:

- CSP nonces: generate a per-request nonce and inject on inline scripts only.
- No `target=_blank` without `rel`: enforce `rel="noopener noreferrer"`.
- Sanitize HTML: never render untrusted HTML; if you must, use a sanitizer (DOMPurify on client, `isomorphic-dompurify`).

## 3) API & Serverless (Vercel Functions)

- Auth: use SIWE (Sign-In With Ethereum) or similar.
- Nonce: fresh, single-use, short expiry; bind session to address + UA fingerprint.
- CSRF: if cookie-based sessions, add double-submit token or `SameSite=Strict` + CSRF header check.
- Rate limit: protect endpoints (quotes, order place, signatures). Consider Upstash Redis or your own Redis.
- Idempotency keys: for trade/place endpoints to avoid duplicates on retries.
- Input validation: Zod/Valibot schemas at the boundary; reject unknown fields.
- CORS: allow only your production domains.
- Webhooks: verify HMAC signatures, reject old timestamps (replay defense).
- Secrets never in client: RPC keys, analytics write keys, order routers → server-only.
- Logging: scrub PII/secrets before logging; log user address, route, status, latency, idempotency key, and signature hash (NOT raw sig).

## 4) Wallet & Key Handling (Critical)

- Never store private keys in browser, localStorage, your DB, or Edge. Period.
- Use EIP-1193 providers (MetaMask, Coinbase Wallet, WalletConnect v2).
- Use EIP-712 typed data for approvals; show a human-readable summary before signing.
- Chain-ID pinning: verify `chainId` for every tx/sign request; block unexpected networks.
- Session hygiene: WalletConnect short session TTL, explicit disconnect on logout.
- Front-run/MEV: provide a private tx path (Flashbots / MEV-aware relayers) for sizeable orders.
- Spend approvals: default to minimal allowance; surface “Revoke” UX and link to revoke.cash-style flows.
- Phishing safety: display the full contract name, address, verified status, and audit badge inline.

## 5) Trading & Price Integrity

- Slippage controls: sane defaults + explicit user override, clamp ranges, warn if > X%.
- Quote freshness: include server timestamp, `quoteId`, and max age; reject stale.
- Oracle sanity: cross-check from 2+ sources when feasible; detect outliers.
- Reorg handling: show pending state; confirm after N blocks (per chain).
- Idempotent order submit with server-side replay protection.
- Blocklists: deny known scam tokens/LPs; require checksummed addresses; optionally integrate trusted token lists.

## 6) Smart Contract Safety (If You Deploy Contracts)

- Audits (real ones).
- Timelock + multisig (Safe) for admin; no EOA god-mode.
- Pausable/guarded: emergency pause, per-function guards.
- Upgradeable? If yes: secure UUPS/proxy admin in multisig; document upgrade path.
- Events & indexing: emit clear events for monitoring, reconciliation, and dispute resolution.
- Test vectors: fuzzing, invariant tests, sandwich simulations, reentrancy tests.

## 7) Supply Chain & Build Security

- Pin deps with lockfile; turn on Dependabot (or Renovate).
- SCA & SAST: Snyk/GitHub Advanced Security; block builds on criticals.
- No `eval` / dynamic import from user input.
- Subresource integrity if loading third-party scripts (ideally don’t).
- Package provenance: prefer official orgs for `@walletconnect/*`, `ethers`, `viem`, `wagmi`; avoid random forks.

## 8) Data & Privacy

- No seed phrases anywhere. Never ask, never store.
- PII: store minimum; encrypt at rest; scrub logs/analytics.
- Cookies: `Secure`; `HttpOnly`; `SameSite=Strict` for session.
- GDPR/CCPA banners if tracking; allow opt-out.

## 9) Bot, Abuse & DDoS Controls

- Checkpoint: hCaptcha/Turnstile on high-risk flows (faucet, promotions, bonus rewards).
- IP + UA fingerprinting (privacy-respecting) to throttle abusive patterns.
- Static hardening: blocklist obvious scrapers at middleware; serve heavy endpoints behind cache where safe.

## 10) Observability & Incident Response

- Error tracking: Sentry on client + serverless; scrub secrets.
- Metrics: latency, error rate, rate-limit hits, order rejects, signature failures.
- On-call: pager rule + runbook (“How to pause trading,” “How to rotate keys,” “How to post a status notice”).
- Status page: public incident banner + discord/x broadcast copy templates.
- Backups: export env vars and database (if any) securely and test restore.

## 11) RPC & External Integrations

- Primary + fallback RPCs (different vendors); health-check and auto-failover.
- Do not leak RPC keys to client; proxy through serverless if the vendor bills by key.
- Webhooks: signed, timestamped, replay-proof; rotate secrets.

## 12) UX Defenses (Phishing & Fat-Finger)

- Human-readable tx previews (what, how much, to whom, risk notes).
- Checksum addresses; short-copy helpers; QR only for verified.
- “Large transfer” interlock: extra confirm if amount > user’s rolling median x N.
- Test mode: simulate on a fork or use a sandbox with pretend funds.

## 13) Compliance (If Any Custodial or Fiat)

- MSB legal counsel; KYC/AML provider; privacy policy + ToS that match reality.
- Geo-fencing where required; block sanctioned addresses/entities.

## 14) Pre-Launch Test Plan

- Automated tests: unit + e2e (Playwright) for connect, sign, approve, trade, revoke, pause.
- Security tests: XSS injection payloads across all inputs; CSRF check; SSRF on any fetchers; open redirect attempts.
- Load test: burst 5–10x expected RPS to serverless endpoints.
- Fire drill: exercise “pause trading” feature flag and incident comms.

## 15) Copy-Paste Snippets

### a) Zod Boundary Guard (API)

```ts
import { z } from "zod";

const PlaceOrderSchema = z.object({
  side: z.enum(["buy", "sell"]),
  base: z.string().regex(/^0x[a-fA-F0-9]{40}$/),
  quote: z.string().regex(/^0x[a-fA-F0-9]{40}$/),
  amount: z.string().regex(/^\d+(\.\d+)?$/),
  slippageBps: z.number().min(1).max(5000),
  idempotencyKey: z.string().uuid(),
});

export type PlaceOrder = z.infer<typeof PlaceOrderSchema>;
```

### b) Simple Redis Rate Limit (Upstash) for `/api/*`

```ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";
import { NextResponse } from "next/server";

const rl = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(60, "1 m"),
});

export async function middleware(req: Request) {
  if (new URL(req.url).pathname.startsWith("/api/")) {
    const ip = req.headers.get("x-forwarded-for")?.split(",")[0] ?? "unknown";
    const { success } = await rl.limit(`api:${ip}`);
    if (!success) return new Response("Too many requests", { status: 429 });
  }

  return NextResponse.next();
}
```

### c) SIWE Nonce + Verify (Outline)

Generate cryptographically random nonce (server) → store with expiry → user signs message → verify signature, `chainId`, and domain → issue short-lived session.

## 16) Weekly Maintenance

- Rotate API/webhook secrets.
- `npm audit` / Snyk scan and patch highs/criticals.
- Review logs for signature failures, unusual slippage, and rate-limit spikes.
- Re-verify token lists / blocklists.
- Run revoke-approvals education campaign inside the app.

## Bonus: Panic Plan Template

- Toggle `PAUSE_TRADING=true` (feature flag).
- Put red banner on all pages with incident ID + status link.
- Invalidate CDN for trading routes, keep read-only pages up.
- Post 3 updates: T+0, T+30m, T+2h with clear next checkpoint.
- Postmortem with concrete fixes and timelines.
