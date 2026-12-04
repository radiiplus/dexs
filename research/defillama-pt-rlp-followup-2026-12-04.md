# Morpho PT-RLP Oracle and Liquidity Follow-up

## Executive result

No profitable liquidation or borrow loop was verified in the Morpho PT-RLP markets at Ethereum block `26,557,593` (2026-12-04 15:09:35 UTC). One Morpho Blue USDC market has seven live borrowers. Its stored debt is `$19.322m`, but Morpho accrues about `$45.259m` more before a liquidation at this block, giving an estimated post-accrual debt of `$64.581m` against about `$522k` of PT collateral at the market oracle. The largest borrower is deeply liquidatable (`HF ≈ 0.006804` after accrual), but this is toxic collateral and bad debt, not a liquidator opportunity.

The significant composition detail is the price path. Morpho's PT-RLP oracle composes a Pendle Chainlink-compatible PT price with a Resolv RLP/USD feed whose reported `updatedAt` is `2026-03-21 12:15:47 UTC`, while the snapshot is `2026-12-04`. Pendle's quote oracle copies that timestamp; Morpho's `ChainlinkDataFeedLib.getPrice` reads `latestRoundData()` but explicitly does not enforce staleness. The resulting Morpho price is still `1.0000007225 USDC/PT`. A read-only ParaSwap quote and the deployed Resolv pause state show that the PT's apparent oracle value is not currently available as atomic USDC proceeds.

Classification: **Rejected for profit extraction at this snapshot; confirmed unhealthy market / stale-feed valuation concern for monitoring.** No transaction or forked state change was attempted in this follow-up.

## Snapshot and deployment evidence

All borrower, lending-market, oracle, and Resolv manager values below are pinned to Ethereum block `26,557,593`, hash `0x65cc118aebe83c976d8791b631a9f068df2a8802cb6a48f75df9a770fbc4a0cc` (2026-12-04 15:09:35 UTC). The Morpho market parameters were joined from the DeFiLlama-led Morpho Blue market discovery and confirmed against `market(bytes32)` storage at this block.

Primary market:

| Item | Value |
|---|---|
| Morpho market ID | `0x1cfdc0154ae6b9f1887a8250f2582d55606e1a2008e65108fb83dd50a928593e` |
| Loan / collateral | USDC / `PT-RLP-9APR2026` |
| Oracle / IRM | `0x89C3Dd5E0c78136EfE412e57CC05A7835EF9F501` / `0x870aC11D48B15DB9a138Cf899d20F13F79Ba00BC` |
| LLTV | 86% |
| Stored market debt / supply | `$19,322,411.23` / `$19,322,571.82` |
| Estimated totals after `accrueInterest` before liquidation | `$64,581,385.46` debt / `$64,581,546.05` supply |
| Estimated added interest before liquidation | `$45,258,974.23` over `4,908,960` seconds; on-chain IRM `borrowRateView` was `253,662,523,920` WAD units per second at this block |
| Market idle USDC | `$160.59` |
| Oracle price | `1.000000722509110994 USDC/PT` |
| PT / SY / YT | `0x29fD7180E5cCEd14Ad148c7997e6B6857a8BE86e` / `0xA004dD9439c2CF00794786C9662267beE6d9F723` / `0x922dE73352658C3dce25fDd99487309d58798056` |
| RLP token | `0x4956b52aE2fF65D74CA2d61207523288e4528f96` |

The persistent borrower inventory is [morpho_pt_rlp_borrowers.json](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_pt_rlp_borrowers.json). Routescan logs found 19 historical borrower addresses for this market through the snapshot; seven had nonzero borrow shares at the block. Their accrued debt estimates after Morpho's next interest accrual sum to `$64,581,385.462774`, matching the post-accrual market total within rounding. The largest account is `0x774a9d67975c2bd5aa52dd89873a2be0c607f888`: `$36,928,854.28` estimated post-accrual debt, `292,169.509722 PT`, `HF ≈ 0.006804`, and an estimated `$279,898.59` USDC repayment to seize all its collateral using Morpho's 4.384% incentive factor at 86% LLTV. The highest health factor among the seven is still only `HF ≈ 0.008635` (the smallest debt account). Exact debt will accrue further if a liquidation is mined in a later block.

