# Changelog

## v1.0.2 — 2026-12-25
No experiment was run for this release, and the service, load-generator and telemetry code is unchanged.
- **Withdrawn:** the 45-run extension added in v1.0.1 (row-lock replication, offered-rate sweep and two-replica check).
  Some runs already had a backlog before the fault, the warm-up was only 5 seconds, and the policy order was fixed. Its
  results should not be cited.
- **Withdrawn:** the detection-timing analysis. It did not check whether a signal was already present before the fault.
- Removed `experiments_2026-11-27/EXPANSION_RESULTS_2026-11-27.md`, `analysis/detection.py` and `paper/` (build files and
  figures of an earlier draft).
- Added `experiments_2026-11-27/WITHDRAWN.md`. The code of the withdrawn runs is kept as a record.
- Corrected `README.md` and `ARCHIVE_NOTES.md`: manuscript status, data availability, policy list and known gaps.
- Added notices to `openloop_rerun/README.md` and `openloop_rerun/RESULTS.md`.
- `analysis/fig_architecture.py` now writes its figure to `analysis/`.
- Updated `CITATION.cff`, `.zenodo.json` and `SHA256SUMS`.

## v1.0.1 — 2026-11-27
> **Withdrawn in v1.0.2.** The extension results described in this entry should not be cited. The word "verified" below is
> the original wording and no longer applies.

- Added `experiments_2026-11-27/` containing the 2-replica round-robin & max/mean telemetry-aggregation gateway extensions (`gw_src_extended/`), 4-shard experiment runner (`run_expansions_v2.sh`), and verified summary (`EXPANSION_RESULTS_2026-11-27.md`).
- Added `.zenodo.json`, `CHANGELOG.md`, `SHA256SUMS`, and updated `CITATION.cff` to `v1.0.1`.
- Preserved `v1.0.0` history and all original replication files.

## v1.0.0 — 2026-11-25
- Initial public archival release of the replication package.
