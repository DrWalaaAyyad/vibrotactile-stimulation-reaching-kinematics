# Effects of vibrotactile stimulation timing on upper-limb reaching kinematics in healthy adults

**Authors:** Walaa Ayyad, Alexandra Schmitz, Kevin Schmitz, and Mazen Al Borno.

This repository accompanies the manuscript on timing-dependent biceps and triceps vibrotactile stimulation during goal-directed reaching in healthy adults. It provides research-specific Python scripts, participant-coded trial-level outcomes, processed kinematic time series, stimulation-event timing, and IMU recordings to support inspection and reproduction of the reported analyses. The repository includes eight main and four supplementary reference figures. Official manuscript figures are supplied separately at submission; repository reference images may differ from the latest submission versions (including Figure 8).

> **Repository status:** Pre-submission research companion. The supplied trial metrics and saved contrasts support review of the analysis outputs. Final QC and public-data-sharing authorization must be confirmed before this package can be described as a fully validated release. See [Reproducibility and validation status](#reproducibility-and-validation-status) and [Data privacy and reuse](#data-privacy-and-reuse).

## Study datasets

All stimulation conditions in the retained trial roster use a 150-ms stimulation duration. The timing values below are nominal stimulation delays, not stimulation durations.

| Manuscript experiment | Conditions (nominal delays) | Participants | Kinematic trials |
| --- | --- | ---: | ---: |
| 1: Biceps | 250, 330, 480 ms | 9 | 539 |
| 2: Triceps | 100, 250, 330, 480 ms | 9 | 717 |
| 3: Validation | Baseline; biceps 100 and 330 ms; triceps 100 and 330 ms | 9 | 900 |
| Total | | 17 unique across all experiments | 2,156 |

Some participants took part in more than one experiment. The first two experiments together contain 13 unique participants. Experiment 3 uses separate biceps and triceps conditions, not simultaneous co-stimulation. The retained roster excludes 230-ms stimulation durations and simultaneous co-stimulation conditions.

**Numbering convention:** For compatibility with the original statistical analysis, `Data/3_Statistical_Analysis_Code/Reviewed_Run/Experiment_1` pools manuscript Experiments 1 and 2; `Reviewed_Run/Experiment_2` denotes manuscript Experiment 3. The processed OpenCap folders and the manuscript experiment field in the boundary tables use manuscript numbering. The legacy IMU folder `combined` denotes Experiment 3.

## Repository structure

```text
.
├── Code/
│   ├── 1_Residual_Filter_Selection/
│   ├── 2_Onset_Offset/
│   ├── 3_Statistical_Analysis_Code/
│   ├── 4_Extreme_Sensitivity_Analysis/
│   └── Figures_Generation/
├── Data/
│   ├── 1_Residual_Filter_Selection/
│   ├── 2_Onset_Offset/
│   ├── 3_Statistical_Analysis_Code/
│   ├── Figures_Generation/
│   │   └── IMULogs/
│   └── Processed_OpenCap/
│       ├── Experiment_1/
│       ├── Experiment_2/
│       └── Experiment_3/
├── Figures/
│   ├── Main_Figures/
│   └── Supplementary_Figures/
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

The code is research-specific, with portable input/output arguments where available. It is not a general-purpose validated segmentation or statistical software library.

## Installation

Use a dedicated Python 3 environment. From the repository root, install the Python dependencies:

```sh
python -m pip install -r requirements.txt
```

The dependency versions are minimum requirements from the prepared analysis package, not a lockfile of the exact historical environment. OpenSim is not required to analyze the supplied residual tables, trial metrics, or processed traces. The optional original-motion diagnostics require a compatible OpenSim Python API environment in addition to the packages in `requirements.txt`. The exact historical package versions have not been independently established.

Run the commands below from the repository root. Use new output directories when rerunning scripts. The `.gitignore` excludes generated outputs, not the supplied source data.

## 1. Residual filter selection

The residual analysis compares unfiltered and filtered 3D hand-position trajectories across 14 cutoff frequencies (2–15 Hz). The supplied residual tables support direct reproduction without raw OpenSim inputs:

```sh
python Code/1_Residual_Filter_Selection/reproduce_cutoff_estimates.py
```

Expected group-level regression cutoff estimates:

| Dataset | Selected trials | Participants | Cutoff estimate |
| --- | ---: | ---: | ---: |
| Experiments 1 and 2 pooled | 126 | 13 | 5.675089997328 Hz |
| Experiment 3 | 90 | 9 | 5.693224645594 Hz |

These estimates support the common 6-Hz cutoff. The archived residual calculation and raw-motion reruns on the study computer reproduced both group estimates to the displayed precision; individual residual values were not all compared.

The optional `residual_analysis.py` scripts in `Experiments_1_and_2/` and `Experiment_3/` document raw-motion calculations. The `final_filter_validation.py` script in `Experiment_3/` documents a 27-trial comparison of 6-Hz and 10-Hz filtering. These require original MOT files, matching scaled OpenSim models, and a local source manifest (not included). See the selected-trial rosters under `Data/1_Residual_Filter_Selection/`. For each residual run, use a CSV with `Subject,Condition,Trial,Selected_MOT,OpenSim_model`, matching the exact roster, and pass `--manifest` and `--out`; `--preflight` checks input paths. Keep original source manifests and diagnostic outputs outside the repository. The optional 27-trial validation has not been rerun. The included OpenSim diagnostic helpers default to 10 Hz and should not be mistaken for the final full-cohort 6-Hz preprocessing pipeline.

## 2. Movement segmentation and processed kinematics

`Data/Processed_OpenCap/` contains 2,156 processed combined kinematic CSV files. The original joint-coordinate trajectories were interpolated on a uniform grid and filtered with a second-order Butterworth low-pass filter (6 Hz), applied forward and backward. Each experiment's `trace_manifest.csv` identifies the trial and its relative trace path. Source-trace checksums were matched to the reviewed data before packaging.

`Data/2_Onset_Offset/` contains the reviewed onset/offset tables and three manual interval corrections. The supplied tables retain review/provenance flags and use consistent participant, condition and trial keys. The corrections are already reflected in the supplied boundary tables; do not apply them a second time.

The portable basic segmentation script searches for peak speed up to maximum shoulder flexion, avoids the initial 0.5 s where possible, and identifies threshold crossings at 10% of peak hand speed. For compatible trial CSVs organized by participant (columns `time`, `s_flex`, `hand_speed_m_s`), its usage is:

```sh
python Code/2_Onset_Offset/movement_segmentation.py --input-dir path/to/compatible_trial_folders --output generated_results/automatic_boundaries.csv
```

`apply_manual_corrections.py` accepts a compatible later-format boundary table and correction CSV (`--input`, `--corrections`, `--output`). It is not a direct continuation of the basic script's output. The basic segmentation code does not implement all later hold-phase, offset-extension and crossing-recovery rules. The later complete automatic segmentation implementation remains to be located. Consequently, reproduction of the statistical analyses begins from the supplied reviewed boundaries and trial metrics rather than claiming complete regeneration of every boundary from raw motion data.

The standalone `extract_kinematic_metrics.py` in Section 3 implements the 15 manuscript outcome formulas on a compatible processed trial CSV with specified onset and offset times. It does not reconstruct the full original batch source-matching and condition-order pipeline. Example usage:

```sh
python Code/3_Statistical_Analysis_Code/extract_kinematic_metrics.py --input path/to/trial.csv --onset 1.0 --offset 2.0 --output generated_results/example_metrics.csv
```

The example times are illustrative only; use the selected boundary values for the actual trial.

## 3. Statistical analysis

The reviewed input directories contain `01_all_trial_metrics_15.csv` (trial-level outcomes, experimental order covariates and QC metadata) and `23_order_contrasts.csv` (reference planned contrasts). The supplied analysis covers 15 outcomes across overall movement, acceleration and deceleration phases. Elbow and shoulder range-of-motion outcomes are not included.

Check input compatibility without fitting models:

```sh
python Code/3_Statistical_Analysis_Code/run_unified_full_analysis.py --verify-only
```

To run the analysis:

```sh
python Code/3_Statistical_Analysis_Code/run_unified_full_analysis.py
```

This entry point runs order-adjusted linear mixed-effects models, planned contrasts, participant directional consistency, leave-one-subject-out (LOSO) analysis, IQR sensitivity and supplementary extreme-trial analyses. Benjamini–Hochberg FDR correction retains the complete 12-contrast family per outcome for Experiments 1 and 2 pooled (180 reference contrast rows across 15 outcomes), and the eight-contrast family per outcome for Experiment 3 (120 reference rows). Do not remove nonsignificant comparisons before correction. The matched-muscle analysis for the original experiments uses the five shared participants. Outputs default to the module's `generated_results/` directory.

The 15-outcome package was scoped to the manuscript without rerunning the full statistical models. Reference estimates and P values are preserved from the reviewed analysis inputs. The manuscript's mentions of auxiliary continuous models and additional auxiliary LOSO sensitivity analyses require reconciliation with the reported results before release.

## 4. Extreme-trial sensitivity analysis

To run the supplementary sensitivity analyses separately from the primary LMMs:

```sh
python Code/4_Extreme_Sensitivity_Analysis/run_extreme_sensitivity.py --verify-only
python Code/4_Extreme_Sensitivity_Analysis/run_extreme_sensitivity.py
```

This entry point shares the numerical implementation and input data from Section 3. It evaluates extreme low peak speed for biceps (25th, 20th, 10th percentiles) and extreme slow reaching for triceps (75th, 80th, 90th percentiles). Logistic GEE accounts for participant clustering; GEE is not adjusted for condition order. The complete six-test FDR families and four-test participant-level permutation families are retained separately for the relevant muscle analyses. Participant-level bootstrap and permutation analyses use the original unified code and default 10,000 draws. The participant resampling order is preserved after coding IDs. The supplementary biceps results were checked against the manuscript at reported precision; the older standalone sensitivity script is excluded to avoid duplicate, inconsistent analyses.

## 5. Figure generation

Only scripts supporting the manuscript's computational figures are provided. Figures 6–8 and Supplementary Figures S1–S2 are experimental illustrations and are not generated by these scripts. `Figures/Main_Figures/` and `Figures/Supplementary_Figures/` contain eight main and four supplementary reference images, respectively. Reference copies may differ in resolution from original journal-submission exports. Generated figure outputs default to the ignored local `generated_results/` directory.

### Figures 2–5: kinematic outcomes

The scripts use the supplied trial metrics and saved planned contrasts without refitting models. Figures 2–5 were rendered successfully during preparation (150-dpi check; the scripts default to 600 dpi). The plotting defaults preserve the manuscript's nominal and FDR significance distinction.

```sh
python Code/Figures_Generation/Fig2_and_Fig4_Biceps.py --output-dir generated_results/Fig2_and_Fig4
python Code/Figures_Generation/Fig3_Triceps_Experiment2.py --output-dir generated_results/Fig3
python Code/Figures_Generation/Fig5_Triceps_Experiment3.py --output-dir generated_results/Fig5
```

### Figure 1: biceps timing

Uses the processed Experiment 1 traces, reviewed boundaries, updated 539-trial trace manifest, and recorded vibration timing table. Use recorded vibration times, not nominal stimulation delays.

```sh
python Code/Figures_Generation/Fig1_Biceps_Timing.py --trace-root Data/Processed_OpenCap/Experiment_1 --timing-csv Data/Figures_Generation/bicep_onset_offset_with_vibration.csv --output-dir generated_results/Fig1
```

The input identities and trace checksums were matched during staging. The assembled repository passed the Figure 1 input-only check: 539 reviewed speed profiles and 539 matched vibration timestamps. Full rendering with the assembled data has not been checked.

### Supplementary Figure S3: acceleration and stimulation timing

```sh
python Code/Figures_Generation/Supplementary_Fig_S3.py --data-root Data/Figures_Generation --out generated_results/Supplementary_Fig_S3
```

The IMU folder contains 99 paired event/readings sessions and 1,976 stimulated trial records. The original inclusion rules retain 1,973 usable trials: three Experiment 3 trials have insufficient signal coverage and remain excluded from the plotted curves. The participant-coded inputs were checked for equivalent relative timing and interpolated acceleration curves. Actual recording dates and times of day were replaced with synthetic timestamps while preserving within-trial intervals. These timestamps must not be interpreted as actual recording times.

### Supplementary Figure S4: example OpenCap–IMU alignment

The code is restricted to the manuscript example (subject1, biceps 250 ms, trial 4; displayed alignment shift 3.730 s). The IMU data and timing row are available, but the exact historical OpenCap speed trace has not yet been confirmed. The script expects the matching historical file under `Data/Figures_Generation/opencap_data/bicep/subject1/`, with the basename recorded in the biceps timing CSV. Do not silently substitute a different trace. Once the historical trace has been confirmed and placed at the expected path, use:

```sh
python Code/Figures_Generation/Supplementary_Fig_S4.py --data-root Data/Figures_Generation --timing-csv Data/Figures_Generation/bicep_onset_offset_with_vibration.csv --output generated_results/Supplementary_Fig_S4.tiff
```

## Reproducibility and validation status

The repository preserves the reviewed trial-level inputs and reference contrasts, rather than asserting that every upstream source and analysis step has been fully validated. The provenance metadata at `Data/3_Statistical_Analysis_Code/Reviewed_Run/00_REVIEWED_BOUNDARIES_QC_PENDING.json` records pending movement-boundary and source-provenance checks and identifies the supplied analysis as not yet authorized as a final validated run. The boundary tables currently retain 2,152 pending boundary-review flags and 906 pending provenance-review flags across 2,156 trials. These flags describe outstanding review status; they do not alone establish that a given movement boundary is erroneous.

The main limitations of this snapshot are:

- Reproduction of the statistical analyses starts from the supplied selected boundaries and trial-level metrics. The complete later automatic segmentation and original batch source-matching implementation are not included.
- The full 15-outcome model suite was not independently rerun when the package was assembled. Reference estimates and P values are supplied for comparison. The exact final manuscript-output version and the auxiliary analyses described in the manuscript must be reconciled with the archived results.
- Figure 1 input matching was checked; complete rendering with the assembled repository remains unverified. Figures 2–5 were rendered during preparation using saved contrasts.
- The optional 27-trial filter diagnostic has not been rerun, and the exact historical OpenCap speed trace for Supplementary Figure S4 remains unconfirmed.
- The historical software environment has not been reconstructed exactly; the stated dependencies represent minimum requirements.

The retained module status and provenance files provide additional detail. Reproducing numerical summaries does not by itself resolve pending validation or source-provenance checks.

## Data privacy and reuse

Participants are represented by consistent codes (`subject1`–`subject17`). Direct personal identifiers and the participant-name mapping are not intended to be included in the data package. A review of the current repository snapshot found coded participant fields and no direct identifiers in the checked CSV content and paths. The 2,156 processed OpenCap trial files contain numeric trajectories; the IMU event logs use synthetic clock times in place of actual recording dates and times, preserving relative intervals. Raw participant videos, original MOT files, session-specific scaled OpenSim models, and private source manifests are not supplied.

These data are **participant-coded (pseudonymized)**, not guaranteed to be irreversibly anonymous. Individual movement and sensor traces may carry residual re-identification risk. Public release and reuse must be consistent with institutional ethics approval, participant consent, and applicable data-sharing permissions. Do not attempt to re-identify participants. The scope of permission for unrestricted public release must be confirmed by the study team; file-level identifier screening does not establish that permission. The current snapshot review did not establish that prior Git commits are free of identifiers.

## Citation

Walaa Ayyad, Alexandra Schmitz, Kevin Schmitz, and Mazen Al Borno. *Effects of vibrotactile stimulation timing on upper-limb reaching kinematics in healthy adults.* Manuscript prepared for submission to Scientific Reports. DOI and publication details will be added when available.

## License

The `LICENSE` file specifies the MIT License for the original source code under `Code/`, subject to confirmation of the copyright holder(s) and authorization for public release. The MIT License does not cover the research datasets under `Data/`, participant recordings, or manuscript materials. Access to those materials does not itself grant permission to reuse or redistribute participant data; applicable institutional approvals, informed consent, and data-sharing conditions must be respected. Third-party materials remain subject to their applicable licenses.
