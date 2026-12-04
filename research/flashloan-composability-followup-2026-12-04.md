# Flashloan Composability Follow-up: Morpho Blue × Pendle × reUSD

**Snapshot:** Ethereum block `26,557,066` (`0x1953a8a`), 2026-12-04 13:23:59 UTC. The source and fork analysis below concerns a specific multi-protocol path. No live transaction was sent.

**Latest eligibility recheck:** At Ethereum block `26,558,516` (2026-12-04 18:14:47 UTC), read-only calls to Morpho Blue and the configured oracle showed the closest previously identified borrower remained healthy: oracle price `0.9984194616772039 USDC/PT`, debt approximately `4,261,702.767077 USDC`, collateral `4,674,412.596653 PT`, estimated LLTV health factor `1.002024`, and about `20.20 bp` price decline to threshold. Morpho market state had been updated 12 seconds earlier. The queried borrower was not liquidatable by the storage-derived check. This refresh covered the lead position, not the entire borrower set or exit quotes. Machine-readable values are in [the persistent borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).

## Question and result

Can a flashloan-funded Pendle market trade change the price Morpho uses quickly enough to make a healthy borrower liquidatable, so that a liquidator can repay Morpho debt, seize collateral, sell it through Pendle and Fluid, and retain a profit?

The composition is real and the borrower is close to liquidation, but **the flashloan-triggered path is rejected**. A large same-block Pendle PT sale materially changed Pendle's stored implied-rate field in an isolated Anvil fork. Morpho's Ojo/Pendle 15-minute TWAP did not move at all beyond the one-second control drift. Morpho therefore continued to consider the borrower healthy, and the liquidation path remains closed. The positive liquidation margin in [the borrower-level follow-up](defillama-profitable-candidate-followup-2026-12-04.md) applies only if the account becomes unhealthy through an independently sustained oracle change or borrower debt/collateral change; it is not an atomic flashloan profit.

## Participating systems and assumptions

1. **Morpho Blue** holds USDC debt and PT collateral, checks a market-configured oracle during liquidation, and offers an unpermissioned USDC or PT flash loan if its core has the token balance.
2. **Pendle V2** trades PT-reUSD against SY-reUSD. A PT sale updates the market's stored implied rate and its oracle observations.
3. **OjoPTFeed / MorphoChainlinkOracleV2** report a conservative price to Morpho. Ojo chooses the lower of a Pendle market TWAP and a deterministic Pendle linear-discount feed.
4. **Fluid and other DEX routes** provide the current reUSD-to-USDC exit path for seized PT. They do not set the Morpho oracle in this market.

The Morpho market is `0x1e9d614631a7df0ec07fb05b2c8cb2491575fd1a63a33bf187a6afb295a4fc64`: USDC loan token, PT-reUSD-10DEC2026 collateral, `91.5%` LLTV, zero market fee. The checked borrower `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2` had `$4.2615m` accrued debt, `4.6744m` PT collateral, and HF `1.00199353`. Its oracle threshold was about `19.90` basis points below the current price. These are same-block chain reads. The later market-wide event-derived borrower scan and reconciled position snapshot are recorded in [the persistent borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json). At block `26,557,384`, Morpho held `150.132m` PT and `164.020m` USDC, enough for either contemplated flash-loan asset at the modeled size.

## Source trace

Morpho Blue was inspected at commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec):

- `src/Morpho.sol:347-378`: `liquidate` accrues interest, reads `IOracle.price()`, and reverts with `HEALTHY_POSITION` when the position passes the LLTV test. The liquidation incentive is `min(1.15, 1 / (1 - 0.3 * (1 - LLTV)))`.
- `src/Morpho.sol:422-430`: `flashLoan` transfers the requested token, calls the receiver, then pulls back exactly the principal. It has no protocol fee.
- `src/Morpho.sol:483-505,527-538`: interest accrual happens before the liquidation health check.

