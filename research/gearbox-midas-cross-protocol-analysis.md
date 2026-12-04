# Gearbox × Midas Cross-Protocol Failure Loop

**Research snapshot:** 2026-12-04 UTC  
**Scope:** Solidity source, tests, protocol documentation, and read-only explorer evidence. No transaction was submitted and no live contract was called in a state-changing way.

## 1. Executive conclusion

The starting hypothesis is **substantially confirmed for the current `integrations-v3` source**, with an important deployment-version caveat.

In the current source, a Midas vault admin can reject a pending request by changing its status to `Canceled` without returning mTokens. Gearbox's matching enum calls this value `REJECTED`. A rejected request is immediately valued at zero by the `MidasRedeemer`, while its redeemer remains in the gateway's pending set. If that set belongs to an enabled Midas phantom token, `MidasAliasedLossPolicyV3` returns `false` for loss liquidation. `CreditFacadeV3` evaluates that policy before it runs liquidator-supplied multicalls. The same transaction therefore cannot use `transferRedeemer` or another adapter call to remove the rejected request before the gate.

This can become a **persistent liquidation-liveness dead end** when all of these conditions hold: (a) the cancelled request was a material part of collateral, (b) the resulting account is unhealthy and falls into CreditFacade's bad-debt branch, (c) the rejected redeemer remains in the pending set, and (d) policy checks are enabled. The debt itself is not stuck on-chain; the lender may record a deficit while the loss-liquidation route is blocked. The borrower can still recover by supplying enough collateral/repayment to make a cleanup call pass, or by fully repaying and closing. A market configurator can disable policy checks. These are economically meaningful escape paths, but shift the loss or burden to the borrower/governance and may be unavailable in an insolvency.

**Deployment caveat:** Gearbox's current repository source is not proof that this exact version is live in a market. Public Gearbox docs list a Plasma Midas gateway and phantom token, and Plasmascan verifies a deployed **legacy** `MidasRedemptionVaultGateway` whose ABI includes permissionless `clearCancelledRequest(account, amount)`. That deployed legacy gateway is materially different from the current `MidasGateway`/per-request `MidasRedeemer` implementation and cannot establish that the new loss-policy composition is deployed. The documented Midas risk text and Gearbox integration specification describe the removed clearing behavior, so they are stale relative to current source. I could not verify a live market's enabled tokens, loss policy, borrower, or current cancelled request state.

**Assessment:** confirmed source-level liveness risk; potentially high severity for a market using the current code and affected configuration; deployment and occurrence unconfirmed. Not evidence of a profitable or permissionless extraction path. The mechanism chiefly strands redemption value and can prevent loss liquidation until an owner, liquidator, or configurator supplies a recovery path.

## 2. Revisions and evidence boundary

The source snapshots inspected were:

| Repository | Commit | Date | Primary files |
|---|---|---|---|
| `Gearbox-protocol/integrations-v3` | `4a0989ea3f6eca6751b7ed6dd502a189ecd425df` | 2026-11-23 | `contracts/integrations/midas/{MidasRedeemer,MidasGateway,MidasAliasedLossPolicyV3,MidasLiquidator,MidasGatewayAdapter,MidasRedemptionVaultPhantomToken}.sol`; Midas tests/spec |
| `Gearbox-protocol/core-v3` | `3791d8ceefa9c75f7d28cc1439a8ebd5244eb228` | 2026-11-23 | `contracts/credit/{CreditFacadeV3,CreditManagerV3}.sol`; `contracts/core/AliasedLossPolicyV3.sol` |
| `midas-apps/contracts` | `025a48e735df4128d4ee379bc1161df27fbd5a3c` | 2026-12-01 | `contracts/RedemptionVault.sol`, `contracts/interfaces/IManageableVault.sol` |

Line numbers below refer to these snapshots. The repositories are source evidence, not a claim that the same bytecode or settings are deployed. Unit tests use mocks and establish the tested code paths only.

## 3. End-to-end execution trace

### A. Request and custody

