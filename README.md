## Tremor

A one minute pool game on 25 Hyperliquid markets, live on Elysium.

Every clock minute the markets race. Each one is scored against its own usual move, players back a runner before the start, and the best scoring runner that somebody backed wins. Stakes are matched, the fee goes to a public burn fund, and every result can be checked against Hyperliquid's own candles.

| | |
|---|---|
| Play | https://tremor.markets |
| How it works | https://tremor.markets/docs |
| Risks | https://tremor.markets/risk |
| Source | https://github.com/TremorMarkets/tremor |
| X | https://x.com/TremorMarkets |

### What is public

- The game contract [`0x2a4Dc474f00E54c8d48425b958747c3B6fb83F2d`](https://tremor.markets/docs) and the burn fund `0x7e0f59F19Ed5011cCbf4F2bE45E7B7c7DE783C0B` on Elysium (chain 99901), with source verified on the explorer.
- The contracts and their tests, the keeper that posts prices and usual moves, the site as served, and two internal contract reviews with their findings left in.

### Built with

Solidity 0.8.24 and Hardhat. A Node.js keeper. A plain JavaScript site with small server functions. Privy for wallet sign in.

There has been no outside audit. This is a game for real money, and you can lose what you stake.
