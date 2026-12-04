# Morpho × Altura AVLT cross-protocol screen

Snapshot date: 2026-12-04 UTC. Research only; no transactions were submitted.

## Executive conclusion

AVLT presents an unusually large accounting-to-market difference across two chains. At the pinned HyperEVM snapshot, the Altura NAV oracle and Morpho oracle both marked AVLT at about `$1.09449` per share, while the active Project X AVLT/USDC pool's on-chain `slot0` sqrt price implied a marginal price near `$0.00445876` per share. A borrower with AVLT collateral could theoretically obtain close to `$1` of USDT0 per share from Morpho if cash were available, or realize the vault's oracle NAV if the vault paid an epoch withdrawal.

Neither monetization path is currently funded. The HyperEVM Morpho market held `$30.952m` supplied and borrowed with zero free liquidity. The Ethereum Morpho market also had effectively zero market cash. Altura's vault held only `0.000008 USDT0` against `$32.437m` of oracle-accounted assets. Its source requires the vault to hold the full amount before a queued withdrawal can be claimed. The only identified direct AMM exit pool had a marginal price near `$0.00446` and held `$276.83` USDC total, which cannot close even a small fraction of the Ethereum borrower's liquidation repayment.

For the largest Ethereum borrower checked, an oracle-value liquidation has an estimated `$884` surplus before bridge costs, gas, interest accrual, and three-day-boundary withdrawal delay, conditional on future vault funding and the NAV remaining realizable; the queue claim itself does not charge the 10 bp immediate-exit fee. That conditional estimate is not a current executable profit. The flashloan path fails because the liquidation proceeds cannot repay a same-transaction loan; the only promising value exit is cross-chain and asynchronous. Classification: **structurally compatible but not currently viable**. Confidence is high on the direct liquidity observations and medium on whether off-chain strategy assets will later fund withdrawals.

## Candidate register entry

`AVLT-MORPHO-ALTURA-01` is recorded in [candidate-register.md](candidate-register.md). Direct raw reads and modeled amounts are in [altura_avlt_morpho_state_2026-12-04.json](data/altura_avlt_morpho_state_2026-12-04.json).

## Systems and state interpretation

- **Ethereum Morpho Blue:** market `0x49b89ee6…fa938a`, USDC debt against the LayerZero AVLT representation `0x74db7a52…301e3e119`, LLTV `86%`. It has a borrower set whose collateral is valued from an oracle, independent of current spot liquidity.
- **LayerZero path:** Ethereum AVLT is an OFT; the HyperEVM address `0x74db…` is an OFT adapter whose underlying token is the Altura NavVault share at `0xd0ee…`. Read-only contract calls previously confirmed the peer configuration between Ethereum endpoint `30101` and HyperEVM endpoint `30367`. Delivery is asynchronous, so this is not an atomic liquidation asset path.
- **Altura NavVault:** HyperEVM ERC-4626 share vault `0xd0ee…`, with USDT0 underlying and NAV-based conversions. The current share conversion is about `$1.09449`; this is an accounting rate, not evidence of immediately withdrawable cash.
- **HyperEVM Morpho Blue:** market `0x8eecdd03…889d0ba5`, USDT0 debt against the native AVLT vault share, LLTV `91.5%`. Its market cash was zero at the pinned block.
- **Project X AVLT/USDC:** pool `0xb0ca…e47b072`, a concentrated-liquidity pool. Its total USDC token balance was `$276.833726` and its AVLT balance was `422,456.327034` shares. The pool `slot0` sqrt price gave a marginal price of about `$0.00445876` USDC per AVLT (consistent with a third-party discovery quote around `$0.0045`); token balance ratio is not the spot price in a concentrated pool. The reserve cash still bounds this pool’s possible gross output at `$276.83` USDC.

The key cross-system difference is that Morpho and the AVLT vault trust a NAV-based share value, while public spot liquidity prices the same share far lower and the vault itself has no immediate withdrawal inventory. The difference is real in contract state; it does not imply the NAV can presently be converted into cash.

## Borrower and market evidence

### Ethereum Morpho account

At Ethereum block `26,558,730` (hash `0xb04d3dd2436f98ddd4103be0b15922e91ecb1115d40f65ad9a894fbcf6b781a2`), borrower `0x43Eaf51948A9cC2145D0EF08bC9025B652665e27` had:

- `19,235.867045756065` AVLT collateral.
- `16,625,017,211,774,336` borrow shares, corresponding to about `$320,530.27` USDC debt at the stored market totals before final liquidation accrual.
- AVLT oracle price `$1.09449293`, approximately `$21,053.52` collateral value.
- LLTV `86%`; health factor about `0.05649`, so it was well below the liquidation boundary in the indexed state.
- Market total supply and borrow were each about `$322,804.90`; free market cash was one raw USDC unit (`$0.000001`).