1. A credit-account call reaches `MidasGatewayAdapter.redeemRequest` and then `MidasGateway.requestRedeem` (adapter call at `integrations-v3/contracts/integrations/midas/MidasGatewayAdapter.sol:124-125`; gateway at `MidasGateway.sol:124-135`). The gateway creates one redeemer per request, transfers mTokens from the credit account to it, and has the redeemer call Midas.
2. `MidasRedeemer.requestRedeem` approves the redemption vault and calls `redeemRequest(quoteToken, amount)` (`MidasRedeemer.sol:83-92`). Midas's `_redeemRequest` transfers any redemption fee to `feeReceiver`, transfers the net mTokens from the caller to the vault, stores a `Pending` request with its rates, and increments the request ID (`midas-apps/contracts/contracts/RedemptionVault.sol:643-709`).
3. The redeemer attempts to sweep only any mToken left on the redeemer back to its account (`MidasRedeemer.sol:141-149`). That sweep does not retrieve the mTokens already held by the Midas vault.

### B. Midas settlement or rejection

4. Approval calls `_approveRequest`; after validation, Midas sends the output token to the configured request redeemer, burns the escrowed mToken, and stores `Processed` (`RedemptionVault.sol:490-542`). Gearbox then values the redeemer's actual quote-token balance as claimable (`MidasRedeemer.sol:123-127`).
5. Rejection calls `rejectRequest`, which validates that the request exists and is still pending, writes `RequestStatus.Canceled`, and emits `RejectRequest`; it performs no token transfer (`RedemptionVault.sol:378-386`). The request is terminal for the normal approval path because `_validateRequest` accepts only `Pending` (`RedemptionVault.sol:552-558`). The inspected vault source has no user refund/clear function for this canceled request. The mTokens therefore remain held by the vault under this implementation unless some separate privileged recovery/upgrade path exists; none was found in the inspected contracts.
6. The Gearbox interface enum is `PENDING=0, APPROVED=1, REJECTED=2` (`integrations-v3/contracts/integrations/midas/interfaces/external/IMidasRedemptionVault.sol:4-8`), while Midas names value 2 `Canceled` (`midas-apps/contracts/contracts/interfaces/IManageableVault.sol:19-24`). This is a numeric ABI mapping, not a semantic disagreement at runtime.

### C. Valuation and policy gate

7. `MidasRedeemer.pendingTokenOutAmount` returns zero for every status other than `PENDING`; its claimable value is only the actual quote-token balance (`MidasRedeemer.sol:105-127`). The Midas phantom token's `balanceOf(account)` sums the gateway's pending and claimable values (`MidasRedemptionVaultPhantomToken.sol:35-43`). CreditManager's collateral calculation consumes enabled token balances through `CollateralLogic.calcCollateral` (`core-v3/contracts/credit/CreditManagerV3.sol:768-777`). In the cancellation case, absent a quote-token refund/transfer to the redeemer, that phantom balance falls to zero.
8. `MidasAliasedLossPolicyV3.isLiquidatableWithLoss` first checks `checksEnabled` and searches enabled tokens for Midas phantom tokens. It walks each gateway's pending redeemers and checks the vault status; any `REJECTED` request returns `false` (`integrations-v3/contracts/integrations/midas/MidasAliasedLossPolicyV3.sol:42-77`). Because the test uses the **pending set**, it stops blocking after the set entry is removed even though the historical ownership set still contains the redeemer.
9. `CreditFacadeV3.liquidateCreditAccount` computes account health and bad debt, then calls `isLiquidatableWithLoss`; a false result reverts with `CreditAccountNotLiquidatableWithLossException`. Only after that check does it snapshot balances and execute `_multicall` (`core-v3/contracts/credit/CreditFacadeV3.sol:347-386`).
10. `MidasLiquidator.liquidateWithRedeemerTransfers` validates the gateway and market adapter, forwards any caller-supplied collateral, temporarily unlocks redeemer transfers, then calls the facade (`integrations-v3/contracts/integrations/midas/MidasLiquidator.sol:43-67`). Because the facade gate runs before `_multicall`, the unlock does not let the same transaction transfer away a rejected redeemer when the account is in the loss-policy branch. A revert also rolls back the pre-forwarded collateral transfer.

### D. The gate applies only to a specific liquidation branch

`_revertIfNotLiquidatable` marks an account unhealthy when `twvUSD < totalDebtUSD` (`CreditFacadeV3.sol:1016-1024`). The loss-policy gate is narrower: `_hasBadDebt` requires `totalValue * liquidationDiscount < (debt + accruedInterest) * 10,000` (`CreditFacadeV3.sol:1026-1032`). Thus a rejected request does **not** block every liquidation. It blocks a liquidation only when the account is unhealthy **and** the liquidation's discounted collateral cannot cover debt. A healthy account, an expired but not unhealthy account, or an unhealthy account whose collateral still covers the debt after the liquidation discount does not enter this policy check.

