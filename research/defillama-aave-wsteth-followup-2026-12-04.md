# Aave V3 wstETH Borrower Follow-up

## Result

### Latest read-only recheck

At Ethereum block `26,558,542` (2026-12-04 18:19:23 UTC), I refreshed current wstETH debt and Aave account-wide health for the 23 accounts in the earlier snapshot with at least `1 wstETH` debt and WETH enabled as collateral. None had HF below 1. The nearest remained `0xFd15cb084cdB5f8Cf51933eA93D0e1F6b21E5cE0`, with `22.09454 wstETH` debt and HF `1.011773`; the next had `91.90599 wstETH` debt and HF `1.022446`. This confirms the material subset stayed healthy. It does not refresh the other 398 previously paired accounts, re-read collateral flags for every user, or prove current flash liquidity and liquidation profitability. Per-user reads and explicit scope limits are in the [borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/aave_v3_wsteth_debt_borrowers.json).

At Ethereum block `26,557,700` (2026-12-04 15:30:59 UTC; hash `0x00f1bdfe3786d05a26d772100f9a25cd17cda1b9d973e82a818169bfa7dbd436`), Aave V3 Ethereum had 595 addresses with nonzero variable wstETH debt, totaling `3,893.397913 wstETH`. Of those, 421 had WETH enabled as collateral. Direct Aave Pool and Protocol Data Provider calls supplied account-wide health factor, liquidation threshold, LTV, WETH collateral balance and eMode for all 421 paired accounts. The complete retained set is [aave_v3_wsteth_debt_borrowers.json](../ethereum/lending/data/cross-protocol-composability-2026-12-04/aave_v3_wsteth_debt_borrowers.json).

Fourteen paired accounts had an account-wide health factor below 1, but none owed a material amount of wstETH: their largest wstETH debt was only `0.0000175361 wstETH`. Those are dust-sized debt legs and cannot cover flash-loan, swap, or gas costs. The closest material borrower was `0xFd15cb084cdB5f8Cf51933eA93D0e1F6b21E5cE0`, with `22.09454 wstETH` debt and HF `1.01177`; the next was `0x1d1A83faF95ceCE9818b51dbF4F35bf990506F96`, with `91.90599 wstETH` debt and HF `1.02244`. The largest wstETH debt was `652.18167` for `0x0eAAdD8751Fa4986B115Fe354Deaab283084852A`, with `921.31502 WETH` supplied and eMode 1, but HF `1.07283`. These are monitor candidates only.

No artificial path to liquidate the healthy accounts was found. The direct Aave configuration uses Chainlink-derived reserve prices for WETH and wstETH and eMode parameters for correlated assets; flashloan-moving a DEX spot price does not directly change those reserve oracle answers. A further snapshot would be needed to confirm current oracle implementation/feeds and exact close factor, liquidation bonus, and available flash liquidity if an account approaches HF 1. No liquidation call or transaction was attempted.

The complete opposite direction—WETH debt with wstETH collateral—was not included in this result. Blockscout's paginated holder index identified a candidate intersection, but the fixed block aged past PublicNode's historical-call window before the position calls completed. An initial result file containing zero positions due to rejected archive reads was deleted. This is explicitly unresolved, not a negative result.

## Method and verification

- Candidate discovery used all paginated Blockscout holders for the Aave variable wstETH debt token `0xC96113eED8cAB59cD8A66813bCB0cEb29F06D2e4`.
- At the fixed block, direct `balanceOf` calls confirmed debt; Aave Protocol Data Provider `getUserReserveData(WETH,user)` confirmed WETH aToken balance and `usageAsCollateralEnabled`; Pool `getUserAccountData(user)` returned account-wide collateral, debt, weighted liquidation threshold, LTV and HF; Pool `getUserEMode(user)` returned eMode.
- Nonzero borrower debt summed to the variable debt token supply at the snapshot within the integer aggregation performed in the inventory. Health metrics are read from the deployed Pool, not inferred from DeFiLlama or token balances.
- The existing [Aave deployment ledger](../ethereum/lending/aave-v3.md) documents the Pool proxy, implementation, verified source bundle, reserve and eMode architecture. It notes the active implementation differs from the public upstream repository snapshot, so source attribution must use the deployed explorer bundle.

## Classification

**Rejected as a currently profitable Aave liquidation loop; near-liquidation monitors retained.** The only currently unhealthy paired accounts have dust wstETH debt; the material accounts remain healthy. This Aave result does not itself rule out other Aave collateral/debt pairs or any non-lending protocol composition.
