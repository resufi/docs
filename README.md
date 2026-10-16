<div align="center">

# Resu Protocol

**Choose where you stand in the loss queue.**

Risk-grading for on-chain assets. Resu splits one asset into three tiers —
**Senior**, **Middle**, **Junior** — that differ only in the order they take a
loss. Senior is protected; Junior takes the first loss and the highest yield.
It's the on-chain buffered note, live on 7 chains.

[App](https://resufi.github.io/fe) · [Overview](docs/01-overview.md) · [How it works](docs/02-how-it-works.md) · [Math](docs/03-math.md) · [Deployments](docs/06-deployments.md)

</div>

---

## What this is

Today, on-chain, everyone in a pool takes the same loss. A hack, a depeg, or a
crash hits the cautious saver and the yield-chaser equally — there is no
protected tier, and no tier that is paid to absorb the first loss.

Resu changes exactly one thing: **you choose your place in the loss queue.**

| Tier | When it loses | What it gets |
|---|---|---|
| **Junior** | first, down to zero | the highest yield / leveraged upside |
| **Middle** | second | the middle |
| **Senior** | last, almost never | the lowest, but protected and predictable |

Loss fills from the bottom up and stops as soon as a tier absorbs it. Senior is
protected not by a promise but by arithmetic: a loss must eat both tiers below it
before it reaches Senior.

## Documentation

| | Document | What's inside |
|---|---|---|
| 01 | [**Overview**](docs/01-overview.md) | The idea in plain language, with worked examples |
| 02 | [**How it works**](docs/02-how-it-works.md) | Tranches, the loss waterfall, the two economic models |
| 03 | [**Math**](docs/03-math.md) | The formulas that price any token, calibration, worked numbers |
| 04 | [**Economics & token**](docs/04-economics-and-token.md) | Where the money comes from, revenue, and the $RESU token |
| 05 | [**Chains**](docs/05-chains.md) | The 7 chains, their assets, and which model each uses |
| 06 | [**Deployments**](docs/06-deployments.md) | Contract addresses, per chain |
| 07 | [**Limits**](docs/07-limits.md) | What the protocol does **not** do — read this one |
| 08 | [**Baskets & zap**](docs/08-baskets-and-zap.md) | One-click profiles, index baskets, and paying with USDC |

## At a glance

- **Live on 7 chains** — Base, Arbitrum, Robinhood, Hyperliquid, Solana, Monad, TON (EVM and non-EVM).
- **Two economic models** — a *coupon* model for price assets (stocks, ETH) and a *fee* model for staking assets (LSTs).
- **One framework, any asset** — the same engine tranches a tokenized stock, a staking token, or ETH; even an asset that yields nothing.
- **Immutable mandates** — each pool's rules are set at deployment and never change. A different calibration is a different pool.
- **Verifiable on-chain** — contracts are deployed on mainnet and open to inspect; see [Deployments](docs/06-deployments.md).
- **One-click and USDC-in** — optional [baskets](docs/08-baskets-and-zap.md) blend the tiers into a single token, and a zap lets you deposit straight from USDC.

> **Note.** This repository is documentation only. For the honest list of what the
> protocol does **not** protect against, read [Limits](docs/07-limits.md) before
> anything else.