There is a second Morpho market with the same PT collateral, but a different oracle and USR debt:

| Item | Value at block `26,557,593` |
|---|---|
| Market ID | `0x4d476977cc953c75516f56df0ce6a07d5fffc1de039f56178057576db20452a7` |
| Loan / collateral | USR / `PT-RLP-9APR2026` |
| Oracle / LLTV | `0x1fe882B57bc42f207ecc9bA32F5815e94c36f589` / 86% |
| Stored USR supplied / borrowed | `1.000300511146355670` / `0.910363191401966433` USR |
| Idle USR | `0.089937319744389237` USR |

It has no useful borrowing liquidity. The full Morpho market configuration export contained only these two markets with this PT collateral and only the USDC market using the stale-feed oracle address above. This says nothing about unindexed venues outside the checked Morpho configuration set.

## The composed price path

The deployed Morpho oracle is a verified `MorphoChainlinkOracleV2`. At the snapshot its immutable `BASE_FEED_1` is Pendle's `PendleChainlinkOracleWithQuote` at `0x3688129491B6fa07949f2A77e486fE0b50577efa`; other feeds and vaults are zero. The Pendle feed reports:

- market `0xfe220a7c2f029a5566AE92bc201f6165B93B4c05`;
- `twapDuration = 1,800` seconds;
- `baseOracleType = 0`;
- quote oracle `0xAdb2c15Fde49D1A4294740aCb650de94184E66b2`;
- the quote oracle description `RLP Price AggregatorV3 interface`, answer `128,718,193` at 8 decimals (`1.28718193`), and `updatedAt = 1,774,095,347`.

The quote timestamp is 258 days and 2 hours older than the pinned block. Pendle's `PendleChainlinkOracleWithQuote.latestRoundData()` obtains the quote answer and timestamp, computes PT price times quote price, and returns that same quote timestamp. Morpho's `MorphoChainlinkOracleV2.price()` calls `ChainlinkDataFeedLib.getPrice()` for the feed. That helper reads the answer from `latestRoundData()` and checks only that it is nonnegative; its source comment explicitly says staleness is not checked because the feed is assumed to keep its promises. This explains how Morpho continues to return roughly `$1/PT` even though current RLP exit liquidity is far below that mark.

This is a cross-system stale-state interaction, not evidence that a flashloan can manipulate the oracle. The oracle's 30-minute Pendle TWAP does not rescue a stale external quote that Pendle copies and Morpho accepts without checking `updatedAt`.

## Liquidation and conversion trace

