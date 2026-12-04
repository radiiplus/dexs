# Morpho USDC / wstUSR liquidation screen

**Snapshot:** Ethereum block `26,558,993`, hash `0x04f8d7cf88d8bab272eadd08ae4725b53b7629731ee333ce7bc66aec47a3b624`, timestamp `2026-12-04 19:50:11 UTC`. Research only; no state-changing transaction was submitted. Direct reads are retained in [the pinned record](data/morpho_wstusr_usdc_liquidation_2026-12-04.json).

## Result

A borrower found in the wider Morpho undercollateralized-position sample has a large USDC debt backed by wstUSR. At the fixed block, direct Morpho position and oracle reads imply health factor `0.0061078`, below the market liquidation threshold. This is not a liquidation opportunity.

Borrower `0xE08D97e151473A848C3d9CA3f323Cb720472D015` had `3,847,025,731,900,616,533` borrow shares and `4,059,319.784023881` wstUSR recorded as collateral. Applying Morpho's virtual-share conversion after accruing from the market's `lastUpdate` with the same-block `borrowRateView` and Taylor-compounding formula gives estimated debt of `688,979,561.14 USDC`. The stored market had not accrued for 2,678,604 seconds; the observed 800% annualized rate at 100% utilization makes omitting accrual material. The oracle price was `1,132,966,158,900,000,000,000,000`; Morpho values the recorded collateral at about `4,599,071.94 USDC`, yielding HF `0.0061078` at 91.5% LLTV.

Seizing all recorded collateral would require approximately `4,481,795.61 USDC` repayment under Morpho's 2.6167% liquidation incentive. The Morpho core held about `178.51m USDC`, enough for the principal of a no-fee Morpho flash loan, while this particular market had zero idle liquidity. Funding is not the limiting condition.

The collateral is absent. Morpho's wstUSR balance was zero, even though the recorded position was 2.42 times the token's entire `1,677,306.53 wstUSR` total supply. A read-only `liquidate` call for a one-wei seizure passed the health/amount path but reverted with `transfer reverted` when Morpho attempted to transfer collateral. Separately, a full-size ParaSwap estimate returned only `674.269451 USDC` for the recorded wstUSR at quote block `26,558,998` (the query allowed 100% max impact). This is an aggregator estimate, not execution proof, but is far below the estimated `$4.48m` repayment. **Classification: rejected; no currently settleable or profitable liquidation.**

## Source trace and accounting

Morpho Blue source at commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec), `src/Morpho.sol:347-416`: `liquidate` accrues interest, reads `oracle.price()`, rejects healthy borrowers, computes the incentive from LLTV, updates accounting, and transfers seized collateral at line 410. That transfer occurs before the optional callback and loan-token pull at line 414. A failed collateral transfer reverts the whole liquidation before repayment settlement.

The wstUSR proxy `0x1202F5C7b4B9E47a1A484E8B270be34dbbC75055` points to implementation `0x4d021a0949086d156746c6DFE9fA8d121A090279`, with verified source on [Blockscout](https://eth.blockscout.com/address/0x4d021a0949086d156746c6DFE9fA8d121A090279?tab=contract). `contracts/WstUSR.sol:98-107` derives `totalAssets` and `convertToAssets` from stUSR conversion accounting. `:118-123` calculates max withdraw/redeem from an owner's shares. `:223-228,299-302` routes redemption to `stUSR.withdraw`. The verified StUSR implementation `0xba1600735a039e2b3bf1d1d2f1a7f80f45973da7`, `contracts/StUSR.sol:78-84`, pays by transferring USR from stUSR.

At the pinned block, wstUSR `totalAssets()` returned about `1.900m USR`; converting this borrower's recorded collateral returned about `4.599m USR`. The stUSR contract held about `2.054m USR`; Morpho held no wstUSR. A share conversion preview is not a transferable collateral balance or proof that the underlying can be withdrawn and sold. The recorded Morpho position exceeds total wstUSR supply, so the live storage and token balance cannot jointly support the liquidation amount.

At the same block, stored market supply and borrow were each `519,544,674.460845 USDC`; accruing `500,143,428.121280 USDC` interest at the source-computed rate brings borrow assets to about `1,019,688,102.58 USDC`. Idle market liquidity remains zero. Morpho core held `178,513,199.504541 USDC`. Its `flashLoan` implementation at `Morpho.sol:422-430` returns principal in the callback without a protocol fee, so adequate flash principal exists even though the target market itself is fully borrowed.

## Exit estimate and costs

ParaSwap's price endpoint estimated `674.269451 USDC` to sell the full recorded wstUSR amount at block `26,558,998`, five blocks after the on-chain snapshot. The API request used `maxImpact=100`; this is not a transaction simulation or exact-block pool quote. The estimated output is about `$4.481m` below repayment required to seize all recorded collateral. Flash fees and gas cannot close that deficit. More directly, the currently observed Morpho collateral transfer reverts before the liquidator callback or repayment.

## Interpretation and remaining check

This is a deployed composition of Morpho borrower/oracle accounting and a share token whose displayed asset conversion is mediated by stUSR. It describes severe bad-debt exposure to lenders, not value extractable by a liquidator. A flashloan cannot supply the missing collateral for free; buying wstUSR or donating it to Morpho would add acquisition cost, while the inspected exit is dramatically below the oracle-priced repayment.

The cause of the recorded-collateral/token-balance divergence is unresolved. Replay the borrower's and market's `SupplyCollateral`, `WithdrawCollateral`, and `Liquidate` event history using an independent archive RPC before attributing it to a historical integration event, token upgrade, or another cause. The pinned direct reads and liquidation `eth_call` establish that the inspected liquidation path is unavailable at this block regardless of cause.
