<p align="center">
  <img src="docs/assets/readme/banner.svg" width="100%" alt="Public Resource Pack: field notes for shipping in public: security checklists, architecture, marketing and design references">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/format-Markdown-ff4770?style=flat-square&labelColor=0b0d14" alt="Format: Markdown">
  <img src="https://img.shields.io/badge/files-10-ff4770?style=flat-square&labelColor=0b0d14" alt="Files: 10">
  <img src="https://img.shields.io/badge/topics-security%20%C2%B7%20architecture%20%C2%B7%20marketing%20%C2%B7%20design-ff4770?style=flat-square&labelColor=0b0d14" alt="Topics: security, architecture, marketing, design">
</p>

A curated set of developer-facing resources, checklists, and marketing notes, organized by topic for easy scanning and future expansion. The repo is designed to be GitHub-ready and safe to share publicly: every file is plain Markdown, there is nothing to install or build, and anything sensitive has been replaced with `[REDACTED]`.

<p align="center">
  <a href="#-whats-in-the-pack">Index</a> ·
  <a href="#-security-vercel--nextjs-hardening">Security</a> ·
  <a href="#-architecture-a-lightweight-saas-blueprint">Architecture</a> ·
  <a href="#-marketing-launch-notes-and-hashtag-sets">Marketing</a> ·
  <a href="#-design-palettes-links-and-symbols">Design</a> ·
  <a href="#-before-anything-goes-public">Publishing checklist</a>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/assets/readme/specimen-02-repo-tree.png" alt="Terminal capture of tree and wc -l in the repo, showing four topic folders, ten Markdown files and 591 lines in total"></td>
    <td width="50%"><img src="docs/assets/readme/specimen-01-secret-scan.png" alt="Terminal capture of the PUBLISHING_RULES quick-scan rg command run in the repo: 31 matches, all rule text or [REDACTED] placeholders"></td>
  </tr>
  <tr>
    <td><sub>◬ specimen 02 · the whole pack: four topic folders, ten files, 591 lines</sub></td>
    <td><sub>◬ specimen 01 · the quick secret scan: 31 hits, every one a rule, a checklist item or a <code>[REDACTED]</code> placeholder</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-01.svg" height="28" align="absmiddle" alt=""> What's in the pack

There is nothing to run. Clone the repo, or browse it on GitHub, and open the file you need.

```bash
gh repo clone builde7b0b/public-resource-pack
# or: git clone https://github.com/builde7b0b/public-resource-pack.git
```

| Topic | File | What it holds |
| --- | --- | --- |
| Security | [`security/vercel-security-checklist.md`](security/vercel-security-checklist.md) | Vercel + Next.js Security Checklist (230 lines) |
| Architecture | [`architecture/architecture-guidelines.md`](architecture/architecture-guidelines.md) | Recommended Architecture (Lightweight SaaS) |
| Marketing | [`marketing/marketing-saas.md`](marketing/marketing-saas.md) | Marketing: Infinimvp (SaaS) |
| Marketing | [`marketing/marketing-hashtags-softwareengineer.md`](marketing/marketing-hashtags-softwareengineer.md) | Software Engineer Hashtag Sets |
| Marketing | [`marketing/marketing-links.md`](marketing/marketing-links.md) | Marketing links: social image sizes, giveaway pickers, digital presenters |
| Design | [`design/go-to-colors.md`](design/go-to-colors.md) | Go-To Colors for Web Design |
| Design | [`design/links.md`](design/links.md) | Design links: formatters, colors, fonts, generative tools, conversions, audio |
| Design | [`design/symbols.md`](design/symbols.md) | Emoji / symbol sets for titles, bullets, headers and footers |
| Publishing | [`PUBLISHING_RULES.md`](PUBLISHING_RULES.md) | Publishing Rules (Sensitive Data Safety): the full checklist |

<sub>⟁ decoded from the file tree. <code>marketing-links.md</code>, <code>links.md</code> and <code>symbols.md</code> exist in the repo but were missing from the previous README index.</sub>

## <img src="docs/assets/readme/sigil-02.svg" height="28" align="absmiddle" alt=""> Security: Vercel + Next.js hardening

**Vercel + Next.js Security Checklist** · Path: [`security/vercel-security-checklist.md`](security/vercel-security-checklist.md)

The longest file in the pack. It is written for a Next.js app on Vercel that touches wallets and trading, so several sections are Web3-specific. Its sections, in order:

<details>
<summary>All 18 sections</summary>