Pendle V2 was inspected at commit [`82e69f0b2279c85f250a87cb0fe16a2b432ebb72`](https://github.com/pendle-finance/pendle-core-v2-public/tree/82e69f0b2279c85f250a87cb0fe16a2b432ebb72):

- `contracts/core/Market/PendleMarketV7.sol:170-196`: `swapExactPtForSy` computes the trade and calls `_writeState` before executing an optional swap callback.
- `contracts/core/Market/PendleMarketV7.sol:318-335`: `_writeState` writes an observation using the prior stored `lastLnImpliedRate`, then stores the new market implied rate.
- `contracts/oracles/PtYtLpOracle/chainlink/PendleChainlinkOracle.sol:34-42,58-98,108-117`: the deployed Pendle feed is configured for a 900-second TWAP and `PT_TO_ASSET` rate.
- `contracts/oracles/PtYtLpOracle/PendlePYOracleLib.sol:20-27,65-82`: PT-to-asset pricing uses the market's cumulative implied-rate observations; a zero-duration read would instead return stored spot, but this deployment is configured for 900 seconds.
- `contracts/core/Market/OracleLib.sol:139-210`: observation queries interpolate cumulative implied-rate observations at the requested timestamps.

The deployed Ojo feed is verified at [Routescan](https://routescan.io/address/0x77ee147391eac11c92817e771860ff4aad265d89#code). Its source is `src/OjoPTFeed.sol:72-96`: it reads two feed answers and returns the lower. At the pinned block, Pendle's feed answered `0.998345746936656623`; the 6%-per-year linear-discount feed answered `0.999105477549467276`. Ojo chose the lower Pendle TWAP answer. The Morpho oracle wraps this Ojo value using a `1e36` price scale.

## Local fork experiment

Anvil `v1.10.1` forked Ethereum at block `26,557,066` using `https://ethereum-rpc.publicnode.com`. The experiment altered only local Anvil state:

1. Impersonate the Morpho Blue address locally and transfer `6,000,000` PT into Pendle market `0x13285bcbc27f92b47b4edb99d744c07b48c977c0`.
2. In the same locally mined block, call `swapExactPtForSy` with that full PT amount.
3. Read the Morpho oracle immediately after the swap.
4. Reset to the same fork block, mine an empty control block, and read the oracle again.

Both local transactions succeeded; the market swap used `165,689` gas. The stored Pendle `lastLnImpliedRate` changed from `111050729904968329` to `177413887015943750` (a `59.76%` relative change in that annualized implied-rate field). **Morpho's oracle did not move:** its answer after the sale matched the empty-block control exactly, with only `0.0000352` basis points of one-second time drift. The trade's measured oracle effect versus control was zero basis points. A same-block local `eth_call` to Morpho `liquidate` with the borrower's full debt shares reverted with `position is healthy` after the PT sale.

The large percentage change in `lastLnImpliedRate` is not a 59.76% token-price change. It is the AMM's stored implied yield rate; its effect on the loan's 15-minute TWAP was absent in the same block. The experiment used a local impersonated token transfer, not a deployed flash-loan receiver, because the oracle result depends on market state and block timestamp rather than on how the PT was funded. It is a local fork state experiment, not a transaction simulation against live state.

## Can the state be retained long enough to affect Morpho?

An additional local fork branch left the 6m PT sale in place, increased local time by 900 seconds, mined, then read the oracle. After that full TWAP interval, the oracle was `0.9973635386428967`, a `9.84` basis-point fall from the pre-sale answer. That is approximately half of the borrower's `19.90` basis-point liquidation distance. This shows that sustained Pendle market pressure could eventually affect this oracle.

The sustained case does not satisfy the flashloan loop. A Morpho flash loan must be repaid before the transaction ends; buying back the PT in that same transaction restores the spot state before time accumulates into the TWAP. Holding the depressed market state for 15 minutes requires inventory or ordinary borrowing over multiple blocks, and the separate funding, unwind, price-impact, and adversarial-arbitrage costs have not been shown profitable. No profit is attributed to this path.

## Separate natural-liquidation economics

At the pinned block, the source liquidation formula gives a `1.0261673` factor (about `2.6167%`). Full repayment of the highlighted borrow would seize about `4.3803m` PT. Pendle RouterStatic's exact-size read-only quote at block `26,557,066` returned `3.9101m` reUSD; ParaSwap quoted `4.3628m` USDC for that reUSD at block `26,557,079`. The estimated spread was `$101.2k` before gas, or about `$35.7k` after a 1.5% adverse exit haircut and an `$84` gas reserve.

Those costs describe a liquidator if the borrower is eligible while similar exit liquidity remains. They do not pay for manipulating the oracle; the borrower is currently healthy, and the fork test shows the flashloan-funded same-block price action cannot make it eligible.

## Other composability paths screened

- **Silo v1 × Pendle PT:** `silo-finance/silo-core-v1` at commit `9eb2ce56106f11507964d02fb4aecf222b0c095d` contains asset-specific Pendle price providers configured with a 1,800-second oracle duration (for example `contracts/priceProviders/pendleTokens/PendleEzETH250424PriceProviderEth.sol` and `PendlePTrsETH27JUN2024PriceProviderEth.sol`). They use Pendle oracle reads, not the instantaneous market rate. The checked hard-coded examples are 2024 maturities, so they are not live candidates in this pass.
- **Silo v1 × Curve LP:** `contracts/priceProviders/curveLPTokens/nonPeggedAssetsPools/CurveNPAPTokensPriceProviderETH.sol` prices LP tokens through Curve `lp_price()`, while the pegged-pool provider uses `get_virtual_price()`. A one-block swap changes reserves/spot but does not itself give the attacker the pool's LP claim; a temporary deposit/withdraw also pays the pool's fees and does not establish a profitable collateral mark. No live borrower/market using a manipulable provider was identified, so this remains a source-level rejection rather than a deployment-wide proof.
- **Euler V2 × Uniswap V3:** the inspected oracle adapter design is a configurable TWAP (`twapWindow`); an atomic swap does not persist into the average used by the lending market. No deployed borrower-level candidate was selected from this path.
- **Fluid lending × Fluid DEX:** official documentation describes oracle checks using multiple TWAP checkpoints and Chainlink comparisons. This is relevant to shared liquidity but does not provide a same-block price input for the lending vault in the reviewed architecture.

## Venus spot sentinel × keeper × persistent market controls

This is a useful example of a multi-contract chain in which an ephemeral DEX state can cause a durable state change in a separate lending system. It is **not currently a profitable extraction candidate**.

The source inspected is `VenusProtocol/venus-periphery` commit `0289bf030a943a8f34a073f3a2965b15befc9506` (2026-11-27). The Ethereum deployment registry in that checkout lists `DeviationSentinel` proxy `0x7D0EFA41eBF1aF242A37174E1E047bD6ea1b1B9c`, `SentinelOracle` proxy `0x444C53E194B40c272fAd683210e2cB1c16Ab132e`, and `EBrake` proxy `0xCD09042c5DFFed762998Df9a058ec5944e39949B`. Read-only calls against Ethereum's public RPC confirmed the sentinel's immutable oracle and EBrake pointers match the latter two deployed addresses. The current deployment registry is source evidence for addresses; this pass did not reconstruct each proxy implementation, token configuration, trusted keeper, configured DEX pool, or ACM grant from historical events, so no claim is made that a specific Ethereum market is currently exposed.

Exact source path:

- `contracts/Sentinels/DeviationSentinel.sol:105-107` rejects callers that are not in `trustedKeepers`.
- `:192-212` reads a configured market's underlying token, requires its monitoring config to be enabled, re-runs the deviation test on-chain, and then routes `sentinelPrice > oraclePrice` to `EBrake.pauseBorrow(market)`. If sentinel price is less than or equal to the ResilientOracle price, it calls `EBrake.decreaseCF(market, 0)` and `EBrake.pauseSupply(market)`.
- `:221-247` compares the prices and considers a deviation present at or above the configured percentage. Its zero-price branch also classifies the difference as a deviation.
- `contracts/Sentinels/Oracles/UniswapOracle.sol`, `CurveOracle.sol`, `PancakeSwapOracle.sol`, and `AerodromeSlipstreamOracle.sol` use instantaneous DEX reads (`slot0`, `get_dy`, or equivalent) per the official Venus reference. These prices feed the SentinelOracle comparison, not the lending liquidation oracle.
- `contracts/EmergencyBrake/EBrake.sol:194-222` lowers collateral factor only when it is above the requested value. On the isolated-pool path it reads the current liquidation threshold and passes that same value to `setCollateralFactor`; on the core path it likewise passes through `currentLT`. Thus this response does not lower liquidation threshold or make existing accounts newly liquidatable. The EBrake interface documents recovery via governance restoration and snapshot reset.

Conditional state sequence: a participant could flashloan-funded trade a configured DEX pool far enough to exceed the deviation threshold; an independently authorized keeper would then need to call `handleDeviation` while that spot remained displaced; the on-chain recheck could persist a borrow pause or zero collateral factor plus supply pause after the flashloan trade is unwound. The keeper's transaction is an indispensable external actor and timing condition. If no trusted keeper call lands inside the manipulation window, there is no durable Venus state transition. A public caller cannot substitute for the keeper.

The persistent response is designed to constrain borrowing or new supply. Existing debt repayment, liquidation eligibility, and liquidation threshold are not enhanced for an extractor. A borrow pause can block new borrowing; a zero collateral factor blocks new borrowing against the asset; a supply pause blocks new mint/supply. The code does not pay the actor or create a right to withdraw another user's assets. The plausible effect is market disruption or griefing, while the actor bears DEX fees, price impact, flashloan fee, gas, and potentially the cost of a keeper transaction that reverts or does not observe the deviation. A secondary hedge or short could monetize an anticipated freeze, but that adds an external market and is not supported by an on-chain risk-free edge in the evidence reviewed.

**Disposition:** structurally composable, conditionally persistent, but rejected as a profitable flashloan extraction path absent a separately demonstrated external position. The Ethereum deployment wiring is partly confirmed; active market/keeper/pool configuration and any keeper ordering opportunity remain unverified. It must not be described as an exploitable Venus price oracle: Venus's sentinel consumes the DEX spot only for a restricted response, while ResilientOracle remains the lending/liquidation price source.

Related official references: [DeviationSentinel](https://docs-v4.venus.io/technical-reference/reference-periphery/deviation-sentinel), [EBrake](https://docs-v4.venus.io/technical-reference/reference-periphery/ebrake), [Venus oracle architecture](https://docs-v4.venus.io/technical-reference/reference-oracle/deviation-bounded-oracle), and [Ethereum deployment registry](https://docs-v4.venus.io/deployed-contracts/periphery).

## Jupiter Perps PnL × JLP collateral × Jupiter Lend: current state and atomicity test

This is a more economically direct cross-protocol chain than the Venus sentinel: Perps trader PnL changes the value of JLP, and Jupiter Lend accepts JLP as collateral. The fresh API snapshot confirms exposure but still does not support a flashloan profit.

At 2026-12-04 13:54 UTC, the documented Jupiter Borrow read endpoint returned 89 main-market vaults. Five used JLP collateral: IDs `8`, `10`, `34`, `58`, and `106`. JLP/USDC vault 8 reported 9,808 positions, 67,460,078.418424 JLP supplied, 149,163,045.613763 USDC debt, 85% collateral factor, 90% liquidation threshold and 3% penalty. JLP/JupUSD vault 58 reported 1,319 positions, 1,014,007.591906 JLP supplied and 2,066,960.732529 JupUSD debt with the same risk parameters. Jupiter's API reports oracle account `2ut2BsiJP3DVdxvPvYWxuLgjHvx2nFLtxNM6j6GzdNYT`, Chainlink source `AyxByfn15hAEhR4G2jR89kqEXZwbaWX4sgyTpGCxSom8`, and equal operate/liquidation JLP prices of `$3.48144128`. These are live API fields, not independently decoded historical account state; the read did not include individual position HF or a finalized slot.

The candidate composition requires a Perps action that reduces JLP pool NAV, a separate lending account whose JLP collateral crosses its liquidation threshold, and a way for the actor to retain Perps gains or otherwise extract value from the resulting lending state. JLP is the Perps counterparty, so a trader win is a real pool loss and falls pro rata across JLP shares. If the borrower itself holds fraction `f` of total JLP supply, its collateral also absorbs roughly `f` of that pool loss. The 85% collateral factor and 90% liquidation threshold leave a 5 point LTV band; for a position opened at the collateral factor, a relative JLP decline of about `1 - 0.85/0.90 = 5.56%` would be needed to reach threshold, before interest/fees. This threshold math is illustrative and does not establish an actual account's leverage.

The artificial trigger needed for a flashloan path is absent in the reviewed evidence. Jupiter Lend reports Chainlink as the JLP price source, not an AMM spot quote. The Jupiter Perps API describes open/close requests with a maximum execution delay of 45 seconds and a token-specific maximum price-impact fee (up to 0.94% in the current SOL market response); this is keeper-mediated execution, not an atomic swap callable and reversible inside a flashloan transaction. The Perps program source repository was not available at the attempted official `jup-ag/perpetuals` GitHub URL, so the execution assumptions here are based on official API/docs rather than source-level reconstruction. The API provides aggregate vault counts and totals, but `/borrow/positions` requires borrower addresses; this pass did not recover every position owner or calculate their HF.

**Disposition:** live structural coupling and substantial borrower count confirmed, but no flashloan-controlled mechanism that makes Perps pay the actor was identified. Pool PnL loss is an economic event, not free value created by borrowing capital temporarily. The active collateral marks use a reported Chainlink source, and asynchronous Perps execution cannot be completed within the flashloan repayment transaction. Rejected as a currently profitable artificial-state loop; retain as a monitoring candidate for live JLP NAV/oracle divergence and near-threshold borrower inventory.

## Euler V2 ERC-4626 collateral conversion: source screen

Euler's official documentation says the router can price ERC-4626 shares by calling `convertToAssets`, which makes donation-sensitive external vaults a plausible source of cross-protocol mark changes. The same documentation says EVK vault conversions use virtual deposits and internal balance tracking to resist donation and rounding manipulation; the EVK exchange rate includes a virtual deposit. EulerEarn's repository similarly says it adopts EVK-style virtual-amount conversions and internal balance tracking.

The composition would require a live liability vault to accept an external ERC-4626 collateral vault whose `convertToAssets` rate can be shifted by a temporary action, and then allow the borrower to retain debt after that rate reverts. Euler's EVC account checks are performed after batches, so a transiently healthy intermediate operation alone does not establish extraction; the final account must still pass the health check using whatever state the oracle actually reports at batch end. The published Euler Data API V3 inventory endpoint (`https://v3.euler.finance/v3/evk/vaults?chainId=1&limit=5`) returned HTTP error code `1010` in this environment. As a result, no active external-vault collateral route or borrower was selected, and this remains a source-screen rejection/unresolved family rather than a deployment finding.

Sources: [Euler EVK overview](https://docs.euler.finance/curate/vaults/evk/overview/), [Euler Data API](https://docs.euler.finance/build/data-querying/euler-v3-api/), [Euler Vault Kit share pricing](https://github.com/euler-xyz/euler-vault-kit/blob/master/docs/whitepaper.md), [EulerEarn protections](https://github.com/euler-xyz/euler-earn), and [Euler Price Oracle repository](https://github.com/euler-xyz/euler-price-oracle).

## Register status

| Candidate | Status | Evidence / remaining work |
|---|---|---|
| Morpho PT-reUSD natural liquidation | Near-liquidation / monitor; positive conditional liquidation estimate; not currently executable | Borrower state and exit route are verified, but eligibility requires an external change. See [position follow-up](defillama-profitable-candidate-followup-2026-12-04.md). |
| Flashloan sale into Pendle to liquidate the Morpho borrower in the same transaction | Rejected for this deployment | A 6m PT sale changed Pendle spot state on a local fork, but changed Morpho's TWAP by zero basis points in the same block; no profit can be booked through this liquidation path. |
| Sustained Pendle repricing held for 15 minutes | Unresolved, not a flashloan opportunity as modeled | A 6m PT sale held locally for 900 seconds moved the oracle `-9.84` bps, short of the borrower's `-19.90` bps trigger. Funding, exact trade sizing, unwind and cross-market response remain unmodeled. |

## Next investigations

1. Find a deployed lending market that reads an AMM's same-block spot rate (or a non-time-weighted share conversion) and pair it with a separately reversible source of temporary capital.
2. Continue screening cross-protocol rates and withdrawal/redemption receipts rather than treating the Morpho position as the conclusion.
3. Enumerate and verify actual borrowers/configuration for any spot-oracle or rate-provider integration before modeling profit.
4. Retain the 406-account borrower snapshot and rerun it only if this market's collateral mix, oracle, or borrower positions change.
5. Continue into direct accounting compositions (for example, lending collateral whose on-chain share conversion or redemption state can be transiently moved) and require that a downstream protocol lets value leave before the temporary state is reversed.


## Follow-up: Pendle PY mint closes the PT flash-loan repayment leg, but does not reach a liquidatable borrower

A closer look at Pendle's SY/PY accounting changes one part of the earlier assessment. The PT sold to move the market does not need to be bought back through that market: the sale proceeds can be sent to the matching Yield Token contract and `mintPY` can issue replacement PT and YT. This is a real cross-feature path worth tracking because it can repay a same-transaction PT flash loan while leaving Pendle's market price state displaced across blocks.

### Source path and defense coverage

At Pendle V2 commit [`82e69f0b2279c85f250a87cb0fe16a2b432ebb72`](https://github.com/pendle-finance/pendle-core-v2-public/tree/82e69f0b2279c85f250a87cb0fe16a2b432ebb72):

- `contracts/core/Market/PendleMarketV7.sol:172-201` executes `swapExactPtForSy`, accounts for the PT input and SY output, and writes market state. The pool enforces a maximum market proportion; at the earlier 6m test size the trade passed, while a 12m static quote was already identified as above the 96% proportion limit.
- `contracts/router/ActionMiscV3.sol:57-63` exposes `mintPyFromSy` as a separate router action. `contracts/router/base/ActionBase.sol:111-121` transfers SY to the YT contract and invokes `mintPY`.
- `contracts/core/YieldContracts/PendleYieldToken.sol:86-105,301-317,348-350` documents and implements tokenizing SY into equal PT and YT quantities, with output calculated from the SY exchange rate. This operation does not trade through `PendleMarketV7`; it therefore does not itself buy PT back against the market whose implied rate was depressed.
- The price defense remains independent: `contracts/oracles/PtYtLpOracle/chainlink/PendleChainlinkOracle.sol:34-42,58-98,108-117` configures a 900-second PT-to-asset oracle, and `PendlePYOracleLib.sol:20-27,65-82` reads cumulative market observations. PY minting can retain the displaced market state, but it cannot make the lending oracle consume a same-block spot move.

The market proportion check is a meaningful size defense: a pool cannot accept arbitrary PT pressure. The oracle's 900-second observation window is a time defense: a successful market trade has to remain displaced long enough before its effect is fully reflected. PY minting bridges the repayment/holding-time problem, but does not bypass either control.

### Local fork reproduction

A second read-only fork experiment used Ethereum block `26,557,295` as the fork base and changed only local Anvil state. A locally impersonated Morpho Blue address supplied the test account with 6,000,000 PT; the test account transferred PT to Pendle market `0x13285bcbc27f92b47b4edb99d744c07b48c977c0` and called `swapExactPtForSy`. That local trade succeeded. It received `5,353,674.331409955871774040` SY (18 decimals), an effective mint conversion of about `0.892279 SY/PT`.

The test then transferred that SY to YT `0xA8bD3B21291AcE53927b35563fc80615919E63D7` and called `mintPY`. It received `5,983,544.823848` PT and the same amount of YT. The PT shortfall against the 6m flash-loan principal is `16,455.176152` PT (about `0.2743%` of the principal). At the pinned conversion rate this is roughly a $16.5k equivalent top-up, subject to the actual PT/SY/reUSD execution rates and fees. The test did not fund that shortfall or claim it can be covered profitably.

After advancing local time by 900 seconds while leaving the market displaced, Ojo's answer was `0.997379310275250509`. The pre-trade fork answer was `0.998355601128743683`, a `9.779` basis-point reduction. The answer immediately after the PY mint was `0.998334872062736769`; PY mint did not restore the market price state or undo the cumulative TWAP movement. These are fork observations, not live transactions. The fork test used separate local transactions and did not implement a custom flash-loan callback, so it demonstrates the state and accounting path, not atomic receiver execution or profitability.

### Complete borrower inventory and maximum-size reachability test

The missing borrower inventory was recovered from Morpho Blue `Borrow` event logs for this market, filtered by market ID from creation block `25,325,379` through block `26,557,066`, using the Ethereum Routescan Etherscan-compatible log API. The recursive block-range scan returned `3,994` Borrow logs and `406` unique `onBehalf` accounts. Each account was then read through Morpho's public per-user position endpoint; all `406` responses reported the same `last_indexed_block`, `26,557,384`. Of these, `215` had nonzero debt at that indexed block. Thus this is a complete event-derived borrower set through the stated log block, with current position state sampled at one consistent later index block; it does not rely on Morpho's private market-wide health endpoint.

The nearest active position remained `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2`:

- Debt: `4,261,557.83` USDC; collateral: `4,674,412.60` PT-reUSD.
- Morpho LLTV/liquidation threshold: `91.5%`.
- Morpho `max_borrow_assets` reported `8,510.96` USDC of remaining borrow capacity; using `debt + capacity` as the LLTV boundary gives HF `1.0019975`, or a required PT oracle decline of `19.93` basis points.
- A direct Ethereum RPC read at block `26,557,384` returned borrow shares `4,090,111,535,177,610,670`, collateral `4,674,412,596,653` PT units, and oracle price `998359204630337197000000000000000000` (about `$0.9983592` per PT). This agrees with the indexed position and the 91.5% threshold calculation.
- The next two active positions ranked by price distance were `0x86ab7f4b12bd1df7d4ec5bd784ed0bfc5f0513a0` at HF `1.0057988` / `57.65` bp and `0x6554874f13f5e953aee06ff38b501cf233e8f438` at HF `1.0059900` / `59.54` bp. No other active account was closer than the first position.

To test the size defense near its limit, fresh Anvil forks used Ethereum block `26,557,384` as the base:

- A `6,800,000` PT transfer into the market followed by `swapExactPtForSy` succeeded. Holding that displaced state for 900 seconds moved the Ojo answer from `0.998359204630337197` to `0.997016275573595390`, a `13.451` bp decline. After sending the sale's `6,065,230.061246255542870231` SY to the YT contract and calling `mintPY`, the test received `6,778,816.508411` PT+YT. The PT shortfall was `21,183.491589` PT (`0.3115%` of the flash principal). The oracle remained effectively at the manipulated value (`0.997016666058169185` immediately after mint, a tiny same-timestamp drift), so the remint still did not erase the 900-second state.
- A `6,860,000` PT sale also succeeded. After 900 seconds the oracle was `0.996972339585860639`, a `13.891` bp decline from baseline.
- A `6,900,000` PT sale reverted with `MarketProportionTooHigh(0.962428938050568526, 0.96)`. The `7m` test reverted at `0.970096415363746251`; `8m` reverted at `1.046771188495523499`. Thus the accepted boundary lies between `6.86m` and `6.9m` PT at this snapshot; the exact maximum was not binary-searched.
- The largest successful tested sale moved the oracle `13.891` bp, still `6.04` bp short of the closest borrower's `19.93` bp threshold. Longer time does not add price impact once the full configured 900-second observation window contains the displaced market state. Tested larger inputs fail the pool's 96% proportion check.

All these market trades, transfers, mints, time advances, and oracle reads occurred only on local Anvil forks. They did not touch Ethereum state. As before, the fork did not implement a custom flash-loan callback or a full liquidation receiver. It reproduced the pool's acceptance/revert boundary and resulting oracle/accounting states; it did not establish live transaction execution or net profit.

### Economics and disposition

There is no executable candidate in this market at the tested snapshot. The best borrower needs `19.93` bp, while the largest successful tested perturbation moved the oracle `13.451` bp, and the complete 406-account borrower set contains no closer active position. The next closest borrowers are more than four times farther from liquidation than the tested movement.

The path is still mechanically unusual: a PT flash loan can in principle be repaid mostly by minting replacement PT+YT from the SY sale proceeds, leaving a roughly `0.31%` PT-equivalent top-up at the near-cap size while preserving the displaced Pendle market state. It fails at the cross-protocol reachability gate: the Pendle 96% proportion constraint limits the sale below the oracle change needed to make any active borrower in this Morpho market liquidatable.

If a borrower were already eligible through independent market movement, earlier fixed-size RouterStatic and ParaSwap quotes estimated a conditional full-liquidation margin of `$35.7k` after a 1.5% output haircut and `$84` gas reserve. That estimate is not profit for this strategy: it excludes the `~$21.2k` PT top-up at the near-cap pressure size, possible YT monetization costs or value, market/DEX fees, time-held inventory funding, adversarial arbitrage, gas for the multi-step pressure/mint/unwind sequence, and changes in the borrower's position or exit route. Morpho's zero market fee and zero flash-loan fee do not compensate for those missing costs or for the fact that the borrower stays healthy.

**Disposition:** classify this candidate as **structurally compatible but currently not viable**. It is rejected as a profitable liquidation route at block `26,557,384` because no market borrower can be pushed through the threshold within the Pendle proportion bound. The source composition remains worth retaining in the register in case the market composition, borrower distance, or oracle configuration changes. No live transaction was attempted.

### Evidence limitations and next investigation

The borrower list is complete with respect to `Borrow` logs from the Morpho market's creation block through block `26,557,384`; a separate Routescan query found no new Borrow events between `26,557,067` and `26,557,384`. All 406 per-user position reads share index block `26,557,384`. Their aggregate accrued debt is `104,262,389.595668` USDC versus on-chain market `totalBorrowAssets` of `104,262,368.360505` USDC before interest accrual, a `$0.021235` difference consistent with accrued interest and rounding. The tested pressure sizes bracket, but do not identify, the exact maximum accepted trade. Price impact was measured on a fork with impersonated token funding and separate local transactions, not a flash-loan receiver; this leaves atomic gas, callback ordering, and YT exit economics unresolved. The complete borrower dataset is saved at `ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json`.

### Morpho PT-reUSD borrower refresh — 2026-12-04 20:44 UTC

I extended the historical `Borrow`-event borrower set through Ethereum block `26,559,364` and read all positions at that same block. The new interval (`26,557,385–26,559,364`) contained two Borrow events from one previously unseen address; it held only about `$0.000003` USDC debt and `0.000005` PT, so it does not change the material candidate set. Across 407 unique borrowers, 215 had nonzero debt and none was materially liquidatable.

At that block (hash `0xf5be5cd4872e7a13064ebe72ecfc8e9adc7146e33335705fe7d98ef60943c535`), the lead `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2` had estimated accrued debt `$4,261,809.96`, `4,674,412.596653` PT-reUSD collateral, oracle price `$0.99842734084/PT`, LLTV `91.5%`, and HF `1.002006462`. The market timestamp matched the block timestamp. The next four material accounts had HFs `1.00581`, `1.00600`, `1.00616`, and `1.00847`. The recheck used direct fixed-block `Morpho.market`, `position`, `idToMarketParams`, oracle `price`, and AdaptiveCurveIRM `borrowRateView` calls, plus a bounded `Borrow` log scan from the prior index boundary.

This confirms a sizeable near-liquidation monitor, not a currently eligible liquidation. The prior positive liquidation margin remains conditional on crossing the threshold and on exit quotes that were not refreshed in this pass; no profitable candidate is established. Raw inputs and formulas are retained in [the borrower dataset](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_reusd_borrowers.json).
