# Gearbox × Midas Cross-Protocol Failure Loop

**Research snapshot:** 2026-12-04 UTC  
**Scope:** Solidity source, tests, protocol documentation, and read-only explorer evidence. No transaction was submitted and no live contract was called in a state-changing way.

## 1. Executive conclusion

The starting hypothesis is **substantially confirmed for the current `integrations-v3` source**, with an important deployment-version caveat.

In the current source, a Midas vault admin can reject a pending request by changing its status to `Canceled` without returning mTokens. Gearbox's matching enum calls this value `REJECTED`. A rejected request is immediately valued at zero by the `MidasRedeemer`, while its redeemer remains in the gateway's pending set. If that set belongs to an enabled Midas phantom token, `MidasAliasedLossPolicyV3` returns `false` for loss liquidation. `CreditFacadeV3` evaluates that policy before it runs liquidator-supplied multicalls. The same transaction therefore cannot use `transferRedeemer` or another adapter call to remove the rejected request before the gate.

This can become a **persistent liquidation-liveness dead end** when all of these conditions hold: (a) the cancelled request was a material part of collateral, (b) the resulting account is unhealthy and falls into CreditFacade's bad-debt branch, (c) the rejected redeemer remains in the pending set, and (d) policy checks are enabled. The debt itself is not stuck on-chain; the lender may record a deficit while the loss-liquidation route is blocked. The borrower can still recover by supplying enough collateral/repayment to make a cleanup call pass, or by fully repaying and closing. A market configurator can disable policy checks. These are economically meaningful escape paths, but shift the loss or burden to the borrower/governance and may be unavailable in an insolvency.

**Deployment caveat:** Etherscan V2 confirms current Midas 3.11 bytecode and an Ethereum Credit Manager with a registered Midas phantom token and adapter. That manager's actual loss policy is generic `AliasedLossPolicyV3` v3.10, with checks enabled; it is not `MidasAliasedLossPolicyV3`. The connected Midas gateway has no observed redemption activity through the pinned block. The exact source-level rejected-request gate is therefore **not confirmed in that configured market**, and no affected borrower/request was found. Separately, public Gearbox docs list a Plasma Midas gateway and phantom token; Etherscan verifies a **legacy** `MidasRedemptionVaultGateway` with manual clearing, not the current per-request implementation.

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

The checked-in `integrations-v3/specs/midas/MidasIntegration.spec.md:74-93, 271, 284` describes a permissionless `MidasRedeemer.clearCancelledRequest(amount)` that accepts quote-token funding and then values the request as manually cleared. That method does not exist in current `MidasRedeemer.sol`; `grep` of the repository found no current implementation. The current implementation instead returns zero immediately on any non-pending status. This is a material stale-spec discrepancy. The older separate `MidasRedemptionVaultGateway` deployed on Plasma does have a manual clear method, so this is a mismatch between integration generations rather than a wholly fictional path.

The history explains it: commit `93110d55de122d077f61565e7106350f9fa5992f` (2026-07-24), titled “removed manual rejected request clearing from Midas + safer redeemer transfer scoping,” deleted `clearCancelledRequest` and its manual-cleared state from `MidasRedeemer` (diff in that commit). The later current Midas tests cover zero pending amount for rejected requests and the policy gate, but do not test manual rejection clearing (`MidasRedeemer.unit.t.sol:225-234`; `MidasAliasedLossPolicyV3.unit.t.sol:195-238`). Unit tests establish the code's intended isolated behavior, not live configuration.

### Etherscan V2 snapshot and deployed configurations

The user-supplied API key was used only in short-lived Python processes and was neither printed nor written to disk. All state reads below were pinned to **Ethereum block 26,556,434** and **Plasma block 39,407,357**. Etherscan V2's `getSourceCode`, `eth_call`, transaction/internal-transaction, and log endpoints returned successfully.

At Ethereum block 26,556,434, the Bytecode Repository at `0x1cE2B1BE96a082b1b1539F80d5D8f82Ec06a0f9A` reported version 311 for `GATEWAY::MIDAS`, `ADAPTER::MIDAS_GATEWAY`, `RWA_LIQUIDATOR::MIDAS`, `PHANTOM_TOKEN::MIDAS_REDEMPTION`, and `LOSS_POLICY::MIDAS_ALIASED`. Its `DeployContract` logs contain four Midas Gateway v3.11 deployments and one Midas Gateway Adapter v3.11 deployment. No `DeployContract` log for `LOSS_POLICY::MIDAS_ALIASED` was found through this block.

