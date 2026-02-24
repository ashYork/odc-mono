# NextGen ODC Experiment (2026 WIP)

Work-in-progress for the 2025 NextGen 7T ODC experiment.

## Contents

- **mono_code_v4** — Main experiment code (v4): timing config, calibration, passive/attention runs. See [mono_code_v4/README_v4.md](mono_code_v4/README_v4.md) for the full workflow.

## Quick start

1. Open MATLAB and `cd` into `mono_code_v4`.
2. Run `preExp` to configure timing, then `doExpCalibrate` for calibration, then `doExp` to run the experiment.
3. See [mono_code_v4/README_v4.md](mono_code_v4/README_v4.md) for details.

## Requirements

- MATLAB with Psychtoolbox (e.g. for display, triggers, timing).