## 4. State-transition model

| State | Midas request | Gearbox pending set | Phantom value | Loss liquidation |
|---|---|---|---|---|
| Request submitted | `Pending`; vault holds mToken | Contains redeemer | Estimated quote amount | Allowed by Midas-specific gate; parent policy still applies if bad debt |
| Approved and funded | `Processed`; quote sent to redeemer | Still present until withdrawn/cleaned | Claimable quote balance | Midas-specific rejection gate off |
| Rejected/canceled | `Canceled`; no refund in inspected Midas function | Still contains redeemer | Zero unless quote was separately transferred to redeemer | Blocked if `checksEnabled` and CreditFacade invokes loss policy |
| Explicit cleanup | Still `Canceled` | Removed by `withdrawFromRedeemer` when pending and claimable are both zero | Zero | Gate cleared; collateral check may still make cleanup revert |
| Legacy manual clear | `Canceled` | Legacy gateway keeps request active and funds output token | Remains represented by funded remainder | Different legacy contract path; not evidence about current loss policy |

The dead-end is therefore compositional rather than an isolated revert: Midas cancellation removes the backing value; Gearbox retains a bookkeeping pointer; the loss policy keys off that pointer; liquidation ordering prevents a liquidator from clearing it before the policy check.

## 5. Recovery-path analysis

### Recovery paths confirmed in current source

- **Owner cleanup after restoring solvency:** `MidasGatewayAdapter.withdrawFromRedeemer(redeemer, 0)` calls `gateway.withdrawFromRedeemer`; zero withdrawal is allowed and the redeemer sweeps residual mTokens. If both pending and claimable quote amounts are zero, the gateway removes the redeemer from `accountToPendingRedeemers` (`MidasGateway.sol:168-185`; `MidasRedeemer.sol:94-103`). The adapter is a credit-facade-only route (`MidasGatewayAdapter.sol:139-150`). A normal owner `CreditFacade.multicall` then runs its full collateral check; `_multicall` calls `_fullCollateralCheck` after adapter calls (`CreditFacadeV3.sol:488-500, 544-684`). If the cancellation left the account below the required health factor, the cleanup and set removal revert atomically.
- **Top-up plus cleanup:** a borrower can add collateral in the same owner multicall and then clear the set entry, provided the post-call health check succeeds. This requires the borrower (or an agent they authorized) to provide recognized collateral. A random third party cannot call `CreditManager.addCollateral` directly; it is facade-only (`CreditManagerV3.sol:473-490`).
- **Repayment/close:** `closeCreditAccount` runs owner multicalls with collateral checks skipped, then asks CreditManager to close; closing still requires debt to be fully repaid (`CreditFacadeV3.sol:292-316`). A borrower able to repay all debt can therefore clean the redeemer and close even if interim collateral is below HF 1.
- **Other claimable redeemers:** `withdraw(amount>0)` visits pending redeemers while the requested amount remains. It removes any visited redeemer whose pending amount is zero, including a rejected request (`MidasGateway.sol:140-165`). This may clean the rejected set entry as a side effect if the request traversal reaches it. It is not guaranteed: the loop stops when enough claimable output has been withdrawn; a zero amount does not enter the loop. Normal account collateral checks still apply around the adapter call.
- **Governance/configurator:** the base loss policy exposes `setChecksEnabled(false)` to the configurator, and the Midas override skips its rejected-request scan when checks are disabled (`core-v3/contracts/core/AliasedLossPolicyV3.sol:90-92, 192-199`; Midas policy `:42-50`). This is a privileged operational escape, not an autonomous user recovery path. The base policy's `AccessMode` can also forbid or permission-gate loss liquidations (`AliasedLossPolicyV3.sol:125-141`).
- **Midas funding assistance:** direct quote-token funding of the redeemer would create an on-chain claimable balance, but the current source has no public `clearCancelledRequest` method to do this through Gearbox's gateway. A direct ERC-20 transfer to the redeemer alone does not remove the rejected status from the policy gate; cleanup is still needed.

### Paths not established as recovery

