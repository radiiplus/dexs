# Ethereum DeFi liquidation and closed-loop screen

**Result:** no currently executable positive-profit liquidation loop was verified at the snapshot. The borrower-level screens found no liquidatable Morpho WETH-debt/wstETH-collateral position and no liquidatable Spark position of meaningful size in either direction. One Spark reverse-direction account was liquidatable but its debt and collateral were dust. Aave borrower eligibility was not established because the available public screen did not provide a complete account inventory. Additional protocol screens found structural markets but no verified executable match.

## Snapshot and evidence standard

All exact account calls and oracle reads cited as on-chain facts were pinned to Ethereum block **26,552,560**, hash `0x2715f8b26c844064ff950ae3b2675fab899c868bd820cff134dd31484ffbf49c`, timestamp **2026-12-03 22:18:59 UTC**. The Morpho market-state index reported that same block. Spark account data came from an index last refreshed at 21:50:42 UTC, then the listed accounts were read from the Spark pool at the snapshot block. Euler and Silo results are discovery screens from their APIs and were **not** pinned to this block. Aave reserve screens are market-level, not borrower-level.

The [snapshot data directory](data/borrower-liquidation-screen-2026-12-03/) preserves raw borrower records, candidate addresses, and the examined-market ledger. The deduplication key is protocol, chain, market/vault, borrower address, and block (plus source timestamp for unpinned API screens). Counts below distinguish indexed borrower candidates from the subset with the desired enabled collateral.

## Findings by classification

### Currently executable

**None verified.** There is no matched pair of currently eligible positions, so there is no repayable paired size, executable swap quote, or positive net profit to report. Aggregate pool cash and market TVL do not establish a liquidation opportunity.

### Near-liquidation / monitor

These accounts were healthy at the fixed block. “Price move to threshold” is a mathematical sensitivity using the snapshot health factor, not a prediction or price quote.

| Protocol / borrower | Debt and collateral | Snapshot HF | Move to threshold | Liquidation terms |
|---|---|---:|---:|---|
| Morpho Blue `0x852F79dAd4e6C44a89bE189Dc3ecf51b3C5273c8` | 308.1831 WETH debt; 255.6349 wstETH collateral; 96.5% LLTV market | 1.001235 | ~0.1235% collateral oracle price decline | Morpho has no conventional close factor; if eligible, repayment can be partial or up to 100%. At this LLTV, formulaic liquidation incentive is ~1.0611%; protocol fee is zero. |
| SparkLend `0x47f6604c7e2a5ae066b9272dfd693dac5ca65292` | 127.9083 WETH debt; 110.0921 wstETH collateral; ETH eMode 1 | 1.001239 | ~0.1238% decline, holding other factors constant | Weighted LT 93%; eMode liquidation bonus 1%. Spark close factor is normally 50% (about 63.9542 WETH if it became eligible while HF >0.95), rising to 100% at HF ≤0.95. Protocol fee is 10% of the bonus. |
| Morpho Blue `0xb224f589297A5A207e6069De5DaFD4b120129817` | 2,610.3396 WETH debt; 2,173.9475 wstETH collateral; 96.5% LLTV | 1.005256 | ~0.5229% decline | Same Morpho terms as above. |
| SparkLend `0x9600a48ed0f931d0c422d574e3275a90d8b22745` | 120,293.9993 WETH debt; 105,522.8633 wstETH collateral; ETH eMode 1 | 1.020430 | ~2.002% decline | Same Spark eMode terms as above; currently no repayable amount. |

The Morpho scan covered **211** indexed positions across five WETH/wstETH markets (four active, one inactive): zero eligible, 57 with HF below 1.05, and 17 below 1.01. The reverse wstETH-debt/WETH-collateral direction had one market, zero debt, and no borrower positions.

Spark’s index listed **148** WETH borrowers, of which **84** had enabled nonzero wstETH collateral; none of those 84 were eligible at the fixed block, and 40 had HF below 1.05. The wstETH reserve had **27** borrowers, of which **20** had enabled nonzero WETH collateral. One was technically eligible but dust-sized. **Seven additional borrowers were healthy with HF < 1.05.** The omitted reverse-direction monitor `0x0c9f1e362b2b3c5cf1fcdb239c13ead7e803981b` has 0.3508445753 wstETH debt, 0.1433674544 WETH debt, and 0.6315875644 WETH collateral; its fixed-block HF is 1.008868. Both WETH collateral and the two debt balances were read at the snapshot block. Its 93% effective liquidation threshold matches Spark ETH eMode category 1, so category 1 is strongly indicated, but the saved evidence did not include a direct `getUserEMode(user)` return; treat the ID as inferred until an archive read confirms it. The full reverse-direction monitor set is listed in [`spark_reverse_near_monitors.json`](data/borrower-liquidation-screen-2026-12-03/spark_reverse_near_monitors.json):

