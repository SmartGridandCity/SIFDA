# SIFDA: Distributed Swarm Integrity Failure Detection Based on Multivariate Polynomial Functions

> **Artifact status:** The executable artifact described here is a deterministic, single-host Python simulator and a set of toy experiments—not a deployed distributed system or a complete implementation of the multivariate-polynomial protocol described in the paper. The notebook describes its executable artifact as an additive finite-field vector simulator. The notebook and its saved outputs are the source for the experiment descriptions and filenames below.

## Overview

SIFDA is presented as an epoch-based integrity-failure detection scheme for ordered shared-register updates. This repository README documents the supplied master notebook (`sifda_master_notebook_v7.ipynb`) and its saved execution outputs. The simulator's historical core adds vectors in \(\mathbb F_p^k\). A separate toy block demonstrates univariate polynomial arithmetic and a matched additive baseline. Neither artifact should be mistaken for a faithful implementation of the paper's multivariate polynomial protocol.

The model uses a **trusted local write gate**: it checks the expected writer/step/version and contribution, compare-and-swap (CAS) state, and an HMAC-SHA-256 transition tag, then commits atomically. Detection and alerting are in scope; recovery, participant exclusion, re-keying, and consensus are not.

## Scope and limitations

- **Single host, local Python:** There is no network, distributed register, deployed CRDT, or native C++ execution in these experiments. Local timings are host-side Python or primitive timings, not end-to-end protocol/network latency.
- **Trusted write gate assumption:** The modeled gate, its keys, and sealed expected contributions are trusted. Gate compromise and a gate-free deployment are not evaluated by the protected-model tests. CAS+MAC behavior is a simulator assumption, not a guarantee of a deployed service.
- **Detection, not recovery:** Alerts/rejections do not themselves diagnose cause, exclude a participant, restore state, or re-key.
- **Polynomial construction:** The toy polynomial code is not a security proof. The multivariate construction from the paper is not implemented, and the construction is not evaluated for secrecy or liveness. Interpolation and toy threshold results must not be generalized to protocol security.
- **E2:** The lognormal delays are synthetic and uncalibrated. The separate T5 measurements are local single-operation HMAC timings; they are not message or network delays. The iid timeout model does not establish an operational false-positive rate.
- **E3:** Measures only a local Python vector-assembly loop. It does not establish universal complexity or protocol-cycle performance.
- **E4:** Ed25519/HMAC and SHA-256/HMAC microbenchmarks are local primitive workloads. PBFT is a simplified analytic message-count model, not an implementation. **No same-hardware PBFT, aggregate-signature, or threshold-signature protocol benchmark** was run; BLS/Schnorr, threshold signatures, and PVSS are qualitative/model comparisons only.
- **E5:** Measures local Python software wake-ups/scheduling. `Event` and `Condition` are not hardware interrupts; results do not measure interrupt-driven register access.
- **C++ prototype:** Its parameters were not recovered from the supplied materials. The simulator's parameters are not historical prototype settings.
- No post-quantum or general security claim is made.

## Repository layout (proposed)

The notebook exports to `tables/`, `figures/`, and `logs/` beneath the output root. This layout is a proposal for organizing those exports in a repository; filenames reflect notebook export names, not a claim that every file is already checked in.

```text
SIFDA/
├── README.md
├── sifda_master_notebook_v7.ipynb
├── tables/                         # CSVs, JSON run results, and parameter records
├── figures/                        # PNG figures
└── logs/                            # execution manifests and toy-experiment metadata
```

In Colab the notebook uses this exact root:

```text
/content/drive/MyDrive/Colab Notebooks/SIFDA/
```

It creates/uses `tables/`, `figures/`, and `logs/` under that root. The T1–T7 test exports are written to the root itself (`DRIVE_ROOT`) rather than to `tables/`.

### Notebook-exported artifacts

**Core E1–E5 and run records**

