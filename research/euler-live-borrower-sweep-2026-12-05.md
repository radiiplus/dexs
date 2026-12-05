# Euler live borrower sweep: Euler USDC × Resolv USR

**Snapshot:** Ethereum block `26,562,134`, hash `0x3c3756c83867fa2ccb01d48549e1ced79f1e76f22d901f895a3845a8e11db98a`, timestamp `2026-12-05 06:19:35 UTC`.

## Conclusion

No profitable Euler liquidation or cross-protocol loop was verified. The sweep did find three Euler V2 accounts whose on-chain liquidation health metric is below one in the indexed borrower set. The largest is an eUSDC-19 borrower collateralized by eUSR-1 (Resolv USR): the Euler lens values its collateral at about `$220.39` raw and `$198.36` after the liquidation adjustment against `$268.73` of debt. However, a pinned Uniswap V3 quote for 220 USR into USDC returns only `$7.32` at the same block. The collateral is therefore not realizable at the Euler oracle mark. Financing the debt with a flashloan cannot bridge that loss; its fee and gas make the result worse.

This is a verified **unprofitable liquidation / bad-debt exposure**, not an executable opportunity. The other two undercollateralized accounts are dust-sized: one has under `$0.09` debt, while the other has `$0.1455` USDC debt and a maximum liquidation output worth at most about `$0.1713` at par before gas. The next closest funded position has a liquidation collateral/debt ratio of about `1.083`, with no demonstrated flashloan-driven route to liquidation.

## Discovery coverage and limits

Euler Data API V3 was used to enumerate Ethereum EVK vaults and their debt-holder candidates. The vault list contained 292 vaults; 17 liability vaults reported more than `$50,000` of indexed borrows. Their debt-holder candidate pages returned 1,770 unique account addresses. Cached account-position data showed 35 active records and identified 24 unique account/controller pairs for same-block live checks. This is a material-borrow screen, not a complete census of every Euler chain or every small-borrow vault.

The account rows were about 2.7 hours old. They were treated only as leads. Euler's API `forceFresh` refresh requests then received Cloudflare HTTP `429` access-denied responses, so refreshed API data could not be relied on. Instead, each of the 24 discovered pairs was queried through Euler's published on-chain `AccountLens` with `eth_call` pinned to block `26,562,134`. Seventeen pairs still had debt. Three had the lens's immediate-liquidation marker; the remainder were healthy at this block or had no active debt/controller state. The full response set and discovery metadata are retained in [the machine-readable record](data/euler_live_borrower_sweep_2026-12-05.json).

The live reads verify Euler's oracle-based health state. For all three accounts below the health threshold, the controller's read-only `checkLiquidation(liquidator, violator, collateral)` was also called at the pinned block to obtain its maximum repay and yield output; the full outputs are retained in JSON. This does not prove a complete flashloan, liquidation, redemption, and swap bundle will execute. No transaction was sent, no state-changing call was made, and no full bundle or gas simulation was run. The Uniswap quote is a read-only exact-input quote; its execution is subject to the quoted pool state changing.

## Position and route check

The primary account is `0xbb1eb255c2de1f95ab13a20f42676eff9e860be3`, controller vault eUSDC-19 `0xcBC9B61177444A793B85442D3a953B90f6170b7D`, with eUSR-1 `0x3A8992754E2EF51D8F90620d2766278af5C59B90` enabled as collateral. At the pinned block, AccountLens returned:

| Metric | On-chain value |
|---|---:|
| eUSDC-19 debt, oracle value | `$268.7293` |
| eUSR-1 collateral, raw oracle value | `$220.3947` |
| eUSR-1 collateral, liquidation-adjusted value | `$198.3552` |
| Collateral/debt liquidation ratio | `0.7381` |
| eUSDC-19 max liquidation discount | `10%` (`maxLiquidationDiscount = 1000` on a 10,000 scale) |
| eUSDC-19 idle cash | `0 USDC` |
| eUSR-1 underlying | USR (`0x66a1E37c9b0eAddca17d3662D6c05F4DECf3e110`) |

