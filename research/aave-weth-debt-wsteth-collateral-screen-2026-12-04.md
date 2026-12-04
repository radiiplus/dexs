# Aave WETH debt / wstETH collateral screen

Snapshot: Ethereum block 26,558,841, hash 0x3b92b3eaf0a33036859d83fd24e88b605d69de2e647b1ded7b1d5fdddfa22c36, timestamp 2026-12-04 19:19:47 UTC. Research only; no transactions or state changes were submitted.

## Executive result

This closes the reverse direction left unresolved in the [earlier Aave follow-up](defillama-aave-wsteth-followup-2026-12-04.md): WETH variable debt with wstETH collateral.

Blockscout's complete returned holder pages identified 2,789 WETH variable-debt-token holders and 4,934 wstETH aToken holders. Their intersection was 414 accounts. Direct Aave Pool and Protocol Data Provider calls at the same fixed block verified account-wide health factor, wstETH collateral balance and collateral-use flag, WETH debt, and eMode:

- 409 had wstETH enabled as collateral.
- 407 had nonzero WETH variable debt.
- 404 had both nonzero WETH variable debt and wstETH enabled as collateral.
- None of the 404 was liquidatable at this snapshot.

The nearest borrower, 0xbc9d1be2a5609525efd9273cd254ef7c156ac33c, had 551.3964704457183 WETH variable debt, 464.30000125468445 wstETH collateral, and HF 1.0006655698003135. Its total account collateral and debt were $905,223.14 and $859,389.997, respectively, both matching the supplied wstETH and WETH balances at Aave's oracle prices. It would need roughly a 6.65 bp decline in wstETH's value relative to WETH to cross HF 1.

A conditional liquidation of this account has attractive modeled economics. eMode 1 gives a 1% liquidation bonus. At the first crossing below HF 1, the deployed liquidation logic uses a 50% close factor because HF remains above 0.95 and this account exceeds the minimum debt/collateral thresholds. Repaying 275.698235 WETH would seize about 222.599770 wstETH; Lido unwrap plus a same-block Curve stETH/ETH quote returned 278.083640 ETH. That is 2.385405 WETH gross surplus before gas, or about $3,717.82 at the pinned WETH/USD price. Balancer's Vault held 1,275.992638 WETH and its current flash-loan fee percentage was zero, enough for this position. At an illustrative 500,000 gas × 10 gwei, modeled gas is 0.005 ETH (~$7.79), leaving around $3,710 before builder/MEV costs and transaction-specific deviations.

This is not currently executable: the account is above HF 1 and Aave will reject liquidation. Nor did I find a flashloan path that can push it below 1. The wstETH oracle is an Aave price-cap adapter that multiplies the same ETH/USD aggregator used for WETH by Lido's getPooledEthByShares ratio; its cap restricts upward ratio growth. Flashloan trading does not alter either input. A real downward Lido ratio move or borrower balance change could activate the liquidation, but neither is a permissionless same-transaction manipulation in the evidence reviewed. Classification: **near-liquidation / monitor**, with a conditional positive liquidation model; not a currently profitable opportunity.

## Borrower inventory and live position

The persistent direct-read dataset is [aave_v3_weth_debt_wsteth_collateral_2026-12-04.json](data/aave_v3_weth_debt_wsteth_collateral_2026-12-04.json). The holder API was used only to discover addresses. Direct reads at block 26,558,841 were made through Aave Pool proxy 0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2 and Data Provider 0x0a16f2FCC0D44FaE41cc54e079281D84A363bECD.

The nearest account:

| Field | Value |
|---|---:|
| WETH variable debt | 551.3964704457183 WETH |
| wstETH collateral, enabled | 464.30000125468445 wstETH |
| Total collateral / debt | $905,223.13786447 / $859,389.99694259 |
| Pool health factor | 1.0006655698003135 |
| Weighted liquidation threshold / LTV | 95% / 93% |
| eMode | 1 |
| Distance to HF 1 | about 6.6513 bp relative wstETH/WETH value decline |

All 404 verified paired accounts and full raw integer fields are in the JSON. The eight nearest material accounts are:

| Borrower | WETH debt | wstETH collateral | HF |
|---|---:|---:|---:|
| 0xbc9d1be2a5609525efd9273cd254ef7c156ac33c | 551.3965 | 464.3000 | 1.000666 |
| 0x08fc17a6a79c74cc6b59868fc503f4f228454e8f | 1,775.6512 | 1,495.1964 | 1.000679 |
| 0x47f6604c7e2a5ae066b9272dfd693dac5ca65292 | 627.1307 | 409.1375 | 1.000683 |
| 0x99a8af20449b218244f73978aa8a373c8b8653e4 | 817.3869 | 688.3009 | 1.000702 |
| 0x0f8f3f27a9626de852cff35c9ed1a261131b70fe | 2,251.7675 | 1,896.1900 | 1.000720 |
| 0xc7fd60e670d35056c3e5fc16cbe9900230eaca39 | 2,002.1793 | 1,686.0928 | 1.000766 |
| 0xf8f59620f260583e833d43a1940e6d210d0ce912 | 2,556.4363 | 2,152.9056 | 1.000793 |
| 0x19647b0e6f6e3776378dac18047148d324472e02 | 1,006.3931 | 847.5365 | 1.000795 |

