# Deployments

Contract addresses, per chain. Everything is on mainnet and readable by anyone,
except Solana (currently devnet).

← [Chains](05-chains.md) · [Back to index](../README.md) · Next: [Limits →](07-limits.md)

> **Source of truth.** These addresses are the current deployment. The canonical,
> always-current list lives in each contract repo's `deployments/` folder and in
> the frontend config (`frontend/src/lib/*.ts`). Tier tokens are ordered
> **Junior / Middle / Senior**. Addresses can repeat across chains — the same
> deterministic deployer produces the same address on each chain; they are
> distinct contracts on distinct networks.

---

## Base — tokenized stocks (coupon model)

**MSFT** · weights 20 / 20 / 60 · coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0xF0cE54781BC29B1FF60915d006628ffeDB5b093C` |
| Asset (MSFTc, B20, 8 dec) | `0xB200000000000000000000Ab99cFa739E253872B` |
| Junior (jrMSFT) | `0x10e20a806F55E8C48771F5b59bdbB227fC5FCbaC` |
| Middle (mlMSFT) | `0xb560Ee3cFbb03910D2cEf6453BEE4B856D7d5B42` |
| Senior (srMSFT) | `0xA9F4A807D2d3D7D7201b493e41265a5a57A0e739` |

**NVDA** · weights 30 / 30 / 40 · coupons Senior 7% / Middle 12%

| Role | Address |
|---|---|
| Vault | `0xaE2746ec22EF9D5821B29AD201fCabcDd5ACF0ea` |
| Asset (NVDAc, B20, 8 dec) | `0xb20000000000000000000078ee7ce2fE4908108C` |
| Junior (jrNVDA) | `0x2Ea7A03B0643449a3FE5a4B8101B650a2db7aDf5` |
| Middle (mlNVDA) | `0xEF317Ed9383B0A814356bCbA9140D89720ee1DB5` |
| Senior (srNVDA) | `0xdb148b3DB6f34F44358540C6f780cDa412470044` |

### Base — one-click profiles & index (convenience wrappers)

See [Baskets & zap](08-baskets-and-zap.md). Each profile wraps one vault; the
index holds Senior across both stocks. Blends are Junior / Middle / Senior.

**NVDA profiles** (SingleAssetBasket over the NVDA vault)

| Profile | Blend | Address |
|---|---|---|
| Conservative | 10 / 20 / 70 | `0x0a2794FB6cB5091F2666A736782AF39e7F14Ca27` |
| Balanced | 20 / 30 / 50 | `0x4Fa0650e8B34f822c32F23e45D14dA0d25ae2961` |
| Aggressive | 50 / 30 / 20 | `0x511Ff9759f8a9e76840D8c558E7eaE4c5Dc4CB46` |

**MSFT profiles** (SingleAssetBasket over the MSFT vault)

| Profile | Blend | Address |
|---|---|---|
| Conservative | 10 / 20 / 70 | `0xC090361274Da6120E0694F3E992948B8A3081450` |
| Balanced | 20 / 30 / 50 | `0x4e0376EB0740867E18fC28429db64329D30f7388` |
| Aggressive | 50 / 30 / 20 | `0xC142f0105438456Dc78f9f3ca7E849A82099b950` |

**Shield Index** (IndexBasket · Senior across MSFT + NVDA · `rSHLD`)

| Role | Address |
|---|---|
| Index | `0x3e872608AeB03ed640f052Ee4c7d2Bd192A6ec19` |

## Arbitrum One — WETH (coupon model)

weights 35 / 35 / 30 · coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0xE078943a7C021b5d9ADCD94F2bC3A52C8fa26FE6` |
| Asset (WETH, 18 dec) | `0x82aF49447D8a07e3bd95BD0d56f35241523fBab1` |
| Junior (jrETH) | `0xB5bb6A23096566c00652CBb3b8Ab8683Bfe3cBbe` |
| Middle (mlETH) | `0xbb62765f8f3cB9bd06a12636aF2cF7B7BF02350f` |
| Senior (srETH) | `0xD3e5E6fa025D11b0F22b65DA16FA1d3F192B1752` |

## Robinhood Chain — tokenized SPY (coupon model)

coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0xa639fB9C115E0C7f71119137e69080B6472526F9` |
| Asset (SPY, 18 dec, Stylus) | `0x117cc2133c37B721F49dE2A7a74833232B3B4C0C` |
| Junior (jrSPY) | `0x162507d813030eB5845e349787a8F040f1cc2F63` |
| Middle (mlSPY) | `0xE078943a7C021b5d9ADCD94F2bC3A52C8fa26FE6` |
| Senior (srSPY) | `0xB5bb6A23096566c00652CBb3b8Ab8683Bfe3cBbe` |

## Hyperliquid (HyperEVM) — HLP (coupon model, precompile-read)

coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0xa71B73207fB0B76d37413E7F3420AeFAaf22b264` |
| Asset (USDC wrapper) | `0xb88339CB7199b77E23DB6E890353E22632Ba630f` |
| HLP vault | `0xdfc24b077bc1425AD1DEA75bCB6f8158E10Df303` |
| Junior (jrHLP) | `0xe9A391a5417Cd6fFd4396b2049790E3C8DeD0CC4` |
| Middle (mlHLP) | `0xAF908F4BA0C5722326475aCD6911B1a483A42dB5` |
| Senior (srHLP) | `0xdD0C964aE11d84e01133B0Ac3E9B12Dd6aF2055B` |

## Monad — aprMON (coupon model over an LST)

Price feed: `MON/USD (Chainlink) × aprMON→MON rate (ERC-4626)`.

| Role | Address |
|---|---|
| Vault | `0x80669f196620597AC5740416CB85754761Ccb786` |
| Asset (aprMON, aPriori LST, 18 dec) | `0x0c65A0BC65a5D819235B71F554D210D3F80E0852` |
| Rate feed (MON/USD × aprMON/MON) | `0x4db603a32a2d47b12b37b990f338b792ec265f8a` |
| Junior (jraprMON) | `0xa639fB9C115E0C7f71119137e69080B6472526F9` |
| Middle (mlaprMON) | `0x162507d813030eB5845e349787a8F040f1cc2F63` |
| Senior (sraprMON) | `0xE078943a7C021b5d9ADCD94F2bC3A52C8fa26FE6` |

## TON — tsTON & tsUSDe (fee model)

weights 20 / 20 / 60 · Senior fee 2%

| Pool | Vault address |
|---|---|
| tsTON (Tonstakers) | `EQCYM6Xhwy-xbfzJtkUrKVjPH2iSjJzkyeq2l9lWFXaqOMTa` |
| tsUSDe (Ethena) | `EQC-EijLoFEAy-pMuvxjlRtQ4yqmKO62ZnptY0J3VvAgVwdE` |

Tier jettons (jrrsGRAM / mlrsGRAM / srrsGRAM, etc.) are derived from the pool; see
`resu-sc-ton/deployments/`.

## Solana — JitoSOL (fee model)

Currently on **devnet**. Program id and pool addresses are in
`resu-sc-solana/deployments/devnet.json`. Mainnet deployment is pending an audit.

---

← [Chains](05-chains.md) · [Back to index](../README.md) · Next: [Limits →](07-limits.md)
