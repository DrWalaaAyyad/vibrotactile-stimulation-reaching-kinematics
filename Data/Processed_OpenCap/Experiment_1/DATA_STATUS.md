# Experiment 1 processed OpenCap kinematics

Contains 539 combined 3D kinematic time series (6 Hz) used in the reviewed analysis. Manuscript numbering is used; the statistical inputs pool manuscript Experiments 1 and 2 under legacy Experiment_1.

Join `trace_manifest.csv` on Subject, Condition, Trial. `trace_file` is relative to this directory. All original CSV bytes and SHA-256 hashes match the reviewed boundary dataset. All trace columns are numeric. No source paths, session IDs, separate duplicate exports, or historical QC reports are included.

Settings: second-order Butterworth per pass, forward/backward scipy.signal.filtfilt, no cutoff compensation, uniform-grid OpenSim coordinate trajectories; hand position is hand_r origin in ground coordinates.

This verifies file identity, not segmentation or source QC clearance. Participant-coded movement data may remain potentially identifying. Release only subject to ethics/consent and privacy review. Raw MOT files and OpenSim models are not included.