## Oracle, eMode, and defenses

Aave Pool's EIP-1967 implementation slot still pointed to 0x4295Fe69b3e978Eb511e4558B4407AD871612fCb at the snapshot. The active implementation and verified source bundle are recorded in the [Aave evidence ledger](../ethereum/lending/aave-v3.md); its deployed runtime was previously recompiled against the explorer's verified bundle and matched byte-for-byte.

The current eMode category 1 configuration returned label ETH correlated, LTV 93%, liquidation threshold 95%, liquidation bonus 10100 bps (1%), and priceSource address(0), so the category does not substitute a single eMode price feed.

The deployed LiquidationLogic source has DEFAULT_LIQUIDATION_CLOSE_FACTOR = 0.5e4 and CLOSE_FACTOR_HF_THRESHOLD = 0.95e18 (verified Blockscout bundle, implementation 0x4295…12fCb, path src/contracts/protocol/libraries/logic/LiquidationLogic.sol:43,49,258-276). Its close-factor branch applies 50% where HF is above 0.95 and both the borrower reserve debt and collateral exceed the configured minimum. At the first crossing below 1, the nearest account meets those conditions.

Aave's wstETH source is [WstETHPriceCapAdapter](https://eth.blockscout.com/address/0xe1d97bf61901b075e9626c8a2340a7de385861ef), verified on chain. The deployed adapter is verified at that address; source is also in aave-dao/aave-price-feeds commit d1d6a2fb30377c1aaafa77ee91bbb548d98633b5. In that commit, WstETHPriceCapAdapter.sol:10-15,35-38 reads Lido getPooledEthByShares(1e18). PriceCapAdapterBase.latestAnswer() multiplies this ratio by BASE_TO_USD_AGGREGATOR.latestAnswer() and caps only when the current ratio is above the time-grown maximum (PriceCapAdapterBase.sol:127-157,163-188,208-224). Updating cap parameters is restricted to Aave Risk Admin or Pool Admin (:127-133), and the supplied snapshot must be between the minimum delay and maximum snapshot term (:169-177). The verified deployed source bundle exposes the same behavior; current on-chain getters confirm the configured values recorded here.

At the pinned block, the wstETH adapter and WETH reserve used the same ETH/USD feed 0x5424384b256154046e9667ddfaaa5e550145215e. Lido's current ratio was 1.250923204813450232; the adapter snapshot ratio had a maximum annual growth parameter of 880 bps, minimum snapshot delay 604,800 seconds, and isCapped() == false. Thus the common ETH/USD factor cancels in this single-debt/single-collateral account's health ratio; the remaining relative input is the Lido share ratio. The upward cap protects against over-crediting LST appreciation, but it does not floor or suppress a genuine ratio decline. Neither the base feed nor Lido's read-only share conversion can be moved by an AMM flashloan.

This makes the 6.65 bp trigger a natural oracle/account-state event, not a spot manipulation route. A Lido loss/report, feed behavior outside the reviewed conditions, or borrower changes could still cause eligibility. No such event is assumed.

## Conditional liquidation route

All values below use the same pinned block and are conditional on the borrower first becoming liquidatable.

1. **Funding:** Balancer Vault 0xBA12222222228d8Ba445958a75a0704d566BF2C8 held 1,275.9926377204163 WETH; its Protocol Fees Collector returned getFlashLoanFeePercentage() == 0. Requesting 275.698235 WETH is within observed capacity. The Aave WETH reserve itself held about 292,069.93 WETH at its aToken, but Aave's own flashloan premium was 5 bps; Balancer is the lower-cost source at this snapshot.
2. **Liquidation:** Aave eMode bonus is 1%; the 50% close-factor amount for the nearest account is 275.698235 WETH. At Aave oracle prices ($1,558.57/WETH, $1,949.65137932/wstETH), the estimated seized amount is 222.599770 wstETH.
3. **Exit:** Lido stEthPerToken() returned 1.250923204813450232, converting the seized amount into 278.455218 stETH. Curve stETH/ETH pool 0xDC24316b9AE028F1497c275EB9192a3Ea0f67022, get_dy(int128,int128,uint256) for indices 1 -> 0, quoted 278.083640 ETH. Wrapping ETH to WETH returns the flash-loan asset.
4. **Settlement:** Repay Balancer 275.698235 WETH. The modeled pre-gas surplus is 2.385405 WETH. At the block's base fee 3.0923 gwei, a 500k gas transaction would cost about 0.00155 ETH at base only; using a conservative 10 gwei all-in estimate gives 0.005 ETH gas and about $3,710.03 modeled surplus after gas. No transaction gas estimate, bundle, liquidation call, or local-fork execution was produced.

