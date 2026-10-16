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
| Vault | `0x80669f196620597AC5740416CB85754761Ccb786` |
| Asset (MSFTc, B20, 8 dec) | `0xB200000000000000000000Ab99cFa739E253872B` |
| Junior (jrMSFT) | `0xa639fB9C115E0C7f71119137e69080B6472526F9` |
| Middle (mlMSFT) | `0x162507d813030eB5845e349787a8F040f1cc2F63` |
| Senior (srMSFT) | `0xE078943a7C021b5d9ADCD94F2bC3A52C8fa26FE6` |

**NVDA** · weights 30 / 30 / 40 · coupons Senior 7% / Middle 12%

| Role | Address |
|---|---|
| Vault | `0xb555F9D5eF631868cF070Fe3466765E26502693A` |
| Asset (NVDAc, B20, 8 dec) | `0xb20000000000000000000078ee7ce2fE4908108C` |
| Junior (jrNVDA) | `0xb445c52873e0dd11fa9a0571A8Ba2aE96FDf17b7` |
| Middle (mlNVDA) | `0x9de2b4325A0ADE2AFb399F73D7e3C4DC5142E660` |
| Senior (srNVDA) | `0x21df86a36e3Cbe48f39B228C17696D0e6F872563` |

### Base — one-click profiles & index (convenience wrappers)

See [Baskets & zap](08-baskets-and-zap.md). Each profile wraps one vault; the
index holds Senior across both stocks. Blends are Junior / Middle / Senior.

**NVDA profiles** (SingleAssetBasket over the NVDA vault)

| Profile | Blend | Address |
|---|---|---|
| Conservative | 10 / 20 / 70 | `0x2Af7f66C3F00111A51F7B50161a66fF4242d9357` |
| Balanced | 20 / 30 / 50 | `0x7cfcc8fc421D54b1Af2D224C14e929521f63B6A6` |
| Aggressive | 50 / 30 / 20 | `0xfFF07484455d76af25Af163F3388Fea0b9E00e44` |

**MSFT profiles** (SingleAssetBasket over the MSFT vault)

| Profile | Blend | Address |
|---|---|---|
| Conservative | 10 / 20 / 70 | `0xF316FF86000eae8808cEF565b24db1fdC2b70E33` |
| Balanced | 20 / 30 / 50 | `0xDc34F79b53f3b2b270A6208C35400435CE7cde43` |
| Aggressive | 50 / 30 / 20 | `0x22744563380F77EbCB4941626c16165f0446A5D5` |

**Shield Index** (IndexBasket · Senior across MSFT + NVDA · `rSHLD`)

| Role | Address |
|---|---|
| Index | `0x5BFfd03ab2EFf2905b846697A18e7173Af1d3aA7` |

## Arbitrum One — WETH (coupon model)

weights 35 / 35 / 30 · coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0x8a8CB825f4CCd2e93604e828f62C3ce3f5C8F464` |
| Asset (WETH, 18 dec) | `0x82aF49447D8a07e3bd95BD0d56f35241523fBab1` |
| Junior (jrETH) | `0xb996a0D4Fe810f6Fc863533b49B4581fC5348B49` |
| Middle (mlETH) | `0xb555F9D5eF631868cF070Fe3466765E26502693A` |
| Senior (srETH) | `0xb445c52873e0dd11fa9a0571A8Ba2aE96FDf17b7` |

## Robinhood Chain — tokenized SPY (coupon model)

coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0x5285F357Eb16E6fd40ba73fCA4F37776A3A5d129` |
| Asset (SPY, 18 dec, Stylus) | `0x117cc2133c37B721F49dE2A7a74833232B3B4C0C` |
| Junior (jrSPY) | `0x8a8CB825f4CCd2e93604e828f62C3ce3f5C8F464` |
| Middle (mlSPY) | `0xb996a0D4Fe810f6Fc863533b49B4581fC5348B49` |
| Senior (srSPY) | `0xb555F9D5eF631868cF070Fe3466765E26502693A` |

## Hyperliquid (HyperEVM) — HLP (coupon model, precompile-read)

coupons Senior 6% / Middle 10%

| Role | Address |
|---|---|
| Vault | `0x53F7e94a0edd3CFb958332842ec1fEce566f941d` |
| Asset (USDC wrapper) | `0xb88339CB7199b77E23DB6E890353E22632Ba630f` |
| HLP vault | `0xdfc24b077bc1425AD1DEA75bCB6f8158E10Df303` |
| Junior (jrHLP) | `0x57b6114b9Ad77ad6F1c2a90413ce735eAa1537Bd` |
| Middle (mlHLP) | `0x65107E1896474946baC14f2849D830725E0288CD` |
| Senior (srHLP) | `0x9E366c12208995667a2C248CbBA4cABDf28B50Fb` |

## Monad — aprMON (coupon model over an LST)

Price feed: `MON/USD (Chainlink) × aprMON→MON rate (ERC-4626)`.

| Role | Address |
|---|---|
| Vault | `0x804E56c448A14611ECAC4cf07a222878820e3876` |
| Asset (aprMON, aPriori LST, 18 dec) | `0x0c65A0BC65a5D819235B71F554D210D3F80E0852` |
| Junior (jraprMON) | `0x5285F357Eb16E6fd40ba73fCA4F37776A3A5d129` |
| Middle (mlaprMON) | `0x8a8CB825f4CCd2e93604e828f62C3ce3f5C8F464` |
| Senior (sraprMON) | `0xb996a0D4Fe810f6Fc863533b49B4581fC5348B49` |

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