- `tables/`: `E1_alert_trajectory.csv`, `E1_fault_summary.csv`, `E1_fault_trials.csv`, `E1_parameter_robustness.csv`; `E2_empirical_vs_eq14_model.csv`, `E2_false_positive_vs_delta.csv`, `E2_simulated_latency_samples.csv`; `E3_cycle_timings.csv`, `E3_loglog_fit.json`, `E3_scaling_percentiles.csv`; `E4_PBFT_model.csv`, `E4_analytic_message_count.csv`, `E4_baseline_summary.csv`, `E4_family_comparison.csv`, `E4_local_baselines.csv`, `E4_primitive_microbench.csv`, `E4_qualitative_comparison.csv`; `E5_meta.json`, `E5_scaling_sweep.csv`, `E5_sync_comparison.csv`, `E5_sync_multiprocess.csv`; `SIM_PARAMS.csv`, `params_run.json`, `run_results.json`, `final_test_summary.csv`, `reviewer_traceability.csv`, `pdf_notebook_audit.csv`, `bible_algorithms.csv`, `bible_references.csv`, `bible_textes.csv`, `comparison_qualitative_v6.csv`, `written_files_log.json`.
- `figures/`: `E1_alert_trajectory.png`, `E2_false_positive_vs_delta.png`, `E3_cycle_time_boxplot.png`, `polynomial_recovery_v6.png`.
- `logs/`: `run_manifest.json`, `polynomial_mitigation_v6.json`, `code_availability_v6.txt`, `section_8_text_v6.md`.
- Polynomial toy exports in `tables/`: `polynomial_mitigation_v6.csv`, `polynomial_mitigation_summary_v6.csv`, `polynomial_tests_v6.csv`.

**Additional T1–T7 exports** (notebook root / `DRIVE_ROOT`):

`T1_final_comparison_failure.csv`; `T2_stalled_verifier.csv`; `T3_omitted_share.csv`; `T4_reproducibility_metadata.json`; `T5_local_hmac_raw.csv`, `T5_local_hmac_summary.json`, `T5_local_hmac_fpr_curve.csv`, `T5_local_hmac_fpr.png`; `T6_E1_elapsed_trials.csv`, `T6_E1_elapsed_percentiles.csv`; `T7_additive_baseline_trials.csv`, `T7_additive_baseline_summary.csv`, `T7_side_by_side_summary.csv`; `T_final_new_test_summary.csv`.

The notebook's output log reports 35 files in `tables/` for its core export run; `figures/`, `logs/`, and T1–T7 root-level exports are separate. Some files are written or refreshed in later cells; rerun the notebook to regenerate them. The supplied file is named `sifda_master_notebook_v7.ipynb`, but several embedded headings, comments, and metadata strings still say “v6”; this README uses the supplied v7 filename without implying that all internal version labels were updated.

## Requirements and recorded environment

The notebook setup **does not install packages** and records observed versions rather than pinning them. The saved run manifest reports:

| Component | Recorded value |
|---|---|
| Python | CPython 3.13.18 (GCC 13.3.0) |
| Platform | Linux 6.6.159+, x86_64, glibc 2.39 |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| Matplotlib | 3.10.0 |
| cryptography | 51.0.0 (optional; used if Ed25519 is available) |
| nbformat | 5.11.1 (version recorded by setup) |

The core imported third-party packages are NumPy, pandas, and Matplotlib; the E4 Ed25519 run conditionally imports `cryptography`. The notebook also uses the Colab Drive mount and IPython display in notebook cells. Standard-library imports include `hashlib`, `hmac`, `json`, `random`, `time`, `statistics`, `threading`, `multiprocessing`, `platform`, `pathlib`, and `concurrent.futures`. SciPy is described as optional in the notebook's setup notes and is not installed by the notebook. No `pip install` commands are present.

The run manifest does not report a CPU model or processor. The paper PDF describes a two-processor Linux/Intel Xeon host for its reported evaluation context, but the v7 notebook manifest itself says the machine and processor are “not reported”; do not attribute the PDF's host description to every v7/T1–T7 measurement. RAM and an exact CPU model are not recorded in the supplied execution metadata.

## Quick start

### Google Colab (notebook's intended path)

1. Open `sifda_master_notebook_v7.ipynb` in Colab.
2. Ensure the required packages listed above are available. The notebook does not install them.
3. Run the Drive-mount cell and authorize access. The setup cell requires `/content/drive/MyDrive/Colab Notebooks/SIFDA` to exist after mounting; it creates `tables/`, `figures/`, and `logs/` below it.
4. Run notebook cells in order. The setup records the environment/configuration and fixes BLAS-related thread environment variables to `1`.

The notebook's export code is Colab/Drive-oriented; do not assume it runs unchanged as a standalone local script.