Morpho's global contract USDC balance was about `$178,968.84`, enough in nominal terms for a collateral-capped liquidation flashloan. That balance is **not** free cash in this market and does not fix the missing AVLT exit. A Morpho flashloan must be repaid in the same transaction.

### HyperEVM Morpho account pool

At HyperEVM block `53,023,252` (hash `0xf368708e38b79e026713a5f7c3db9ee20d13e806be7a4e1b4b66b6d35d50e586`), direct reads from Morpho Blue at `0x68e37dE8d93d3496ae143F2E900490f6280C57cD` returned market parameters matching the API-discovered AVLT/USDT0 market:

- collateral `0xd0ee…`, loan token USDT0 `0xb8ce…`, oracle `0xf3fAf23D…`, LLTV `91.5%`.
- supply assets = borrow assets = `30,951,855.058497 USDT0`; free market cash = zero.
- Morpho oracle `price()` returned `1.09449293e36`, the expected 1e36-scaled `$1.09449293` per share (both tokens have six decimals).

The account-level borrower inventory for this HyperEVM market was not reconstructed. It is not necessary to determine current borrowing availability: market cash is zero.

## Altura source and deployed configuration

Altura's public source repository is `AlturaTrade/contracts`, commit `4d5fa8cd2b1c72ee8b6b94e846ff4cf7d812998b`. The deployed NavVault and NavOracle each return Sourcify `exact_match` on chain ID `999` (verified May 2026). Links: [NavVault verified source](https://sourcify.dev/server/v2/contract/999/0xd0ee0cf300dfb598270cd7f4d0c6e0d8f6e13f29?fields=abi,metadata,sources), [NavOracle verified source](https://sourcify.dev/server/v2/contract/999/0x314A79618d86309e91aa972CAfd143ffca80AE8F?fields=abi,metadata,sources), and [AlturaTrade/contracts at the inspected commit](https://github.com/AlturaTrade/contracts/tree/4d5fa8cd2b1c72ee8b6b94e846ff4cf7d812998b).

Relevant source behavior:

- `NavVault._readPps1e18()` (`contracts/NavVault.sol:225-231`) rejects a zero PPS, stale timestamp, or paused/invalid oracle. `totalAssets()` and share conversion use oracle PPS (`:258-283`). This is accounting NAV, not a balance-sheet sum of the vault's ERC-20 balance.
- `previewRedeem()` deducts the configured gross exit fee (`:301-306`). Standard `redeem()` transfers assets from the vault immediately (`:421-450`), so it cannot succeed when the vault lacks cash.
- `queueWithdrawal()` escrows shares and sets `claimableAt` to the next epoch boundary (`:510-548`). `epochSeconds` is `259,200` seconds (three days) at the snapshot; elapsed wait to that boundary depends on request time.
- `claimWithdrawal()` requires the owner, open request, elapsed boundary, nonzero converted assets, and `liquid >= fullAssets`, otherwise it reverts with `InsufficientLiquidity` (`:550-575`). Thus elapsed time alone does not make a withdrawal payable.
- `moveAssets()` lets the OPERATOR_ROLE transfer vault cash to `liquidityRecipient` subject to accrued-fee reserves (`:597-608`); `fundLiquidity()` permits anyone to return underlying to the vault (`:610-613`). Recovery is possible if an operator or another actor funds liquidity, but neither path is guaranteed by the NAV number.
- `NavOracle.reportNav()` is REPORTER_ROLE-only, rejects stale/zero input, and limits PPS changes only when `maxPpsMoveBps > 0` (`contracts/NavOracle.sol:58-91`). The deployed value was `0`, so the rate limiter is disabled. The reporter role remains privileged; this is not a permissionless flashloan price move. Oracle was unpaused and valid at the snapshot.

Deployed state differs from source defaults in a material configuration detail: `exitFeeBps` was `10` (10 bps), while the constructor initializes it to `1` bps. `availableLiquidity()` and USDT0 `balanceOf(vault)` both returned `8` raw units, equal to `0.000008 USDT0`. `totalSupply()` was `29,636,794.85391 AVLT`, and `totalAssets()` was `32,437,234.873245 USDT0` according to the NAV conversion. The liquidity recipient `0xfc45cf9323a3057899bc681bcb7f781f87660adf` held zero USDT0 at the same snapshot; this does not establish where strategy assets are held off-chain or on other systems.

## Conditional liquidation arithmetic

Using the Ethereum borrower's oracle value and Morpho's LLTV-based liquidation incentive formula:

- Collateral oracle value: `19,235.867045756065 × $1.09449293 = $21,053.52`.
- With LLTV `0.86`, liquidation factor estimate is `1 / (1 - 0.3 × (1 - 0.86)) = 1.0438413`.
- Repayment needed to seize all collateral is estimated at `$20,169.27`, before final accrual/rounding.
- If every seized share could later claim at the current NAV, `claimWithdrawal()` would pay about `$21,053.52`; the conditional pre-cost surplus is about `$884.25`. The queued claim path returns `convertToAssets(sharesEscrow)` directly and does not apply `exitFeeBps`; the 10 bp fee is charged by immediate ERC-4626 withdraw/redeem paths, not by this queue claim.

