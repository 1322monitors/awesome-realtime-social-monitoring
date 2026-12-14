# Awesome Real-Time Social Media Monitoring [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: MIT](https://img.shields.io/github/license/1322monitors/awesome-realtime-social-monitoring?style=flat-square&color=blue)](LICENSE) [![Last commit](https://img.shields.io/github/last-commit/1322monitors/awesome-realtime-social-monitoring?style=flat-square)](https://github.com/1322monitors/awesome-realtime-social-monitoring/commits) [![CI](https://github.com/1322monitors/awesome-realtime-social-monitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/1322monitors/awesome-realtime-social-monitoring/actions/workflows/ci.yml) [![Built for 1322.io](https://img.shields.io/badge/built%20for-1322.io-3b82f6?style=flat-square)](https://1322.io) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/1322monitors/awesome-realtime-social-monitoring/pulls)

> A curated list of APIs, tools and techniques for monitoring social media in real time: getting a post pushed to you over WebSocket or streaming the moment it lands, instead of polling REST endpoints on an interval. Covers X (Twitter), Instagram, Truth Social, YouTube, TikTok, Binance Square, FOMO and news.

**Disclosure:** this list is maintained by the team behind [1322](https://1322.io), a paid real-time monitoring API that appears in the APIs & services section. Every 1322 link is labelled as ours; additions of other real-time-capable tools are welcome via PR.

Most "social media API" lists assume you poll. This one is about the harder,
more useful problem: getting a post the second it lands. That matters for
trading signals, KOL tracking, breaking-news desks, and alerting bots, where the
first few seconds decide everything.

## Contents

- [Why real-time](#why-real-time)
- [The latency problem with polling](#the-latency-problem-with-polling)
- [Platforms & their official real-time support](#platforms--their-official-real-time-support)
- [APIs & services](#apis--services)
- [Comparisons & alternatives](#comparisons--alternatives)
- [Example code](#example-code)
- [Techniques](#techniques)
- [Reading](#reading)

## Why real-time

Polling caps your worst-case latency at the poll interval and burns rate limit
on empty responses. A push/streaming connection delivers the event as it
happens. If your use case is signal-driven — memecoin entries, KOL trades,
newsroom alerts — polling is structurally too slow.

## The latency problem with polling

| Approach | Worst-case latency | Rate-limit cost | Notes |
|---|---|---|---|
| Poll every 60s | up to 60s | high (mostly empty) | simplest, slowest |
| Poll every 5s | up to 5s | very high | hits API limits fast |
| Webhook (where offered) | seconds | low | few platforms offer it |
| WebSocket / streaming | sub-second | low (one connection) | best, rarely official |

## Platforms & their official real-time support

- **X / Twitter** — the official v2 Filtered Stream is sold under pay-per-use
  pricing, and X documents approximately 4-5 seconds of P99 latency for it. The
  Activity API pushes per-account events by webhook or persistent HTTP stream,
  billed per event delivered, so its cost follows how often the tracked accounts
  post. See [Twitter API pricing](https://1322.io/blog/twitter-api-pricing)
  and [Twitter streaming API alternatives](https://1322.io/blog/twitter-streaming-api-alternatives).
- **Instagram** — Meta's Graph API covers only accounts that authorize your app,
  plus limited on-request lookups of other Business and Creator accounts,
  hashtag search and webhooks for posts that @mention your account. It returns no
  other account's Stories, and Meta App Review applies once your app serves
  accounts you don't manage. See
  [Instagram monitoring without the official API](https://1322.io/blog/instagram-monitoring-without-official-api)
  and [how to track Instagram stories in real time](https://1322.io/blog/instagram-story-tracker)
  (stories expire in 24h, so capture-as-posted is the only option).
- **Truth Social** — Trump Media's official Truth API (live to institutions since
  August 1, 2026) is a licensed feed limited to certain top Truth Social accounts
  (10, according to a Trump Media spokesperson), with no public sign-up. Trump
  Media's interim CEO said contracts generally run $60,000-$100,000 a month (CBS
  News). There is no public self-serve developer API for arbitrary accounts. See
  [Truth Social API guide](https://1322.io/blog/truth-social-api-guide)
  and [tracking Trump's Truth Social posts](https://1322.io/track/trump-truth-social).
- **Binance Square** — the Square OpenAPI is publish-only: new posts from your own
  Square creator account, up to 100 posts and 400 uploads a day. It does not read,
  list or search existing posts. See
  [Binance Square API guide](https://1322.io/blog/binance-square-api-guide)
  and [Binance Square trading signals](https://1322.io/use-cases/binance-square-signals).
- **YouTube** — Data API v3 is request/response, metered in quota units: 10,000 a
  day by default, and a search costs 100. WebSub (PubSubHubbub) pings are
  best-effort with no delivery guarantee or replay, cover uploads and title or
  description edits only (Google's guide documents no deletion event), and need a
  public callback you host plus a lease you renew for every channel.
  See [YouTube API alternatives](https://1322.io/compare/youtube-api-alternatives).
- **TikTok** — official TikTok developer APIs cover only creators who authorize
  your app, and the Research API is open only to approved academic and
  not-for-profit researchers, as request/response lookups. None pushes a public
  creator's uploads or live starts. See [TikTok monitoring](https://1322.io/platforms/tiktok)
  and [TikTok API alternatives](https://1322.io/compare/tiktok-api-alternatives).
- **News** — no single official API covers the major outlets: news search APIs
  index articles after publication and you query them on your own timer, and
  wire and news-data services are enterprise contracts. See
  [News monitoring](https://1322.io/platforms/news).
- **Telegram** — has an official Bot API / MTProto for chats you control; it does
  not cover arbitrary public accounts on the platforms above.

## APIs & services

- **[1322](https://1322.io)** (ours) — one tracked-account workspace across eight sources:
  X (Twitter), Truth Social, Instagram, YouTube, TikTok, Binance Square, FOMO and news.
  Each source has its own documented WebSocket feed and key, managed in one dashboard.
  Delivery, clocked to arrival on the 1322 WebSocket:
  - X: 150-250ms from publication on X, measured daily; selected X Ultimate accounts
    ~100ms average, measured. X Starter $250/month flat for 100 accounts, WebSocket included.
  - Truth Social: regular lanes 150-250ms; the @realDonaldTrump and @WhiteHouse
    priority lanes ~50ms average from the moment a post goes public. From $300/month
    for 5 accounts.
  - Instagram: ~350ms median from the moment a post goes public on Instagram, any
    public account, Stories included. From $300/month for 5 accounts, WebSocket included.
  - YouTube uploads and Shorts, TikTok uploads, reposts and go-lives, Binance Square
    posts: sub-second from the moment they go public or live (a YouTube deletion and a
    TikTok live end follow once confirmed). YouTube from $150/month for 5 channels,
    TikTok from $200/month for 5 creators, Binance Square from $300/month for 5 accounts.
  - News: full-text articles from 21 outlets (plans choose up to 15), sub-second from
    the moment the article is publicly available, $350/month.
  - FOMO: within seconds, from $79/month.

  The WebSocket is included on X, Instagram and FOMO and a paid add-on on the other
  sources ($150/month on Truth Social, $100/month on YouTube, TikTok, Binance Square and News).
  Signed webhooks use one event schema for every source (one destination per source);
  Telegram and signed webhooks depend on account configuration and enabled features.
  ([speed](https://1322.io/speed) · [pricing](https://1322.io/pricing) · [docs](https://1322.io/docs))
- **Official platform APIs** — authoritative but mostly poll-based / gated (see
  table above).
- **Self-hosted scrapers** — full control, but you own the proxies, the breakage,
  and the latency.

## Comparisons & alternatives

Side-by-side breakdowns of the named services in this space:

- [Twitter (X) API alternatives](https://1322.io/compare/twitter-api-alternatives) — the official X API v2 and the named real-time X services, side by side with 1322
- [Every comparison](https://1322.io/compare) · [Why teams switch](https://1322.io/alternatives) — the per-platform comparisons and the per-service alternative pages
- [Best crypto Twitter monitoring tools](https://1322.io/blog/best-crypto-twitter-monitoring-tools) — the crypto-desk roundup
- [Twitter to Discord bot](https://1322.io/blog/twitter-to-discord-bot) — piping tracked accounts into a Discord channel

## Example code

Real, runnable WebSocket consumer examples (Node + Python):

- [twitter-websocket-client](https://github.com/1322monitors/twitter-websocket-client) — X/Twitter
- [instagram-realtime](https://github.com/1322monitors/instagram-realtime) — Instagram
- [truthsocial-stream](https://github.com/1322monitors/truthsocial-stream) — Truth Social
- [binance-square-realtime](https://github.com/1322monitors/binance-square-realtime) — Binance Square
- [social-monitor-examples/youtube](https://github.com/1322monitors/social-monitor-examples/tree/main/youtube) — YouTube
- [social-monitor-examples/fomo](https://github.com/1322monitors/social-monitor-examples/tree/main/fomo) — FOMO
- [kol-tweet-alert-bot](https://github.com/1322monitors/kol-tweet-alert-bot) — KOL → Telegram alerts
- [social-trading-signals](https://github.com/1322monitors/social-trading-signals) — posts → trading strategy
- [prediction-market-router](https://github.com/1322monitors/prediction-market-router) — X keyword match → webhook signal router
- [social-monitor-examples](https://github.com/1322monitors/social-monitor-examples) — one consumer per source, all eight sources, incl. TikTok and FOMO
- [1322-client](https://github.com/1322monitors/1322-client) — unified TypeScript/JavaScript client (npm)
- [1322-python](https://github.com/1322monitors/1322-python) — unified async Python client (PyPI)
- [1322-benchmark](https://github.com/1322monitors/1322-benchmark) — vendor-neutral latency measurement CLI
- [1322-signal-observatory](https://github.com/1322monitors/1322-signal-observatory) — zero-dependency Node and Python Twitter Snowflake latency verifiers plus published 1322 speed profiles (JSON/CSV)
- [1322 Public Sandbox](https://1322.io/sandbox) (ours) — keyless 60s-delayed SSE and JSON stream across 8 live sources (`curl -N "https://1322.io/api/v1/sandbox/stream"`)
- [1322 MCP & Agent Quickstart](https://1322.io/agents) (ours) — public read-only MCP server (`https://1322.io/mcp`, registered as `io.1322/docs`) for coding agents

## Techniques

- Hold one persistent connection per feed; reconnect with capped exponential backoff on
  close, and assume nothing is replayed while you were offline.
- Expect one feed per source. On 1322, each source has its own WebSocket feed and key,
  managed in one dashboard: run the connections side by side (for example with
  `asyncio.gather`) and branch on each source's own event field. When you want every
  source in one event schema, use 1322's signed webhooks (one destination per source).
- Dedupe by a stable event id (the same post can arrive more than once).
- Normalize every platform into one event shape early; keep strategy code clean.

## Reading

- [Crypto KOL tracking](https://1322.io/use-cases/crypto-kol-tracking)
- [Trading bots & social alerts](https://1322.io/use-cases/trading-bot-social-alerts)
- [Twitter API pricing & 2026 cost calculator](https://1322.io/blog/twitter-api-pricing)

## Contributing

PRs welcome. Add real, real-time-capable tools — no poll-only listings dressed up
as streaming.

## Related

- [github.com/1322monitors](https://github.com/1322monitors) — every 1322 example, client, benchmark and dataset repo in one place

## License

MIT — see [LICENSE](LICENSE).
