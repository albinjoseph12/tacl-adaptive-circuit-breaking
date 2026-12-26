# Archive notes

Corrected in v1.0.2. Earlier versions of this file described a larger local archive with raw results and a manuscript
folder. Those items are **not** in this repository or in its Zenodo record.

**Contents.** Gateway and downstream services (`services/`), fault injectors and telemetry logger (`telemetry/`), closed-loop
and open-loop load generators (`load/`), run scripts, and analysis scripts (`analysis/`).

**Not included.** `results/`, `results_openloop_rerun/`, all raw per-request logs and telemetry files, the derived tables,
and any manuscript.

**Open-loop campaign and clock correction (20 November 2026)**
- `openloop_rerun/` holds the driver, VM setup scripts, environment records, instrumented generator, checking script and notes
  of a 190-run open-loop campaign (5 repetitions).
- `open_loop_gen_instrumented.py` differs from `load/open_loop_gen.py` by the extra `sent_ts_ms` column.
- `analysis/analyze_openloop.py` was corrected so that each event window uses its own clock: the generator's clock for the
  flash crowd, and the server's clock for injected faults. Details are in `openloop_rerun/RESULTS.md`, section 1.

**Withdrawn material.** See the notice in `README.md` and `experiments_2026-11-27/WITHDRAWN.md`.