0. Mindset (Before You Ship)
1. Vercel Config Hardening
2. Next.js Headers / Middleware
3. API & Serverless (Vercel Functions)
4. Wallet & Key Handling (Critical)
5. Trading & Price Integrity
6. Smart Contract Safety (If You Deploy Contracts)
7. Supply Chain & Build Security
8. Data & Privacy
9. Bot, Abuse & DDoS Controls
10. Observability & Incident Response
11. RPC & External Integrations
12. UX Defenses (Phishing & Fat-Finger)
13. Compliance (If Any Custodial or Fiat)
14. Pre-Launch Test Plan
15. Copy-Paste Snippets: (a) Zod boundary guard for an API, (b) simple Redis rate limit (Upstash) for `/api/*`, (c) SIWE nonce + verify outline
16. Weekly Maintenance
17. Bonus: Panic Plan Template

</details>

## <img src="docs/assets/readme/sigil-03.svg" height="28" align="absmiddle" alt=""> Architecture: a lightweight SaaS blueprint

**Recommended Architecture (Lightweight SaaS)** · Path: [`architecture/architecture-guidelines.md`](architecture/architecture-guidelines.md)

A short early-MVP plan in two parts:

- **Authentication flow:** one free analysis without signup, 6-digit email codes (via a service like Resend or SendGrid), session tokens and usage counters kept in `localStorage`, with no database at first.
- **Monetization:** freemium (1 free analysis, then pay-per-analysis or subscription), Stripe for payments, and email capture for later marketing.

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-04.svg" height="28" align="absmiddle" alt=""> Marketing: launch notes and hashtag sets

**Marketing: Infinimvp (SaaS)** · Path: [`marketing/marketing-saas.md`](marketing/marketing-saas.md)
Launch-listing notes: free directories (AngelList, BetaBound, BetaTesting, The Startup Pitch), paid listings (VentureBeat, Product Hunt, BetaList, Launching Next) with their logins sanitized to `[REDACTED]`, a LinkedIn Ads link, and a beta-pitch question template.

**Software Engineer Hashtag Sets** · Path: [`marketing/marketing-hashtags-softwareengineer.md`](marketing/marketing-hashtags-softwareengineer.md)
Nine ready-to-post hashtag bundles (Set A to Set I) for social content.

**Marketing links** · Path: [`marketing/marketing-links.md`](marketing/marketing-links.md)
A social media image-size guide, random name / giveaway pickers, and digital-presenter references.

## <img src="docs/assets/readme/sigil-05.svg" height="28" align="absmiddle" alt=""> Design: palettes, links and symbols

**Go-To Colors for Web Design** · Path: [`design/go-to-colors.md`](design/go-to-colors.md)
Eight two-color palettes and one three-color palette, each with its meaning and hex codes, drawn from a Tailor Brands article on logo color combinations.

**Design links** · Path: [`design/links.md`](design/links.md)
A raw link list grouped under colors, fonts and symbol generators, generative tools, conversions and audio.

**Symbols** · Path: [`design/symbols.md`](design/symbols.md)
Emoji combinations for titles, bullets, headers, footers and questions.

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-06.svg" height="28" align="absmiddle" alt=""> Before anything goes public

Rules I follow before any public push:

- Remove credentials, API keys, tokens, cookies, or session data.
- Replace any login details with `[REDACTED]`.
- Check for private URLs or invite links and sanitize if needed.
- Search for common secret patterns (`api_key`, `token`, `secret`, `password`, `bearer`).
- Confirm all files are safe to publish in a public repo.
- Commit in small, traceable steps with clear messages.

See [`PUBLISHING_RULES.md`](PUBLISHING_RULES.md) for the full checklist. It adds checks for customer data, private keys, seed phrases and wallet mnemonics, extends the pattern list with `apikey`, `private_key`, `mnemonic` and `seed`, and says never to push if any redaction is incomplete. Its quick scan (needs [ripgrep](https://github.com/BurntSushi/ripgrep)):

```bash
rg -n -i "api_key|apikey|token|secret|password|bearer|private_key|mnemonic|seed" .
```

Run against this repo it returns 31 lines. Each one is rule text, checklist advice, or a `[REDACTED]` placeholder (specimen 01 above), so expect matches: the scan is a prompt to read each hit, not a pass/fail test.

> [!WARNING]
> **Safety note.** Anything involving credentials, private links, or sensitive operational details should stay out of this repo. If you need a private version of any doc, keep it in a separate, non-public folder or repo.

<p align="center"><sub>⟁ end of transmission · builde7b0b</sub></p>
