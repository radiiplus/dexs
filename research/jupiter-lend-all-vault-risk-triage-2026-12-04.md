# Jupiter Lend all-vault liquidation triage

**Observation window:** DeFiLlama-led follow-up on 2026-12-04 UTC. Read-only requests only. No transaction was constructed or submitted.

## Result

I screened the 89 vaults returned by Jupiter's public Borrow API and compared each API `topTick` with the corresponding on-chain `VaultState.topmost_tick`. At confirmed Solana slots `477538798–477538811`, all 89 values matched. This is a discovery pass, not a borrower inventory: it does not establish which position owns the top tick, the account's full current debt, eligibility under deployed liquidation code, or an executable route.

An exploratory SDK-style risk-ratio calculation put these vaults closest to the threshold at the time of the API observation:

| Vault | Collateral / debt | API positions | Exploratory HF at top tick | Listed liquidation penalty |
|---:|---|---:|---:|---:|
| 70 | jlJUPUSD / USDG | 76 | 1.0111 | 1.00% |
| 99 | reUSD / JupUSD | 59 | 1.0126 | 2.00% |
| 61 | PST / JupUSD | 98 | 1.0133 | 2.00% |
| 31 | syrupUSDC / USDG | 775 | 1.0138 | 1.00% |
| 101 | sUSDai / USDC | 232 | 1.0156 | 2.00% |
| 102 | sUSDai / JupUSD | 15 | 1.0175 | 2.00% |

These figures are **unverified estimates**, not health factors reported by the protocol. They combine a current API oracle value and threshold with a vault tick and exchange-price fields read at slightly different confirmed slots. The endpoint does not return a slot. A top tick is not by itself proof that a nonzero, active borrower exists at that tick, and the public IDL does not expose the deployed liquidation implementation. No profit or present liquidation eligibility is claimed.

## Method and limitations

- Fetched the public `GET https://lite-api.jup.ag/lend/v1/borrow/vaults?market=main` response and enumerated all 89 returned vault IDs.
- Derived each vault's `VaultState` PDA and compared `topmost_tick` at the on-chain account with API `topTick`; all 89 matched. The `VaultState` accounts came from `getMultipleAccounts` in batches of ten. Recorded slots range from `477538798` through `477538811`.
- Applied the tick ratio and exchange-price relation in the published `@jup-ag/lend-read` 0.0.14 SDK's `getRatioAtTick` and `getAllPositionsWithRiskRatio` methods. This reproduced an exploratory ordering but did not reproduce the full position-reading path.
- Tried the SDK position inventory for the small vaults. Its oracle view simulations failed against available public RPCs; subsequent RPC requests returned 429 rate limits. A direct `getProgramAccounts` retry was also rejected (429/403). Thus I did not obtain borrower identities, exact debt, NFT ownership, current position/tick liquidation bookkeeping, or same-slot account health.
- API collateral/debt prices and borrower counts are indexed, unpinned observations. No aggregator quotes, flashloan liquidity, flash fee, liquidation transaction simulation, gas, or atomic settlement were checked. These vaults are not profitability candidates yet.

The method and machine-readable screen are retained in [the data record](data/jupiter_lend_all_vault_risk_triage_2026-12-04.json). The SDK method's own comments describe `riskRatio` as borrow divided by supply valued at the vault oracle. Its package is a public reader, not the deployed program source, so its calculation is a prioritization aid only.

## Candidate register entry

- **Hypothesis:** One of Jupiter Lend vaults 70, 99, 61, 31, 101, or 102 may contain a borrower near or beyond its configured liquidation threshold, with enough penalty and exit liquidity to produce a positive liquidation route.
- **Required conditions:** Identify a live borrower and NFT; recompute its complete position and eligibility from on-chain state at one slot; establish that the deployed liquidator accepts it; source repayment capital; and sell all returned collateral for more than repayment, financing, swaps, network/priority fees, and execution loss.
- **Possible artificial trigger:** No trigger identified. API oracle sources and flashloan influence have not been inspected for this shortlist.
- **Counterevidence / escape paths:** The calculated health values are not borrower-level; the apparent top position may be absent, supply-only, already processed, or incorrectly represented by the tick shortcut. Even if eligible, thin collateral exits or a nonzero funding cost can erase the listed 1–2% penalty.
- **Deployment verification:** Vault state `topmost_tick` matched the API at slots `477538798–477538811`; borrower and liquidation state not verified. Published IDL/SDK are not deployed-code verification.
- **Confidence:** High that 89 vault IDs were screened and API/state top ticks matched at those slots; low that the six estimates identify unhealthy borrowers; none on profitability.
- **Next investigation:** Resume with a less rate-limited indexed/archive RPC or a reliable NFT-owner index; enumerate positions in the six vaults, validate the highest-risk positions with the official reader at a pinned slot, then quote only eligible accounts.

## Classification

**Unresolved discovery shortlist.** No currently executable opportunity, near-liquidation borrower, or positive net profit was verified in this pass. The shortlist is retained to avoid re-running the same all-vault triage.
