# IMU input data for Supplementary Figures S3 and S4

Contains 99 paired readings/event sessions and 1,976 stimulated trial event records matching the final reviewed trial roster. Excluded 230-ms-duration sessions, simultaneous co-stimulation, and non-roster trials. Retained three roster trials with insufficient coverage; S3 excludes them using the original rules. No imputation.

Participant pseudonyms already match the statistical input roster. Original recording dates and clock times were removed: each trial's detection time is represented within the synthetic second 12:00:00 (retaining the original fractional second), and all Python reading and event timestamps in that trial are translated by the same offset at millisecond precision. These are not actual times of day. Original within-trial intervals, accelerometer/gyroscope values, Arduino timestamps, and recorded duration/latency values are retained. Session file names use synthetic session suffixes. No cross-trial absolute clock reconstruction is supported.

Input-level comparison using the existing S3 code confirmed the same 1,973 included trial identities, participant coverage, group delays, durations and interpolated acceleration curves (floating-point tolerance). S4's exact IMU example matches its original relative time and gyroscope signal and the recorded shift (3.730 s); the OpenCap trace remains necessary to render S4. No statistical models rerun. This does not establish clinical/source-data QC clearance. Confirm ethics and consent permissions before public deposition of these pseudonymized human sensor signals.

From the repository root:

```
python Code/Figures_Generation/Supplementary_Fig_S3.py --data-root Data/Figures_Generation
```

S4 additionally requires its original processed OpenCap speed trace in `Data/Figures_Generation/opencap_data/bicep/subject1/`.
