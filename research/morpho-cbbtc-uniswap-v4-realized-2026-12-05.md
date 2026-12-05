# Morpho cbBTC liquidations settled through a Uniswap V4 flash swap

## Conclusion

At Ethereum block `26,560,269`, a solver contract combined two live Morpho Blue cbBTC/USDC liquidations with a Uniswap V4 PoolManager swap. The PoolManager advanced `402.345015 USDC` as swap output; the executor then repaid `387.012894 USDC` to Morpho and settled `0.00894657 cbBTC` seized from the two borrowers into the PoolManager. The executor's USDC inventory increased by `15.332121 USDC`.

The initiating EOA spent `0.010328792853461204 ETH` in receipt gas. Chainlink ETH/USD at the transaction block was `$1,415.22208454`, valuing gas at `$14.61753575`. Against the approximately $15.332121 USDC residual, transaction-level value after gas was **about `$0.714585`**, treating USDC as $1. The executor retained the residual in its balance. Its deployed runtime includes the sender address as a constant, and it continued spending USDC in subsequent transactions. This supports, but does not mathematically prove, that the initiator controlled the accumulated solver balance.

This is a real, borrower- and position-verified, positive-result transaction, but it has already been consumed. A follow-up direct eligibility sweep at block `26,560,300` found no currently liquidatable material borrower in the selected cbBTC/USDC and neighboring major Morpho markets. The narrow margin and historical state mean this is a successful historical route rather than a currently executable opportunity.

## Borrowers and pre-transaction eligibility

At block `26,560,268` (hash `0x073ad30a35b61b7a654dcf5b6a3a0f50cbe3ad98c643aba02101067478cbbe37`), direct reads from Morpho Blue core `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb` gave the market LLTV of 86%, oracle `0xa6d6950c9f177f1de7f7757fb33539e3ec60182a`, current market state, and both positions:

| Borrower | USDC debt | cbBTC collateral | Morpho health factor |
|---|---:|---:|---:|
| `0xD0CAe02373C612E7FA2643F6742D5264685d2C75` | `$254.071112` | `0.00641031` | `0.979772` |
| `0xbA7EBe92Fa678e3B40D635Fa2bde628dc0Ec24F9` | `$132.941771` | `0.00334049` | `0.975776` |

A fixed-block `eth_call` to the deployed Morpho `liquidate` function for each borrower passed the health eligibility check and reverted later at `transferFrom`, because the read-only caller was not funded/approved. The next block's successful receipt confirms two liquidation events. Repay and seized-collateral values in the receipt were `254.071119 USDC / 0.00587336 cbBTC` and `132.941775 USDC / 0.00307321 cbBTC`, respectively. No borrower state is inferred from TVL.

## Atomic execution and economics

Transaction [`0x1bc5a3b342d02e4988abfd7459e93438b2081d7e487e7a7f60e4604df66925b5`](https://etherscan.io/tx/0x1bc5a3b342d02e4988abfd7459e93438b2081d7e487e7a7f60e4604df66925b5) succeeded at block `26,560,269`:

1. EOA `0x00ae3b7e535d6e003132bf0000000000005d5e03` called executor `0x00acd5005200e7009beb000000e35e1e002b5565`.
2. The executor unlocked Uniswap V4 PoolManager `0x000000000004444c5dc75cb358380d2e3de08a90` and took the cbBTC/USDC swap output. Receipt transfers and the PoolManager Swap event show `402.345015 USDC` output against `0.00894657 cbBTC` input.
3. The executor used that USDC to liquidate both Morpho accounts. Morpho received `254.071119 + 132.941775 = 387.012894 USDC`; the executor received `0.00587336 + 0.00307321 = 0.00894657 cbBTC`.
4. It settled the seized cbBTC into the PoolManager. The PoolManager unlock completed with its deltas settled.
5. The executor USDC balance moved from `4,394.515744` to `4,409.847865 USDC`, an exact increase of `15.332121 USDC`. There is no direct USDC transfer to the sender in this receipt.
6. Receipt gas was `269,638 × 38,306,146,958 wei = 0.010328792853461204 ETH`. The official Chainlink ETH/USD feed at this block returned `$1,415.22208454`; gas therefore cost `$14.61753575`. Estimated net transaction-level residual is `$0.714585` before accounting for small USDC basis risk and any unobserved off-chain solver costs.

The Uniswap V4 swap output already includes pool fee and price impact; it is an actual on-chain amount, not an API quote. There is no separate Morpho flashloan fee. The funding is an AMM flash swap settled inside the PoolManager unlock, with Morpho liquidation proceeds supplying the input asset. The two legs and the AMM settlement occur in one transaction.

## Source behavior

- Morpho Blue source reference commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec): [`Morpho.sol:347-389`](https://github.com/morpho-org/morpho-blue/blob/e9df9fba6288dec1323ad10d57e915f9089098ec/src/Morpho.sol#L347-L389) checks market existence, accrues interest, rejects healthy accounts, calculates the liquidation incentive, repays shares, and transfers seized collateral; [`Morpho.sol:483-539`](https://github.com/morpho-org/morpho-blue/blob/e9df9fba6288dec1323ad10d57e915f9089098ec/src/Morpho.sol#L483-L539) covers accrual and health.
- Uniswap V4 source reference commit [`bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`](https://github.com/Uniswap/v4-core/tree/bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6): [`PoolManager.sol:103-114`](https://github.com/Uniswap/v4-core/blob/bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6/src/PoolManager.sol#L103-L114) opens a callback and requires all currency deltas to be settled before relocking; [`:187-227`](https://github.com/Uniswap/v4-core/blob/bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6/src/PoolManager.sol#L187-L227) accounts swap deltas; [`:291-302`](https://github.com/Uniswap/v4-core/blob/bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6/src/PoolManager.sol#L291-L302) lets the unlocked caller take currency before settlement; [`:349-365`](https://github.com/Uniswap/v4-core/blob/bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6/src/PoolManager.sol#L349-L365) credits the later payment.

These are official source references, not a bytecode-to-source equivalence proof for the deployed Morpho core or PoolManager.

## Current status and limitation

At block `26,560,300`, an API-discovered set of five sub-1 candidates across the selected Morpho markets was rechecked with direct on-chain liquidation calls; all five now reverted `position is healthy`. The two strongest cbBTC/USDC positions had already been liquidated together at block `26,560,269`. The screen covers the selected Morpho markets and was not a complete scan of every market/protocol, so it does not establish the absence of a fresh opportunity elsewhere.

**Classification:** historically executed positive transaction-level result; consumed. Monitor the same market family and keep searching other DeFiLlama-led lender and non-lender paths for a currently executable candidate. Exact snapshots and raw accounting are in [`research/data/morpho_cbbtc_uniswap_v4_realized_2026-12-05.json`](data/morpho_cbbtc_uniswap_v4_realized_2026-12-05.json).
