# Morpho USDC / USR Stale Feed and Liquidity Screen

**Position snapshot:** Ethereum block `26,558,680`, hash `0xacd5bbf84c4be6c383745139783dbada3ef41a63a43edb34060b29799cf3fb62`, 2026-12-04 18:47:35 UTC. **Route quote:** ParaSwap response reports block `26,558,689`; it is an off-chain executable-route estimate, not a pinned transaction simulation. All chain reads were read-only.

## Conclusion

Morpho Blue has an on-chain unhealthy USDC-debt / USR-collateral borrower whose configured oracle still marks USR at `$1`, although a same-minute large-size ParaSwap quote estimates only `$1,008.962970 USDC` for the borrower's entire `148,638.212197 USR` collateral. Liquidating all collateral would require approximately `$144,848 USDC` repayment at Morpho's 91.5% LLTV incentive formula. The indicated exit is therefore gross-negative by about `$143,839`, before gas or financing. Morpho's core can flash-lend enough USDC principal for the repayment, but the loan-token exit cannot repay it.

The position's Morpho market has only `$0.015728` accounting liquidity. This blocks a new borrow against the stale price. Euler's current Ethereum collateral-set inventory found one eUSDC liability vault accepting Euler's eUSR collateral, but direct cash was only `$0.002899`; Aave V3 and SparkLend reserve lists did not include the USR token. A temporary Morpho flash loan cannot manufacture reusable market cash: `borrow` checks that the market's total borrow assets remain no greater than its supply assets. Supplying flash-borrowed cash and borrowing it back cannot return more cash than was supplied, while buying USR also consumes cash.

**Classification:** *Currently liquidatable position; rejected as a profitable liquidation and as a new-borrow extraction route. The state is consistent with stale-price bad debt, not a positive liquidation opportunity.*

## Position and market state

| Field | Value at block `26,558,680` |
|---|---:|
| Morpho market ID | `0x8e7cc042d739a365c43d0a52d5f24160fa7ae9b7e7c9a479bd02a56041d4cf77` |
| Loan / collateral | USDC / USR |
| Oracle / LLTV | `0x8875ceb24e656fca062759bdcf870f59a2b0187b` / 91.5% |
| Borrower | `0xA23eb9c863D61425BE839C78501CC642e253eFFD` |
| Borrow shares converted at stored market totals | `21,855,327.554097 USDC` |
| Collateral | `148,638.212196647895 USR` |
| Oracle price | `1 USDC per USR` |
| Oracle-valued collateral | `148,638.212197 USDC` |
| Pre-accrual health factor | `0.00622292` |
| Market supplied / borrowed | `45,876,786.837589` / `45,876,786.821861 USDC` |
| Market idle accounting liquidity | `0.015728 USDC` |
| Morpho core USDC token balance | `178,541.176252 USDC` |

The user position, market totals, market parameters, oracle price, and core token balance were read directly at the pinned block. The market `lastUpdate` was `2026-12-02 04:34:35 UTC`, so `liquidate` accrues additional interest before its health check. The position is already far below the health boundary before that accrual. No complete borrower inventory for this market is claimed here.

## Oracle state and source trace

At the snapshot, Morpho oracle `0x8875ceb24e656fca062759bdcf870f59a2b0187b` returned price `1e24`, the scale used by this deployment for the USDC/USR decimal pair. Its verified `MorphoChainlinkOracleV2` immutables were read on chain: `BASE_FEED_1` is `0xf9c7c25fe58aaa494ee7ff1f6cf0b70d7c7ce88c`; the second feed and both vault conversions are zero. The feed's on-chain `description()` is `USR Price AggregatorV3 interface`, it has 8 decimals, and `latestRoundData()` returned answer `100000000` with `updatedAt = 1,774,095,347`, or 2026-03-21 12:15:47 UTC. That round was over eight months old at the position snapshot.

