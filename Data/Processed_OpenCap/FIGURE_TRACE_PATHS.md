# Figure 1 input paths

Replace the earlier `Data/Figures_Generation/fig1_trace_manifest.csv` with the copy in this package. From the repository root run:

```
python Code/Figures_Generation/Fig1_Biceps_Timing.py --trace-root Data/Processed_OpenCap/Experiment_1 --timing-csv Data/Figures_Generation/bicep_onset_offset_with_vibration.csv
```

Supplementary Figure S4 currently expects a legacy OpenCap path. The exact historical speed trace used by that figure has not been confirmed to be byte-identical to the reviewed 6-Hz trace; do not silently substitute it.