| Spark borrower | HF | wstETH debt | WETH debt | enabled WETH collateral | Snapshot status |
|---|---:|---:|---:|---:|---|
| `0x2bc2ee8c4587bc706735078431fb27e3f6ce2f92` | 0.943933 | 0.000000988605 | 0 | 0.0001642753 | Eligible, dust; rejected on costs |
| `0x058bbff7be9d3cb50cdb9e6f6929f023f2763b98` | 1.007060 | 0.0005116672 | 0 | 0.0006807785 | Monitor, dust |
| `0x0c9f1e362b2b3c5cf1fcdb239c13ead7e803981b` | 1.008868 | 0.3508445753 | 0.1433674544 | 0.6315875644 | Monitor; only material reverse-direction position |
| `0x84ad027c066b0f5cb7e2d61cf1e1c6b616df1bd2` | 1.011448 | 0.0000135964 | 0 | 0.0000200017 | Monitor, dust |
| `0x6236b9a8477d934dd1bfc9899bd8a11b8a670afc` | 1.025891 | 0.0000328396 | 0 | 0.0000490002 | Monitor, dust |
| `0x317ed0b90f245c3ccbef059cee3c7c9646e8cbb9` | 1.029749 | 0.0210215237 | 0 | 0.0314843558 | Monitor |
| `0xc337fe9a69276243f20fefc3010be3daf78b0698` | 1.038242 | 0.0000047023 | 0 | 0.0000071009 | Monitor, dust |
| `0xb7bfd8acdcd8f372a6bb2a8ee8f1327807cbd5af` | 1.045455 | 0.0000000082 | 0 | 0.0000000124 | Monitor, dust |

All raw debt and collateral balances are preserved in the JSON artifact. At HF 1.008868 the omitted borrower is healthy, so current repayable amount is **zero**. If it later becomes liquidatable while HF >0.95, the nominal close-factor ceilings are 0.1754222877 wstETH for the wstETH debt leg or 0.0716837272 WETH for the WETH debt leg, subject to collateral-value and protocol caps. At HF <=0.95, the close-factor ceiling rises to the full selected debt balance. No amount is repayable at the snapshot.

### Joint liquidation reachability for the reversed WETH/wstETH pair

The assets matching across the two legs do not make the liquidations jointly reachable through one common relative-price move. Let `q = USD(wstETH) / USD(WETH)`. For the nearest Morpho monitor `0x852F...273c8`, whose only debt is WETH and collateral is wstETH, `HF_M(q)` increases with `q`; it is liquidatable only for `q <= 1.2492846`, about **0.1234% below** the snapshot ratio. For Spark borrower `0x0c9f...981b`, the full account has WETH collateral and both WETH and wstETH debt, so `HF_S(q) = 0.93 * WETH_collateral / (WETH_debt + wstETH_debt * q)` decreases with `q`; it is liquidatable only for `q >= 1.2655432`, about **1.1765% above** the snapshot ratio. These trigger intervals do not overlap. At Morpho’s threshold Spark’s HF remains about 1.00981; at Spark’s threshold the Morpho position’s HF is about 1.01301.

This calculation includes the Spark borrower’s other WETH debt rather than treating it as a single-debt account. The two debt balances and WETH collateral reconcile to its full `getUserAccountData` totals within rounding (about $954.58 debt and $1,035.53 collateral), which supports the account composition used here. It rules out simultaneous eligibility for this healthy borrower pair under a common relative wstETH/WETH price path with balances, effective LT, and oracle relationship fixed. The already-liquidatable Spark dust account is a separate exception: at the Morpho trigger price its HF would still be about 0.9451, so both positions could technically be eligible then, but that Spark debt remains dust and cannot form an economic loop. It does **not** prove all reversed-asset cycles impossible: independent debt accrual or borrower actions can move account thresholds; divergent oracle behavior can break the common-price assumption; and extra debt/collateral composition changes the sensitivity equations. Any further loop search must test same-block joint eligibility after modeling those effects. Inputs and equations are in [`joint_reachability.json`](data/borrower-liquidation-screen-2026-12-03/joint_reachability.json).

