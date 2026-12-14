# Darius

**Liquidity, aligned by clans. On Robinhood Chain.**

[darius.gold](https://darius.gold) · [Docs](https://darius.gold/docs) · [Telegram bot](https://t.me/darius_gold_bot) · [X @UseDarius](https://x.com/UseDarius)

Darius is a terminal and a clan layer for concentrated liquidity on Robinhood Chain (chain id `4663`, an Arbitrum Orbit L2):

- **Ladder** liquidity into Uniswap v3 and v4: pick a range and a shape (Spot, Curve, Bid-Ask), and every bin is minted in one transaction to your own wallet.
- **Clans**: key markets on one fixed curve, where every trade pays the members 5%, split evenly among up to 64 of them.
- **Pledge** your Uniswap positions to your clan without moving them. Clans rank on the world map by pledged liquidity.
- **Launch** a coin against any token on the chain in one transaction. At least half the supply goes into the pool.
- **Stocks desk**: resting limit orders on tokenised equities, built as single-sided Uniswap ranges.

No admin keys, no pause, no upgrade path, no custody.

## Repositories

| | |
|---|---|
| [darius-contracts](https://github.com/UseDarius/darius-contracts) | The Solidity contracts: DariusKeys, DariusLaunch, DariusCoin, DariusRouter, DariusV4Router, DariusQuoter, DariusLens. Foundry, 102 tests. |
| [darius-sdk](https://github.com/UseDarius/darius-sdk) | A read-only JavaScript client: the key curve, DariusKeys and DariusLens reads, Uniswap tick math. No dependencies. |

### Built on

Forks of the open-source projects Darius depends on, kept here for reference:
[Uniswap v3-core](https://github.com/UseDarius/v3-core) ·
[v3-periphery](https://github.com/UseDarius/v3-periphery) ·
[v4-core](https://github.com/UseDarius/v4-core) ·
[v4-periphery](https://github.com/UseDarius/v4-periphery) ·
[Permit2](https://github.com/UseDarius/permit2) ·
[forge-std](https://github.com/UseDarius/forge-std) ·
[Arbitrum Nitro](https://github.com/UseDarius/nitro) ·
[Blockscout](https://github.com/UseDarius/blockscout)

## Contracts on Robinhood Chain

| | |
|---|---|
| DariusKeys | `0x6E411C5Fa42feC07B3De269deB5897b0A93Ad864` |
| DariusLaunch | `0x126Edc233B73E28Cb25c8028923d4EA86b0FA1F0` |
| DariusRouter | `0x8D25Bf8C5480813329B96325bceda08b0D27fFb2` |
| DariusV4Router | `0x60E497e9dc075CdA609A07f3a49e221d7b5532b1` |
| DariusLens | `0xb5f6759F2CD24D41A2c1a6a5859F3D8B3F814a80` |
| $DARIUS | `0x4DC8F07734D7AAC3510c3bD51686B29Cd7171562` |

Check every address on [Blockscout](https://robinhoodchain.blockscout.com) before you sign anything. Darius never asks for a private key or a seed phrase.