### Local Python (adaptation required)

Use Python 3.13.18 and the recorded package versions above as a reproduction reference, not as pinned requirements. Install/prepare NumPy, pandas, and Matplotlib; install `cryptography` if you want the optional Ed25519 branch. Open the notebook in Jupyter and skip/adapt the `google.colab` Drive-mount cell and the hard-coded Drive output root for your local environment before running subsequent cells. Keep the same `tables/`, `figures/`, and `logs/` separation. This local adaptation changes the output destination; the supplied notebook does not document or validate a standalone command-line runner.

## Experiments and outputs

| Experiment | What it does | Principal output files | What it does **not** show |
|---|---|---|---|
| **E1 — fault injection** | Four deterministic scenarios: missing data, tampering, replay, and out-of-order write; 30 seeds per scenario (120 trials). Missing data times out; the gate rejects tampering/replay/order violations. Alert steps are logical steps. | `E1_fault_trials.csv`, `E1_fault_summary.csv`, `E1_alert_trajectory.csv`, `E1_parameter_robustness.csv`, `E1_alert_trajectory.png` | No field reliability or deployment detection-rate estimate; no measured detection latency in the base E1 trajectory. T6 separately records local simulator elapsed time. |
| **E2 — synthetic timeout model** | 1,600 seeded lognormal synthetic delays (median 2.0 ms, sigma 0.5); compares resampled cycle timeouts and an iid model across configured Δ and N values. Parameters are explicitly illustrative and marked for verification against the PDF exports. | `E2_simulated_latency_samples.csv`, `E2_false_positive_vs_delta.csv`, `E2_empirical_vs_eq14_model.csv`, `E2_false_positive_vs_delta.png` | Not measured/network delays, calibrated distributions, or operational false-positive rates. |
| **E3 — vector-loop timings** | Local Python modular vector-sum loop; 30 repetitions per configuration. N sweep `{4, 8, 16, 32, 48, 64}` at `k=4`; k sweep `{1, 2, 4, 8, 16}` at `N=16`. Six N levels, five k levels, 330 timings total. | `E3_cycle_timings.csv`, `E3_scaling_percentiles.csv`, `E3_loglog_fit.json`, `E3_cycle_time_boxplot.png` | Not a protocol-cycle, C++ implementation, network, or universal asymptotic measurement. |
| **E4 — local baselines and comparison** | At `N={4,16,64}`, 12 repetitions of per-writer HMAC-SHA256 and (if available) individual Ed25519 sign+verify; local SHA-256/HMAC microbenchmark; qualitative family comparison and simplified PBFT full-mesh count model. | `E4_local_baselines.csv`, `E4_baseline_summary.csv`, `E4_primitive_microbench.csv`, `E4_analytic_message_count.csv`, `E4_PBFT_model.csv`, `E4_family_comparison.csv`, `E4_qualitative_comparison.csv` | Not a like-for-like protocol comparison or PBFT/BLS/Schnorr/threshold/PVSS implementation benchmark. |
| **E5 — synchronization** | Local thread and multiprocessing wake-up comparisons (busy wait, poll/sleep, Event, Condition, busy-wait/yield), plus a thread wake-all scaling analogue. Saved configuration uses seed `20261126`, 200 thread repetitions per mode, 120 process repetitions per mode, 30 scaling repetitions per k, and 2,000 bootstrap resamples. | `E5_sync_comparison.csv`, `E5_sync_multiprocess.csv`, `E5_scaling_sweep.csv`, `E5_meta.json` | Not interrupt-driven access, distributed-memory synchronization, protocol latency, or network behavior. |
| **Polynomial toy / matched baseline** | Empirical univariate polynomial-sharing toy over `p=2,147,483,647`: degrees 1–10, thresholds `t=2..d+1`, 80 trials per pair; toy consistency/replay checks. T7 matches an additive baseline on 55 `(degree, threshold)` pairs, 80 trials, and 0–2 corrupted shares. | `polynomial_mitigation_v6.csv`, `polynomial_mitigation_summary_v6.csv`, `polynomial_tests_v6.csv`, `polynomial_recovery_v6.png`, `T7_additive_baseline_trials.csv`, `T7_additive_baseline_summary.csv`, `T7_side_by_side_summary.csv` | No secrecy/liveness proof or full paper-protocol test. Replay contrast reflects a duplicate validator included in the polynomial path and absent in the bare additive baseline, not an intrinsic polynomial advantage. |
| **T1–T7 reviewer tests** | T1 final-value fixture comparison; T2 local stalled-verifier scheduling; T3 omissions and known-target substitution; T4 provenance; T5 local HMAC timing/tail model; T6 elapsed-time rerun of four E1 faults; T7 matched additive-baseline comparison. | The T1–T7 root-level filenames listed above. | These tests do not establish deployed attacks, general security, real-time/distributed progress, or native implementation results. T1 bypasses the expected-contribution gate and does not verify HMAC authenticity. |