The eUSDC-19 debt vault had zero idle USDC, but that does not prevent a third-party liquidator from bringing repayment assets. The account held `199.7046641` eUSR shares, which `convertToAssets` valued at `220.3946859 USR` at the same block. Uniswap V3 QuoterV2 returned `7.335278 USDC` for that exact underlying amount through the 0.05% USR/USDC pool. DeFiLlama's token-price endpoint independently showed about `$0.0347/USR`; that API price is discovery evidence, while the pool quote is the direct on-chain route check.

The Euler liquidation source computes the health-based discount, limits seized collateral to the violator's collateral balance, and reduces repayment when the collateral cap binds. At a 10% maximum discount, this position can require substantial USDC repayment to receive collateral that currently sells for only a small fraction of its oracle valuation. Even the impossible upper bound of selling all 220 USR at the quoted marginal rate is under `$8`, before transaction and flashloan fees. The complete route is deeply negative.

Two further lens-immediate-liquidation results were found:

* `0x3b8dfe237895f737271371f339eecbd66face43c` in eUSDC-19 has only about `$0.0823` debt and `$0.0608` liquidation-adjusted collateral.
* `0xaadea5a1dab8fcc99fd58ae8524187d7516d9be0` in eUSDC-22 has `$0.145512` USDC debt. Its three enabled collateral vaults have zero balances except for `0.2` ePT-USDe-25SEP2025 shares. AccountLens reports zero aggregate liquidation collateral value, but a pinned `checkLiquidation` call for the balance-bearing collateral returns `145,512` raw USDC units of maximum repayment and `0.1712765545` ePT shares of maximum yield. If the matured PT redeems at par, that output is at most about `$0.1713`, leaving roughly `$0.0258` gross before gas; no redemption route was simulated. This edge is real at the liquidation quote level but uneconomic.

The exact account/controller reads, enabled collateral addresses, and values are in the JSON record. Candidate addresses are included there to preserve the discovery register; none is a profitable route.

## Source trace and deployed evidence

Euler's official docs describe AccountLens as a read-only source for current position and risk values; `getAccountInfo(account, vault)` includes the controller status and `liquidityInfo`. The health score uses liquidation-adjusted collateral value divided by liquidation liability value. See [Euler lens docs](https://docs.euler.finance/build/data-querying/lens-contracts/) and [using lens contracts](https://docs.euler.finance/build/data-querying/using-lens-contracts/).

Source versions inspected:

* `euler-xyz/evk-periphery`, commit `027153ffe162f52dd0ffdf5585e9842242e1c38f`: `src/Lens/AccountLens.sol:15-24, 285-328`; `src/Lens/Utils.sol:17, 181-239`. `TTL_LIQUIDATION` is `-1`, and `_calculateTimeToLiquidation` returns it when liquidation liability is at least liquidation-adjusted collateral.
* `euler-xyz/euler-vault-kit`, commit `93a1de491531e54cbbcf0e5c8cacfe558f924867`: `src/EVault/modules/Liquidation.sol:37-49, 52-63, 120-183`. `checkLiquidation` is a view that returns maximum repay/yield; `liquidate` validates controller/collateral/cool-off state, computes the discount from health subject to `maxLiquidationDiscount`, and caps yield by the collateral actually held.
* `euler-xyz/euler-interfaces`, commit `5f9bacae91f395efeb77ef448b6d21226ef85ad0`: `addresses/1/LensAddresses.json` lists AccountLens `0x2C5C13e4600AAbf77c1FdaA7b63d2D654DdFf7C5`; `addresses/1/CoreAddresses.json` lists the Ethereum EVC. The AccountLens address returned non-empty code and accepted the pinned read calls. Exact deployed-bytecode equivalence to the source commit was not established.

The deployed eUSDC-19 and eUSR-1 vaults, their assets, balances, max discounts, and the borrower values were independently queried by `eth_call` at block `26,562,134`. The machine record includes the block hash and output values. This is stronger than the index snapshot but remains a snapshot, not a guarantee at later blocks.

