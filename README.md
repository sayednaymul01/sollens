# SolLens — Solana Token Transparency Report

Paste any Solana token mint address and get one plain-English transparency
report: mint authority, freeze authority, holder concentration, CoinGecko
market data, and a 0–100 risk score with every red flag explained. No wallet
connection, no sign-up, no API key required.

Built for the Superteam **“Long Tail” CoinGecko hackathon** (Analytics track).
Thousands of new Solana tokens launch every week — the long tail — and most
buyers check nothing before buying. SolLens turns the three checks that matter
most (can supply be inflated? can my account be frozen? who actually holds
this?) plus independent market data into a 10-second report anyone can read.

## What the report shows

- **Mint authority** — active (supply can be inflated at any time) or revoked
- **Freeze authority** — active (your account can be frozen) or revoked
- **Holder concentration** — largest holder and top-10 share of supply, with
  the top-10 token accounts listed
- **Market data** — price, market cap, 24h volume and 24h change from CoinGecko
- **Risk score (0–100)** — transparent, rule-based deductions, each one listed
  as a green/amber/red finding in plain English
- Graceful handling of invalid addresses, non-mint accounts, tokens that are
  not listed on CoinGecko, and API rate limits

One-tap examples are built in: **USDC** (authorities active — it is a regulated
stablecoin) and **BONK** (both authorities revoked, moderately concentrated
holders), so the contrast between report types is visible immediately.

## Setup

SolLens is a single self-contained `index.html` — no build step, no
dependencies, no server.

```bash
# Option A: just open it
open index.html            # or double-click the file

# Option B: serve it locally (any static server works)
python3 -m http.server 8000
# then visit http://localhost:8000
```

To deploy, upload `index.html` to any static host (GitHub Pages, Netlify,
Vercel, Cloudflare Pages). That is the whole deployment.

### Configuration

No configuration is required. Optional overrides are read from URL query
parameters, which keeps the single-file app key-free by default:

| Parameter | Purpose |
|---|---|
| `?rpc=<url>` | Use a custom Solana RPC endpoint instead of the public one |
| `?cg_key=<key>` | CoinGecko Demo/Analyst API key — raises rate limits |
| `?mint=<address>&autorun=1` | Deep-link straight to a token's report |

For hosted deployments the equivalent environment variables are documented in
[`.env.example`](.env.example); a static host can inject them as the query
parameters above, or the defaults in the `CONFIG` object at the top of the
script can be edited directly.

## CoinGecko API usage

SolLens uses the **CoinGecko Keyless Public API** — no API key and no sign-up,
which is what makes the zero-setup demo possible.

- Endpoint: `GET https://api.coingecko.com/api/v3/coins/solana/contract/{mint}`
  with `localization=false&tickers=false&community_data=false&developer_data=false`
  to keep the response small.
- One report = **one** CoinGecko call. The keyless tier allows roughly
  5 calls/minute from a shared IP pool, and the UI tells the user to wait a
  minute between reports; HTTP 429 and “not listed” (404) are handled with
  explicit, honest messages instead of a broken page.
- Fields used: `name`, `symbol`, and `market_data` (`current_price.usd`,
  `market_cap.usd`, `total_volume.usd`, `price_change_percentage_24h`).
  Volatility (>30% in 24h) and thin trading (24h volume < 1% of market cap)
  feed the risk score.
- If a CoinGecko Demo/Analyst key is supplied via `?cg_key=`, it is sent as
  the `x-cg-demo-api-key` header and the same code path runs with higher limits.
- Attribution: “Market data by CoinGecko” is shown in the page footer and in
  every report's source line.

Docs: <https://docs.coingecko.com/docs/keyless-public-api>

## Solana integration

All on-chain data comes from Solana mainnet JSON-RPC
(`https://api.mainnet-beta.solana.com` by default, overridable via `?rpc=`):

- `getAccountInfo` with `jsonParsed` encoding reads the mint account:
  `mintAuthority`, `freezeAuthority`, `supply`, `decimals`. The response is
  validated (`parsed.type === "mint"`) so pasting a wallet or token account
  produces a clear error instead of a misleading report.
- `getTokenLargestAccounts` provides the top token accounts for the holder
  concentration calculation (largest holder and top-10 share of supply).
  The free public RPC frequently rate-limits this one method, so when it
  returns an error SolLens falls back to the public RugCheck report API
  (`https://api.rugcheck.xyz/v1/tokens/{mint}/report`, `topHolders`) and
  **labels the source in the report**. If neither source answers, holder
  concentration is shown as unknown — never guessed.
- Addresses are validated client-side (base58, 32–44 characters) before any
  network call.

## Risk score

The score starts at 100 and deducts for each finding, with every deduction
listed in the report: active mint authority −30, top-10 holders over 50% −25,
active freeze authority −20, single holder over 20% −15, top-10 over 30% −10,
not listed on CoinGecko −10, extreme 24h volatility −5, thin volume −5.
80+ = low risk, 55–79 = medium, below 55 = high. It is a transparency
summary, not financial advice.

## Limitations

- Keyless CoinGecko rate limits (~5 calls/min, shared pool) mean rapid-fire
  reports can hit HTTP 429; the app says so and asks the user to retry.
- Holder data depends on public RPC / RugCheck availability (see above).
- The score is rule-based and intentionally simple; it does not audit contract
  code, liquidity locks, or team identity.

## License

MIT
