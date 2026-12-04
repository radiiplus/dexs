# Base Aave borrower liquidation: realized flash-funded result

## Conclusion

A real Base Aave liquidation at block `66,181,415` produced a small positive realized return for its initiator after receipt gas: `0.000764931273502851 WETH`, approximately `$1.07` using the Aave WETH oracle price read for the pre-liquidation block. It is a borrower- and position-verified profitable historical execution, not a current opportunity. The account was liquidatable immediately before the transaction, and the transaction repaid Aave debt with cbBTC collateral seized from that account.

This is the strongest direct positive outcome in the current research register: it demonstrates that an atomic flash-funded liquidation can clear the flash debt and transaction gas while retaining value. Its small margin is sensitive to execution price and is not evidence that the route can be reproduced profitably now.

## Borrower and eligibility

At Base block `66,181,414` (hash `0x6a74828b9e373922b124e50865ebce7a91a35e52a0aa5c9bf9b969d0fb14a35b`), direct `eth_call` to Aave Pool `0xA238Dd80C259a72e81d7e4664a9801593F98d1c5`, `getUserAccountData(0xe6219a4ce15ff977fd898f177493addcb725ede1)` returned:

- Health factor `0.987077577712219665`.
- Collateral value `$46,912.38548078`; debt value `$40,397.56201441` in Aave's 8-decimal base unit.
- Aggregate liquidation threshold `8,500` bps.
- The borrower had `1.04880271 cbBTC` collateral and `40,405.834705 USDC` variable debt.
- eMode category 10 applied. Its configuration was 82% LTV, 85% liquidation threshold and 4% liquidation bonus. cbBTC's protocol fee was 10% of the bonus portion, so the nominal liquidator incentive before swap and execution effects was about 3.6%.
- The health factor exceeded 0.95, so a 50% close factor applied. Actual debt repaid was `$2,020.291735`.

These are direct deployment reads at the pre-transaction block; no borrower API or aggregate TVL was used to infer eligibility.

## Execution trace and realized economics

Transaction [`0xdeb7ea7224d4ec567d8c10cf57d80f4f1a5269c815f48be74193dea7281096f3`](https://basescan.org/tx/0xdeb7ea7224d4ec567d8c10cf57d80f4f1a5269c815f48be74193dea7281096f3) succeeded at block `66,181,415`:

1. Initiator `0xac72c49f1e847decfe3715e5e11d062abb75bb7e` called receiver `0xa1168ccec7e6ff1f3786577dc0d343844ef5075e`.
2. The receiver borrowed `2,020.291735 USDC` from Balancer V2 Vault `0xBA12222222228d8Ba445958a75a0704d566BF2C8`. The Balancer `FlashLoan` event reported a zero fee; the receipt shows the same principal returned.
3. Aave liquidated borrower `0xe6219a4ce15ff977fd898f177493addcb725ede1`: `2,020.291735 USDC` debt was repaid and `0.04678332 cbBTC` was seized by the receiver.
4. The seized cbBTC was swapped to WETH through Uniswap V3; WETH was swapped to USDC through Aerodrome. These swaps yielded `2,021.864007 USDC` in the receiver. The receiver returned the full Balancer principal and routed the `1.572272 USDC` residual through a small cbBTC/WETH conversion. It sent `0.001147695202380431 WETH` to the initiator.
5. Receipt gas was `797,245` at `480,108,284 wei` per gas: `0.000382763928877580 ETH`. Subtracting gas from the initiator's WETH transfer leaves `0.000764931273502851 WETH`, approximately `$1.07234` at the Aave WETH oracle price `$1,401.87756412` read at the prior block.

The collateral sale's realized price was materially below the contemporaneous oracle mark. The 4% bonus therefore did not become a 4% cash margin. The observed trade still finished positive after gas, but its dollar margin was only about one dollar. Flash premium was zero in this execution; DEX fees, route price impact, and swap costs are already reflected in the actual transfer amounts rather than separately estimated.

## Current follow-up and scope limitation

At Base block `66,183,669` (hash `0x13e4c516618d0613e814ff998b052c630e09280533368a4b00c9eed3a9d0be12`), I refreshed 5,719 distinct `onBehalfOf` borrowers from Aave Borrow events over the previous 10,000,000 blocks and queried each account's health at that exact block using Multicall3. Three were below HF 1, each with less than `$4.14` total debt. The largest historical borrower above was no longer eligible: it had been liquidated in the observed transaction and another subsequent liquidation. No material currently liquidatable borrower was found in this indexed set.

That scan does not cover the entire market. At the same block, summed event-indexed borrower debt was `$142.57m` against `$284.32m` aggregate reserve debt (about 50.15%). Attempts to extend `eth_getLogs` to older history returned HTTP 403 from the available public RPCs, even for small old block windows. The historical scan therefore demonstrates a realized route and screens a substantial borrower set, but it cannot support a complete negative finding about all current Base Aave borrowers. `ETHERSCAN_API_KEY` was not present in this process environment, so Etherscan V2 was not used.

## Classification

**Historical realized opportunity; positive after observed gas, consumed and not currently executable.** The result is strong evidence of a real borrower liquidation and actual residual value. It is not a recommendation or a claim of repeatability. No current borrower with comparable verified eligibility and positive same-block route economics has been confirmed.

The full machine-readable evidence, including addresses, exact raw token amounts, the fixed-block borrower scan and coverage caveat, is in [`research/data/aave_base_realized_liquidation_2026-12-04.json`](data/aave_base_realized_liquidation_2026-12-04.json).