The one v3.11 adapter is `0x1a1c874ccfe034cfb1437c86755d520293a17e27`. Pinned getters identify its Credit Manager as `0xbadfe155662646a1a668c00276220b02fb7f1b23` and gateway as `0x805ccc01428ce2f4d3ed23f96c2837393172cdb1`. The manager's `contractToAdapter(gateway)` returns that adapter; `getTokenMaskOrRevert(phantom)` returns mask `4`, confirming the Midas phantom is registered as market collateral. Its facade is `0xf4540daa35b108fe02268540bcbcc8f61a3ff3c0`. The facade's `lossPolicy()` is `0xb83ee089fcd6fef58b8736a930d18a6d58a60cef`; its verified source is generic `AliasedLossPolicyV3`, contract type `LOSS_POLICY::ALIASED`, version 310. Pinned reads give `checksEnabled=true` and `accessMode=0` (Permissionless). Thus this manager has a loss policy, but not the Midas rejection-specific precheck.

The adapter-connected gateway is configured for mF-ONE (`0x238a700ed6165261cf8b2e544ba797bc11e466ba`) redemptions to frxUSD (`0xcacd6fd266af91b8aed52accc382b4e165586e29`) through vault `0x44b0440e35c596e858cea433d0d82f5a985fd19c`; its phantom is `0x5d1c51ae5219deddefad70821d006fb40a4457f5`. Its internal-transaction history through the snapshot contains four CREATE2 records at its deployment block, 25,940,241, and none later. The vault had `currentRequestId=85` and three historical `RejectRequest` events (IDs 4, 10, 47). None lists the Gateway itself as request sender; current Gearbox requests use per-request redeemers, so the logs alone cannot attribute those rejects to Gearbox. No Gateway request creation was observed for this address.

The four Gateway deployments show shared Midas contracts across instances:

| Gateway | mToken | Quote token | Redemption vault | Phantom | Adapter link observed |
|---|---|---|---|---|---|
| `0x4b98387f3b2a61881a7a7c58438420f5dd326895` | mF-ONE | USDC | `0x44b0440e35c596e858cea433d0d82f5a985fd19c` | `0xe3e5b39e3dc6fff34110dc611115bbe07a3170c7` | None found |
| `0x805ccc01428ce2f4d3ed23f96c2837393172cdb1` | mF-ONE | frxUSD | `0x44b0440e35c596e858cea433d0d82f5a985fd19c` | `0x5d1c51ae5219deddefad70821d006fb40a4457f5` | Adapter `0x1a1c...` → Credit Manager `0xbadf...` |
| `0x247af73f7668e351c47c3d6dfb31318b4e8fc4d0` | mGLOBAL | USDC | `0x1e0fd66753198c7b8ba64edee8d41d8628bf20d7` | `0x443d657ad8c624c2283da2b30293ddc18094bf7c` | None found |
| `0xd2fba367ae269afefaeea8c0a8e85a918c0022ba` | mGLOBAL | USDC | `0x1e0fd66753198c7b8ba64edee8d41d8628bf20d7` | zero address | None found |

The mF-ONE gateways read the same Midas rate feed `0xcf4e49f5e750af8f2f9aa1642b68e5839d9c1c00`; the mGLOBAL gateways read `0xb468a6f63868cb6c6d99105edfbe73d6b21f139e`. Shared vault/feed configuration is verified, while each gateway retains its own quote token and pending set. The mGLOBAL vault had request counter 11 and three historical rejects (IDs 7, 9, 8); neither associated Gearbox gateway showed post-deployment calls through this block.

The Ethereum Midas vault proxies are `0x44b0440e35c596e858cea433d0d82f5a985fd19c` → implementation `0x2118d1d95f82b0778c9335eafb3a65838c4d8067` (`MFOneRedemptionVaultWithMToken`) and `0x1e0fd66753198c7b8ba64edee8d41d8628bf20d7` → implementation `0xe98a4fb7a2e87ad888ccef0587dc820cf1a7cabb` (`MGlobalRedemptionVaultWithSwapper`). Both implementations have verified source. Their deployed `rejectRequest` bodies validate pending status, set `RequestStatus.Canceled`, and emit `RejectRequest`; they do not transfer mTokens. Their shared `_validateRequest` accepts only `Pending`, confirming that ordinary approval cannot later process canceled requests. This independently matches the inspected Midas repository behavior.

The market check confirms token registration, not borrower-specific enabled-token masks. No borrower position, current rejected request, or live bad-debt account was verified.

