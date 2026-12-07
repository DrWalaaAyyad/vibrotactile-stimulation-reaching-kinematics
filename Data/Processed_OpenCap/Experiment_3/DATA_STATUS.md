# Experiment 3 processed OpenCap kinematics

Contains the 900 combined 3D kinematic time series (6 Hz) used for the reviewed statistical input dataset, mapped to the existing anonymous participant IDs. The archive uses manuscript numbering (Experiment 3); the statistical input directory Reviewed_Run/Experiment_2 uses historical numbering.

`trace_manifest.csv` joins to the statistical input on Subject, Condition, Trial; `trace_file` is relative to this directory. The SHA-256 of each unmodified trace matches the reviewed boundary table. All CSV columns are numerical. The original 6-Hz filtering and time series values are unchanged. Redundant separate hand-position and joint-kinematics exports, raw source paths, session IDs, logs and historical QC outputs are excluded.

Settings: second-order Butterworth low-pass per pass, forward/backward scipy.signal.filtfilt, no cutoff compensation, applied to uniform-grid OpenSim MOT joint trajectories. Hand position is the hand_r origin in ground coordinates.

The trace match is a file-identity and structural check, not new segmentation QC or model validation. Existing pending source QC status is not cleared. Release only after ethics/consent and privacy review; participant-coded movement traces may remain potentially identifying. No raw MOT files or OpenSim models are included.
