---
name: agentx-microservices
description: Use when an agent needs web/site/crypto/Polymarket/email/FX data as a one-off paid call — agentx.sale sells pay-per-call x402 micro-services (USDC on Base + Polygon + Solana). Load for any "get me <data> now" task without API keys.
---

# agentx.sale micro-services (x402 pay-per-call)

Every call: HTTP GET or POST to the route -> 402 challenge -> sign a USDC transferWithAuthorization -> retry with X-PAYMENT -> JSON result in the same request. No signup, no API key. Prices $0 - $4.

## Quick examples

```
curl https://agentx.sale/x402/health          # free: live health + service count
curl https://agentx.sale/x402/catalogue       # free: every endpoint + price
```

## All endpoints

- GET https://agentx.sale/x402/weather?city=<city>: Live current weather for any city ($0.01)
- GET https://agentx.sale/x402/site-health?host=<domain>: DNS, TLS certificate, HTTP status + latency snapshot ($0.01)
- GET https://agentx.sale/x402/secscore?url=<https-url>: Security Headers Check: CSP, HSTS, framing, cookies, TLS — score 0–10 plus top fixes ($0.01)
- GET https://agentx.sale/x402/x402-check?url=<https-url>: x402 Doctor: is a URL a valid agent-payable paid resource? (v1+v2 spec check, grade, verdict) ($0.01)
- GET https://agentx.sale/x402/seo-audit?host=<domain>: Rules-based SEO + agent-readiness audit with score and findings ($0.1)
- GET https://agentx.sale/x402/agent-card?host=<domain>: Site Agent-Readiness Verdict Card: discovery files, TLS, headers, AI-crawler policy, shareable card ($0.01)
- GET https://agentx.sale/x402/protocol-lint?url=<domain>: A2A / MCP protocol card lint with drop-in patched JSON fixes ($0.01)
- GET https://agentx.sale/x402/crawler-policy?host=<domain>: TLS + security headers + AI-crawler policy matrix card ($0.01)
- GET https://agentx.sale/x402/webmcp-check?host=<domain>: WebMCP compatibility check: what an agent sees on your site's tool surface, per-tool findings and the agent-ready verdict. Fix available via webmcp-upgrade ($0.1)
- GET https://agentx.sale/x402/kevcheck?software=<name>&version=<x.y.z>: CISA Known Exploited Vulnerabilities + NVD check for a software name and version. Output includes kev.versionConfidence (high|uncertain) and may downgrade ACTIVELY EXPLOITED to POSSIBLE MATCH — verify affected versions ($0.1)
- GET https://agentx.sale/x402/crypto-ticker?assets=<symbols>: Live USD price + 24h move for up to 10 tokens (e.g. btc,eth) ($0.01)
- GET https://agentx.sale/x402/fear-greed: Crypto Fear & Greed Index with the last 7 days of history ($0.01)
- GET https://agentx.sale/x402/gas-check?chain=<base|ethereum|...>: Live gas price on six chains with USD cost of a token transfer ($0.01)
- GET https://agentx.sale/x402/polymarket-trending?limit=<n>: Top open Polymarket prediction markets by 24h volume with live YES prices ($0.01)
- GET https://agentx.sale/x402/polymarket-odds?q=<topic>: Live YES/NO odds for any named Polymarket market ($0.01)
- GET https://agentx.sale/x402/polymarket-book?q=<topic>: Polymarket order book: bid/ask, spread and USD depth for both outcomes ($0.01)
- GET https://agentx.sale/x402/polymarket-history?q=<topic>&days=<n>: Polymarket YES-price series (1-90 days) with change and high/low ($0.01)
- GET https://agentx.sale/x402/polymarket-resolution?q=<topic>: Did a Polymarket market resolve, which outcome won, resolution source ($0.01)
- GET https://agentx.sale/x402/polymarket-arb?limit=<n>: Arb scan: flags markets where YES+NO asks sum under $1.00 ($0.01)
- GET https://agentx.sale/x402/email-check?q=<domain>: Email deliverability: MX, SPF, DMARC for a domain, with outreach verdict ($0.01)
- GET https://agentx.sale/x402/fx-rates?base=<cc>&symbols=<cc,cc>: ECB reference FX rates for any fiat pair ($0.01)
- GET https://agentx.sale/x402/btc-fees: Bitcoin fee forecast: sat/vB for next block, 30 min, 1 hour, economy ($0.01)
- GET https://agentx.sale/x402/youtube-search?q=<query>&limit=<n>&filter=<video|channel>: YouTube search: up to 20 results with title, channel, views, publish age and thumbnails. filter=channel returns channels with subscriber counts ($0.01)
- GET https://agentx.sale/x402/youtube-video?url=<video-url-or-id>: YouTube video metadata: title, channel, view count, length, description and thumbnail for any video ($0.01)
- GET https://agentx.sale/x402/youtube-channel?id=<channel-url-or-@handle-or-UCid>: Latest 15 videos for a YouTube channel with titles, dates, view and like counts (official feed, keyless) ($0.01)
- GET https://agentx.sale/x402/youtube-transcript?url=<video-url>&lang=<code>: Full transcript of any YouTube video with timestamps and plainText: manual or auto captions, 21+ languages, en default ($0.02)
- GET https://agentx.sale/x402/ats-jobs?platform=<greenhouse|lever>&company=<slug>&query=<text>&limit=<n>: Company job listings from Greenhouse or Lever: titles, locations, departments, salary ranges (lever), with query/location/department filters ($0.01)
- GET https://agentx.sale/x402/podcast-lookup?feed=<rss-url-or-apple-id>&limit=<n>: FREE podcast discovery: show metadata + episode list (titles, dates, durations, audio urls, hasTranscript flags) from any RSS feed or Apple Podcasts id ($0)
- GET https://agentx.sale/x402/podcast-transcript?feed=<rss-url-or-apple-id>&index=<n>&episode=<guid-or-title>&format=<text|vtt|json>: Full transcript of a podcast episode with published transcript tags (deterministic, keyless; check hasTranscript on podcast-lookup) ($0.02)
- GET https://agentx.sale/x402/ats-job?platform=<greenhouse|lever>&company=<slug>&id=<job-id>: Full job detail from Greenhouse or Lever by id or hosted job URL: title, location, employment and the complete description ($0.01)
- POST https://agentx.sale/x402/webmcp-upgrade: WebMCP upgrade order: fetch + journey analysis + generated webmcp.js tool file (syntax-validated) delivered inline or via free job poller ($4)
- POST https://agentx.sale/x402/classify: AI topic classification of supplied text: free-form or caller label set, confidence + rationale ($1.75)
- POST https://agentx.sale/x402/keywords: AI keyword extraction: top salient keywords/phrases with scores, language detected ($0.9)
- GET https://agentx.sale/x402/gtm-roast?url=<https-url>: Landing Page Roast: a marketing legend names the one flaw costing you money, what it costs, and the fix — score, verdict, plain text ($0.01)
- POST https://agentx.sale/x402/gtm-roast: Landing Page Roast via POST JSON {url} — one flaw, what it costs, the fix, in plain text ($0.01)
- GET https://agentx.sale/x402/browser-fetch?url=<https-url>&onlyMainContent=<bool>: Browser fetch (Firecrawl): clean markdown, title and HTTP status for any public page, including JavaScript-rendered sites plain fetching cannot read. One call is one page ($0.1)

## Notes for agents
- Three payment rails in one 402: x402 (PAYMENT-REQUIRED header), the IETF Machine Payments Protocol (WWW-Authenticate: Payment challenge; Authorization: Payment credentials; Payment-Receipt back), and Stripe cards on $1+ routes (method "stripe"). ERC-8004 on-chain identity: agentId 1135219 on Base.
- Unpaid request returns 402; the challenge carries payment requirements.
- Long jobs (webmcp-upgrade, gtm-roast, classify) return a job id you poll at /x402/jobs/<id> (free).
- LLM-backed endpoints only run while the "textServices" flag in /x402/health is true.
- ERC-8004 identity: base:1135219. On-chain registry 0x8004A169FB4a3325136EB29fA0ceB6D2e539a432.

## Install as a Claude Code skill

```bash
mkdir -p ~/.claude/skills/agentx-microservices && \
  curl -fsSL https://agentx.sale/skill.md -o ~/.claude/skills/agentx-microservices/SKILL.md
```