### Deployed legacy Plasma contract

Gearbox docs list a Plasma Hyperithm gateway `0xB375DF6a1D7a1c172e65D4FBDA2d3caa144Bf8e7` and phantom token `0x0835e60e9A56734cEE76e3953c3BE0635Fcb71d5`. Etherscan V2 verifies both at Plasma block 39,407,357; the gateway source identifies `MidasRedemptionVaultGateway`, version 3.10, and its constructor/getter points to Midas redemption vault `0x880661F9b412065D616890cA458dcCd0146cb77C`. Its verified ABI and source include `clearCancelledRequest(address,uint256)`, which accepts a canceled request, requires at least the rate-derived amount, pulls quote tokens from the caller, and leaves that amount as a withdrawable remainder. Its mToken is `0xb31bea5c2a43f942a3800558b1aa25978da75f8a`; the phantom reports that gateway and output token `0xb8ce59fc3717ada4c02eadf9682a9e934f625ebb`.

At this Plasma snapshot, BCR latest versions exist for the legacy `GATEWAY::MIDAS_REDEMPTION_VAULT` and `PHANTOM_TOKEN::MIDAS_REDEMPTION` at 310; no versions are registered there for current `GATEWAY::MIDAS`, its adapter, its Midas loss policy, or its liquidator. The legacy gateway and phantom internal-transaction histories show only their constructor-time CREATE2 creation. The configured Midas vault's current request counter is 640, with no `RedeemRequest` log whose indexed sender equals the legacy gateway. The verified legacy contracts exist, but no use of that gateway was found.