- **Same-transaction liquidator cleanup:** blocked by the policy-before-multicall ordering above.
- **Midas reapproval:** unavailable through the inspected vault's ordinary `approveRequest`, because canceled requests fail the `Pending`-only validation.
- **Midas refund on reject:** not present in the inspected `rejectRequest` body.
- **Partial liquidation:** `partiallyLiquidateCreditAccount` does not call the loss policy, but it withdraws a selected collateral amount and then requires the account to pass `_fullCollateralCheck` with HF at least 1 (`CreditFacadeV3.sol:432-476`). It does not itself clear the rejected pending-set entry. If remaining collateral can support a safe partial liquidation, that route may improve the debt ratio, but it cannot cure a true deficit where post-liquidation collateral remains below the check.
- **Direct token transfer to the credit account:** can add balances, but it does not call `withdrawFromRedeemer` and does not remove the policy's pending-set record. The account still needs an authorized facade call for cleanup.

## 6. Specification, implementation, tests, and deployments

### Source/spec mismatch

The checked-in `integrations-v3/specs/midas/MidasIntegration.spec.md:74-93, 271, 284` describes a permissionless `MidasRedeemer.clearCancelledRequest(amount)` that accepts quote-token funding and then values the request as manually cleared. That method does not exist in current `MidasRedeemer.sol`; `grep` of the repository found no current implementation. The docs' described minimum amount uses the request snapshot rates. The current implementation instead returns zero immediately on any non-pending status. This is a material stale-spec discrepancy.

The history explains it: commit `93110d55de122d077f61565e7106350f9fa5992f` (2026-07-24), titled “removed manual rejected request clearing from Midas + safer redeemer transfer scoping,” deleted `clearCancelledRequest` and its manual-cleared state from `MidasRedeemer` (diff in that commit). The later current Midas tests cover zero pending amount for rejected requests and the policy gate, but do not test manual rejection clearing (`MidasRedeemer.unit.t.sol:225-234`; `MidasAliasedLossPolicyV3.unit.t.sol:195-238`). Unit tests establish the code's intended isolated behavior, not live configuration.

### Deployed legacy contracts found

Gearbox's live documentation lists a Plasma Hyperithm gateway `0xB375DF6a1D7a1c172e65D4FBDA2d3caa144Bf8e7` and phantom token `0x0835e60e9A56734cEE76e3953c3BE0635Fcb71d5`. Plasmascan marks both source verified and records creation in block `5,154,426` on 2025-11-02. The gateway's verified source identifies it as `MidasRedemptionVaultGateway`, version 3.10, and its constructor argument is Midas redemption vault `0x880661F9b412065D616890cA458dcCd0146cb77C`. Its verified ABI includes `clearCancelledRequest(address,uint256)`; the published verified source confirms that it accepts a canceled request, requires at least the rate-derived amount, pulls quote tokens from the caller, and leaves that amount as a withdrawable remainder. This is a **different legacy gateway design** from the current per-request redeemer design.