## Reproducibility and parameters

- **Base seed:** `20261110`. The setup seeds Python `random` and NumPy. `derive_seed` derives stable sub-seeds from SHA-256 over a JSON-encoded base seed, domain, and indices (first 8 digest bytes, unsigned big-endian). Specific experiment cells also use explicit seed expressions; E5 uses `20261126`, and the polynomial toy derives its own seed from the master seed and label `poly_v6`.
- **E1/T1/T3/T6 seeds:** Main E1 uses offsets 0–29 from the base seed (effective values 20261110–20261139); T1, T3, and T6 also explicitly use this literal range where specified.
- **Vector simulator:** `p = 2^61 - 1 = 2305843009213693951`, reference `N=8`, `k=4`; `N` levels `{4,8,16,32,48,64}`; `k` levels `{1,2,4,8,16}`; E4 `N` levels `{4,16,64}`. `H=SHA-256`; MAC is HMAC-SHA-256; configured key length is 32 bytes (256 bits). `Δ=0.050` seconds on a local monotonic clock. The gate's illustrative key material is generated within the simulation; this is not recovered C++ key provisioning.
- **E1/E3/E4 setup:** 30 E1 seeds per scenario; E3 30 repetitions per configuration and 500 bootstrap resamples for its fit; E4 12 repetitions per N. E2 has 1,600 synthetic samples and 500 bootstrap repetitions; its lognormal parameters are illustrative, with status “absent from PDF reference exports.”
- **Polynomial toy:** field modulus `2,147,483,647`, 80 repetitions, degrees 1–10, thresholds 2 through `d+1`; it is a separate toy from the vector simulator's field/modulus.
- **T5/T7:** T5 uses 1,600 local HMAC-SHA256 samples and seed `20261110`. T7 uses 55 degree-threshold pairs, 80 trials per pair, and corruption counts `{0,1,2}`.
- **Timing convention:** N ordered writes/steps followed by local parallel verification; the rejected alternative is a blocking 2N-step convention. Monotonic durations are used for timeouts; timing operations use `perf_counter_ns`.
- **Runtime/hardware:** The saved manifest reports CPython 3.13.18 and Linux 6.6.159+ x86_64/glibc 2.39; it leaves machine/processor unreported. Environment package versions are recorded, not pinned. The T4 metadata has no notebook hash and says the executing notebook file could not be located; it provides no commit ID (`not supplied; not inferred`).

## Citation

TODO: Add the verified bibliographic citation for the paper (authors, title, venue, year, pages/DOI) and confirm the relevant reference metadata before publication. The supplied materials do not establish a verified citation string for this repository.

## Repository and author metadata TODOs

- Repository URL: `https://github.com/SmartGridandCity/SIFDA` (provided target repository; verify availability/content before release).
- Zenodo DOI: **TODO — authors to create and add**.
- Author contact: **TODO — authors to provide**.
- License: **TODO — authors to choose and add**. No license is inferred here.

## Source discrepancy to resolve

The supplied PDF reports a different E3 fit and timing summary from the saved outputs of the v7 notebook. The notebook cell 24 fit is slope **0.918085** (95% bootstrap interval **[0.905740, 0.926991]**, intercept **−5.214637**, `R²=0.999390`); its p50 at `N=4` is **0.019977 ms** and at `N=64` is **0.255734 ms**. The supplied PDF instead reports slope **0.7608** (95% interval **[0.7525, 0.7648]**, intercept **−4.9295**, `R²=0.9973`) and medians **0.020286 ms** and **0.164585 ms**. These cannot be silently combined: this README records the v7 notebook values as the experiment artifact and flags the manuscript/PDF values for reconciliation.
