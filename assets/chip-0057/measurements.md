# CHIP-0057: Measurements

This file holds the derivation of *K*<sub>max</sub> and the mainnet surveys that [CHIP-0057](../../CHIPs/chip-0057.md) cites. It is informative. Timings are from one core of the machine that ran each survey and are given for scale, not as a benchmark.

## Derivation of *K*<sub>max</sub>

Chia cost constants:

| Constant | Value | Source |
|----------|-------|--------|
| Maximum block cost | 11,000,000,000 | Chia consensus |
| Maximum spend bundle cost | 5,500,000,000 | Mempool rule (half of block cost) |
| CREATE_COIN cost | 1,800,000 | CLVM condition cost |
| AGG_SIG_ME cost | 1,200,000 | CLVM condition cost |
| Byte cost | 12,000 | CLVM byte multiplier |

Per-output minimum cost:
- CREATE_COIN condition: 1,800,000
- Output puzzle hash (32 bytes): 32 · 12,000 = 384,000
- Output amount (up to 8 bytes): 8 · 12,000 = 96,000
- **Per-output total: ~2,280,000**

Single-spend baseline overhead (from the reference implementation's tests):
- CLVM execution: ~27,000
- AGG_SIG_ME: 1,200,000
- Byte cost (~433 bytes for puzzle reveal + solution): ~5,196,000
- **Baseline total: ~6,423,000**

Maximum outputs from a single spend bundle:
- Available cost: 5,500,000,000 - 6,423,000 = 5,493,577,000
- Theoretical maximum: floor(5,493,577,000 / 2,280,000) = 2,409

***K*<sub>max</sub> = 2,400**, just under the theoretical maximum for a single spend bundle.

The spend bundle cost limit is a mempool policy, not a consensus rule. A farmer could include a spend bundle that uses the full block cost, which would allow about 4,800 outputs. *K*<sub>max</sub> covers the standard mempool case.

## Survey of spend kinds and concurrent-spend cycles (2026-10-05)

Read from a mainnet full node's block database, with no network calls. Heights are [start, end).

| Range | Heights | Cycles of XCH coins only | Cycles of XCH and CAT coins | Multi-input groups, eligible spends only | The same, if other coins could bind |
|---|---|---|---|---|---|
| Recent | 9,376,300 to 9,381,300 (5,000, about 1.09 days) | 17 | 53 | 70 | 70 |
| One year earlier | 7,680,000 to 7,682,000 (2,000, about 0.43 days) | 35 | 110 | 147 | 148 |
| Two years earlier | 6,000,000 to 6,002,000 (2,000) | 0 | 0 | 0 | 0 |

A cycle is a strongly connected component of size two or more in the graph of `ASSERT_CONCURRENT_SPEND` conditions; the coins counted are coins in the standard puzzle, bare or inside `cat_v2`. The last two columns compare the rule of the CHIP (a coin that is not an eligible spend adds no vertex and no edge) with the rejected alternative; they differ by one group over the three ranges.

CAT assets per block, over blocks with at least one tweak point:

| Range | Mean | Median | 95th percentile | Maximum |
|---|---|---|---|---|
| Recent | 0.45 | 0 | 2 | 9 |
| One year earlier | 1.29 | 1 | 4 | 11 |

A CAT wrap hash took 12.76 microseconds in the run over the recent range and 13.04 in the run over the range one year earlier (10<sup>6</sup> runs each).

## Survey of tweak points and scanning cost (2026-10-03)

Heights 9,361,300 to 9,381,300 (20,000 heights, 2026-09-29 to 2026-10-04, about 4.33 days), under the rules for XCH coins only.

| Quantity | Value |
|---|---|
| Transaction blocks | 7,283 (36.4% of heights) |
| Coin spends | 166,243, of which eligible 120,710 (72.6%) |
| Tweak points | 120,893, about 27,900 a day |
| Tweak points from multi-input groups | 183 (0.15%) |
| Blocks with at least one tweak point | 5,153 (70.8% of transaction blocks) |
| Tweak points per such block | mean 23.5, median 11, 95th percentile 61, maximum 3,907 |

Scanning cost per tweak point, from a sample of 4,000 points (median):

| Labels scanned for besides the change label | Candidates per point | Time per point | Time per day of chain | Time per year of chain |
|---|---|---|---|---|
| 0 | 2 | 0.86 ms | 24 s | 2.4 h |
| 10 | 12 | 2.87 ms | 80 s | 8.1 h |
| 100 | 102 | 21.1 ms | 589 s | 59.7 h |

Each row includes decoding the point with its subgroup check (0.10 ms) and the ECDH with SHA-256 (0.16 ms). With CAT coins eligible the recent range of the first survey had 3.8% more tweak points a day than under the rules for XCH only.