Evidence links: [Gearbox delayed-redemption docs](https://docs.gearbox.finance/developers/delayed-redemptions), [Gearbox adapter configuration and Midas addresses/risk text](https://docs.gearbox.finance/curators/configure-adapters#), [Plasmascan verified legacy gateway](https://plasmascan.to/address/0xB375DF6a1D7a1c172e65D4FBDA2d3caa144Bf8e7#code), [Plasmascan verified phantom token](https://plasmascan.to/address/0x0835e60e9A56734cEE76e3953c3BE0635Fcb71d5#code).

The current integration's upload script lists the Midas gateway, adapter, phantom token, liquidator, and loss policy as version 3.11 bytecodes (`integrations-v3/script/upload/Upload_2026_08_14_Integrations.s.sol:18-68`). This proves the code was packaged for a bytecode upload; it does **not** prove a gateway was instantiated with those parameters, a market enabled its phantom token, or a market selected this loss policy.

### Explorer/API limits

`ETHERSCAN_API_KEY` is **unset** in the research environment. The Python client therefore did not make an Etherscan V2 API request; recorded failure: `Etherscan V2 request not made: ETHERSCAN_API_KEY is unset in this environment.` A direct read-only request to the Plasmascan legacy `/api` endpoint returned `NOTOK: Invalid API URL endpoint, use api.plasmascan.to`; the suggested host returned `NOTOK: You are using a deprecated V1 endpoint, switch to Etherscan API V2`. Plasmascan's public verified-contract pages were still usable. I did not infer account-level state, market setup, or event completeness from the docs or ABI.

## 7. Candidate register

| Hypothesis | Source evidence | Required conditions | Counterevidence / escape paths | Deployment verification | Confidence | Next investigation |
|---|---|---|---|---|---|---|
| Rejection destroys represented redemption value | Midas `rejectRequest` only sets `Canceled`; Gearbox values only non-rejected pending estimates plus actual redeemer quote balance | Current Midas vault semantics; no quote refund to redeemer | A privileged off-chain/upgrade recovery not found in inspected source; separate quote funding could restore claimable balance | Legacy deployed gateway exists; exact new Midas vault/current markets unverified | High source; medium-low deployed | Read verified current vault bytecode/config and market records once API access exists |
| Rejected pending record blocks loss liquidation before cleanup | Midas loss policy scans pending redeemers; facade checks loss policy before multicall | Current policy installed; checks enabled; rejected request remains pending; account unhealthy and bad debt | Normal liquidation if not in bad-debt branch; owner cleanup with restored HF; full close after repayment; configurator may disable checks | Current source only; deployed configuration unknown | High source; low deployment | Query each Gearbox market's CreditManager, phantom, policy, and `checksEnabled` at one block |
| Cleanup itself may revert under insolvency | Owner multicall health-checks after adapter calls; cleanup removes zero-value phantom but does not restore value | Remaining account collateral remains below required HF after cleanup | Top-up/repayment; full repayment and close; other claimable withdrawals may clean set as side effect | Not checked against a live account | High source | Fork/simulation against a pinned deployment block, only after address/config discovery |
| Legacy manual clearing is available on deployed Plasma gateway | Verified source/ABI for legacy `MidasRedemptionVaultGateway` includes `clearCancelledRequest`; verified docs list gateway and phantom | Account/request must use that legacy gateway and Midas request status `Canceled` | Legacy implementation is not the current `MidasGateway`+`MidasRedeemer` composition; gateway docs/spec may be stale | Contract source verified; no live market/borrower association verified | High for contract existence, low for current use | Inspect bytecode repository events, market configurators, adapter registration, and recent request events |
| Related Midas markets share this failure mode | Current policy recognizes Midas phantom type and reads its gateway/vault; gateways are parameterized by vault and quote token | Multiple live markets use same current implementation/policy, or share a vault whose rejected requests interact with each | Docs explicitly advise one gateway and phantom per curator/chain/vault; different vaults or legacy code separate states | No complete current market inventory | Medium source-level concern, deployment unknown | Enumerate all active Gearbox CreditManagers and enabled Midas phantoms, grouping by gateway/vault/quote token/feed |

## 8. Related configurations and feedback loops

- The policy searches every **enabled** token and recognizes Midas phantom tokens by `contractType`; it then reads the gateway and that gateway's Midas vault. It is not hard-coded to one mToken or quote token. Any market reusing this policy and current phantom implementation inherits the same rejected-pending-set condition.
- `MidasGateway` is constructed with one redemption vault and one quote token, and creates its phantom token against that quote token (`MidasGateway.sol:85-121`). This makes a same-vault/same-gateway reuse the most relevant coupling. Current docs say curators should use a separate gateway and phantom per vault, which limits cross-market accounting contamination if followed; the on-chain policy has no global registry to prove that operators comply.
- The Midas vault can have many requests from many senders, but each new Gearbox request has a distinct redeemer and request ID. A rejection affects that account's specific pending-set item. The policy does not scan every account or every Midas request.
- The current policy's use of `pendingRedeemers(account)` means clearing or transferring the redeemer removes the gate for the source account. `accountToRedeemers` retains ownership for `withdrawFromRedeemer`, while the collateral set is a subset. The source comments explicitly say there is no path back into the pending set after a redeemer leaves (`MidasGateway.sol:68-74`).
- No evidence was found that the mToken price feed itself creates the lockup. The price feed determines the pending estimate before decision; after `Canceled`, the current implementation ignores both initial and live rates and returns zero. The terminal status and pending-set pointer drive the loop.

## 9. Counterarguments and healthy explanations

1. **It is a narrow branch gate.** A rejection alone does not stop all liquidations. The loss policy is reached only for unhealthy accounts that also satisfy the liquidation-discount bad-debt test. Some accounts may still be liquidatable through the ordinary profitable path.
2. **It is not inherently permanent.** Borrower top-up, sufficient repayment, full repayment/close, a successful owner cleanup, or a configurator intervention can remove the pointer or bypass the policy. “Persistent” means persistent without one of those interventions, not immutable state.
3. **The rejection is privileged and terminal.** Only the vault admin can call Midas `rejectRequest`; normal `approveRequest` cannot later process the canceled status. This is an issuer/admin operational failure mode, not a borrower-created permissionless trigger in the Midas source.
4. **Current deployment may be safer/different.** The one verified Plasma gateway is the older implementation with an explicit manual funding route. The current source and that deployed address must not be conflated. Public docs also retain old behavior descriptions, so docs alone do not establish the current deployed code path.
5. **The canceled mToken may be recoverable operationally.** This source review did not find a vault-level refund path, but it cannot rule out a governance migration, privileged token rescue outside the inspected repository, off-chain settlement, or a deployment-specific implementation. Such recovery should be demonstrated with its exact code and role, not assumed.
6. **A phantom valuation drop can be a correct recognition of actual impairment.** If the issuer has canceled redemption and supplies no recoverable claim, removing the estimated output from collateral is conservative. The concern is the separate policy gate preventing loss liquidation while no collateral remains to transfer.

## 10. Final severity, confidence, and next investigations

**Severity:** conditional **High liveness / bad-debt recognition risk** for any live market that uses the current integration and loss policy with checks enabled. Confidence is **high** in the current source ordering and recovery mechanics, **medium** in Midas cancellation semantics for the inspected source revision, and **low** that this exact current composition is deployed or currently affecting a borrower. No live borrower or loss amount was verified.

**Next investigations:**

1. Read the Gearbox bytecode repository and each chain's market/configurator state at a consistent block; enumerate active CreditManagers, enabled Midas phantom tokens, gateway/vault/quote token, assigned loss policy, and its `checksEnabled`/`accessMode` values.
2. For the verified Plasma legacy gateway, resolve its creation transaction and associated market/configurator, then inspect the configured Midas vault and Midas token. Determine whether this legacy gateway remains enabled or is only a historical artifact.
3. Once addresses are known, query `pendingRedeemers`, request status, redeemer quote/mToken balances, borrower debt/collateral, and relevant `RejectRequest`/`RedeemRequest`/settlement events at a single block. Do not infer a live case from aggregate TVL or a deployed contract alone.
4. Confirm whether the current Midas vault implementation is upgradeable or has a privileged recovery route for canceled escrowed mTokens. If so, identify the role, delay, and exact state transition.
5. Simulate owner cleanup, owner top-up plus cleanup, full repay/close, partial liquidation, ordinary liquidation, and Midas liquidator call ordering against an archival fork of any confirmed deployment. Keep all calls read-only/fork-local.
6. Compare the current Gearbox docs/spec, current integration source, bytecode repository contents, and verified deployed source before treating either implementation as the production configuration.

## Source index

- Gearbox integrations: commit [`4a0989ea`](https://github.com/Gearbox-protocol/integrations-v3/tree/4a0989ea3f6eca6751b7ed6dd502a189ecd425df). Key paths/lines: `contracts/integrations/midas/MidasRedeemer.sol:83-149`; `MidasGateway.sol:68-74, 124-239`; `MidasAliasedLossPolicyV3.sol:42-87`; `MidasLiquidator.sol:43-87`; `MidasGatewayAdapter.sol:124-164`; `MidasRedemptionVaultPhantomToken.sol:35-43`; tests `contracts/test/unit/integrations/midas/MidasRedeemer.unit.t.sol:225-234, 280-292`, `MidasAliasedLossPolicyV3.unit.t.sol:195-238`, `MidasGateway.unit.t.sol:907-925`; specification `specs/midas/MidasIntegration.spec.md:74-93, 271-284`.
- Gearbox core: commit [`3791d8ce`](https://github.com/Gearbox-protocol/core-v3/tree/3791d8ceefa9c75f7d28cc1439a8ebd5244eb228). Key paths/lines: `contracts/credit/CreditFacadeV3.sol:292-316, 347-406, 432-500, 544-684, 1016-1032`; `contracts/credit/CreditManagerV3.sol:473-490, 768-783`; `contracts/core/AliasedLossPolicyV3.sol:87-141, 183-199`.
- Midas: commit [`025a48e7`](https://github.com/midas-apps/contracts/tree/025a48e735df4128d4ee379bc1161df27fbd5a3c). Key paths/lines: `contracts/RedemptionVault.sol:229-251, 378-386, 490-558, 643-709`; `contracts/interfaces/IManageableVault.sol:19-24`.
- History: integrations commit [`93110d55`](https://github.com/Gearbox-protocol/integrations-v3/commit/93110d55de122d077f61565e7106350f9fa5992f) removed the manual rejected-request clear from the current per-request redeemer implementation.