This estimate assumes the complete share amount remains eligible for redemption at the same PPS and the vault obtains sufficient underlying. It excludes the LayerZero message fee, source and destination gas, execution costs, final interest accrual, capital carry over the withdrawal period, oracle movement, and the possibility that the vault cannot fund a claim. It is not a validated expected return.

For an immediate AMM exit, the Ethereum ParaSwap quote at block `26,558,731` returned `$20.201218` USDC for the full collateral and flagged `ESTIMATED_LOSS_GREATER_THAN_MAX_IMPACT`. HyperEVM's identified Project X pool had a marginal price near `$0.00446` and only `$276.83` USDC total at block `53,023,252`, far below the `$20,169` required repayment. A liquidation funded by a flashloan therefore cannot close through the inspected spot paths.

## Reachable state model and artificial influence

1. An actor can buy AVLT from a shallow pool; the measured pool is too small to obtain a position comparable to the live borrower's collateral without materially changing price.
2. A holder can bridge the Ethereum OFT representation to the HyperEVM adapter. The transfer is asynchronous, so it cannot be combined with a single-block flashloan repayment.
3. The holder can supply AVLT to the HyperEVM Morpho market and request a loan against the oracle's ~$1.09449 NAV. At the snapshot, the market has no loan cash, so the request cannot deliver funds.
4. A holder can queue shares in NavVault. After the next three-day epoch boundary, claim still fails unless the vault holds the full USDT0 amount. Current inventory is only 8 raw units.
5. A liquidator can use Morpho's global flashloan balance to fund a same-transaction repay/seize leg, but cannot return the flash principal from the inspected AMM proceeds. Waiting for a bridge and vault claim is outside the flashloan transaction.

Flash capital can amplify a genuinely funded lending or redemption route, but it cannot create the missing external USDT0 or make the withdrawal queue synchronous. The currently observed opportunity is therefore conditional on protocol cash returning, not on flashloan size.

## Counterevidence, recovery, and healthy explanations

- The vault's NAV may represent assets deployed outside the vault contract. A low spot price can be rational compensation for uncertain strategy value, redemption delays, low secondary liquidity, or trust in the operator. This screen did not establish insolvency or misreporting.
- The rate limiter being zero allows a privileged reporter to update PPS without the configured movement cap. It does not give arbitrary traders the ability to set PPS, and a reported NAV is not by itself immediately redeemable.
- Altura can recover redemption capacity by returning funds through `fundLiquidity()` or by the operator changing allocations and funding the vault. No such state change was attempted or assumed.
- A larger/other AMM, OTC transfer, an external redemption facility, or additional lenders with available cash could change the economics. Only the identified Project X pool and the two AVLT Morpho markets were checked here.
- The three-day queue is a delay, not a permanent lockup. The persistent issue is the separate full-cash check at claim time.

## Classification and follow-up

- **Currently executable:** none identified.
- **Near-liquidation / monitor:** Ethereum borrower `0x43E…5e27` was already liquidatable by the indexed Morpho oracle, but there is no executable profitable repayment/exit route.
- **Structurally compatible but not currently viable:** Morpho liquidation → bridge AVLT → queue redemption at NAV. The theoretical pre-cost margin is positive only if future liquidity makes claims payable.
- **Rejected:** immediate sale through the inspected Ethereum and HyperEVM AMM routes; borrowing AVLT against the HyperEVM Morpho market at the snapshot. Reasons: output liquidity and loan cash are insufficient.

Next evidence needed before upgrading this candidate: inventory and age of open NavVault withdrawal requests; trace recent `moveAssets`, `fundLiquidity`, and `WithdrawalClaimed` events; verify where the NAV assets sit and whether they can be returned; obtain an exact LayerZero `quoteSend` for the liquidation size; enumerate the HyperEVM market's borrowers and suppliers; and recheck both chains at a synchronized later snapshot after liquidity changes.

## Evidence limitations

Ethereum borrower and Morpho market reads were made directly through a read-only Ethereum RPC at the pinned block. HyperEVM state was read directly from `https://rpc.hyperliquid.xyz/evm`. Morpho's deprecated GraphQL endpoint and DeFiLlama were used for discovery and cross-checking, not as the authority for pinned state. Project X price statistics were not substituted for on-chain token balances. No full account inventory of every borrower in either AVLT market or all AVLT venues was completed. `ETHERSCAN_API_KEY` was absent from the process environment, so Etherscan V2 was not called; this does not affect the direct RPC reads. No local fork simulation, transaction, or state-changing call was made.
