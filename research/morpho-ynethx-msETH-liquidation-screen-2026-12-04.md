# Morpho msETH / ynETHx Liquidation and Cross-Protocol Exit Screen

**Snapshot:** Ethereum block `26,558,596`, hash `0xa37c8d9170e926494bc57504cd61bd6ffdbb10e1645486dda9304bffcd039c29`, 2026-12-04 18:28:47 UTC. All contract reads and DEX quotes were read-only `eth_call`; no transaction or local state mutation was performed.

## Conclusion

The Morpho Blue market has currently liquidatable msETH borrowers, including an account with about `474.56 msETH` accrued debt and `449.78 ynETHx` collateral. Morpho’s core holds enough msETH to fund a principal-only flash loan. The borrower is real and liquidatable at the pinned block.

The opportunity fails at collateral settlement. Liquidation would seize about `442.06 ynETHx`. The largest direct Curve route, `ynETHx → WETH → msETH`, returns only `14.0524 msETH` against `474.5609 msETH` of flash principal. That is a gross loss of `460.5085 msETH` before gas. Smaller sampled sizes are also gross negative: repaying `0.1 msETH` returns `0.09553 msETH` after the two swaps. Morpho’s 2.6167% liquidation incentive cannot bridge the gap between its oracle value and executable exits.

YieldNest’s ERC-4626 preview reports `485.76 WETH` for the seized share amount, but the vault’s underlying buffer currently reports only `1.0783e-11 WETH` withdrawable. The `ynETHx/WETH` Curve pool has `12.0588 WETH` in its WETH reserve, which is far below the liquidation size. A possible second route through Metronome’s synthetic minting is unavailable: the live Metronome Pool has 12 configured DepositToken wrappers and none has `ynETHx` as its underlying asset.

**Classification:** *Currently liquidatable borrower; rejected as a profitable liquidation. The tested route has deeply negative gross settlement and indicates liquidator-negative collateral recovery / bad-debt exposure.* The broader token and market universe may contain other exits; none were established here.

## Discovery and live position

DeFiLlama’s token market listing surfaced the Curve `ynETHx/WETH` market; Morpho’s market listing surfaced `msETH` debt backed by `ynETHx`. The discovery screens were treated as leads. At the pinned block, Morpho Blue storage, the market oracle, loan-token balance, and all 21 borrower addresses surfaced as unhealthy by the Morpho health feed were re-read directly.

| Field | Pinned value |
|---|---:|
| Morpho market ID | `0xd2630c0ebf33ba83c82e8cd400a8e6345370238ca695ce58773b2d3e43de1b0a` |
| Loan / collateral | `msETH` / `ynETHx` |
| Oracle | `0xc28F86C86F79282E2d2A1f45442339C55f7eB22D` |
| LLTV | `91.5%` |
| Oracle price | `1.1015516459444543 msETH per ynETHx` |
| Largest borrower | `0x14bCD9da052Cdc6fE0b9446d5a616D5b7B4d4550` |
| Accrued debt, rounded up from shares | `474.560945 msETH` |
| Collateral | `449.781265 ynETHx` |
| Morpho health factor after interest accrual | `0.95535` |
| Liquidation incentive factor | `1.0261672653` (`2.6167%`) |
| Collateral seized for full debt repayment | `442.057182 ynETHx` |
| Morpho core msETH balance | `5,108.636549 msETH` |

The market’s stored state was last updated about `53,556` seconds before the block. I queried the configured AdaptiveCurveIRM’s `borrowRateView` and applied Morpho’s `wTaylorCompounded` accrual formula before converting the borrower’s debt shares to assets. The same accrued market state and oracle price were used for the borrower eligibility check. Twenty-one unhealthy-feed accounts were re-read; the register does not claim this is a complete inventory of healthy borrowers.

## Execution and settlement trace

1. Morpho `liquidate` accrues interest, reads the market oracle and rejects healthy positions. This borrower is below the `91.5%` LLTV threshold, so the health gate is open.
2. For this LLTV, Morpho’s incentive formula gives a `1.0261672653` seizure factor. Full repayment of `474.560945 msETH` removes approximately `442.057182 ynETHx` from the borrower.
3. The best directly checked settlement path swaps ynETHx to WETH on Curve pool `0xd65ed4bce447195187f37ce7d82f56adf1826f8f`, then WETH to msETH on Curve pool `0xa4c567c662349bec3d0fb94c4e7f85ba95e208e4`.
4. At the same block, the first pool held `290.099692 ynETHx` and `12.058841 WETH`; the second held `5,276.433430 msETH` and `327.406501 WETH`. Exact-input `get_dy(int128,int128,uint256)` calls returned the following amounts:

| msETH repaid | ynETHx seized | WETH after first Curve swap | msETH after second swap | Gross delta |
|---:|---:|---:|---:|---:|
| 0.1 | 0.093157 | 0.081290 | 0.095528 | -0.004472 |
| 1 | 0.931565 | 0.802321 | 0.942540 | -0.057460 |
| 10 | 9.315653 | 6.556122 | 7.682240 | -2.317760 |
| 100 | 93.156528 | 11.734875 | 13.719846 | -86.280154 |
| 474.560945 | 442.057182 | 12.020778 | 14.052403 | -460.508542 |

The two pools quote a negative gross delta at every sampled size; the larger quote is also reserve-limited. These figures already exclude gas, which would make each result worse. Morpho Blue’s `flashLoan` pulls back the principal and charges no fee in the inspected implementation. The tested source is msETH, because it is the liquidation debt asset; a flash loan does not solve the missing collateral exit.

## YieldNest redemption path

