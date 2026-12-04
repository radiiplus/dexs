# DeFiLlama Ethereum Lending universe: loop candidate screen

## Scope

This is a **protocol and market-structure screen** of DeFiLlama’s Ethereum Lending category. It identifies systems and market families that deserve further defensive review. It does not nominate live borrowers or provide an executable liquidation route.

On 2026-12-04, the public [`/protocols` API](https://api.llama.fi/protocols) returned **169** records where `category == Lending` and `chains` contains `Ethereum`. The [category dashboard](https://defillama.com/protocols/lending/ethereum) reported **141** Ethereum lending protocols on Dec 3. The [API documentation](https://api-docs.defillama.com/) describes the protocol catalog endpoint. The counts differ, so the API set is treated as a discovery superset; catalog membership is not proof of an active deployment or market. The full response filter is preserved in [`protocols.json`](data/defillama-lending-universe-2026-12-04/protocols.json). DeFiLlama’s API docs describe `/protocols` as a catalog endpoint; its TVL methodology is not borrower-position evidence.

The screen reuses existing protocol ledgers in this repository and the fixed-block borrower records from the December 3 study. Where a protocol did not have asset-pair and borrower evidence, it is marked **unverified** rather than promoted based on TVL or token names.

## Candidate disposition

| Protocol / market family | Pair or liquidation mechanics evidence | Disposition for a closed loop |
|---|---|---|
| **Aave V3 Ethereum Main and Lido** | WETH and wstETH reserves are present in both markets ([Aave market data](https://aave.com/docs/aave-v3/markets/data)). Liquidation transfers collateral to the caller, subject to borrower health, close factor, reserve settings, and eMode ([Aave positions](https://aave.com/docs/aave-v3/markets/positions)). The Dec 3 market API showed nonzero wstETH borrowing in both markets, but the required borrower inventory was not obtained. | **Highest-priority unresolved structural candidate.** It could only be called a loop candidate after same-block borrower enumeration confirms two compatible live positions and their combined settlement; no borrower match is established here. |
| **Morpho Blue** | The [pinned scan](borrower-liquidation-loop-screen.md) found WETH debt/wstETH collateral positions, but the reverse wstETH debt/WETH collateral market had zero debt. Morpho Blue supports partial/full liquidation once the market oracle says LTV exceeds LLTV ([mechanics](https://docs.morpho.org/learn/concepts/blue/liquidation/)). | **No reverse leg in the examined snapshot.** |
| **SparkLend** | Both reserve directions existed in the pinned data ([account records](data/borrower-liquidation-screen-2026-12-03/sparklend_positions.json)). One reverse-direction dust account was eligible; the material reverse borrower was healthy ([joint reachability](data/borrower-liquidation-screen-2026-12-03/joint_reachability.json)). The nearest healthy Morpho and Spark monitors had disjoint common-price liquidation thresholds. | **No economic loop in the pinned snapshot.** A broader same-block borrower refresh would be needed before reconsidering. |
| **Euler V2** | WETH debt and wstETH debt vaults were found, and an API controller/account screen was performed ([Euler liquidation mechanics](https://docs.euler.finance/learn/liquidations/)). The discovered WETH-debt candidate used other collateral; no active reverse wstETH-debt leg surfaced. | **Structural candidate, no matched pair surfaced.** Previous API screen was not snapshot-pinned. |
| **Silo V3** | A WETH/wstETH market pair was found ([Silo API](https://docs.silo.finance/docs/developers/apis/api-overview/)). The indexed WETH debt was dust and far from liquidation; reverse wstETH debt was zero. | **Rejected for the examined pair.** Silo V2 remains unverified. |
| **Fluid Lending** | Fluid supports user-position and vault-specific lending data, but no global borrower inventory was obtained in the previous pass. | **Unverified structural candidate.** Needs a protocol-wide market and account index before borrower claims can be made. |
| **Fraxlend** | Isolated pair markets make opposite-direction pairs structurally possible in principle; no Ethereum wstETH/WETH pair inventory was collected in this screen. | **Unverified.** Pair existence, current debt, liquidation state, and oracle source all need verification. |
| **Compound V3** | The reviewed [Ethereum USDC Comet](compound-v3.md) lists wstETH as collateral, but Comet `absorb` moves collateral to the protocol; collateral is purchased separately when protocol conditions allow ([Compound liquidation docs](https://docs.compound.finance/liquidation/)). The reviewed USDC Comet alone does not provide direct collateral delivery for an atomic cross-liquidation. | **Not a direct atomic liquidation leg.** Other base Comets would need separate review. |
| **Compound V2** | Compound-style markets can return seized collateral tokens to a liquidator, but no same-block Ethereum wstETH/WETH market and borrower inventory was collected here. | **Unverified structural candidate.** |
| **Venus Core Pool** | The repository’s active Ethereum Core market ledger lists WETH but not wstETH among active markets; legacy LST markets are exit-only. | **No current Core pair evidenced.** Venus isolated pools were not assessed. |
| **Aave V2, Aave V4, Gearbox, Dolomite, Notional V3, Ajna V2, Revert Lend, and remaining API entries** | DeFiLlama catalog membership alone does not establish the required reserve/vault pair, on-chain deployment, borrower state, liquidation transfer semantics, or oracle behavior. | **Discovery queue only.** No candidate finding is claimed until market contracts and positions are verified. |

## Broader market families to screen

If the next pass extends beyond wstETH/WETH, a market-level asset graph can first examine pairs that appear across Ethereum lending systems: ETH and LST/LRT assets (wstETH, stETH, weETH, rsETH), wrapped/native BTC assets, and major stablecoin pairs. This is an asset-coverage queue only. It does not imply borrowers exist in both directions or that a common price change can make both sides liquidatable.

For any apparent reverse pair, eligibility must be tested jointly. With fixed borrower balances and a shared price ratio, a position owing asset A against collateral B usually responds in the opposite direction from one owing B against collateral A. Additional debt/collateral, independent debt growth, borrower actions, and divergent oracle paths can change that result, so market overlap alone is insufficient.

## Next defensive verification gates

1. Resolve each catalog entry to an active Ethereum deployment and market list; deduplicate protocol wrappers, legacy/exit-only markets, and multiple DeFiLlama slugs for the same contracts.
2. For candidate systems, verify asset direction, collateral transfer behavior, close factor, liquidation incentives/fees, oracle sources, flash-loan availability/fees, and borrower-index completeness at one common block.
3. Compare account-level health under a shared price path and separate borrower-state changes. A pair is not a loop candidate if one leg cannot become eligible while the other is eligible at a settlement-compatible size.
4. Only after those gates pass, assess net economics from public, non-manipulative market quotes and actual transaction simulation.

## Evidence and limits

The raw catalog is dated 2026-12-04. The Morpho/Spark account observations remain pinned to Ethereum block `26,552,560`; Euler and Silo discovery screens are not pinned; Aave account enumeration remains incomplete. This screen does not claim the 169 protocols are all active, permissionless, collateralized lending markets. It makes no borrower-specific opportunity or profitability claim.
