# Jupiter Lend JLP/JupUSD liquidation route follow-up

**Snapshot:** API prices at 2026-12-04 21:54 UTC; quote contexts at Solana slots `477,532,298–477,532,299`; direct borrower/flashloan account checks at confirmed slot `477,532,459`. Research only. No transactions or simulations were submitted.

## Result

Jupiter Lend position 102 in vault 58 is a source-backed, on-chain position monitor with a potentially positive liquidation route. Its Position PDA decodes to vault 58, NFT 102, 22,204.262612 JLP collateral, tick 690, and the expected position NFT. The NFT token account contains one NFT owned by `AMomy…CnCBL`. The 22:08 UTC Jupiter Borrow API snapshot reports 65,221.222344 JupUSD debt and a liquidation oracle mark of $3.30746042/JLP, but its row is unpinned to a Solana slot.

Using the latest API health mark and the directly decoded 90% liquidation threshold gives an estimated HF of `1.0145659`; JLP would need to fall about `1.4357%` relative to JupUSD for HF to reach 1. The account is reported not liquidated and remains above threshold, so **no liquidation is currently executable**.

A conditional full-debt liquidation model applies the listed 3% collateral penalty and estimates 20,291.596918 JLP seized. Jupiter's live router returned 66,961.74 USDC for that amount; its 50 bps minimum-output bound was 66,626.93 USDC. An exact-output USDC→JupUSD route for the full reported debt required 65,217.81 USDC, with a 50 bps maximum-input bound of 65,543.90 USDC. That leaves an indicative $1,083.03 at both quote bounds before network costs, competition, or deviations in the protocol's actual liquidation amount.

Jupiter Lend's flashloan admin PDA was decoded using the published Anchor IDL at the same confirmed slot. It reports an active protocol and `flashloan_fee=0`. The JupUSD liquidity reserve held 2,387,936.277896 JupUSD at the preceding reserve read, about 36.6 times the target debt. Thus principal and fee capacity are available at the checked slot. The remaining central uncertainties are whether the vault currently accepts a full-debt liquidation at that threshold, the exact collateral returned, and whether the quote route fills in one transaction at those bounds.

### Position recheck at 22:08 UTC

The public API oracle mark had moved back up to $3.30746042/JLP. At the API snapshot, the reconstructed HF was `1.0145659`, about `1.4357%` relative JLP decline from HF 1; it still reported `isLiquidated=false`. An independent read-only check with Jupiter’s published `@jup-ag/lend` 1.0.0 SDK and `@jup-ag/lend-read` 0.0.14 at confirmed slot `477535819` returned position tick 690 / tick id 1, collateral raw `22204262612385`, debt raw `62458904057507`, dust debt raw `45321571182`, and borrow exchange price `1044984482954`. Applying the SDK’s tick and exchange-price accounting produced `65,221.2252 JupUSD`, matching the API’s `65,221.2223` within rounding. The SDK read reports `userLiquidationStatus=false`; this represents the position’s tick/branch liquidation bookkeeping and is not itself the HF eligibility test. The route quotes below remain the earlier 21:55 UTC quote snapshot and must be refreshed before any current profitability claim.

## Execution path being evaluated

1. Borrow 65,221.086078 JupUSD from Jupiter's no-fee flashloan program.
2. Call Jupiter Lend `liquidate` for vault 58 / position 102, supplying JupUSD and receiving JLP.
3. Swap the estimated 20,291.596918 JLP to USDC.
4. Spend up to 65,543.900441 USDC to obtain the exact JupUSD principal under the quoted 50 bps max-input setting.
5. Repay the flashloan in the same transaction and retain any USDC residual.

This is a route model, not a constructed or simulated transaction. Jupiter's official liquidation docs state that the position must cross its vault-specific liquidation threshold; they document the `getLiquidateIx` builder and explain that liquidators pay debt tokens and receive collateral. Official flashloan docs describe same-transaction repayment and no fee. These docs establish the intended interfaces, not exact deployed execution or current transaction success.

## Source and state evidence