### Structurally compatible but not currently viable

- **Euler V2:** the API exposed the WETH debt vault `0xD8b27CF359b7D15710a5BE299AF6e7Bf904984C2` and wstETH debt vault `0xbc4b4ac47582c3e38ce5940b80da65401f4628f1`, with candidate lists totaling 272 debt-holder/controller accounts. The current indexed account screen surfaced no active wstETH-debt candidate and no WETH-debt position using the paired wstETH collateral. This was not replayed at block 26,552,560, so it is a discovery result, not a fixed-block exclusion.
- **Silo V3:** the API’s WETH/wstETH pair showed one tiny WETH borrower, about 0.001331 WETH debt against 0.001651 wstETH collateral, with reported LTV ~64.48% against a 96% liquidation threshold; reverse wstETH debt was zero. Its API screen was not block-pinned.
- **Aave V3:** Ethereum Main and Lido markets have both assets and market liquidity, but the screen did not enumerate borrowers. Consequently there are **no verified borrower addresses, health factors, repayable amounts, eMode settings, or liquidation eligibility** for the reverse wstETH-debt direction. Do not treat reserve debt or liquidity as a borrower match. The follow-up attempted the official Ethereum Main and Lido V3 subgraphs, but both Graph endpoints returned HTTP 403 without a Graph API key; PublicNode also rejected historical `eth_call` requests without a personal archive token. We did not substitute latest state for the snapshot. Aave remains a material unresolved search gap. The current Aave market API screen (not block-pinned) showed Ethereum Main WETH available liquidity/debt of 278,345.47/1,920,884.08 and wstETH of 1,114,022.53/3,893.40; the Lido market showed WETH 1,506.97/17,314.24 and wstETH 35,296.32/14,067.08. Aave Main’s `FLASHLOAN_PREMIUM_TOTAL()` was 5 (5 bps) at the snapshot block; the reserve parameters and liquidity are API values, not fixed-block facts.
- **Fluid:** the available position resolver is user-address scoped; a complete borrower list was not obtained. No borrower-level eligibility claim is made.
- **Compound V3:** WETH and wstETH base markets are structurally relevant, but no complete borrower inventory was obtained. Its `absorb` flow transfers collateral to the protocol; the liquidator does not receive seized collateral directly in the same atomic form assumed for Morpho/Spark/Aave swaps.

### Rejected

- **Spark reverse-direction dust borrower** `0x2bc2ee8c4587bc706735078431fb27e3f6ce2f92`: at the snapshot, wstETH debt was 0.000000988604861476 wstETH (~$0.2454 by the indexed account values), WETH collateral was 0.000164275255766524 WETH (~$0.2693), HF 0.943933, eMode 0. WETH collateral was enabled. HF ≤0.95 permits up to 100% close factor, so the full microscopic debt is nominally repayable. With WETH’s 5% bonus and 10% fee on the bonus, estimated net incentive is about **$0.011** before costs. An illustrative 300k–600k gas at the snapshot base fee (~0.376 gwei) and ~$1,600/ETH is roughly $0.18–$0.36 before priority fee, calldata/routing costs, or execution risk. It is uneconomic by at least an order of magnitude.
- **Morpho reverse direction:** no debt or borrower positions existed in the screened wstETH-debt/WETH-collateral market.
- **Silo indexed WETH position:** far below its liquidation threshold and dust-sized; reverse market debt zero.
- No healthy Morpho or Spark monitor is classified as liquidatable: the repayable amount and current liquidation bonus realized are both zero while HF ≥1.

## Closed-loop mechanics and settlement

A natural route, if both legs were eligible, is to flash-borrow **WETH**, liquidate a WETH-debt/wstETH-collateral borrower to receive wstETH, use that wstETH to repay a wstETH-debt/WETH-collateral borrower, receive WETH collateral, then return the flash principal and any fee. Spark was the best identified WETH flash source in this screen: **268,930.7393 WETH** underlying cash and a zero flash premium at the fixed block. Morpho Blue also had fee-free flash liquidity, but only **16,272.4341 WETH** in the Blue contract’s WETH balance. Spark’s wstETH cash was 977,603.1490 wstETH. These balances are on-chain cash, not a guarantee of successful execution; reserve/configuration and transaction simulation still matter.

