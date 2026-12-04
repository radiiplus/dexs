# Morpho PT-reUSD Liquidation Candidate Follow-up

**Snapshot:** Ethereum block `26,557,066` (`0x1953a8a`), 2026-12-04 13:23:59 UTC. Read-only RPC and quote requests only; no transaction was submitted.

## Conclusion

The strongest position-level liquidation candidate found in this pass is a Morpho Blue USDC / PT-reUSD-10DEC2026 position. Its borrower is real, its debt and collateral were read from Morpho storage at the same pinned block as the market state and oracle, and a full-position liquidation has positive modeled proceeds at the quoted size.

It is **not currently executable**: the position's Morpho health factor is `1.00199353`, so Morpho rejects liquidation. It needs roughly a `0.199%` decline in the oracle price, more debt, or a collateral reduction that passes Morpho's health check. The route economics are therefore a **near-liquidation monitor with positive conditional PnL**, not a presently executable liquidation. This report does not claim that the market will reach the trigger.

At the pinned state, repaying all of the borrow would seize about `4.3803m` PT. The on-chain Pendle RouterStatic quote converts that exact PT amount into `3.9101m` reUSD. ParaSwap quoted `4.3628m` USDC for those reUSD at block `26,557,079`. Against about `4.2615m` USDC of debt, this is `~$101.2k` before gas. A further `1.5%` adverse route haircut leaves `~$35.8k`; budgeting `5.3m` gas at 10 gwei and the pinned Chainlink ETH price costs about `$84`, leaving approximately `$35.7k` in this stress case. Morpho Blue's USDC flash loan has no protocol fee in the inspected implementation, and the Morpho contract held about `$166.0m` USDC at the snapshot.

The positive model depends on the oracle price staying near the quoted liquidation value and on both swaps remaining available at execution. A cross-protocol token unit mismatch initially looked like a much larger edge: PT sells for about `0.893` reUSD, while reUSD was then quoted around `1.116` USDC. Composing both legs yields about `0.996` USDC per PT, close to the oracle's `0.99835`; the apparent 10% dislocation is not a profit source.

## Market and borrower evidence

