# 402.pub

[![GitHub Sponsors](https://img.shields.io/github/sponsors/TheCryptoDonkey?logo=githubsponsors&color=ea4aaa&label=Sponsor)](https://github.com/sponsors/TheCryptoDonkey)

**Nostr:** [`npub1mgvlrnf5hm9yf0n5mf9nqmvarhvxkc6remu5ec3vf8r0txqkuk7su0e7q2`](https://njump.me/npub1mgvlrnf5hm9yf0n5mf9nqmvarhvxkc6remu5ec3vf8r0txqkuk7su0e7q2)

**The open marketplace for paid APIs.** Discover services on Nostr, pay with L402, x402, or Cashu — no registry, no API keys, no gatekeepers.

**Needs:** A browser and any static file host. Connects to Nostr relays over WebSocket and fetches an external directory. No money, no account, no key.

[402.pub](https://402.pub/) is a live directory that streams [kind 31402](https://github.com/forgesworn/402-announce) service announcements from Nostr relays in real time. It also indexes external directories like [l402.directory](https://l402.directory/) so you get a single view of the entire L402 ecosystem.

![402.pub social preview](social-preview.png)

## Who is this for?

### I run an API

Gate any HTTP endpoint behind a paywall in a few lines of code. Announce it on Nostr and it appears here automatically.

```bash
npm i @forgesworn/toll-booth
```

- [toll-booth](https://github.com/forgesworn/toll-booth) — L402 paywall middleware for Express, Hono, or any HTTP framework
- [402-announce](https://github.com/forgesworn/402-announce) — publish your service on Nostr for decentralised discovery
- [toll-booth-announce](https://github.com/forgesworn/toll-booth-announce) — one-line bridge from your toll-booth config to Nostr

### I build agents

Give your AI agent a wallet. It discovers paid APIs on Nostr, pays with L402, x402, or Cashu, and caches credentials — no human approval needed.

```bash
npx 402-mcp
```

- [402-mcp](https://github.com/forgesworn/402-mcp) — MCP server that lets AI agents discover, pay for, and consume L402 APIs autonomously

## How it works

1. The page connects to multiple Nostr relays via WebSocket
2. It subscribes to **kind 31402** events — the standard for announcing paid API services
3. Services appear in a filterable, searchable directory with live health checks
4. External directories (l402.directory) are fetched in parallel to fill gaps

All service data is sourced from public Nostr events. There is no backend, no database, no sign-up.

## Running locally

This is a static site — no build step required.

```bash
# Serve with any static file server
npx serve .

# Or use Python
python3 -m http.server 8000
```

Open `http://localhost:8000` and services will stream in from the configured relays.

## Project structure

```
index.html          Landing page + live service directory
style.css           Design system (dark theme, amber/blue accents)
app.js              Nostr relay manager, event parser, DOM renderer
social-preview.*    Social preview assets (PNG + SVG source)
favicon.*           Favicon set (ICO, SVG, PNG sizes)
```

## Part of the L402 ecosystem

402.pub is the public face of a suite of open-source tools for paid APIs:

| Package | Purpose |
|---------|---------|
| [toll-booth](https://github.com/forgesworn/toll-booth) | L402 paywall middleware |
| [402-announce](https://github.com/forgesworn/402-announce) | Nostr service announcements |
| [toll-booth-announce](https://github.com/forgesworn/toll-booth-announce) | Config-to-Nostr bridge |
| [402-mcp](https://github.com/forgesworn/402-mcp) | AI agent MCP client |

## Part of the ForgeSworn Toolkit

[ForgeSworn](https://forgesworn.dev) builds open-source cryptographic identity, payments, and coordination tools for Nostr.

| Library | What it does |
|---------|-------------|
| [nsec-tree](https://github.com/forgesworn/nsec-tree) | Deterministic sub-identity derivation |
| [ring-sig](https://github.com/forgesworn/ring-sig) | SAG/LSAG ring signatures on secp256k1 |
| [range-proof](https://github.com/forgesworn/range-proof) | Pedersen commitment range proofs |
| [canary-kit](https://github.com/forgesworn/canary-kit) | Coercion-resistant spoken verification |
| [spoken-token](https://github.com/forgesworn/spoken-token) | Human-speakable verification tokens |
| [toll-booth](https://github.com/forgesworn/toll-booth) | L402 payment middleware |
| [geohash-kit](https://github.com/forgesworn/geohash-kit) | Geohash toolkit with polygon coverage |
| [nostr-attestations](https://github.com/forgesworn/nostr-attestations) | NIP-VA verifiable attestations |
| [dominion](https://github.com/forgesworn/dominion) | Epoch-based encrypted access control |
| [nostr-veil](https://github.com/forgesworn/nostr-veil) | Privacy-preserving Web of Trust |

## Licence

MIT

## Public storage discovery

Paid Wildbloom storage and public free mirror shelter use the versioned
`forgesworn-storage-service-v1` kind 31402 profile. The directory validates
signatures and the closed shared schema through the locally vendored pure
`402-announce/storage` 2.3.0 parser. It displays the actual Wildbloom checkout
flow and whole-package prices. Free shelter means authorised mirrors with
best-effort evictable retention, not unknown-user direct uploads.

Replacement happens before expiry/withdrawal filtering, with lowest-event-ID
ties. Signed watermarks remain in bounded page memory across relay updates;
fresh pages cannot detect newer events a relay omits. Expiry is re-evaluated
locally. Storage cards and details show operator claims, never uptime or
retention guarantees, and do not enter automatic HTTP health probes or payment
flows. Review current `/services/v1` separately before using the private
Wildbloom quote/payment UI. No buyer or payment data belongs in public listings.

The site remains static with no deployment build/install step. Maintainer-only
validator reproduction and controlled browser tests are documented in
[vendor/README.md](vendor/README.md).