1. `Morpho.liquidate` accrues interest, reads the oracle, rejects healthy borrowers, and computes the incentive from LLTV. For this 86% LLTV market the incentive factor is `1 / (1 - 0.3 * (1 - 0.86)) = 1.0438413361…`. There is no close-factor cap. The liquidator pays USDC and receives seized PT; if collateral is exhausted while debt remains, Morpho writes off the residual borrower debt as bad debt.
2. This PT expired on `2026-04-09`. Pendle's YT `redeemPY` path can burn the PT and send SY to a receiver. Post-expiry it redeems the PT balance held by YT without burning YT, then computes the SY amount from the current PY index. `getTokensOut()` for this SY only lists RLP. `previewRedeem(USDC, ...)` reverts `SYInvalidTokenOut`; the SY's USDC `assetInfo()` is a valuation descriptor, not a direct USDC redemption route.
3. At block `26,557,593` the read-only Pendle RouterStatic `redeemPyToTokenStatic(YT, 292,169.509722 PT, RLP)` quote returns about `226,984.013687 RLP`. This does not establish the USD realization of the RLP.
4. The deployed Resolv RLP request manager `0x10f4d4eAd6Bcd4de7849898403d88528e3Dfc872` reports `paused() == true`, `isWhitelistEnabled() == true`, and whitelist `0x5943026E21E3936538620ba27e01525bBA311255` at block `26,557,593`. Its verified source makes `requestBurn` provider-whitelisted and `whenNotPaused`, and completion is restricted to `SERVICE_ROLE`; it is an asynchronous request / treasury transfer flow, not same-transaction redemption.
5. The Curve RLP/USDC pool `0x8e001d4bac0eae1eea348dfc22f9b8bda67dd211` held only `20,551.245598 RLP` and `517.212057 USDC` at the earlier, same-day snapshot block `26,557,471`. A read-only `get_dy` for the full `226,984 RLP` input reverted. A current ParaSwap quote response at block `26,557,534` (59 blocks before the borrower snapshot; quote service did not honor a historical `blockNumber` request) estimated `1,435.029301 USDC` for that input and flagged `ESTIMATED_LOSS_GREATER_THAN_MAX_IMPACT`. This is an indicative quote, not a guaranteed execution result.

At that quoted exit, the largest borrower's full-collateral liquidation would lose roughly `$278,464` before gas, financing, and route changes (`$1,435` indicative proceeds against about `$279,899` USDC repayment). Once the collateral is gone, Morpho would also write off the borrower's remaining roughly `$36.65m` debt under its bad-debt accounting path. No reasonable flashloan fee or gas improvement can bridge that gap. A Morpho core USDC flashloan is fee-free in source, but the core held only `$163,072.76` USDC at block `26,557,471` and the individual market had only `$160.59` idle. Another flash lender could address funding size, not the negative asset conversion.

## Candidate register entry

| Field | Assessment |
|---|---|
| Hypothesis | A participant buys discounted matured PT-RLP, uses the stale Morpho PT oracle to borrow USDC (or liquidates an existing account), then redeems / sells the PT for enough value to repay flash capital. |
| Source evidence | Morpho Chainlink adapter ignores staleness; Pendle quote feed returns stale RLP/USD timestamp; on-chain oracle still returns `$1/PT`; actual Morpho borrowers are deeply unhealthy. |
| Conditions required | Cheap PT acquisition, meaningful available USDC lending liquidity or a profitable liquidation repay size, an exit path that returns enough USDC, and permission / liveness to redeem RLP if relying on protocol redemption. |
| Artificial trigger | No flashloan trigger identified. The price mismatch follows a stale external RLP quote and a protocol pause; buying PT is only useful if the Morpho market has cash. |
| Counterevidence / escape paths | The USDC market is effectively fully utilized; Morpho core cash is below the full liquidation repay; RLP redemption is paused and whitelisted; Curve liquidity is tiny; ParaSwap's large-size indicative quote is about 0.6% of the USDC repayment. Same-PT USR market has less than 0.1 USR available. |
| Deployment status | Verified read-only at block `26,557,593`; borrower history and all seven positions are persisted. The ParaSwap estimate is at block `26,557,534`, slightly earlier than the position snapshot. No transactions were sent. |
| Confidence | High that this is not currently executable profit at the snapshot; high that the oracle accepts the stale quote timestamp; medium on exact large-size exit proceeds because routes and off-chain Resolv processing are dynamic. |
| Next investigation | Check whether Resolv's RLP price feed is refreshed or the redemption manager unpaused; then re-screen other DeFiLlama-listed lenders for the same PT/RLP or copied quote feed and live borrowable liquidity. |

## Related candidate: Morpho wstUSR / USDC

