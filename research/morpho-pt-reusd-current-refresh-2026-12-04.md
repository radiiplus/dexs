# Morpho PT-reUSD market: current borrower and liquidation refresh

## Finding

The PT-reUSD Morpho lead remains a **near-liquidation monitor**, not a live liquidation. At Ethereum block `26560170` (hash `0x993e2b5c3675a0c81f73faab14680974da12762aa83c066df8a8056d50980f80`), the full event-derived inventory contained `406` addresses and `215` positions with borrow shares. Their summed borrow shares exactly equal the market's total borrow shares (`100%` coverage). No new Morpho `Borrow` events appeared after the previous inventory boundary at block `26559863`.

For each of the 215 debt-bearing positions, I performed a read-only `eth_call` to the deployed Morpho `liquidate` function at this same block, using a small seize amount. All `215` reverted before effects with `position is healthy`. This directly confirms the exact deployed contract currently rejects liquidation for every accounted borrower; no state changes were submitted.

The closest material account, `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2`, has approximately `$4,261,912.96` USDC debt, `4,674,412.596653` PT-reUSD, and computed HF `1.00203578`. The current oracle price is `$0.9984806815/PT` and LLTV is `91.5%`. Its required collateral-price decline to reach the liquidation boundary is roughly `20.32` basis points, assuming debt and collateral stay fixed.

## Why the flashloan manipulation path remains rejected

The existing Pendle/Morpho follow-up tested whether a large PT sale could lower the oracle enough to liquidate this position. The source path separates a Pendle swap's immediate pool state from the 900-second oracle observation used by the Morpho market. A same-transaction flashloan sale moved the Morpho oracle by 0 bp in the prior local fork. A sustained sale that was allowed through Pendle's pool proportion check moved the oracle about 13.891 bp, below the lead's roughly 20 bp threshold; a slightly larger tested sale reverted at Pendle's 96% proportion limit. These were local-fork/source tests at earlier blocks, not current deployments' executable quotes. There is no basis to claim a profitable artificial trigger now.

Earlier fixed-block route quotes suggested a positive conditional liquidation margin if the borrower naturally crosses the threshold, but those quotes are stale and the borrower is healthy at this snapshot. I have not classified that conditional estimate as an executable opportunity. A new same-block exit quote would be required after eligibility changes.

## State and source method

- Market ID: `0x1e9d614631a7df0ec07fb05b2c8cb2491575fd1a63a33bf187a6afb295a4fc64`; Morpho Blue core: `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`.
- Parameters were read from `idToMarketParams`; market totals from `market`; every position from `position`; oracle price from the configured oracle; IRM rate from the configured IRM. Every call was pinned to block `26560170`.
- The 406 address inventory was previously built from market `Borrow` events from the market creation block and incrementally refreshed. At this new block, total borrow shares held by those addresses exactly matched market `totalBorrowShares` (`102563029758944852622` raw), an independent coverage check.
- Official source reference: Morpho Blue commit [`e9df9fba6288dec1323ad10d57e915f9089098ec`](https://github.com/morpho-org/morpho-blue/tree/e9df9fba6288dec1323ad10d57e915f9089098ec), [`src/Morpho.sol:347-389`](https://github.com/morpho-org/morpho-blue/blob/e9df9fba6288dec1323ad10d57e915f9089098ec/src/Morpho.sol#L347-L389) for liquidation ordering and eligibility, [`src/Morpho.sol:483-539`](https://github.com/morpho-org/morpho-blue/blob/e9df9fba6288dec1323ad10d57e915f9089098ec/src/Morpho.sol#L483-L539) for interest accrual and health math, and [`src/libraries/MathLib.sol:38-43`](https://github.com/morpho-org/morpho-blue/blob/e9df9fba6288dec1323ad10d57e915f9089098ec/src/libraries/MathLib.sol#L38-L43) for Taylor compounding. The source commit is a source reference, not proof that the live bytecode is identical.

## Classification and next step

**Near-liquidation / monitor.** The lead is large and close to threshold, but all positions were healthy in exact liquidation calls. Prior flashloan impact was too small or too slow to cross the threshold. The next useful check is a fresh borrower/route refresh if the oracle price drops about 20 bp or debt accrues enough to cross the boundary. All 406 positions and raw block data are retained in [`research/data/morpho_pt_reusd_latest_refresh_2026-12-04.json`](data/morpho_pt_reusd_latest_refresh_2026-12-04.json).

## Current full-set refresh — Ethereum block 26,562,273

At block `26,562,273` (hash `0x0d92e02ae85d176b1ad04a109cc37d5a602b298975fddbc98e7ad018600673aa`, 2026-12-05 06:47:35 UTC), I re-read the Morpho market, oracle and every address in the retained 406-address Borrow-event inventory. Summed borrower borrow shares exactly equal market `totalBorrowShares` (`96,879,207,173,422,971,373` raw), giving 100% debt-share coverage. There are 214 currently debt-bearing positions; one address active in the prior snapshot had repaid by this block.

The closest account remains `0x92ee32937f3a86bb897e3b15de55078f18cb7cb2`, with `4,674,412.596653 PT`, approximately `$4,262,700.46` debt using stored market totals, oracle price `$0.9979738597/PT`, and estimated HF `1.00134213` (about 13.40 bp price decline to the boundary). Debt estimates omit any interest not yet accrued into stored market totals. To verify eligibility, the deployed Morpho `liquidate` call was read-only simulated for all 214 debt-bearing accounts plus the one prior-snapshot address that had repaid. All 215 calls reverted `position is healthy`; no candidate is currently liquidatable in this market at this block.

This update makes the PT-reUSD borrower monitor more urgent, but does not establish an artificial trigger. The prior Pendle local-fork test at block `26,557,066` showed a 6m PT same-block trade changed the Morpho TWAP by 0 bp; retaining market pressure for 900 seconds changed the oracle 9.84 bp in that particular fork. The current threshold gap (13.40 bp) is narrower than the historical sustained move, but the move required non-flash inventory held across time and has no current-state manipulation/unwind cost model. The prior 13.891 bp result in another fork branch is also historical. Neither result demonstrates a profitable artificial trigger at the present state. No current exit quote or complete transaction estimate was rerun because the borrower remains healthy.

The raw current positions, exact coverage and call summary are retained in [the 2026-12-05 dataset](data/morpho_pt_reusd_latest_refresh_2026-12-05.json). **Classification remains near-liquidation / monitor; currently executable: no.**