The deployed oracle source is verified through [Routescan](https://routescan.io/address/0x8875ceb24e656fca062759bdcf870f59a2b0187b#code). Its source corresponds to Morpho's `morpho-blue-oracles` repository; the inspected upstream snapshot was commit [`8a3ea87c4197b239141517b8c4767dfd43a0fbd3`](https://github.com/morpho-org/morpho-blue-oracles/tree/8a3ea87c4197b239141517b8c4767dfd43a0fbd3). Morpho Blue core behavior was checked at [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec). The verified oracle paths are:

- `src/morpho-chainlink/MorphoChainlinkOracleV2.sol:144-150`: `price()` combines configured base and quote feeds, using a neutral factor of `1` for zero-address feeds.
- `src/morpho-chainlink/libraries/ChainlinkDataFeedLib.sol:13-27`: `getPrice` reads only `latestRoundData().answer`, rejects negative values, and explicitly documents that it does not check staleness.
- `src/Morpho.sol:235-260`: `borrow` accrues interest, updates borrower and market debt, checks health, then requires `totalBorrowAssets <= totalSupplyAssets` before transferring loan tokens.
- `src/Morpho.sol:347-416`: `liquidate` accrues interest, checks the oracle health condition, applies the LLTV-derived incentive, caps repayment to the collateral supplied when `seizedAssets` is specified, and writes off remaining debt when collateral reaches zero.
- `src/Morpho.sol:422-430`: `flashLoan` transfers tokens, invokes the callback, then pulls back the exact principal; this implementation adds no fee.
- `src/Morpho.sol:515-538`: health is based on borrower collateral value times LLTV compared with debt shares converted to assets.

This is a source-confirmed stale-feed acceptance path and a deployment-confirmed market state. It does not establish who can update or recover the external aggregator, nor why that publisher's value remained at `$1`.

## Liquidation route economics

At 91.5% LLTV, Morpho's incentive factor is `1 / (1 - 0.3 × (1 - 0.915)) = 1.0261672653`, or about 2.6167%. Seizing the borrower's full collateral at the oracle price implies about `148,638.212197 / 1.0261672653 = 144,847.94 USDC` repayment. Because the borrower owes far more, the remaining debt would be written off when the collateral is exhausted.

ParaSwap's exact-input price endpoint for all `148,638.212196647895 USR` returned `1,008.962970 USDC` and flagged `ESTIMATED_LOSS_GREATER_THAN_MAX_IMPACT`. It allocated the route across Curve StableSwap NG and other pools; the response was based on block `26,558,689`, nine blocks after the direct position snapshot. This quote is not guaranteed execution evidence, but it is already roughly `$143,839` below required repayment. The aggregator's 100-token USR quote at block `26,557,725` was `$3.347842`; a small-size quote cannot be extrapolated to the 148k-token position because the large-size route shows severe price impact and shallow exit depth.

Morpho core held enough USDC to flash the repayment principal at the direct snapshot. That does not make the liquidation solvent: the liquidator receives USR, and the indicated USDC route cannot repay the flash loan. A different flash source would change financing cost but not the deficit in collateral realization.

## Cross-lender borrowing reachability

The stale `$1` mark also raises a new-borrow question. The direct Morpho market had only `0.015728 USDC` of idle market liquidity, despite the Morpho core's larger aggregate token balance. Core `flashLoan` cash is not assigned to this market's `totalSupplyAssets`; a borrower cannot withdraw it through `borrow` without market supply. If a participant flash-loans USDC, supplies it to the market, and borrows against newly acquired USR collateral, the borrow is limited both by the contributed market liquidity and the account's LLTV. It cannot repay more than the deposited flash principal, and acquiring the collateral consumes part of that principal. This cannot bootstrap an atomic positive USDC balance out of the market.

Additional read-only deployment checks:

- Euler API pagination covered all 292 Ethereum EVK vaults. The current collateral sets showed `eUSDC-19` as the only USDC-liability vault accepting eUSR-1 collateral. A direct underlying USDC `balanceOf(eUSDC-19)` at block `26,558,659` was `2,899` raw units, or `$0.002899`. Its collateral config and cash are retained in [the Euler RLP refresh](data/euler_resolv_rlp_refresh_2026-12-04.json); Euler API collateral metadata was not pinned to the same chain block.
- Aave V3 Pool `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2` returned 68 reserve assets at block `26,558,698`; USR was absent.
- SparkLend Pool `0xC13e21B648A5Ee794902342038FF3aDAB66BE987` returned 20 reserve assets at block `26,558,699`; USR was absent.
- Compound V3 Ethereum USDC Comet `0xc3d688B66703497DAA19211EEdff47f25384cdc3` returned 13 collateral assets at block `26,558,720`; USR was absent.

These checks make the stale-USR-as-collateral path unpromising in the inspected major lenders. They do not cover every lending deployment, every Morpho market configuration, or every private source of liquidity.

## Candidate register

| Field | Assessment |
|---|---|
| Hypothesis | A stale USR/USD mark can be monetized by liquidating USDC debt / USR collateral or by borrowing fresh USDC against USR before the feed updates. |
| Required conditions | The actor needs a liquidatable account with realizable seized collateral, or a lender with both USR collateral acceptance and substantial withdrawable USDC/other debt liquidity. |
| Artificial trigger | Flash capital can fund liquidation repayment, but cannot change the external feed; bootstrapping Morpho market liquidity with the same flash loan does not create cash beyond supplied liquidity. |
| Counterevidence / recovery | Full collateral liquidation requires about `$144.8k` USDC but the latest large-size route estimate returns only `$1,008.96`. Morpho target market cash is `$0.015728`; inspected Euler USDC cash is `$0.002899`; Aave and Spark do not list USR. Feed publisher may update the external answer, but that update path was not investigated here. |
| Deployment status | Direct Morpho position/oracle/market reads at block `26,558,680`; Chainlink-compatible feed data at the same block; ParaSwap quote at block `26,558,689`; direct Euler cash at `26,558,659`; Aave and Spark reserve lists at `26,558,698` and `26,558,699`. |
| Classification | Currently liquidatable position, structurally stale valuation, rejected as profitable liquidation and new-borrow loop. High confidence on Morpho state and source behavior; medium on route loss because the large-size quote is off-chain. |
| Next investigation | Reopen if the feed updates, the market receives meaningful USDC supply, or a lender adds substantial USR-backed borrowing capacity; then recheck borrowers and all exits at a single block. |

No transaction, impersonation, or local fork state change was performed.