The same Resolv stale-quote path appears on a much larger Morpho market using wstUSR directly. At the same Ethereum block `26,557,593`, market `0xd9e34b1eed46d123ac1b69b224de1881dbc88798bc7b70f504920f62f58f28cc` had `$519,544,674.46` stored USDC debt and no idle cash. Its 168 historical `Borrow`-event accounts resolve to 33 nonzero positions whose borrow shares sum exactly to the market's `5,693,588,881,882,475,880` stored shares. Using the on-chain IRM `borrowRateView` and Morpho's Taylor-compounding formula, the next interest accrual at this block adds about `$495.912m` over `2,661,768` seconds, leaving about `$1.01546b` debt before liquidation; this is an estimate of the `accrueInterest` state transition, not a transaction.

The top account `0xe08d97e151473a848c3d9ca3f323cb720472d015` held `4,059,319.784024 wstUSR` and had about `$686.121m` projected debt after accrual (`HF ≈ 0.006133`). Morpho's oracle valued wstUSR at `1.1329661589 USDC`, using a 10-billion-wstUSR conversion sample and wstUSR `convertToAssets` rate `1.132966158918315225`; its `BASE_FEED_1` is the Resolv `USR Price AggregatorV3 interface`, answer `$1.00` with the same stale `updatedAt = 2026-03-21 12:15:47 UTC`. Thus the current interest-bearing debt is far above both the oracle-valued collateral and any likely liquidation recovery.

No profitable liquidation was found. Morpho market liquidity is zero. A ParaSwap quote response at block `26,557,669` estimated only `$679.934 USDC` for selling the top account's entire `4.059m wstUSR` collateral and flagged `ESTIMATED_LOSS_GREATER_THAN_MAX_IMPACT`; required USDC repayment to seize all collateral at the Morpho oracle and 91.5% LLTV's 2.6167% incentive factor is about `$4.482m`, a roughly `$4.481m` pre-gas shortfall. A second wstUSR/USDC market, `0x9a9a96b822945c73eb7395edca049ba942adc597878854e4502148fa6c2480c8`, has `$2,001` USDC idle and no borrower, but its configured oracle's `price()` reverted at the pinned block, so it cannot currently support a valid borrow. This is a useful counterexample to the idea that every stale Resolv market can still create fresh debt.

This remains a **rejected liquidation / bad-debt exposure**, not a flashloan opportunity: both relevant markets lack usable borrow cash or a functioning oracle, and the exited wstUSR quote is orders of magnitude below the repay amount. Full position state is persisted in [morpho_wstusr_usdc_borrowers.json](../ethereum/lending/data/cross-protocol-composability-2026-12-04/morpho_wstusr_usdc_borrowers.json). Euler's current V3 `open-interest/by-collateral` endpoint returned no RLP collateral positions for Ethereum, Arbitrum, or Base in this screen; that endpoint does not establish whether every Euler vault has disabled new RLP collateral, so configuration review remains open.

## Euler wstUSR debt vault: real but healthy borrower against matured PT collateral

A wider Euler V3 scan surfaced a small live Euler position that the broad open-interest-by-collateral filter did not expose: Euler vault `ewstUSR-1` (`0x9f12d29c7CC72bb3d237E2D042A6D890421f9899`) lends wstUSR against two enabled collateral vaults, including `ePT-wstUSR-27MAR2025-1` (`0x81fa50cBe6C7Ed61961fE601B7c5AC334c2c84bB`). The current Euler V3 API snapshot listed `$81.06` total borrows and `$604.28` cash in the wstUSR loan vault, with nine debt-holder records. Those API values are discovery data; all conclusions below use direct Ethereum calls at one block.