| Field | Pinned value |
|---|---:|
| Morpho market ID | `0x1e9d614631a7df0ec07fb05b2c8cb2491575fd1a63a33bf187a6afb295a4fc64` |
| Loan token | USDC, `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| Collateral | PT-reUSD-10DEC2026, `0xeCfaFdC7741323a945A163ed068B5a3C43483957` |
| Oracle / IRM | `0x217d6DdCDB95112C51657F6270e8C079CFDB51f0` / `0x870aC11D48B15DB9a138Cf899d20F13F79Ba00BC` |
| LLTV / market fee | `91.5%` / `0%` |
| Borrower | `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2` |
| Debt after interest accrual to block timestamp | `4,261,516.673356 USDC` |
| Collateral | `4,674,412.596653 PT` |
| Morpho oracle price | `0.9983457469366566 USDC/PT` |
| Health factor | `1.0019935314` |
| Oracle-price fall to liquidation threshold | `0.1989565%` |
| PT maturity | 2026-12-10 00:00 UTC (`expiry()` = `1796860800`) |

The position values use the public Morpho `market(bytes32)` and `position(bytes32,address)` storage getters at block `26,557,066`. The position's borrow shares were converted with the accrued market borrow assets. The AdaptiveCurveIRM `borrowRateView` result was applied for the `144` seconds since `lastUpdate`, using Morpho's Taylor-compounded accrual formula. Health uses Morpho's floor-rounded collateral value and LLTV check. This accounts for the fact that `liquidate` accrues interest before checking eligibility.

The initial borrower query through block `26,557,043` returned 398 accounts and left `$163.7k` of aggregate debt unreconciled. A later complete scan, documented in [the flashloan composition follow-up](flashloan-composability-followup-2026-12-04.md), extended the event query through block `26,557,384`: it found 3,994 Morpho `Borrow` events and 406 unique accounts, read all accounts at Morpho index block `26,557,384`, and reconciled accrued position debt to market debt within `$0.021235`. The full borrower inventory is persisted at [morpho_pt_reusd_borrowers.json](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).

## Source trace and oracle behavior

### Morpho liquidation and flash loan

The Morpho Blue repository was inspected at commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec).

- `src/Morpho.sol:347-378`: `liquidate` accrues market interest, calls the configured oracle, rejects a healthy account with `ErrorsLib.HEALTHY_POSITION`, then computes the liquidation incentive as `min(1.15, 1 / (1 - 0.3 * (1 - LLTV)))`. For `LLTV = 0.915`, the factor is `1.026167265264238` (about `2.6167%`).
- `src/Morpho.sol:380-416`: repaid shares/assets and seized collateral are removed from the position, collateral is transferred to the liquidator, optional `onMorphoLiquidate` callback runs, and the loan token is pulled back from the liquidator. The function has no Aave-style close-factor cap. The borrower can be fully repaid if the caller supplies the full debt shares and the collateral covers the calculated seizure.
- `src/Morpho.sol:422-430`: `flashLoan` transfers the requested token amount, calls `onMorphoFlashLoan`, then pulls back exactly the principal. This implementation charges no flash-loan fee.
- `src/Morpho.sol:483-505,527-538` and `src/libraries/MathLib.sol:38-43`: interest accrual and the health check use the market state, oracle price, LLTV, and documented rounding described above.
- `src/libraries/ConstantsLib.sol:8-14`: oracle scale `1e36`, liquidation cursor `0.3e18`, and maximum incentive `1.15e18`.

At the snapshot, Morpho Blue held `166,011,262.755714` USDC in its core contract, versus the `4.2615m` needed for the loan-token flash leg. The individual market had `16,301,275.780813` USDC of accounting liquidity (`totalSupplyAssets - totalBorrowAssets`). Core token balance is the relevant amount for the public Morpho `flashLoan` function; it is not inferred from aggregate TVL.

### Oracle composition

The market's Morpho oracle is a verified `MorphoChainlinkOracleV2`. Its immutable getters show no vault conversions, the Ojo feed at `0x77ee147391eac11c92817e771860ff4aad265d89` as `BASE_FEED_1`, and zero for the other feeds. The Morpho oracle returns the Ojo feed's price scaled to Morpho's `1e36` convention.

The verified Ojo source at [Routescan](https://routescan.io/address/0x77ee147391eac11c92817e771860ff4aad265d89#code) identifies `OjoPTFeed`:

- `initialize` stores two feeds only if both are nonzero and have equal decimals (`src/OjoPTFeed.sol:19-30`).
- `latestRoundData` reads both feed answers, checks 24-hour staleness for nonzero update timestamps, and returns the lower answer (`src/OjoPTFeed.sol:72-96`).
- The deployed `FEED_1` is Pendle's `PendleChainlinkOracle` for market `0x13285bcbc27f92b47b4edb99d744c07b48c977c0`; its `twapDuration` is `900` seconds and `baseOracleType` is `1` (`PT_TO_ASSET`). The observed answer at the snapshot is `0.998345746936656623`.
- `FEED_2` is a `ChainlinkCurrentTimestampAdapter` wrapping `PendleSparkLinearDiscountOracle` `0x8e42d93eac7dfef8d061dd18a2acfc839e724309`. The linear oracle's immutable annual discount is `6%`; with about six days to maturity it returned `0.999105477549467276`. The wrapper makes its `updatedAt` the current block time. Ojo therefore selects the lower Pendle TWAP answer.

The Pendle source is from [`pendle-finance/pendle-core-v2-public` commit `82e69f0b2279c85f250a87cb0fe16a2b432ebb72`](https://github.com/pendle-finance/pendle-core-v2-public/tree/82e69f0b2279c85f250a87cb0fe16a2b432ebb72): `contracts/oracles/PtYtLpOracle/chainlink/PendleChainlinkOracle.sol:34-42,58-98,108-117` and `contracts/oracles/internal/PendleSparkLinearDiscountOracle.sol:10-46`. The oracle's 15-minute average resists one-block flash-loan price manipulation. Sustained market pressure could affect the TWAP, but no manipulation-cost model is claimed here.

### Exit path and quote evidence

At block `26,557,066`, a read-only `eth_call` to Pendle RouterStatic's `swapExactPtForTokenStatic(market, exactPtIn, reUSD)` returned `3,910,108.3559435317` reUSD for the full `4,380,274.9939` PT seizure. This call used the deployed Pendle RouterStatic at `0x263833d47eA3fA4a30f269323aba6a107f9eB14C` and the source interface `contracts/interfaces/IPActionMarketCoreStatic.sol:124-136`. The static AMM response includes a `193.1585` reUSD fee and `0.06115%` price impact.

ParaSwap's sell quote at block `26,557,079` routed the resulting reUSD through Fluid to USDT and then split USDT-to-USDC over Metric, Aerodrome CL, Uniswap V3/V4, Pancake, and Titan routes. It quoted `4,362,751.047093 USDC`, with estimated swap-route gas cost `$0.59`. The estimate is an off-chain aggregator quote, not a transaction simulation or guarantee of fill.

| Component | Amount |
|---|---:|
| USDC debt repaid | `4,261,516.67` |
| PT collateral seized | `4,380,274.99` |
| Pendle static quote | `3,910,108.36` reUSD |
| ParaSwap estimate | `4,362,751.05` USDC |
| Gross spread before gas | `101,234.37` USDC (`2.38%` of debt) |
| 1.5% adverse haircut on final quote | `65,441.27` USDC |
| Spread after that haircut | `35,793.11` USDC |
| Conservative gas budget | `$84` (5.3m gas at 10 gwei, using block-pinned ETH/USD) |
| Stress-case modeled net | `~$35,709` |

The 1.5% haircut is an analyst stress allowance, not a fee observed on-chain. The exact future route, output, and gas price are unknown. Morpho's market fee is zero and its flash-loan fee is zero; no second lender or fee is needed. A fallback flash source could materially increase costs and was not used in this estimate.

## Reachability, counterevidence, and interpretation

- The current health check blocks liquidation. The 0.199% price move is a threshold distance, not proof that the position will cross it.
- The account itself cannot arbitrarily withdraw collateral or borrow past the limit: Morpho checks health after those actions. A permissionless liquidator can only act after the oracle marks it unhealthy.
- A single flash loan cannot directly move this oracle in the same transaction because the active market-derived feed uses a 15-minute TWAP. Sustained selling or natural repricing could change the average; potential manipulation costs and arb response are unmodeled.
- PT-to-reUSD at `~0.893` is not PT-to-USDC. The reUSD-to-USDC aggregator leg was quoted near `1.116`; combined realization was `~0.996` USDC/PT, only about `0.24%` below the Morpho price. Treating the first leg alone as a 10% underpricing would be incorrect.
- The user can see a profitable estimated liquidation margin only if health crosses while roughly similar output routes remain. A sharp depeg could lower both the oracle and sell proceeds, or make the exit route unavailable, changing the result.
- No live transaction or state-changing operation was attempted. ParaSwap and Pendle API quotes are not guaranteed execution. The pinning is exact for all chain state and the RouterStatic quote; the aggregator route quote was 13 blocks later and is labeled separately.

## Latest full borrower-set recheck

At Ethereum block `26,558,621` (hash `0xb196d527ea2e8cbd0de33a2ae1df188c30cff7616274647c844e0fb9de13113a`, 2026-12-04 18:35:47 UTC), I re-read Morpho market state, its configured Ojo oracle, and all 406 addresses in the retained Borrow-event inventory at that same block. There were 215 nonzero-debt accounts. No material account was liquidatable using the stored market borrow totals and same-block oracle price (`0.99842381772 USDC/PT`). The lead borrower `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2` had about `4.261714m USDC` debt, `4.674413m PT`, and pre-accrual HF `1.00202538`; the next three material accounts were at HF `1.00583`, `1.00602`, and `1.00618`. The complete checked set is retained in [the borrower inventory](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).

This recheck did not include interest accrued during the 156 seconds since Morpho's stored market `lastUpdate`, so these health factors are slight overestimates; it did not discover a current eligible position. The Borrow-event inventory boundary remains the earlier block, so accounts first borrowing afterward are not included.

## New live Aave liquidation candidate — GHO debt / WBTC collateral

The refreshed Aave borrower screen also surfaced a position outside the original WETH/wstETH pair. At Ethereum block `26,559,941` (hash `0x09bcd04cc7849806ad607c1068e94d0917a99f0bb8aafb8ee0bc4cffb407e804`), direct Pool and Data Provider calls showed borrower `0xd05bc6f6dae2d04f8c0976e3e8061f92052b628d` at HF `0.9960385841`, eMode 0. It held `0.12123345 WBTC`, enabled as collateral, and owed `3,674.67347675 GHO`; it also had small wstETH and USDT collateral, and WETH/USDT debts. Pool account data reports total collateral base `561,204,581,613`, debt base `478,711,556,748`, and weighted liquidation threshold `8,496` (84.96%). This was an actually eligible borrower at the pinned block, not a historical or token-index-only match.

The WBTC reserve configuration returned LTV 81%, liquidation threshold 85%, liquidation bonus 5%, and liquidation protocol fee `2,000` bps of the bonus slice (20% of the bonus). The account HF is above the configured 0.95 close-factor threshold, so the deployed Aave liquidation branch permits at most 50% of the selected GHO debt reserve: `1,837.336738377 GHO`. Applying the deployed collateral-price and bonus calculation gives `0.04212302 WBTC` gross seizure; the protocol fee is `0.00040117 WBTC`, leaving `0.04172185 WBTC` for the liquidator. These values use the WBTC and GHO oracle answers at the same block. The exact raw inputs and rounded outputs are in [the candidate data](data/aave_v3_gho_wbtc_live_candidate_2026-12-04.json).

The best checked flash source is GHO itself from Balancer Vault `0xBA12222222228d8Ba445958a75a0704d566BF2C8`. Its balance was `40,612.7182 GHO` at the quote block and the Protocol Fees Collector returned a zero flash-loan fee percentage. That covers the `1,837.34 GHO` liquidation repayment by over 22 times. Aave's GHO aToken held about `46.98m GHO`, but Aave's flash premium was 5 bps; Balancer is cheaper at this snapshot. Morpho's core held only 10 GHO, so it was not a usable source for this amount.

ParaSwap v6.2 quoted selling the liquidator's WBTC amount through Uniswap V2 WBTC/WETH, Ring V2 WETH/USDC, and Maverick V2 USDC/GHO. At its pinned block `26,559,941`, it estimated `1,931.105101 GHO` before and `1,930.911990 GHO` after its 0.01% partner fee. Against the `1,837.336738 GHO` repayment and zero Balancer flash fee, the modeled gross margin is `93.575252 GHO`. ParaSwap estimated `425,900` swap-route gas and `$83.657187` in swap gas cost. That left only about `$9.92` before the Aave liquidation call, flash-loan callback, approvals/transfers, and settlement gas. At the pinned ETH price and fee level, that residual covers only roughly another 50,000 gas. A full liquidation plus flash callback cannot responsibly be called profitable on this evidence; no complete calldata simulation was performed.

At the later block `26,559,952` (hash `0xae0149b640aab01e268d7e8d1f277c36155575f71c8e56152244ff817b7afd73`), just eleven blocks later, direct `Pool.getUserAccountData` returned HF `1.0010940698`; the same account was healthy and no longer liquidatable. The latest WBTC oracle price was higher, so the maximum 50% GHO repayment would seize less collateral. ParaSwap's same-block quote returned `1,920.693984 GHO` after partner fee, against `1,837.337084 GHO` repayment: `$83.356899` gross. Its estimated swap gas alone was `$90.984097`, already about `$7.63` negative before liquidation or flash-loan execution. The opportunity therefore appeared briefly in the read-only state sequence, but neither the eligible block nor the latest block produces verified positive net economics. This candidate is **rejected for verified profitability**, and it is not currently eligible at the latest checked block.

### Source trace and limits

The active Pool proxy `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2` pointed to implementation `0x4295Fe69b3e978Eb511e4558B4407AD871612fCb`. The [Aave evidence ledger](../ethereum/lending/aave-v3.md) records that the Blockscout 44-file explorer source bundle was recompiled and matched to the deployed Pool runtime. The relevant deployed paths are `lib/aave-v3-origin-private/src/contracts/protocol/libraries/logic/LiquidationLogic.sol`: `executeLiquidationCall` line 166, `_calculateAvailableCollateralToLiquidate` line 583, and `_burnDebtTokens` line 506; `ValidationLogic.sol`: `validateLiquidationCall` line 253; and `FlashLoanLogic.sol`: `executeFlashLoan` line 57 and `_handleFlashLoanRepayment` line 215. The config and actual borrower eligibility are direct chain reads; ParaSwap's route amount and gas remain estimates, and the extra call gas remains unmeasured. No transaction or local state-changing fork operation was run.

The best realistic assessment is therefore: **brief liquidation eligibility at block `26,559,941`, followed by recovery above HF 1 at block `26,559,952`; no profitable opportunity was verified**. Recheck only if WBTC oracle/market basis widens or network fees fall enough to leave a materially larger margin after a full transaction gas estimate.

## Lower-fee Aave deployment expansion

To widen the borrower search beyond Ethereum, I used DeFiLlama's [Aave V3 chain breakdown](https://api.llama.fi/protocol/aave-v3) to prioritize Base and Arbitrum. At the API's latest data timestamp `1796419259`, Base reported `$382.75m` supplied and `$295.05m` borrowed; Arbitrum reported `$355.15m` supplied and `$275.19m` borrowed. These figures select markets for follow-up only and do not establish liquidator capital or user balances.

Direct RPC calls confirmed the Aave Pool/Data Provider reserve sets at Base block `66,177,429` (hash `0x4ccbe5d04125d781dbb838627dccc102acdbd656b3ce00b95525e2cf1128d73b`, 15 reserves) and Arbitrum block `530,254,282` (hash `0x1e9edae7c424a65900d9d0936b62587f640513dd85feab7c4c394aaa3ebabf95`, 20 reserves). Token addresses and reserve LTV, liquidation threshold, bonus, and status fields are retained in [the market universe snapshot](data/aave_l2_market_universe_2026-12-04.json). This is deployment/configuration evidence only; I did not infer borrower eligibility from it.

The next required step is a current borrower-address index on each network, followed by same-block Pool health and full-position reads. The available Blockscout token-holder endpoints returned HTTP 403 for both networks, and no borrower inventory was produced in this pass. Therefore Base and Arbitrum remain promising search avenues because of their size and lower execution costs, but **no borrower-verified opportunity has been identified there yet**. The specific blocker and next path are retained as `AAVE-L2-POSITION-SWEEP-01` in the candidate register.

### Lead borrower recheck

At block `26,559,213` (hash `0xc77eb7a938b8eabdbbc686f7f5e10d69f9578d4270453fe64ac4721dc812bf7f`, 2026-12-04 20:34:23 UTC), I directly re-read the lead account's market parameters, market state, position, oracle price and AdaptiveCurveIRM rate. Accruing 72 seconds of interest using Morpho's Taylor-compounding formula gives estimated debt `4,261,790.89 USDC`; the oracle price was `0.9984217033 USDC/PT`, collateral `4,674,412.60 PT`, and estimated HF `1.00200529`. It remains healthy. This confirms the earlier threshold distance has not been crossed; the all-borrower scan and the exit quote were not repeated at this latest block. Raw values and method are appended to the persistent [borrower record](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).

## Candidate status and next work

**Classification:** Near-liquidation / monitor, with positive conditional liquidation economics at the quoted size. **Currently executable:** no.

This is the first borrower-verified positive-margin candidate from the expanded DeFiLlama-led search, but it does not yet meet a stricter “execute now” criterion. The complete borrower scan later confirmed that this account is the closest active Morpho borrower at the tested snapshot, while the maximum accepted Pendle sale moved the oracle only 13.891 bp against its 19.93 bp threshold; see the flashloan composition follow-up. Continue screening other DeFiLlama lending markets for a currently unhealthy borrower and refresh this position and route only if its oracle approaches liquidation. No transaction is authorized or proposed by this report.

### Fresh position and exit recheck — block 26,559,454

At Ethereum block `26,559,454` (hash `0x4a69eaf45a19cdbfb15f6f56804aa9ebe23d6aed310d824bd6e83f8354415a97`), the lead borrower had estimated accrued debt `$4,261,821.23`, `4,674,412.596653` PT collateral, Ojo/Morpho price `$0.99843117597/PT`, LLTV `91.5%`, and HF `1.0020076623`. Morpho core held `$180.232m` USDC; it remains healthy and cannot currently be liquidated. Full repayment would seize about `4,380,213.22 PT` under the Morpho liquidation incentive formula `1.0261672653`.

The current Pendle hosted SDK (`GET /core/v2/sdk/1/convert`) returned, for a 50,000 PT input, a minimum output of `44,217.4731` reUSD after its requested 1% slippage setting. ParaSwap quoted `$49,349.1938` USDC for that minimum output at block `26,559,454` (its route estimate reports `$1.285` swap gas). Repaying the amount corresponding to 50,000 PT seized is approximately `$48,648.5590`; the modeled gross surplus is `$700.63` before Morpho liquidation gas, Pendle execution gas, bundling and any additional execution loss. The 10,000 PT screen gives only `$140.12` gross before those missing costs. These are partial-size sensitivities and depend on the borrower first becoming unhealthy.

A recent on-chain Pendle `Swap` event provides independent size evidence: at block `26,559,141`, tx `0xb98008f525a1e6ca4e397e1578b4ad8d8cd7dffa910bf58ed7517acd85af4cf0` sold `163,092.531934 PT` for `145,686.559239` SY (`0.8932755 SY/PT`). That matches the SDK's conservative output scale. In contrast, a direct RouterStatic `swapExactPtForTokenStatic` call returned `982,047.97` reUSD for 10,000 PT, while `getPtToAssetRate` was `0.9984307`; its full-size call also reverted with `MarketProportionTooHigh`. I excluded the anomalous static-helper amount from economics. The exact helper/deployment behavior remains unresolved, and the hosted SDK quote is not an execution simulation. The SDK returned a full-size minimum of `3.8715m` reUSD and ParaSwap estimated `$4.3184m` USDC, which would exceed the current debt by about `$56.6k`; **do not treat that full-size figure as executable** while the market-proportion limit and quote inconsistency remain unresolved.

This is still **near-liquidation / monitor**, not currently executable. At 50,000 PT, the path looks positive before full-bundle costs, but complete calldata execution, measured gas and same-transaction repayment were not validated. The updated raw calls, outputs, formulas and discrepancy are in [the borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).


### Full borrower-set recheck — block 26,559,863

At Ethereum block `26,559,863` (hash `0xf40dceac47d0f581f15698c2b5869f2adbf1d51c8594eeaf1d8ba2c664a4eb96`), I checked Morpho `Borrow` logs through the block via Routescan; no new borrower events appeared since the prior inventory boundary at block `26,559,364`. All 406 persisted borrower addresses were re-read from Morpho at the same block. 215 had nonzero debt, and none was liquidatable after applying the deployed IRM `borrowRateView`, 432 seconds of Taylor-compounded interest, the configured oracle price, and 91.5% LLTV.

The lead borrower had `$4,261,873.46` estimated accrued debt, `4,674,412.596653 PT` collateral, oracle `$0.99846776018/PT`, and HF `1.00203210`. It is slightly farther from liquidation than at block `26,559,454`. The near-threshold conditional exit figures above are not refreshed to this block; they remain conditional route evidence, not a current executable opportunity. Raw state and method are retained under `latest_direct_chain_recheck_2026_12_04_block_26559863` in the [borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).
