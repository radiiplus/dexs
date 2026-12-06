# Chainlink report production and consumer safeguards

## Purpose and scope

This is a defensive, source-level overview of how a numerical price report can move from configured observations to an onchain answer, and how a consumer should validate that answer before using it in accounting. It describes general implementation boundaries and review questions. It does not assess a specific live feed, market, consumer deployment, or transaction, and it does not demonstrate a price manipulation or financial outcome.

## How a report reaches an onchain reader

For OCR numerical feeds, a node's observation is supplied by its configured data source. Generic OCR and median-reporting code defines observation and report interfaces, aggregation steps, and report triggers; it does not by itself specify which exchanges, pools, or market-data providers a particular feed uses. Those details depend on the feed's node configuration and runtime setup.

The report contract checks report authorization, signatures, configuration context, ordering, and answer constraints before storing an answer. These checks establish that the report satisfies the configured protocol rules and was authorized by the configured signers. They do not independently prove that the offchain observations reflect a representative market price or disclose their source provenance.

Once stored, the answer is returned by feed readers until another accepted report updates it. Reading the feed does not itself collect a new market observation. Report cadence and the chance of seeing a brief market move depend on feed-specific observation sources, timing, reporting configuration, transmission, and block inclusion. Generic OCR source does not promise a universal TWAP or a minimum duration filter.

## Time-weighted averages and gaps

A consumer-side TWAP must be reviewed from the exact implementation. Determine whether it integrates price over elapsed time, averages samples equally, or uses a different rule. Check how it handles repeated timestamps, missing observations, long gaps, window boundaries, and observations that age out of a rolling window. Do not infer these semantics from the word “TWAP” or from the upstream feed interface alone.

## Consumer safeguards

A downstream contract should validate the returned value and its metadata before using it for collateral valuation, borrowing limits, liquidation eligibility, or other accounting. A review should establish whether the consumer checks:

- that the answer is positive and within the expected numeric range;
- that the observation timestamp is present and recent enough for the protocol's risk model;
- that decimals and unit conversions match the intended assets;
- that composed feeds and intermediate conversions preserve freshness and bounds;
- how the protocol handles stale, invalid, unavailable, or disagreeing sources;
- whether any additional plausibility, deviation, or circuit-breaker checks exist.

The exact checks are consumer-specific. A valid upstream signature does not replace consumer validation.

## Accounting after a price change

Restoring a market price does not necessarily undo an accounting action already completed at a prior price. Whether an effect reverses depends on the consumer's state transitions. For each operation, trace which storage values change, which checks run on later transactions, and whether repayment, liquidation, a new valuation, or another explicit action is needed to change state again. The source code alone cannot establish that a particular account or position experienced an effect.

## Temporary capital

Temporary capital is a funding input; it does not by itself cause an offchain observation, make an OCR report pass its configured checks, or cause a consumer to act. Any economic analysis must independently establish the market's liquidity response, the feed's observation and reporting behavior, the consumer's accounting path, and all costs. This overview makes no claim that a particular strategy is feasible or profitable.

## Review checklist for a specific deployment

1. Identify the exact feed address, proxy/aggregator implementation, decimals, and answer units.
2. Verify the deployed code and configuration at the relevant block, including OCR signer/transmitter configuration and reporting parameters.
3. Establish the actual node data-source configuration and observation behavior for that feed; generic source interfaces are insufficient.
4. Trace the exact consumer adapter and every downstream accounting decision that reads the answer.
5. Validate timestamp, bounds, unit conversion, fallback, and disagreement behavior in the consumer.
6. If a TWAP is used, derive its weighting and gap behavior from the deployed implementation and test vectors.
7. Separate source-level possibilities from claims about live operation; corroborate deployment-specific claims with onchain configuration and transaction evidence.

## Primary source references

- [libocr median reporting plugin](https://github.com/smartcontractkit/libocr/blob/master/offchainreporting2/reportingplugin/median/median.go)
- [libocr EVM median report codec](https://github.com/smartcontractkit/libocr/blob/master/offchainreporting2/reportingplugin/median/evmreportcodec/reportcodec.go)
- [libocr OCR2 aggregator contract](https://github.com/smartcontractkit/libocr/blob/master/contract2/OCR2Aggregator.sol)
- [Chainlink Data Feeds documentation](https://docs.chain.link/data-feeds)