Evidence links: [Gearbox delayed-redemption docs](https://docs.gearbox.finance/developers/delayed-redemptions), [Gearbox adapter configuration and Midas addresses/risk text](https://docs.gearbox.finance/curators/configure-adapters#), [Ethereum adapter](https://etherscan.io/address/0x1a1c874ccfe034cfb1437c86755d520293a17e27), [Ethereum Credit Manager](https://etherscan.io/address/0xbadfe155662646a1a668c00276220b02fb7f1b23), [Ethereum connected gateway](https://etherscan.io/address/0x805ccc01428ce2f4d3ed23f96c2837393172cdb1), [legacy Plasma gateway](https://plasmascan.to/address/0xB375DF6a1D7a1c172e65D4FBDA2d3caa144Bf8e7#code), [legacy Plasma phantom](https://plasmascan.to/address/0x0835e60e9A56734cEE76e3953c3BE0635Fcb71d5#code).

### Explorer/API limits

Etherscan V2 reads succeeded after the key was supplied. The remaining gaps are market-wide: no complete Credit Manager/borrower registry was obtained, and no account-specific enabled-token masks, pending redeemer sets, debts, or health factors were enumerated. Explorer event/trace indexes can have coverage limits; “not observed” is not proof of no unindexed or deployment-specific route.

## 7. Candidate register

| Hypothesis | Source evidence | Required conditions | Counterevidence / escape paths | Deployment verification | Confidence | Next investigation |
|---|---|---|---|---|---|---|
| Rejection destroys represented redemption value | Midas `rejectRequest` only sets `Canceled`; Gearbox values only non-rejected pending estimates plus actual redeemer quote balance | Current Midas vault semantics; no quote refund to redeemer | A privileged off-chain/upgrade recovery not found in inspected source; separate quote funding could restore claimable balance | Verified deployed mF-ONE and mGLOBAL vault implementations match this reject behavior; no Gateway-originated rejection/request found | High source and deployed semantics; no affected borrower verified | Inspect any future RejectRequest with its full `redeemRequests` state and Gearbox redeemer attribution |
| Rejected pending record blocks loss liquidation before cleanup | Midas loss policy scans pending redeemers; facade checks loss policy before multicall | Current policy installed; checks enabled; rejected request remains pending; account unhealthy and bad debt | Normal liquidation if not in bad-debt branch; owner cleanup with restored HF; full close after repayment; configurator may disable checks | Current source only; the one adapter-connected Ethereum manager checked at block 26,556,434 uses generic `AliasedLossPolicyV3`, not Midas policy | High source; low live occurrence | Enumerate all active CreditManagers and policies; locate any account using Midas-specific policy |
| Cleanup itself may revert under insolvency | Owner multicall health-checks after adapter calls; cleanup removes zero-value phantom but does not restore value | Remaining account collateral remains below required HF after cleanup | Top-up/repayment; full repayment and close; other claimable withdrawals may clean set as side effect | Not checked against a live account | High source | Fork/simulation against a pinned deployment block, only after address/config discovery |
| Legacy manual clearing is available on deployed Plasma gateway | Verified source/ABI for legacy `MidasRedemptionVaultGateway` includes `clearCancelledRequest`; verified docs list gateway and phantom | Account/request must use that legacy gateway and Midas request status `Canceled` | Legacy implementation is not the current per-request composition | Verified at Plasma block 39,407,357; no use found | High contract existence; low use | Check whether any Credit Manager registers the legacy gateway adapter |
| Related Midas gateways share vaults and feeds | Ethereum snapshot shows two mF-ONE gateways share one vault/feed and two mGLOBAL gateways share another | A rejected request must originate through an attached gateway and relevant policy must be installed | Connected manager uses generic loss policy; pending sets and quote tokens are gateway-specific; no gateway activity observed | Static configuration verified at Ethereum block 26,556,434; borrower activity absent | High shared config; low live risk | Enumerate all managers/accounts and verify other gateway attachments and assigned policies |

## 8. Related configurations and feedback loops

- The policy searches every **enabled** token and recognizes Midas phantom tokens by `contractType`; it then reads the gateway and that gateway's Midas vault. It is not hard-coded to one mToken or quote token. Any market reusing this policy and current phantom implementation inherits the same rejected-pending-set condition.
- `MidasGateway` is constructed with one redemption vault and one quote token, and creates its phantom token against that quote token (`MidasGateway.sol:85-121`). This makes a same-vault/same-gateway reuse the most relevant coupling. Current docs say curators should use a separate gateway and phantom per vault, which limits cross-market accounting contamination if followed; the on-chain policy has no global registry to prove that operators comply.
- The Midas vault can have many requests from many senders, but each new Gearbox request has a distinct redeemer and request ID. A rejection affects that account's specific pending-set item. The policy does not scan every account or every Midas request.
- The current policy's use of `pendingRedeemers(account)` means clearing or transferring the redeemer removes the gate for the source account. `accountToRedeemers` retains ownership for `withdrawFromRedeemer`, while the collateral set is a subset. The source comments explicitly say there is no path back into the pending set after a redeemer leaves (`MidasGateway.sol:68-74`). Etherscan confirms gateways sharing each product's vault and rate feed, with distinct quote tokens and pending sets.
- No evidence was found that the mToken price feed itself creates the lockup. The price feed determines the pending estimate before decision; after `Canceled`, the current implementation ignores both initial and live rates and returns zero. The terminal status and pending-set pointer drive the loop.

## 9. Counterarguments and healthy explanations

1. **It is a narrow branch gate.** A rejection alone does not stop all liquidations. The loss policy is reached only for unhealthy accounts that also satisfy the liquidation-discount bad-debt test. Some accounts may still be liquidatable through the ordinary profitable path.
2. **It is not inherently permanent.** Borrower top-up, sufficient repayment, full repayment/close, a successful owner cleanup, or a configurator intervention can remove the pointer or bypass the policy. “Persistent” means persistent without one of those interventions, not immutable state.
3. **The rejection is privileged and terminal.** Only the vault admin can call Midas `rejectRequest`; normal `approveRequest` cannot later process the canceled status. This is an issuer/admin operational failure mode, not a borrower-created permissionless trigger in the Midas source.
4. **Current deployment may be safer/different.** The one verified Plasma gateway is the older implementation with an explicit manual funding route. The current source and that deployed address must not be conflated. Public docs also retain old behavior descriptions, so docs alone do not establish the current deployed code path.
5. **The canceled mToken may be recoverable operationally.** This source review did not find a vault-level refund path, but it cannot rule out a governance migration, privileged token rescue outside the inspected repository, off-chain settlement, or a deployment-specific implementation. Such recovery should be demonstrated with its exact code and role, not assumed.
6. **A phantom valuation drop can be a correct recognition of actual impairment.** If the issuer has canceled redemption and supplies no recoverable claim, removing the estimated output from collateral is conservative. The concern is the separate policy gate preventing loss liquidation while no collateral remains to transfer.

## 10. Final severity, confidence, and next investigations

**Severity:** conditional **High liveness / bad-debt recognition risk** for a live market that assigns `MidasAliasedLossPolicyV3` with checks enabled and reaches the bad-debt branch. Confidence is **high** in source ordering and recovery mechanics, **high** that the inspected Ethereum manager assigns the generic policy, and **low** that an affected borrower/request exists. No live borrower or loss amount was verified. The connected gateway is deployed and its phantom is registered, but no gateway activity was observed through block 26,556,434.

**Next investigations:**

1. Enumerate every active Credit Manager at one block; resolve Midas adapters/gateways, registered collateral, assigned policy and policy settings, then inspect borrower-specific enabled-token masks.
2. Resolve the legacy Plasma gateway's market adapter/configurator and determine whether it remains supported or is historical; its verified history currently shows construction only.
3. For attached gateways, query `pendingRedeemers`, request status, redeemer quote/mToken balances, borrower debt/collateral, and relevant request/settlement events at one block. The connected Ethereum and legacy Plasma gateways showed no observed redemption activity at their snapshots.
4. Confirm whether the current Midas vault implementation is upgradeable or has a privileged recovery route for canceled escrowed mTokens. If so, identify the role, delay, and exact state transition.
5. Simulate owner cleanup, owner top-up plus cleanup, full repay/close, partial liquidation, ordinary liquidation, and Midas liquidator call ordering against an archival fork of any confirmed deployment. Keep all calls read-only/fork-local.
6. Compare the current Gearbox docs/spec, current integration source, bytecode repository contents, and verified deployed source before treating either implementation as the production configuration.

## Source index

- Gearbox integrations: commit [`4a0989ea`](https://github.com/Gearbox-protocol/integrations-v3/tree/4a0989ea3f6eca6751b7ed6dd502a189ecd425df). Key paths/lines: `contracts/integrations/midas/MidasRedeemer.sol:83-149`; `MidasGateway.sol:68-74, 124-239`; `MidasAliasedLossPolicyV3.sol:42-87`; `MidasLiquidator.sol:43-87`; `MidasGatewayAdapter.sol:124-164`; `MidasRedemptionVaultPhantomToken.sol:35-43`; tests `contracts/test/unit/integrations/midas/MidasRedeemer.unit.t.sol:225-234, 280-292`, `MidasAliasedLossPolicyV3.unit.t.sol:195-238`, `MidasGateway.unit.t.sol:907-925`; specification `specs/midas/MidasIntegration.spec.md:74-93, 271-284`.
- Gearbox core: commit [`3791d8ce`](https://github.com/Gearbox-protocol/core-v3/tree/3791d8ceefa9c75f7d28cc1439a8ebd5244eb228). Key paths/lines: `contracts/credit/CreditFacadeV3.sol:292-316, 347-406, 432-500, 544-684, 1016-1032`; `contracts/credit/CreditManagerV3.sol:473-490, 768-783`; `contracts/core/AliasedLossPolicyV3.sol:87-141, 183-199`.
- Midas: commit [`025a48e7`](https://github.com/midas-apps/contracts/tree/025a48e735df4128d4ee379bc1161df27fbd5a3c). Key paths/lines: `contracts/RedemptionVault.sol:229-251, 378-386, 490-558, 643-709`; `contracts/interfaces/IManageableVault.sol:19-24`.
- History: integrations commit [`93110d55`](https://github.com/Gearbox-protocol/integrations-v3/commit/93110d55de122d077f61565e7106350f9fa5992f) removed the manual rejected-request clear from the current per-request redeemer implementation.
- Ethereum Etherscan records: [adapter](https://etherscan.io/address/0x1a1c874ccfe034cfb1437c86755d520293a17e27), [connected gateway](https://etherscan.io/address/0x805ccc01428ce2f4d3ed23f96c2837393172cdb1), [Credit Manager](https://etherscan.io/address/0xbadfe155662646a1a668c00276220b02fb7f1b23), [facade policy](https://etherscan.io/address/0xb83ee089fcd6fef58b8736a930d18a6d58a60cef), [mF-ONE vault proxy](https://etherscan.io/address/0x44b0440e35c596e858cea433d0d82f5a985fd19c), [mF-ONE implementation](https://etherscan.io/address/0x2118d1d95f82b0778c9335eafb3a65838c4d8067), [mGLOBAL implementation](https://etherscan.io/address/0xe98a4fb7a2e87ad888ccef0587dc820cf1a7cabb).
- Plasma Etherscan records: [legacy gateway](https://plasmascan.to/address/0xB375DF6a1D7a1c172e65D4FBDA2d3caa144Bf8e7#code), [legacy phantom](https://plasmascan.to/address/0x0835e60e9A56734cEE76e3953c3BE0635Fcb71d5#code), [configured Midas vault](https://plasmascan.to/address/0x880661F9b412065D616890cA458dcCd0146cb77C).
