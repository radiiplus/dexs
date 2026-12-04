# Jupiter Lend JLP/JupUSD liquidation route follow-up

**Snapshot:** Latest borrower/oracle check at slots `477,536,466–477,536,469`; route quotes at `477,536,544`; flashloan fee/reserve at `477,536,600`. Earlier observations are retained below for comparison. Research only. No signed or state-changing transaction was sent. The oracle value was checked with a non-persisting `simulateTransaction` RPC call.

## Result

Jupiter Lend position 102 in vault 58 is a source-backed, on-chain position monitor with a potentially positive liquidation route. Its Position PDA decodes to vault 58, NFT 102, 22,204.262612 JLP collateral, tick 690, and the expected position NFT. The NFT token account contains one NFT owned by `AMomy…CnCBL`. The 22:10 UTC Jupiter Borrow API snapshot reports 65,221.250773 JupUSD debt and a liquidation oracle mark of $3.310221/JLP, matching the direct oracle simulation at slot 477536469; the API row itself is unpinned to a Solana slot.

Using the latest oracle and API debt-side mark with the directly decoded 90% liquidation threshold gives an estimated HF of `1.0154347`; JLP would need to fall about `1.5200%` relative to JupUSD for HF to reach 1. The account is reported not liquidated and remains above threshold, so **no liquidation is currently executable**.

The latest conditional full-debt model applies the listed 3% collateral penalty and estimates 20,270.483211 JLP seized. Jupiter's router returned 67,065.49 USDC, with a 50 bps minimum-output bound of 66,730.16 USDC. Exact-output USDC→JupUSD for the reported debt required 65,217.50 USDC, with a 50 bps maximum-input bound of 65,543.59 USDC. That leaves an indicative $1,186.57 at both quote bounds before network costs, competition, or deviations in the protocol's actual liquidation amount. The prior 21:55 quote is documented in the raw record.

Jupiter Lend's flashloan admin PDA was decoded using the published Anchor IDL at slot `477536600`. It reports active status and `flashloan_fee=0`. The JupUSD liquidity reserve held 2,339,130.636412 JupUSD, about 35.86 times the target debt. Thus principal and fee capacity were available at the checked slot. The remaining central uncertainties are whether the vault currently accepts a full-debt liquidation at that threshold, the exact collateral returned, and whether the quote route fills in one transaction at those bounds.

### Latest on-chain recheck at 22:10 UTC

At confirmed slot `477536469`, a non-persisting Solana RPC simulation of Jupiter Oracle `get_exchange_rate_liquidate` returned liquidation price raw `3310221000000000`, or `$3.310221/JLP`. The same oracle value was present in Jupiter's 22:09 API row. At that observation the API reported 22,204.262612 JLP, 65,221.250773 JupUSD, and JupUSD at `$0.99883728`; this gives estimated HF `1.0154347` and about `1.5200%` relative JLP decline to HF 1. The API row itself is not slot pinned.

The official SDK read around slots `477536466–477536469` reconstructed 65,221.250234 JupUSD debt from on-chain tick debt and exchange-price state, matching the API within rounding. The liquidation bookkeeping flag was false.

Jupiter quotes at context slot `477536544` estimated 20,270.483211 JLP for full-debt repayment at the listed 3% penalty. JLP→USDC returned `$67,065.49` with a 50 bps minimum output of `$66,730.16`; exact-output USDC→JupUSD for 65,221.250773 JupUSD required `$65,217.50`, with a 50 bps max input of `$65,543.59`. The residual at both quote bounds was `$1,186.57` before network costs, competition, and actual liquidation sizing. At slot `477536600`, the flashloan fee remained zero and the JupUSD reserve held 2,339,130.636412 JupUSD (35.86× the modeled principal). These reads are close in time but do not share one block/slot.

The position is healthy and remains **not currently executable**. Quotes in this section supersede the earlier 21:55 figures for the latest economics.

## Execution path being evaluated

1. Borrow 65,221.250773 JupUSD from Jupiter's no-fee flashloan program.
2. Call Jupiter Lend `liquidate` for vault 58 / position 102, supplying JupUSD and receiving JLP.
3. Swap the estimated 20,270.483211 JLP to USDC.
4. Spend up to 65,543.586804 USDC to obtain the exact JupUSD principal under the quoted 50 bps max-input setting.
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

The public Borrow API identifies the vault oracle source as Chainlink and the vault config points to oracle account `2ut2BsiJP3DVdxvPvYWxuLgjHvx2nFLtxNM6j6GzdNYT`. An earlier direct feed-state check at slot `477469785` returned `FLAGGED`; I have not rechecked that state at the current slot. A DEX spot move in JLP alone is not shown to alter that oracle mark. JLP NAV can change through its underlying inventory, fees and Perps trader PnL, but no same-transaction action was identified that cheaply moves the feed by the remaining 1.52% and reverses while preserving value. Treat the trigger as a natural market/oracle or borrower-state change unless stronger evidence appears.

The Jupiter API health factor is reconstructed from API debt, oracle prices, and the vault threshold; it is not a direct program health result. The API has no slot on the position row. Direct RPC verified the current borrower identity, NFT, collateral amount and tick, but did not decode all branch/tick debt state or simulate liquidation. The router estimate and reserve balance are close in time but not one common slot. The latest computed $1,186.57 bound-to-bound residual is therefore **conditional route headroom**, not verified net profit.

## Candidate register update

- **Hypothesis:** JLP/JupUSD position 102 becomes liquidatable after a small enough JLP oracle decline; a JupUSD flashloan funds liquidation, and JLP→USDC→JupUSD settlement can retain the 3% liquidation discount.
- **Required conditions:** actual risk ratio crosses 90%; position has not entered the 95% absorption path; full or selected repay amount is permitted; liquidation returns enough JLP; JupUSD flashloan is still fee-free and sufficiently funded; both router legs execute within current bounds.
- **Possible artificial trigger:** a participant may influence JLP NAV through economic exposure to Jupiter Perps, but this screen found no reversible, same-transaction trigger. AMM spot alone is not enough on the evidence reviewed.
- **Counterevidence/recovery:** latest HF estimate 1.01543; healthy positions cannot be liquidated. JLP and JupUSD quotes move, and route execution may consume the $1.19k bound-to-bound margin. The protocol may cap liquidation or absorb the position at the max limit.
- **Deployment verification:** position PDA, NFT owner and config verified on chain; latest oracle output via non-persisting RPC simulation at slot 477536469; official SDK position/debt reconstruction around the same slot; route quotes at slot 477536544; flashloan fee/reserve at slot 477536600. The JupUSD API market price is not slot pinned.
- **Confidence:** High that the borrower position exists and was still above the API-derived threshold; medium that the modeled route has positive pre-cost headroom; low that it is currently executable or net profitable.
- **Next investigation:** derive the active vault's exact liquidation sizing from a read-only simulation or public implementation; verify JLP feed state and risk ratio at one slot; build the full unsigned liquidation/flashloan/swap transaction and simulate without submission; then refresh output route, fees and network costs.

**Classification:** Near-liquidation / monitor, with a positive but unverified conditional route. Not currently executable. No profits are claimed.