## Cross-protocol interaction and recovery countercheck

The apparent margin is created by a mismatch between Euler's configured oracle valuation of USR and its live Uniswap exit price. This could harm the lender through bad debt; it does not provide the liquidator a profit. A flashloan only supplies temporary USDC repayment capital and cannot make the collateral redeem or sell at the oracle mark.

Resolv's recovery portal material was also checked as a possible alternate exit. The published Stage 2 conditions were tied to a June 3 snapshot and the portal closed August 26, 2026; the listed post-incident USR recovery was 0.5 USDC per USR, while higher nominal recovery categories depended on eligibility and RESOLV allocations. This account cannot be assumed eligible for a holder-specific recovery claim, and the period had already closed by this snapshot. See the [Resolv recovery portal](https://www.resolv-lab.com/web/) and Resolv's [published recovery updates](https://t.me/s/resolvlabs). No recovery entitlement or proceeds were attributed to the Euler collateral.

## Classification

* **Currently executable, profitable:** none found.
* **Near-liquidation / monitor:** the largest healthy position in the checked set was at ratio `1.0834`; the next at `1.1447`. No price-sensitive path was shown to cross the line and remain profitable.
* **Structurally compatible but not viable:** eUSDC-19 debt against eUSR-1 collateral. Euler permits liquidation at its oracle health mark, but the current collateral exit is far below the repayment value.
* **Rejected:** dust eUSDC-19 liquidation and zero-collateral eUSD0-4 debt; gross recovery cannot cover execution costs.

## Multichain Euler screen

The same borrower-first check was extended to Base, Arbitrum, Monad, Unichain, Linea, and Plasma, using Euler's Data API to discover debt-holder candidates and each chain's published AccountLens deployment for pinned `eth_call` health reads. The full positions, blocks, and hashes are retained in [the multichain data record](data/euler_multichain_borrower_sweep_2026-12-05.json).

| Chain | Material liability vaults | Account/controller pairs checked | Live debt pairs | Below liquidation value |
|---|---:|---:|---:|---:|
| Ethereum | 17 | 24 | 17 | 3, including the USR case and two dust accounts |
| Base | 7 | 165 | 165 | 0 |
| Arbitrum | 2 | 449 | 306 | 2, both under `$1` of debt or collateral |
| Monad | 8 | 75 | 75 | 1, dust |
| Unichain | 1 | 123 | 42 | 0 |
| Linea | 1 | 9 | 8 | 0 |
| Plasma | 3 | 110 | 68 | 0 |

The most relevant healthy monitors at those snapshots were Arbitrum eWETH-1 at ratio `1.0063` with about `$125,044` debt (15 days to liquidation under the lens's interest-only model), Plasma eUSDT0-4 at `1.0052` with about `$31,397` debt (24 days), and Monad eWETH-3 at `1.0131` with about `$54,183` debt (250 days). The corresponding blocks and account identifiers are in the retained JSON. These ratios are Euler's oracle-adjusted values; the time estimate assumes current interest-rate conditions and is not a prediction of market prices. They remain healthy at their snapshot blocks. The checked eWETH liability vaults use external oracle values, so this sweep found no verified same-transaction flashloan route that moves their recognized prices and leaves a liquidation discount behind.

Euler's API blocked cached-account refresh requests with HTTP 429 after the Ethereum enumeration. For the additional chains, candidate accounts came from each material vault's debt-holder endpoint and the account/controller pairs were checked directly on chain. This captures borrower candidates without depending on the blocked refreshed-position endpoint, but it does not establish complete coverage of every sub-$50,000-borrow market or every chain Euler lists.

Taken together, this seven-chain Euler screen produced one live but deeply unprofitable oracle-mark liquidation family, several healthy monitor accounts, and no verified profitable candidate. Do not treat the USR oracle mark or any recovery-program value as cash without current eligibility and executable exit evidence. The broader DefiLlama protocol universe remains under investigation.
