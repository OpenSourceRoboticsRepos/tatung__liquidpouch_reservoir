# CLAUDE.md

Guidance for working with this repository.

## What it is
Material of "Modeling The States of Liquid Phase Change Pouch Actuators by Reservoir Computing" (IROS 2025).
- `README.md`: the method as a Python script. It uses the separate package PhysRes
  (https://github.com/KawaharaLab/PhysRes) and an OptiTrack array on Google Drive (login needed in December 2026).
- `thermal_camera/THERMAL_MLX90640/`: Arduino firmware (M5StickC, MLX90640 thermal camera).
- Branches `dev` and `serial_log_separate_file`: `pouch_heater/` (heating cycles) and `log_serial/` (PC logger).

## Build and run
    docker build -t osrr/tatung__liquidpouch_reservoir:demo .
    docker run --rm osrr/tatung__liquidpouch_reservoir:demo
CPU only, about one minute. `DATA=<file.npy>` uses the real array; `STEPS` and `SEED` set the synthetic one.

## Method
Each experiment is one row (time steps x 15 coordinates, column order). The input is the row without its last half
coordinate, the target is the row shifted by half the time steps. PhysRes makes 1000 states per row; the linear
readout is a pseudo-inverse (closed form, no gradient training).

## Docker section
- `Dockerfile`: Python 3.10, pinned packages, PhysRes at 15018e9, user `demo`.
- `docker/demo/run_demo.bash`: PhysRes NARMA10 example, then the README script; prints `[demo] RESULT`.
- `docker/demo/run_readme.py`: extracts the README code and runs it verbatim, then compares with a baseline.
- `docker/demo/make_synthetic.py`: SYNTHETIC data. Its numbers are not results of the paper.