At block `26,557,700`, hash `0x00f1bdfe3786d05a26d772100f9a25cd17cda1b9d973e82a818169bfa7dbd436` (2026-12-04 15:30:59 UTC), direct calls to Euler `ewstUSR-1` found five nonzero debt accounts among the nine indexed debt holders. Their total direct debt is approximately `2,112.52 wstUSR`; this is consistent with the Euler API's reported aggregate, not its USD quote. The largest account is `0x659e146d0abf7dc32e7a4fd2f812bbc9ff8c3443`, with `2,080.987690 wstUSR` debt and `2,748.049308` ePT-wstUSR collateral shares/assets. At this block its liquidation-adjusted collateral value is `2,473.244377` common oracle units against `2,357.688630` liability units, a `1.0490` collateral/liability ratio. `checkLiquidation(0x000…001, borrower, ePT-wstUSR-27MAR2025-1)` returned `(0, 0)`: no repayable amount and no seizeable yield. The position is a near-liquidation monitor, not currently executable.

The collateral token is already past its 2025-03-27 maturity. Its Euler collateral factor is 85% borrow LTV / 90% liquidation LTV according to the current Euler V3 indexed config, and the current account state uses the 90% liquidation factor (`2,748.049308 × 0.90 = 2,473.244377`). A relative collateral/oracle decline of roughly `4.67%`, with debt and other state fixed, would reach the liquidation boundary. No permitted temporary action producing that movement was established. The PT is matured, the current indexed collateral route reports a fixed `1.0` amount-out against the wstUSR loan vault, and the common oracle-unit accounting leaves the account healthy. This needs review if the Pendle redemption index or Euler router config changes; the API snapshot itself does not prove the PT's executable redemption value.

The other four nonzero Euler borrowers in this loan vault were also healthy at the same direct-call block: debts were about `17.8745`, `13.6115`, `0.03843`, and `0.01005 wstUSR`; their respective liquidation-adjusted collateral/liability ratios were about `1.0512`, `1.5405`, `2.5869`, and `9.8900`. `accountLiquidity(account, true)` and `debtOf(account)` were called at block `26,557,700`; a direct `checkLiquidation` for the largest PT-backed account returned zero. The other borrower health ratios derive from `accountLiquidity` and are not asserted as exact repay capacities.

This is a useful boundary case for the stale-Resolv hypothesis. The collateral and debt share a common wstUSR-denominated oracle unit, so the observed incident-era USD repricing by itself does not create a liquidation discount between the two legs. To profit from it, a participant would need a relative oracle divergence or actual PT redemption above the amount being repaid, and must first make the borrower liquidatable. The block-pinned liquidation call shows that neither condition currently permits an execution. Fluid's current Ethereum borrowing-vault API had no wstUSR-linked borrowing vault among 120 listed vaults; older integration/risk pages are not evidence of a live lending position. This screening is not a complete Fluid DEX/collateral-accounting audit.