The route settles only if the second leg can consume no more wstETH than the first returns (otherwise a wstETH purchase is needed), and the second leg returns enough WETH to repay the flash principal, any flash fee, swap fees/slippage, gas, and builder/priority payments. If excess wstETH remains, it must be sold or otherwise valued. For Spark’s ETH eMode, the gross liquidation bonus is only 1%, reduced by a 10% protocol share of that bonus (~0.9% net before execution costs); the Morpho 96.5% LLTV incentive is ~1.0611% with no protocol fee. Aave flash credit costs 5 bps at the pinned getter. No eligible matched pair exists here, so there is no defensible executable-size DEX quote or net-profit calculation. The relevant cost terms are recorded, but a simulated route would invent a size and borrower state.

## Verification and source notes

On-chain facts preserved in the original Spark ledger were read at the common block using Ethereum RPC. Follow-up verified the saved account rows and the pinned block hash; direct re-reading of `getUserEMode` was unavailable because PublicNode requires a personal archive token for historical `eth_call`. The 93% effective LT indicates ETH eMode category 1, but we mark that as inference. Borrower discovery and parameters are preserved in the accompanying JSON artifacts. Protocol mechanics and API scope can be checked in primary documentation:

- [Morpho Blue liquidation mechanics](https://docs.morpho.org/learn/concepts/blue/liquidation/) and [Morpho API](https://docs.morpho.org/api/).
- [SparkLend product and liquidation documentation](https://docs.spark.finance/products/sparklend) and [SparkLend Pool contracts](https://docs.spark.finance/dev/sparklend/core-contracts/pool).
- [Aave positions](https://aave.com/docs/aave-v3/markets/positions), [Aave market data](https://aave.com/docs/aave-v3/markets/data), [Aave protocol subgraphs](https://github.com/aave/protocol-subgraphs), and [Aave FAQ](https://aave.com/faq).
- [Euler V3 API](https://docs.euler.finance/build/data-querying/euler-v3-api/) and [Euler liquidations](https://docs.euler.finance/learn/liquidations/).
- [Silo API overview](https://docs.silo.finance/docs/developers/apis/api-overview/).
- [Fluid user positions resolver](https://docs.fluid.instadapp.io/integrate/vault-user-positions.html/) and [Compound liquidation mechanics](https://docs.compound.finance/liquidation/).


### Flash-loan oracle-resilience screen

No flash-loan-driven oracle manipulation path was verified. At the documentation level, Spark routes reserve prices through Chainlink-compatible aggregator contracts; its WETH source is described as a redundant Chainlink/Chronicle/RedStone aggregate, while wstETH valuation uses ETH/USD and Lido’s wstETH exchange rate. No DEX spot quote appears in those documented inputs, so a transient DEX spot move alone is not shown to alter Spark’s liquidation price in the same transaction. This is an architecture-level assessment; the exact underlying feed addresses and settings were not re-read at the pinned block. See [Spark AaveOracle docs](https://docs.spark.finance/dev/sparklend/core-contracts/aaveoracle) and the [official Spark advanced oracle contracts](https://github.com/sparkdotfi/sparklend-advanced).

Morpho uses a market-specific oracle. The fixed-block ledger identifies the nearest candidate’s oracle as `0xbD60A6770b27E084E8617335ddE769241B0e71D8`, but this pass did not verify the contract’s feed composition or determine whether any input is AMM spot-derived. Aave remains without borrower-level verification; Euler and Silo candidates were not pinned to the snapshot. Their flash-loan oracle exposure is therefore unresolved. The available evidence does not establish that flash liquidity can push any listed borrower over its liquidation threshold, and it also does not prove every oracle configuration is resistant. The per-protocol evidence and confidence levels are recorded in [`flashloan_oracle_resilience.json`](data/borrower-liquidation-screen-2026-12-03/flashloan_oracle_resilience.json).

### Limitations

This is a point-in-time screen. Oracle state, borrower balances, protocol configuration, market liquidity, and transaction ordering can change between the snapshot and execution. The Morpho and Spark screens provide the strongest fixed-block borrower evidence. The Spark discovery index was refreshed at 21:50:42 UTC, 28 minutes before the snapshot; on-chain checks validate the discovered accounts, but index completeness at the later block is unproven. Euler/Silo index results were not pinned to the snapshot; Aave was not account-enumerated because historical API access was unavailable; Fluid/Compound borrower coverage is incomplete. The wider asset-cycle universe has not been exhaustively searched. Swap cost and builder payment are unquoted because no eligible loop size was found. The report is research only; no transaction was submitted.