No currently liquidatable account was found, so the model is not currently executable despite its positive conditional economics. The loan must cross HF 1 first.

### Latest direct position recheck

At block `26,559,197` (hash `0x512afa9f2557d5b53fbef0761def621e81d0f458c4e0fdefaa57dcc528061c3b`, 2026-12-04 20:31:11 UTC), a read-only call to Aave Pool `getUserAccountData` for the nearest borrower returned health factor `1.000662873053496949`, liquidation threshold `9,500` bps, and no available borrowing capacity. It remains above the liquidation boundary. This is a direct current check of the lead position only; the full 404-account inventory was not repeated at this later block. The raw result is recorded under `latestDirectRecheck` in [the borrower data](data/aave_v3_weth_debt_wsteth_collateral_2026-12-04.json).

### Latest direct position recheck

At Ethereum block `26,559,489` (hash `0x57647433c18c36ac921cc1fada1a66f226e50387303aaf26e2afea15f52df40b`, observed 2026-12-04 21:29:35 UTC), a read-only `Pool.getUserAccountData` call returned health factor `1.0006606624852543`, collateral base `87,584,190,779,366`, debt base `83,150,047,123,616`, and liquidation threshold `9,500` bps. The borrower remains healthy; the HF decreased by about `0.00000221` from the prior check at block `26,559,197`. The position is still a monitor and the conditional positive liquidation economics are not currently executable. Raw result is retained in the borrower JSON under `latestDirectRecheck`.

### Latest full inventory recheck

At Ethereum block `26,559,863` (hash `0xf40dceac47d0f581f15698c2b5869f2adbf1d51c8594eeaf1d8ba2c664a4eb96`), I refreshed both Blockscout holder indexes. The WETH variable-debt token returned 2,788 holders; the wstETH aToken returned 4,933; their intersection was 414, ten more than the prior 404-address set, with no prior paired address missing. These indexes discover addresses only.

I called Pool `getUserAccountData` directly for all 414 addresses at the pinned block. All 414 calls returned; none had HF < 1. The closest was still `0xbc9d1be2a5609525efd9273cd254ef7c156ac33c`, at HF `1.0006578165276467`. At the same block, direct `getUserConfiguration`, wstETH aToken `balanceOf`, and WETH variable-debt-token `balanceOf` confirmed its exact paired position: `464.30000127269345` wstETH collateral enabled and `551.4007427849441` WETH variable debt. It remains in eMode 1 and is not liquidatable.

The ten newly indexed intersections were checked directly at block `26,559,861`. None had both a nonzero wstETH collateral balance enabled as collateral and nonzero WETH variable debt. They were token-index intersections, not new paired borrower positions. Per-account values and read details are preserved under `latestFullInventoryRecheck` and `newIndexedAddressChecks` in the [data file](data/aave_v3_weth_debt_wsteth_collateral_2026-12-04.json).

The updated inventory therefore still yields no presently executable liquidation. It does strengthen the monitor: several existing positions are within roughly 6.6–7.1 basis points of the liquidation boundary. The conditional 1% bonus route remains contingent on a real oracle or account-state crossing, and flashloan spot trading does not alter the configured Aave oracle inputs.

## Classification and follow-up

- **Currently executable:** none.
- **Near-liquidation / monitor:** the 404 paired accounts above; nearest HF 1.00066557.
- **Structurally compatible but not currently viable:** Balancer WETH flashloan → Aave WETH repayment → wstETH seizure → Lido unwrap → Curve stETH/ETH → WETH repayment, conditional on a real HF crossing.
- **Rejected:** flashloan-driven AMM repricing as the activation mechanism. Aave reads its configured oracle; wstETH is derived from the Lido shares ratio and the same Chainlink ETH/USD base feed as WETH, not DEX spot.
- **Unresolved:** exact probability/timing of a 6.65 bp downward ratio move, current Chainlink heartbeat/deviation behavior, and borrower balance changes. These require monitoring, not a claim of an existing trigger.

The opposite Aave direction (wstETH debt / WETH collateral) remains a separate data set in the [prior report](defillama-aave-wsteth-followup-2026-12-04.md). Its price sensitivity is opposite; a common ratio move does not make both exact reverse single-pair positions liquidatable together.