The ynETHx proxy is `0x657d9ABA1DBb59e53f9F3eCAA878447dCfC96dCb`; its current EIP-1967 implementation pointer at the snapshot is `0x9c1713bc42dcf621038f4016664ffab096a05410`. Its ERC-4626 `asset()` is WETH. At the pinned block:

- `previewRedeem(442.057182 ynETHx)` returned about `485.764496 WETH`.
- The configured buffer strategy’s `maxWithdraw(ynETHxVault)` returned `0.000000000010782995 WETH`.
- The vault’s `maxWithdraw` and `maxRedeem` are bounded by that buffer capacity, and `_withdraw` calls the buffer strategy to transfer the assets.

The source behavior is in YieldNest `yieldnest-vault` commit [`680d74bc22bec02b8dd653307339bd067b42e1ae`](https://github.com/yieldnest/yieldnest-vault/tree/680d74bc22bec02b8dd653307339bd067b42e1ae), `src/BaseVault.sol:239-253,260-271,364-390,596-601`. The live implementation’s verified Blockscout source matches this vault interface. YieldNest’s [ynETHx documentation](https://docs.yieldnest.finance/protocol-design/max-vaults/yneth-max-ynethx) describes instant withdrawals as buffer-dependent and says withdrawals pause if the buffer is depleted. At this snapshot, the ERC-4626 conversion estimate cannot be realized in a same-transaction liquidation at meaningful size.

## Metronome secondary mint path

Metronome documents a collateralized synth marketplace that allows users to mint synthetic assets against supported collateral, then exchange synthetic assets subject to its minting constraints and fees ([Synth Protocol](https://docs.metronome.io/metronome-synth/metronome-synth-protocol), [Synth Marketplace](https://docs.metronome.io/metronome-synth/metronome-synth-protocol/synth-marketplace)). This looked like a possible route from seized ynETHx into msETH.

The live Ethereum Pool `0x3364f53cB866762Aef66DeEF2a6b1a17C1F17f46` returned 12 registered DepositToken wrappers at the snapshot. Their on-chain `underlying()` values do not include ynETHx, and `doesDepositTokenExist(ynETHx)` returns false. Metronome’s source evaluates account collateral through each registered wrapper and its collateral factor (`contracts/Pool.sol:289-302`); its `getDepositTokens` and `doesDepositTokenExist` functions expose the accepted set (`Pool.sol:342-352,376-378`), and only governance can add a validated DepositToken wrapper (`Pool.sol:713-733`). Source snapshot: [`autonomoussoftware/metronome-synth-public` commit `1852ce00751499beccf302d324687be3ad9bd27f`](https://github.com/autonomoussoftware/metronome-synth-public/tree/1852ce00751499beccf302d324687be3ad9bd27f). Thus, the proposed collateral-to-synth leg is not reachable in the current deployment configuration.

## Source and deployment evidence

- Morpho Blue source: [`morpho-org/morpho-blue` commit `e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec). `src/Morpho.sol:347-416` covers liquidation eligibility, incentive calculation, collateral seizure and repayment; `src/Morpho.sol:422-430` covers the no-fee principal flash loan; `src/Morpho.sol:483-505` accrues interest before liquidation.
- Morpho, market, oracle, borrower positions, and msETH balance were read from Ethereum RPC at block `26,558,596`. Source and arithmetic details are retained in [the machine-readable record](data/morpho_msETH_ynETHx_liquidation_2026-12-04.json).
- Curve pools and their token balances were identified through on-chain `coins(uint256)` / `balances(uint256)` reads; all route values are pinned `get_dy` calls at the same block. DeFiLlama’s [ynETHx market listing](https://defillama.com/token/YNETHX) and [yield pool record](https://defillama.com/yields/pool/08d9e568-98b5-4957-bad6-e69ed4cf0d76) were discovery references, not liquidity proof.
- YieldNest proxy implementation was read from its EIP-1967 implementation slot. Its buffer, `asset`, `previewRedeem` and buffer `maxWithdraw` were read at the pinned block; implementation source is published by [Blockscout](https://eth.blockscout.com/address/0x9c1713bc42dcf621038f4016664ffab096a05410#code).
- Metronome’s live Pool returned the supported DepositToken set, underlying tokens and collateral factors via read-only calls at the same block.

## Candidate register and next checks

### Additional exit venue check

At a separate latest-state read, Ethereum block `26,558,636` (hash `0xfd789248e37fcf1aeecca3629b877f341e09a3743c8faadf31f5b9b65452cc61`), I checked the Uniswap V3 factory for the direct ynETHx/WETH pair at all standard fee tiers (100, 500, 3,000, and 10,000 ppm). Each `getPool` call returned the zero address, so there is no deployed Uniswap V3 pool to quote as a second direct exit at that snapshot. This is a venue existence check, not a complete scan of routers, private RFQ liquidity, or every Ethereum AMM. The RPC did not provide archive calls at the original block without a provider token, so these factory reads are recorded at the later fixed block rather than mixed into the original quote table.

| Field | Result |
|---|---|
| Hypothesis | Morpho liquidation bonus plus Curve exit or YieldNest redemption yields enough msETH to repay a flash loan; Metronome synth mint could provide an alternate route |
| Conditions met | Real borrower; current Morpho health check allows liquidation; loan-token flash principal is available; oracle-priced shares produce a positive nominal incentive |
| Counterevidence | Every sampled Curve size is gross negative; large quote reaches the pool’s WETH reserve ceiling; YieldNest immediate buffer is negligible; Metronome has no ynETHx DepositToken |
| Artificial trigger | None needed for current eligibility; flashloan only funds the debt repayment |
| Status | Rejected as profitable; retain as current liquidation and collateral-realizability monitor |
| Next investigation | Recheck if YieldNest buffer liquidity or an additional deep ynETHx exit appears; inspect other active Morpho liquidations where seized collateral has multiple genuinely executable exits |