The Euler V3 source checked at commit [`93a1de491531e54cbbcf0e5c8cacfe558f924867`](https://github.com/euler-xyz/euler-vault-kit/tree/93a1de491531e54cbbcf0e5c8cacfe558f924867) confirms the relevant mechanics: `RiskManager.sol:17-29` obtains controller collateral and calls `calculateLiquidity`; `Liquidation.sol:37-49` exposes a view `checkLiquidation`; `Liquidation.sol:65-105` validates the controller, enabled/trusted collateral, deferred health status, and liquidation cool-off before calculating amounts; `Liquidation.sol:120-134` returns without liquidation when adjusted collateral exceeds liability. The deployment is confirmed by direct calls to `debtOf`, `accountLiquidity`, and `checkLiquidation` at the pinned block. Euler API endpoints used for discovery/account lists are `https://v3.euler.finance/v3/evk/vaults`, `/v3/evk/vaults/{chainId}/{address}/debt-holders`, and `/v3/accounts/{address}/positions`; their index timestamps do not pin results to block `26,557,700`.

## Euler RLP collateral against USR / USDC debt: mismatch screened, no current profitable loop

The same Euler scan found eRLP collateral registered in multiple lending vaults, including eUSR-1, eUSDC-19, and eUSDC-62. Euler's current indexed collateral config returns `1.28718193` for 1 RLP (the stale Resolv feed price); eRLP-1 enables 85% borrow LTV and 87.5% liquidation LTV in eUSR-1 and eUSDC-19. This was a more promising configuration than the Morpho RLP market because Euler eUSR-1 still has live liquidity and can borrow against collateral while the older eUSDC-19 market is fully utilized.

The actual economics reject it at this snapshot. At ParaSwap route block `26,557,725`, selling 100 RLP to USDC returned `4.321997 USDC`, and selling 100 USR returned `3.347842 USDC`; the observed RLP/USR spot ratio (`~1.291`) is close to Euler's stale oracle ratio (`1.287`). Under 85% LTV, a user buying RLP at this cross-rate and borrowing USR against the stale dollar mark receives at most about `0.85 × 1.287 = 1.094 USR` per RLP before fees. At the quoted USR exit, that is about `$0.0366` against `$0.0432` RLP acquisition cost, already a loss before swap impact, gas, and any flash-loan fee. The 100-token ParaSwap routes are indicative and the route API priced them at block `26,557,725`, 25 blocks after the Euler borrower snapshot; this is a first-pass cross-rate rejection, not a guaranteed execution quote.

The market-specific limits also remove the straightforward stronger-token path: eUSDC-19 (`0xcBC9B61177444A793B85442D3a953B90f6170b7D`) had `$107,593.91` supplied and borrowed with zero cash in the indexed snapshot and is flagged deprecated for Resolv incident exposure; eUSDC-62 (`0x9f936cD7bC9c7aA90Bbb27Ce1B961655434754cB`) had zero supply/borrow/cash and its oracle router refused the collateral quote. eUSR-1's `82,353.65 USR` indexed cash is worth only about `$2,789` at the current route's USR price. API visibility/deprecation flags are curation status, not direct on-chain pause proofs, but the cross-rate and LTV already fail even if eUSR borrowing is enabled.

Euler eUSR-1's current borrower set does include RLP-backed debts, but the indexed accounts are not presently eligible liquidations. For example, the largest RLP-backed active account has about `9,567.55 USR` debt and roughly `10,106.45` liquidation-adjusted USDC collateral in Euler's account view, so `accountLiquidity(..., true)` remains above the liquidation boundary. Its economic USD value is not the same as Euler's oracle unit during the Resolv depeg. No DEX price manipulation of the Resolv feed was observed, and a price change alone does not alter a fixed stale Chainlink response. This composition is therefore logged as a **rejected stale-collateral borrowing path**, with an important configuration caveat: eUSDC-62's router failure and eUSDC-19's zero cash were indexed values, not direct `eth_call` checks at the same block as the eUSR account. The market's normalized state should be re-read before any future promotion.

### Live collateral-set and cash recheck

I reopened the RLP lead and paginated the current Euler V3 API's full Ethereum EVK list (292 vaults; API snapshot around `2026-12-04T18:41Z`). For each vault I queried its `/collaterals` set and retained vaults accepting the eRLP-1 share, ePT-RLP-4DEC2025 share, or ePT-RLP-4SEP2025 share. The current index returned three liability vaults: eUSR-1, ewstUSR-1, and eUSDC-19. Their configured RLP collateral prices remained `1.28718193` in the API's reported oracle units, with 85% borrow LTV in eUSR-1/eUSDC-19 and 82.5% in ewstUSR-1. No other Ethereum EVK collateral set in the 292-vault inventory included those RLP share vaults.

At Ethereum block `26,558,659` (hash `0x5daea458ca4e8bbad18dbcb08280d3a65263b088a9ed42fe8129641a31f58eb2`, 2026-12-04 18:43:23 UTC), direct RPC `asset()` and underlying-token `balanceOf(vault)` calls confirmed that eUSR-1 held `82,353.652153 USR`, eUSDC-19 held only `0.002899 USDC`, and eUSDC-62 held zero USDC. A near-time Euler API snapshot reported ewstUSR-1 cash of `15,747.527297 wstUSR`; its total borrows were `2,112.567094 wstUSR`. The API reported eUSR-1 total borrows of `35,128.977853 USR`. The API's `oraclePriceRaw` for eRLP was not a block-pinned RPC read; only the eUSR-1/eUSDC cash values above are direct on-chain facts.

This closes the earlier deployment-configuration gap: among the current Euler vaults that accept the RLP collateral wrappers, the only material open capacity is in USR/wstUSR debt assets, while the direct USDC liability market has effectively no cash. The prior ParaSwap snapshot priced RLP around `$0.04322` and USR around `$0.03348`, consistent with a cross-rate near `1.291 RLP per USR`; applying the 85% borrow LTV leaves the USR route value below RLP acquisition cost before fees. The recheck therefore strengthens rejection of this stale-price borrowing loop, while leaving a small non-USDC capacity and the API/on-chain snapshot mismatch as explicit limits.

The query and direct balance reads are retained in [the Euler RLP refresh record](data/euler_resolv_rlp_refresh_2026-12-04.json). The DeFiLlama/Euler APIs were used for collateral-set discovery and oracle metadata; they do not establish a block-pinned borrow quote. No borrowing, collateral deposit, liquidation, or other state-changing action was performed.

## Sources and version notes

- Morpho Blue source, commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec): `src/Morpho.sol:347-416` (`liquidate` and bad-debt accounting).
- Morpho Chainlink Oracle V2 deployed verified source: `src/morpho-chainlink/MorphoChainlinkOracleV2.sol:144-150` and `src/morpho-chainlink/libraries/ChainlinkDataFeedLib.sol` (especially `getPrice` and its staleness comment). Deployment: [Morpho oracle on Etherscan](https://etherscan.io/address/0x89C3Dd5E0c78136EfE412e57CC05A7835EF9F501#code).
- Pendle source, commit [`82e69f0b2279c85f250a87cb0fe16a2b432ebb72`](https://github.com/pendle-finance/pendle-core-v2-public/tree/82e69f0b2279c85f250a87cb0fe16a2b432ebb72): `contracts/core/YieldContracts/PendleYieldToken.sol:131-139,323-368`; `contracts/core/YieldContracts/PendlePrincipalToken.sol:17-24,32-59`; and `contracts/oracles/PtYtLpOracle/chainlink/PendleChainlinkOracleWithQuote.sol:36-48`.
- Resolv's currently deployed verified source was read through Routescan's Etherscan-compatible API because `ETHERSCAN_API_KEY` was unavailable in this environment. The fetched manager source is `contracts/ExternalRequestsManager.sol`, extracted SHA-256 `dde76086feace608b1063a920b11d60abfa157d22ffac2111adcc3c5437daed4`; deployed ABI/source evidence: [RLP request manager on Etherscan](https://etherscan.io/address/0x10f4d4eAd6Bcd4de7849898403d88528e3Dfc872#code). In this verified source, `onlyAllowedProviders` is at lines 33-38, `requestBurn` at 192-215, `cancelBurn` at 233-243, and `completeBurn` at 245-266. This deployed source is not attributed to an upstream Git commit; older third-party audit/specification materials differ on the burn function's minimum-output argument, while the deployed ABI/source includes `_minWithdrawalAmount`.
- The second market's Morpho borrower inventory and wstUSR oracle state are pinned to the same block. ParaSwap route estimates are served at block `26,557,669` and `26,557,534`, and must not be read as guaranteed execution. The DeFiLlama/Euler cross-chain open-interest scan is an indexed API result, not a pinned on-chain configuration read.
- RLP token and Resolv feed addresses were checked by direct Ethereum `eth_call`; the manager's pause and whitelist flags are on-chain reads. Etherscan API key check: environment variable absent; no key was printed or embedded. Routescan and Blockscout were used as read-only verified-source fallbacks.
