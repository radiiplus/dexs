# Base Aave borrower liquidation: realized flash-funded result

## Conclusion

A real Base Aave liquidation at block `66,181,415` produced a small positive realized return for its initiator after receipt gas: `0.000764931273502851 WETH`, approximately `$1.07` using the Aave WETH oracle price read for the pre-liquidation block. It is a borrower- and position-verified profitable historical execution, not a current opportunity. The account was liquidatable immediately before the transaction, and the transaction repaid Aave debt with cbBTC collateral seized from that account.

This is the strongest direct positive outcome in the current research register: it demonstrates that an atomic flash-funded liquidation can clear the flash debt and transaction gas while retaining value. Its small margin is sensitive to execution price and is not evidence that the route can be reproduced profitably now.

## Borrower and eligibility

At Base block `66,181,414` (hash `0x6a74828b9e373922b124e50865ebce7a91a35e52a0aa5c9bf9b969d0fb14a35b`), direct `eth_call` to Aave Pool `0xA238Dd80C259a72e81d7e4664a9801593F98d1c5`, `getUserAccountData(0xe6219a4ce15ff977fd898f177493addcb725ede1)` returned:

- Health factor `0.987077577712219665`.
- Collateral value `$46,912.38548078`; debt value `$40,397.56201441` in Aave's 8-decimal base unit.
- Aggregate liquidation threshold `8,500` bps.
- The borrower had `1.04880271 cbBTC` collateral and `40,405.834705 USDC` variable debt.
- eMode category 10 applied. Its configuration was 82% LTV, 85% liquidation threshold and 4% liquidation bonus. cbBTC's protocol fee was 10% of the bonus portion, so the nominal liquidator incentive before swap and execution effects was about 3.6%.
- The health factor exceeded 0.95, so a 50% close factor applied. Actual debt repaid was `$2,020.291735`.

These are direct deployment reads at the pre-transaction block; no borrower API or aggregate TVL was used to infer eligibility.

## Execution trace and realized economics

