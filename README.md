# TACL testbed — Telemetry-driven Adaptive Circuit breaking and Load shedding

TACL is a research prototype and benchmark testbed. A Java gateway polls runtime telemetry from a downstream service and
uses it to adjust a concurrency limit, per-route caps and a circuit breaker.

> **Withdrawal notice (2026-12-25).** Two items that were part of release v1.0.1 are withdrawn. Please do not cite them
> as findings.
>
> 1. **The 45-run extension of 27 November 2026** (row-lock replication, offered-rate sweep and two-replica check). A later
>    review found that some runs already had a backlog before the fault was injected. Every run used only a 5-second warm-up
>    at 150 req/s, and the policies always ran in the same order. All latency, goodput and "lower p99" figures from these
>    runs are withdrawn. See `experiments_2026-11-27/WITHDRAWN.md`.
> 2. **The detection-timing analysis** (`analysis/detection.py`, now removed). It recorded when each signal was first seen
>    after the fault, without checking whether the signal was already present before the fault. It does not measure how
>    early a fault is detected.
>
> The files remain in the v1.0.1 tag and in its Zenodo archive, which are kept as a historical record.

## Status

This repository holds research software for an unpublished manuscript by Albin Joseph and Ashbin Joseph. The manuscript is
not included here. It is a retrospective audit of telemetry from twelve earlier single-service TACL runs. It does not use the
withdrawn runs, and it does not claim that TACL outperforms a matched fixed limit or detects faults earlier.

Some code comments and notes refer to "the paper" or to section and table numbers. These refer to earlier unpublished
drafts, not to the current manuscript.

## What is in the repository

```
tacl-adaptive-circuit-breaking/
├── docker-compose.yml          PostgreSQL 16 + catalog-service + gateway + Locust + telemetry logger (CPU-pinned)
├── run_experiment.sh           one benchmark run, native mode
├── plan_campaign.py, run_campaign.sh           randomised closed-loop campaign (seed 20260907)
├── plan_campaign_ext.py, run_campaign_ext.sh   library comparators and ablations
├── full_matrix.sh, hang_matrix.sh, sweep.sh    earlier batch scripts
├── services/
│   ├── catalog-service/        downstream order service: embedded Tomcat 10.1 + HikariCP + PostgreSQL JDBC, /telemetry endpoint
│   ├── gateway/                Netty 4.1 + JDK asynchronous HttpClient, pluggable resilience policies
│   ├── lib/                    third-party runtime jars (one is missing, see "Known gaps")
│   └── build.sh                javac build (JDK 21)
├── seed/seed_db.py             synthetic `orders` table with 2,000,000 rows (deterministic, heavy-tailed)
├── load/                       closed-loop Locust workload, open-loop generator, warm-up, remote-run helper
├── telemetry/                  100 ms telemetry logger and fault injectors (row lock, GC storm, process hang)
├── analysis/                   scripts that turn raw run logs into tables and figures
├── openloop_rerun/             scripts, environment records and notes of a 190-run open-loop campaign (November 2026)
└── experiments_2026-11-27/     code of the WITHDRAWN 45-run extension, kept as a record
```

## Policies (first argument of `run_experiment.sh`)

| Name | Description |
|---|---|
| `none` | no protection (3 s call timeout only) |
| `static` | count-based sliding-window circuit breaker (window 100, minimum 20 calls, failure rate 50 %, slow-call rate 50 % at 1 s, 10 s open, 10 half-open probes) |
| `static-aggr` | same breaker with a 250 ms slow-call threshold and 5 s open time |
| `gradient` | latency-only adaptive concurrency limit written for this testbed, in the style of Netflix Gradient2 |
| `resilience4j` | circuit breaker from the Resilience4j 2.2.0 library with the same settings as `static` |
| `concurrency-limits` | `Gradient2Limit` from the Netflix concurrency-limits 0.5.4 library |
| `adaptive` | **TACL**: a pressure index from downstream telemetry drives an AIMD concurrency limit, route caps sized by arrival share, and the breaker threshold and recovery |

The pressure index is the maximum of five terms: worker-thread use, 0.9 × connection-pool use, connection waiters,
connection acquisition delay and recent garbage-collection pause time. The gateway smooths it with an exponentially
weighted moving average. A high value can therefore mean only that the connection pool is busy.

## Scenarios (second argument)

`spike` (500 users switch to a 0.1–0.3 s think time for 20 s), `lock` (a transaction holds row locks on the hot id range for
45 s), `gc` (allocation storm in the downstream JVM for 45 s), `hang` (the downstream JVM is stopped for 20 s) and `steady`
(no fault). Set `TOPOLOGY=split` to send reads to one service and writes to a second one that shares the database.

## Running

The native mode needs Linux (`taskset`), JDK 21, PostgreSQL 16, and Python 3.11 with locust, psycopg2, pandas and
matplotlib. The open-loop generator also needs httpx.

```
services/build.sh
python3 seed/seed_db.py
./run_experiment.sh adaptive lock 1      # one run: policy, scenario, repetition
./plan_campaign.py && ./run_campaign.sh  # randomised closed-loop campaign
python3 analysis/validate_runs.py        # flags broken runs and checks for drift
python3 analysis/analyze.py
python3 analysis/extended.py
```

For Docker, see the header of `docker-compose.yml`. The scripts write results to `results/`, which is not tracked by git.
The scripts restore the database before every run (extra rows deleted, then `VACUUM ANALYZE`).

## Known gaps

* `services/lib/` does not contain `tomcat10-embed-core-10.1.55.jar`, which `services/build.sh` lists and
  `CatalogService.java` needs. Add that jar before you build.
* `openloop_rerun/independent_check_analyze_rerun.py` reads a local folder of the author and imports a helper from `paper/`,
  which was removed in v1.0.2. It is kept as a record and does not run from this repository.

## Data availability

This repository and its Zenodo record contain code, configuration, scripts and notes. They do **not** contain the raw
request logs or telemetry of the closed-loop or open-loop campaigns, so results cannot be recomputed from them alone.

Zenodo archives:

* all versions: https://doi.org/10.5281/zenodo.24614372
* v1.0.2, current release (this version): https://doi.org/10.5281/zenodo.25645180
* v1.0.1, historical snapshot that still contains the withdrawn material: https://doi.org/10.5281/zenodo.24614373

These DOIs identify the software. They do not identify the current manuscript or its data.

## How to cite

To cite the software, use `CITATION.cff` (GitHub's "Cite this repository" button) and name the version you used.

## License

The code written for this project is under the MIT License (see `LICENSE`). The jars in `services/lib/` are third-party
software under their own licences.
