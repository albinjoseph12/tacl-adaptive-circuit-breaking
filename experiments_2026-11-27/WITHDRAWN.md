# Withdrawn: 45-run extension of 27 November 2026

Notice posted 2026-12-25.

The results of the experiments run with the code in this folder are **withdrawn**. This covers all 45 runs:

- the row-lock replication (15 runs),
- the offered-rate sweep from 200 to 1,200 req/s (12 runs), and
- the two-replica check with a GC storm or row locks (18 runs).

**Why.** A review after release found problems in how the runs were carried out:

- Some runs already had a backlog before the fault was injected.
- Each run had only a 5-second warm-up at 150 req/s before the measured load.
- The policies always ran in the same order, so a start-up or order effect cannot be separated from a policy effect.
- The sweep had only one run per rate and policy.

**What this means.** Do not cite any goodput, latency, rejection or "lower p99" figure from these runs. The summary file
`EXPANSION_RESULTS_2026-11-27.md` was removed in v1.0.2. It can still be seen in the v1.0.1 tag and in the Zenodo archive
https://doi.org/10.5281/zenodo.24614373, which are kept as a historical record. The current unpublished manuscript does not
use these runs.

The code (`run_expansions_v2.sh` and `gw_src_extended/`) is kept so that readers can see what was run. The runs have not been
repeated.