Transaction [`0xdeb7ea7224d4ec567d8c10cf57d80f4f1a5269c815f48be74193dea7281096f3`](https://basescan.org/tx/0xdeb7ea7224d4ec567d8c10cf57d80f4f1a5269c815f48be74193dea7281096f3) succeeded at block `66,181,415`:

1. Initiator `0xac72c49f1e847decfe3715e5e11d062abb75bb7e` called receiver `0xa1168ccec7e6ff1f3786577dc0d343844ef5075e`.
2. The receiver borrowed `2,020.291735 USDC` from Balancer V2 Vault `0xBA12222222228d8Ba445958a75a0704d566BF2C8`. The Balancer `FlashLoan` event reported a zero fee; the receipt shows the same principal returned.
3. Aave liquidated borrower `0xe6219a4ce15ff977fd898f177493addcb725ede1`: `2,020.291735 USDC` debt was repaid and `0.04678332 cbBTC` was seized by the receiver.
4. The seized cbBTC was swapped to WETH through Uniswap V3; WETH was swapped to USDC through Aerodrome. These swaps yielded `2,021.864007 USDC` in the receiver. The receiver returned the full Balancer principal and routed the `1.572272 USDC` residual through a small cbBTC/WETH conversion. It sent `0.001147695202380431 WETH` to the initiator.
5. Receipt gas was `797,245` at `480,108,284 wei` per gas: `0.000382763928877580 ETH`. Subtracting gas from the initiator's WETH transfer leaves `0.000764931273502851 WETH`, approximately `$1.07234` at the Aave WETH oracle price `$1,401.87756412` read at the prior block.

The collateral sale's realized price was materially below the contemporaneous oracle mark. The 4% bonus therefore did not become a 4% cash margin. The observed trade still finished positive after gas, but its dollar margin was only about one dollar. Flash premium was zero in this execution; DEX fees, route price impact, and swap costs are already reflected in the actual transfer amounts rather than separately estimated.

## Current follow-up and scope limitation

At Base block `66,183,669` (hash `0x13e4c516618d0613e814ff998b052c630e09280533368a4b00c9eed3a9d0be12`), I refreshed 5,719 distinct `onBehalfOf` borrowers from Aave Borrow events over the previous 10,000,000 blocks and queried each account's health at that exact block using Multicall3. Three were below HF 1, each with less than `$4.14` total debt. The largest historical borrower above was no longer eligible: it had been liquidated in the observed transaction and another subsequent liquidation. No material currently liquidatable borrower was found in this indexed set.

That scan does not cover the entire market. At the same block, summed event-indexed borrower debt was `$142.57m` against `$284.32m` aggregate reserve debt (about 50.15%). Attempts to extend `eth_getLogs` to older history returned HTTP 403 from the available public RPCs, even for small old block windows. The historical scan therefore demonstrates a realized route and screens a substantial borrower set, but it cannot support a complete negative finding about all current Base Aave borrowers. `ETHERSCAN_API_KEY` was not present in this process environment, so Etherscan V2 was not used.

## Classification

**Historical realized opportunity; positive after observed gas, consumed and not currently executable.** The result is strong evidence of a real borrower liquidation and actual residual value. It is not a recommendation or a claim of repeatability. No current borrower with comparable verified eligibility and positive same-block route economics has been confirmed.

The full machine-readable evidence, including addresses, exact raw token amounts, the fixed-block borrower scan and coverage caveat, is in [`research/data/aave_base_realized_liquidation_2026-12-04.json`](data/aave_base_realized_liquidation_2026-12-04.json).

## Expanded Base borrower refresh — block 66,215,819

At Base block `66,215,819` (hash `0x03727ffceb1cb0a09d54dad03a991498bc82265ac260b38f3cfdfa7b0532e01b`, 2026-12-05 01:18:59 UTC), I expanded the Borrow-event inventory through an independent Base RPC. The exact event signature is `Borrow(address,address,address,uint256,uint8,uint256,uint16)`; 275 contiguous 50,000-block windows from block `52,500,000` through the pinned block returned 103,258 logs and 10,676 unique indexed `onBehalfOf` addresses. All 10,676 `Pool.getUserAccountData` reads were eventually resolved at this same block; 513 first-pass per-call failures succeeded on individual retry.

The indexed borrower set held `$183.12m` of Aave debt by `getUserAccountData`; direct `DataProvider.getReserveData` totals multiplied by the Aave oracle's asset prices gave `$276.83m` debt across 15 reserves. This is 66.15% coverage. It is a stronger current borrower sample than the prior 5,719-address scan, but not a complete negative finding because older Borrow history before block `52,500,000` was unavailable. Etherscan V2 returned the exact plan error `Free API access is not supported for this chain. Please upgrade your api plan for full chain coverage.` The PublicNode RPC returned `Archive requests require a personal token.` for older ranges. The key was not printed or retained in the evidence file.

Among indexed borrowers, 18 had HF below 1. Their largest total debt was only `$0.080586`; all are dust-scale positions. A one-raw-unit read-only `liquidationCall` probe for each account, using its largest debt reserve and collateral reserve, reverted `MustNotLeaveDust` (`0xb629b0e4`). That probe does not establish whether paying the full dust debt would pass; the account-level values do establish that no material debt is presently liquidatable in this inventory. No complete liquidation or route simulation was attempted for these cents-scale positions.

The closest material monitor was `0x227e8e8f9d7c1d78696a09bcd1c6f38ab7d429a8`: HF `1.00668004`, `$9,933.99` debt, `$12,686.79` collateral, and eMode 14 (`LBTC__USDC_GHO`, 75% LTV, 78% eMode liquidation threshold, 5% eMode bonus). Its enabled collateral is `6.0257451243 wstETH` and `0.04957995 LBTC`; it owes `9,936.024936 USDC`. A uniform ~66.36 bp fall in collateral marks would reach HF 1 if debts and positions stay fixed. The current Balancer V2 Vault held `47,100.697302 USDC`, and its Protocol Fees Collector returned a zero flash-loan fee percentage at this block, so the source can cover a 50% close-factor amount if the position becomes eligible. That is funding evidence only. The account is healthy, no current liquidation is possible, and I did not quote the collateral exit or claim a conditional profit. Aave reads Chainlink-based reserve prices, so a flashloan-funded DEX spot move alone does not supply the required oracle change.

A broader near-threshold set contained 142 indexed accounts in `[1.00, 1.03)` HF; 41 had more than `$1,000` debt. They are monitors, not liquidations. The highest-priority position and all raw borrower/account/reserve data are preserved in [the current screen](data/aave_base_borrower_scan_2026-12-05.json).

**Classification:** no current profitable candidate in this Base Aave sample. The historical realized liquidation remains a confirmed, consumed ~$1.07 net result. This newer scan improves borrower coverage but does not eliminate the unresolved older history or Arbitrum search avenue.

## Current-risk-set recheck and wstETH/WETH monitor — Base block 66,325,030

I refreshed the 160 accounts from the prior `[HF 0, 1.03)` subset plus all 372 new `onBehalfOf` addresses from 762 Aave Borrow events since block `66,215,819`. The health reads were pinned to Base block `66,324,537` (hash `0xf293ca1e552385791ae464a8296a6e4e59e5c625bcc40867f0e93a6ea640a897`); all 528 reads succeeded. Seventeen accounts still had HF below 1, all dust-sized (largest total debt `$0.010692` at this later read); 102 of the checked accounts were in `[1,1.03)`. No newly borrowed account was below HF 1. The prior lead `0x227e…29a8` had repaid about half its debt and its HF rose from `1.00668` to `1.18495`.

The closest material monitor in the refreshed subset is `0x34fb5e72a593ec2a3a1fe04eb9a52a3cc48acc18`. At Base block `66,325,030` (hash `0xda192e5e9e8f810e09397410849df05e1c19406dc430e92e7d3f60794158d7ec`), Pool `getUserAccountData` returned HF `1.0103619941`, debt `$35,910.28`, collateral `$38,191.98`, weighted LT 95%, and LTV 93%. The account is in eMode 8 (`wstETH/WETH`, category LT 95%, liquidation bonus 1%). It has `21.684843918360188409 wstETH` enabled as collateral and `25.505483061735624680 WETH` variable debt. The Aave oracle reports wstETH `$1,761.22916674` and WETH `$1,407.94347724`. If all else stays fixed, the wstETH/WETH relative oracle ratio must fall about 102.56 bp before the account reaches HF 1. A common ETH/USD move does not materially change this correlated eMode position's HF.

A conditional 50% liquidation model repays `12.752741530867812340 WETH`. Using the category's 1% bonus and wstETH reserve's 500-bp fee on the bonus slice gives about `10.29151245 wstETH` for the liquidator after protocol fee. At route quote block `66,326,511` (hash `0x59a34d4b883bcb9afca2c377b4f1e9d5a38a12e6f292d08bc9a9c26ba2095e9c`), I rechecked the same borrower: HF remained `1.0103617951`, debt was `$35,882.35`, and collateral was `$38,104.54`. The account then owed `25.50548809 WETH`; a 50% close-factor model repays `12.75274404 WETH`. The liquidation math requires about `10.29151515 wstETH` for the liquidator after the 1% eMode bonus and reserve protocol fee. ParaSwap quoted `12.81536690 WETH`, or `12.81408536 WETH` after its 0.01% partner fee, leaving `0.06134132 WETH` (`$86.30`) above modeled repayment before Aave liquidation and flash-callback gas. The route estimate reports 2,845,500 swap gas and `$0.024549` swap gas cost. The sale input was sized 311 blocks earlier; at the quote block it is short by about `0.00000042 wstETH`, immaterial to the estimate. At the same block, Balancer held `22.82049061 WETH` and its Protocol Fees Collector returned a 0% flash fee. This remains a **conditional quote**, not a current liquidation or verified full-bundle net profit.

This lead does not support artificial flashloan manipulation. The Aave oracle source for wstETH describes a capped `wstETH / stETH(ETH) / USD` feed, while WETH uses `ETH / USD`; a DEX spot trade does not change either feed. More importantly, a wstETH/WETH relative price fall is the route's own risk factor: a roughly 0.47% decline in exit ratio erases the current `$84.85` estimated surplus, while about 1.026% is needed for oracle health to cross 1. If the DEX exit reprices with the Chainlink relative-price decline, the liquidation economics turn negative before eligibility. Debt accrual alone is not a reliable trigger because wstETH exchange-rate growth can offset WETH debt accrual; no such cross-protocol trigger was found.

**Classification:** near-liquidation / monitor with a positive current conditional route estimate, but not currently executable and not a flashloan-manipulable oracle opportunity. The quote does not include a full liquidation-plus-flash-callback gas trace and is not evidence of realized profit. Current set and raw quote are retained under `latestRiskSetRefresh` and `nearPositionConditionalQuote` in [the machine-readable screen](data/aave_base_borrower_scan_2026-12-05.json).
