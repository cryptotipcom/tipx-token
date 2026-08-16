# CryptoTipX (TIPX) token

Public record of the TIPX token contract, its audits and its verified on-chain parameters.
TIPX is the BEP-20 utility token of [CryptoTipX](https://cryptotipx.com), a non-custodial tipping platform on BNB Smart Chain.

<img src="assets/tipx-256.png" alt="TIPX" width="96" />

## Contract

| Field | Value |
|---|---|
| Name / symbol | CryptoTipX / TIPX |
| Standard / chain | BEP-20 / BNB Smart Chain (chain id 56) |
| Address | [`0x145020Ca4E9Dd6627921416631b90b95CeeeAb5d`](https://bscscan.com/token/0x145020Ca4E9Dd6627921416631b90b95CeeeAb5d) |
| Decimals | 18 |
| Total supply | 1,000,000,000 TIPX, fixed (minted once in the constructor; no mint function after deployment) |
| Source | verified on BscScan; `contracts/CryptoTipX.sol` in this repo is the audited source (Solidity 0.8.19, MIT) |
| Blacklist | none (no such function) |
| Buy fee | 3% (1% liquidity + 2% marketing); hard cap 5% |
| Sell fee | 3% (1% liquidity + 2% marketing); hard cap 5% |
| Wallet-to-wallet transfer fee | 0% (cap 3%) |
| Anti-whale | max 20,000,000 TIPX (2% of supply) per buy and per sell, floor 0.1% of supply |
| Trading | not yet enabled (as of 2026-08-16); `enableTrading()` is one-way |
| DEX | PancakeSwap v2 pair TIPX/WBNB `0xf173b33F7203719298780A32984030B04423489D` |

Values above were read from the chain on 2026-08-16. Owner-adjustable values (fees within caps, max-transaction amounts above the floor, marketing wallet) may change; the chain is the source of truth.

## Audits

- **Coinsult**, 20 February 2025: [report (PDF)](audits/Coinsult_CryptoTipX_Audit_2025-02-20.pdf) and [live page](https://app.coinsult.net/bsc/0x145020Ca4E9Dd6627921416631b90b95CeeeAb5d).
- **SolidProof**, 10 March 2025: [audit and team KYC](https://app.solidproof.io/projects/cryptotipx).

## Links

- Website: https://crypto-tip.com · App: https://cryptotipx.com
- Whitepaper: https://crypto-tip.com/whitepaper
- X: https://x.com/CryptoTipX · Telegram: https://t.me/CryptoTipX_chat · Medium: https://medium.com/@CryptoTipX
- Contact: contact@crypto-tip.com

## Verify it yourself

```bash
# read live parameters with any BSC RPC (example uses cast from Foundry)
cast call 0x145020Ca4E9Dd6627921416631b90b95CeeeAb5d "tradingEnabled()(bool)" --rpc-url https://bsc-dataseed.binance.org
cast call 0x145020Ca4E9Dd6627921416631b90b95CeeeAb5d "totalSupply()(uint256)" --rpc-url https://bsc-dataseed.binance.org
```

## Notice

This repository documents a token contract. It is not an offer, invitation or recommendation to buy or sell any token, and nothing here is financial advice. TIPX is a utility token; it does not promise yield, rewards or returns. Operated by CRYPTOTIP.COM LTD (England and Wales, company no. 16199167).
