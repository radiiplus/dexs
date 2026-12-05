# Polymarket complete-set refresh

**Snapshot:** Gamma/CLOB observations at `2026-12-05T06:50:11Z`; DeFiLlama Prediction Market category was the discovery entry point. Research only.

The current top-volume Gamma query returned 100 rows despite a requested limit of 300. All 100 were binary; 91 had usable two-sided books for both outcomes. The best paired ask cost was `$1.001` per complete set, and the best paired bid proceeds were `$1.000`. No pair had buy cost below `$1` or sell proceeds above `$1` at top of book. The sell side therefore has zero gross edge before fees, CTF settlement gas, and any flash-loan premium; the buy side is already negative by `$0.001` per set.

The best asks/bids showed only `$1,000` limiting size for the Fed December-rate market. That market reported fees enabled and a `1,000` taker base fee. Books are off-chain snapshots, not fill guarantees. I did not simulate order matching, on-chain split/merge, or flash funding because neither raw route is positive before costs.

**Classification:** rejected at this snapshot as a profitable complete-set route. This is a bounded top-100 market screen, not proof that every active Polymarket market or cross-venue equivalent lacks an edge. Raw row-level books and timestamps are in [the scan data](data/polymarket_complete_set_scan_2026-12-05.json).
