![banner](assets/banner.png)

# Awesome Solana Token Safety [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

> Free checks to run **before** you buy a Solana token, what each one actually shows, and where it falls short.

No tool here can tell you a token is safe. They can show you facts that make some tokens clearly unsafe. Use several,
because each one misses things. Nothing on this list is financial advice, and no listing is paid or sponsored.

## Contents

- [The 60-second checklist](#the-60-second-checklist)
- [Token scanners](#token-scanners)
- [Explorers](#explorers)
- [Holders and wallet clusters](#holders-and-wallet-clusters)
- [Liquidity, volume and price](#liquidity-volume-and-price)
- [Liquidity locks and verification](#liquidity-locks-and-verification)
- [Token-2022 extensions](#token-2022-extensions)
- [Free APIs for your own checks](#free-apis-for-your-own-checks)
- [Open-source tools](#open-source-tools)
- [Before you run any "free trading bot"](#before-you-run-any-free-trading-bot)

## The 60-second checklist

1. **Mint authority renounced?** If not, more tokens can be printed.
2. **Freeze authority renounced?** If not, your tokens can be frozen so you can't sell (normal for USDC, a red flag for a memecoin).
3. **Transfer fee or risky Token-2022 extension?** Fees, permanent delegates and transfer hooks can drain or block sells.
4. **LP locked or burned?** If the liquidity can be pulled, the price can go to zero in one transaction.
5. **Top holders and clusters?** One wallet, or a group of linked wallets, holding a big share can dump on everyone.
6. **Volume vs liquidity?** Volume many times bigger than the pool is often wash trading.
7. **Can you sell?** A tiny test buy and sell is the only real proof, and it costs money and can still be a trap later.

## Token scanners

- [RugCheck](https://rugcheck.xyz) - Risk report for any Solana mint: authorities, LP lock, top holders, insider networks, risk score. *Limits: automated score; can lag on brand-new tokens; can't label every exchange or team wallet.*
- [SolSniffer](https://www.solsniffer.com) - Automated audit score with authority, liquidity and holder checks. *Limits: a single score hides detail; read the individual checks.*
- [De.Fi Scanner](https://de.fi/scanner) - Multi-chain token and contract scanner, including Solana. *Limits: generic checks; Solana coverage is narrower than its EVM coverage.*
- [GMGN](https://gmgn.ai) - Memecoin dashboard showing dev holdings, insider/sniper share, top-10 share and burn status. *Limits: built for fast trading, so it pushes you to act quickly; labels are heuristics.*

## Explorers

- [Solscan](https://solscan.io) - Token page shows supply, mint/freeze authority, holders and every transfer. *Limits: raw data only; you have to interpret it.*
- [SolanaFM](https://solana.fm) - Explorer with readable transaction breakdowns and account labels. *Limits: same as any explorer: facts, not judgements.*

## Holders and wallet clusters

- [Bubblemaps](https://bubblemaps.io) - Draws top holders as bubbles and links wallets that sent tokens to each other, which exposes hidden clusters. *Limits: only top holders; wallets funded through exchanges or bridges may not show as linked.*
- [GMGN](https://gmgn.ai) - Insider, sniper and bundler share per token. *Limits: classification is automatic and can be wrong.*

## Liquidity, volume and price

- [DexScreener](https://dexscreener.com) - Every pool for a token with liquidity, volume, buys/sells and pair age. *Limits: volume includes bots and wash trades; "boosted" tokens are paid ads.*
- [GeckoTerminal](https://www.geckoterminal.com) - Pool data, liquidity and trades, with a GT score. *Limits: the score is a summary, not a safety check.*
- [Birdeye](https://birdeye.so) - Prices, liquidity, holders and trader stats across Solana DEXs. *Limits: many views need an account; data is aggregated.*

## Liquidity locks and verification

- [Jupiter Lock](https://lock.jup.ag) - Look up tokens and LP locked with Jupiter's open-source lock program. *Limits: only covers locks made there.*
- [Streamflow](https://streamflow.finance) - Token vesting and lock dashboard, widely used for team and LP locks. *Limits: only covers Streamflow contracts.*
- [Jupiter Verify](https://verified.jup.ag) - Community token verification used for Jupiter's verified badge. *Limits: verified means "this is the real token for that name", not "this token is safe".*

## Token-2022 extensions

Token-2022 tokens can carry features a normal SPL token can't. Read what they do before buying:

- [Solana docs: Token Extensions](https://solana.com/docs/tokens/extensions) - Official list of every extension. Watch for **Transfer Fee**, **Permanent Delegate** (can move tokens out of any wallet), **Transfer Hook** (custom code on each transfer), **Pausable**, **Default Account State: frozen** and **Non-Transferable**.
- [Token-2022 program docs](https://www.solana-program.com/docs/token-2022/extensions) - How each extension works, with examples. *Limits: developer docs, not a scanner.*

## Free APIs for your own checks

- [RugCheck API](https://api.rugcheck.xyz/swagger/index.html) - Free token reports (`/v1/tokens/{mint}/report`), no key for basic use. *Limits: rate-limited; format can change.*
- [DexScreener API](https://docs.dexscreener.com/api/reference) - Free pair and token data, no key. *Limits: rate-limited; max 30 pairs per token lookup.*
- [LASIIMOV Rug Check API](https://lasiimov.com/developers) - Free 0-100 rug-risk score with the reasons behind it: pool size vs market cap, share of sells, coin age, mint/freeze authority and top-10 holders. No key; also covers Base, BNB Chain and Ethereum. *Limits: a heuristic score; top-10 can include pools and exchanges; run by a trading site.*
- [Jupiter Tokens API](https://developers.jup.ag/docs/tokens) - Token metadata, verification and organic-score data. *Limits: some endpoints need a free key.*
- [Helius docs](https://www.helius.dev/docs) - RPC and enhanced APIs with a free tier. *Limits: account and key needed.*

## Open-source tools

Free, read-only command-line tools (Python, no wallet, no trading):

- [solana-token-safety-check](https://github.com/lovgolf/solana-token-safety-check) - Mint/freeze authority, transfer fee, risky extensions, LP locked %, top holders, from RugCheck plus the public RPC.
- [solana-rugcheck-toolkit](https://github.com/lovgolf/solana-rugcheck-toolkit) - Scam-sign scorer: linked wallets, creator stake, holders, wash trading, plus the safety checks above.
- [liquidity-volume-check](https://github.com/lovgolf/liquidity-volume-check) - Volume vs liquidity with a wash-volume warning, from DexScreener.
- [trading-repo-safety-scanner](https://github.com/lovgolf/trading-repo-safety-scanner) - Scans a trading-bot repo for key-stealing code without running it.
- [solana-copytrade-wallet-grader](https://github.com/lovgolf/solana-copytrade-wallet-grader) - Grades a Solana wallet before you copy it: realized PnL, win rate and sample size, a copy-delay test, fee and slippage drag, and whether the profit is one lucky trade. *Limits: past trades only; the late-entry test is an estimate unless market prices are available.*

## Before you run any "free trading bot"

- Never paste a seed phrase or the private key of a funded wallet into a bot, website or Telegram chat.
- Scan the code first (for example with [trading-repo-safety-scanner](https://github.com/lovgolf/trading-repo-safety-scanner)) and read every hit.
- Use a fresh wallet holding only what you can afford to lose, and paper-trade first.
- "Guaranteed profit", "never loses" and "100x in a day" are marketing, not results.

## Contributing

Suggestions welcome through issues or pull requests. Each entry needs: a free tool, what it shows, and an honest limit.
No paid placements, referral links or trading signals.

## Limits of this list

- It is curated by hand and not checked live, so a tool or link may have changed or gone offline.
- A listed tool can show warning signs, but none of them can prove a token is safe.
- No entry is a recommendation to buy or sell anything.

## Disclaimer

For education and research only. **Not financial advice.** Tools change and can be wrong. Always do your own research.

## License

MIT, see [LICENSE](LICENSE).