- Jupiter's official docs: [liquidation flow](https://developers.jup.ag/docs/lend/borrow/liquidation.md), [flashloans](https://developers.jup.ag/docs/lend/flashloan.md), and [position/vault data](https://developers.jup.ag/docs/lend/borrow/read-vault-data.md).
- Public [IDL repository](https://github.com/jup-ag/jupiter-lend/tree/7960a14a5a760abc41db3ed1395dc5cb56a1f8db/target/idl) commit `7960a14a5a760abc41db3ed1395dc5cb56a1f8db`: `target/idl/vaults.json` defines the `Position` account fields and `liquidate` instruction arguments (`debt_amt`, `col_per_unit_debt`, `absorb`, and remaining-account indexes); `target/idl/flashloan.json` defines `flashloan_borrow`, `flashloan_payback`, and the `FlashloanAdmin` fields; `target/idl/liquidity.json` defines `TokenReserve`. The repository contains IDLs/reference material, not the deployed Rust implementation, so it cannot prove the liquidation formula or deployed code identity.
- On-chain checks: `Position` PDA `2ULWL…dUos` owned by Jupiter Vaults program `jupr81…Bdzi`; decoded `vault_id=58`, `nft_id=102`, `position_mint=44C8…ihFp`, `tick=690`, `tick_id=1`, and raw supply amount `22204262612385`. NFT token account `7Hpy…WJZUg` contains amount 1 for that mint and is owned by borrower `AMomy…CnCBL`. Position/NFT were fetched via confirmed Solana RPC at slot `477532459`. The vault config PDA (the vault address) was decoded at slot `477533235` and confirmed `collateral_factor=850`, `liquidation_threshold=900`, `liquidation_max_limit=950`, `liquidation_penalty=300`, and the configured oracle/token addresses.
- Flash source: `FlashloanAdmin` PDA `ALXW…PTYWL`, program `jupgf…N6XS`, reports status 1, fee raw 0 and no active flashloan at slot `477532459`. JupUSD TokenReserve `2tQE…Njkod` points to token vault `9kGq…ouAQ7`; its SPL balance was read at slot `477532513` as `2,387,936.277896 JupUSD`.
- Router quotes: Jupiter Swap API contexts `477532298–477532299`. The exit splits across GoonFi V2, Whirlpool, Jupiter Perps, SOL and BisonFi; the debt conversion uses Whirlpool. These are off-chain quotes, not fills, and the two routes were not atomically simulated.

## Reachability and defense assessment

The listed max liquidation limit is 95%, above the 90% liquidation threshold. Jupiter's official agent skill describes liquidation max limit as the absolute maximum risk boundary at which the protocol absorbs a position. This account's API-derived risk remains below even the ordinary liquidation threshold, and the official liquidate guide warns that only positions above their configured threshold can be liquidated. At the current state, an attempted liquidation should fail eligibility checks.

The public Borrow API identifies the vault oracle source as Chainlink and the vault config points to oracle account `2ut2BsiJP3DVdxvPvYWxuLgjHvx2nFLtxNM6j6GzdNYT`. An earlier direct feed-state check at slot `477469785` returned `FLAGGED`; I have not rechecked that state at the current slot. A DEX spot move in JLP alone is not shown to alter that oracle mark. JLP NAV can change through its underlying inventory, fees and Perps trader PnL, but no same-transaction action was identified that cheaply moves the feed by the remaining 1.42% and reverses while preserving value. Treat the trigger as a natural market/oracle or borrower-state change unless stronger evidence appears.

The Jupiter API health factor is reconstructed from API debt, oracle prices, and the vault threshold; it is not a direct program health result. The API has no slot on the position row. Direct RPC verified the current borrower identity, NFT, collateral amount and tick, but did not decode all branch/tick debt state or simulate liquidation. The router estimate and reserve balance are close in time but not one common slot. The computed $1,083 bound-to-bound residual is therefore **conditional route headroom**, not verified net profit.

## Candidate register update

- **Hypothesis:** JLP/JupUSD position 102 becomes liquidatable after a small enough JLP oracle decline; a JupUSD flashloan funds liquidation, and JLP→USDC→JupUSD settlement can retain the 3% liquidation discount.
- **Required conditions:** actual risk ratio crosses 90%; position has not entered the 95% absorption path; full or selected repay amount is permitted; liquidation returns enough JLP; JupUSD flashloan is still fee-free and sufficiently funded; both router legs execute within current bounds.
- **Possible artificial trigger:** a participant may influence JLP NAV through economic exposure to Jupiter Perps, but this screen found no reversible, same-transaction trigger. AMM spot alone is not enough on the evidence reviewed.
- **Counterevidence/recovery:** current HF estimate 1.01438; healthy positions cannot be liquidated. JLP and JupUSD quotes move, and route execution may consume the $1.08k bound-to-bound margin. The protocol may cap liquidation or absorb the position at the max limit.
- **Deployment verification:** position PDA, NFT owner and flashloan config verified on chain at slot 477532459; reserve token balance at 477532513; current oracle/debt values and swap quotes from the public API without block-pinned state.
- **Confidence:** High that the borrower position exists and was still above the API-derived threshold; medium that the modeled route has positive pre-cost headroom; low that it is currently executable or net profitable.
- **Next investigation:** derive the active vault's exact liquidation sizing from a read-only simulation or public implementation; verify JLP feed state and risk ratio at one slot; build the full unsigned liquidation/flashloan/swap transaction and simulate without submission; then refresh output route, fees and network costs.

**Classification:** Near-liquidation / monitor, with a positive but unverified conditional route. Not currently executable. No profits are claimed.
