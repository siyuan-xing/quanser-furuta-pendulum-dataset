# Quanser Furuta Pendulum Dataset

Experimental data from a Quanser QUBE-Servo 3 rotary pendulum. The motor arm was driven with sine, square, random, and impulse voltage inputs while the arm and pendulum angles were recorded at 1 kHz. The runs include small swings, large swings, and the pendulum going fully over the top.

![Pendulum phase portrait, all runs](figures/pendulum_phase_portrait_all.png)

## Overview

| Item | Details |
|---|---|
| System | Quanser QUBE-Servo 3 with rotary pendulum (Furuta pendulum) |
| Runs | 59 accepted (71 collected) |
| Run length | 20 s per run: 10 s input, 10 s settling at 0 V |
| Sample rate | 1 kHz |
| Inputs | Sine (17), square (15), random (15), impulse (12) |
| Format | Processed: CSV. Raw: MATLAB `.mat` |
| Collected | November 19, 2026 |

## Variables

| Symbol | Column | Description | Units |
|---|---|---|---|
| θ | `theta_rad` | Arm angle | rad |
| φ | `phi_rad` | Pendulum angle | rad |
| θ̇ | `theta_dot_rad_s` | Arm velocity | rad/s |
| φ̇ | `phi_dot_rad_s` | Pendulum velocity | rad/s |
| V | `V_volts` | Motor voltage command | V |
| t | `t_s` | Time from the start of the input | s |

- **φ is not wrapped.** φ = 0 is hanging down. Each full turn adds or subtracts 2π, so 0, ±2π, ±4π, ... all mean hanging down.
- **θ = 0** is the arm's zero mark. Positive voltage gives positive θ.
- The pendulum angle was called **α** during development. That name still shows up in some raw file fields.
- Velocities are not measured. They are calculated from the encoder angles (finite difference + 10 Hz low-pass filter).

## How a Run Works

Each run on the QUBE is 28 s. The processed files keep the last 20 s.

| Raw time | Processed time | Phase | What happens |
|---|---|---|---|
| 0–8 s | (removed) | Reset | A PID controller returns the arm to zero and holds it while the pendulum settles |
| 8–18 s | 0–10 s | Input | The input voltage is applied |
| 18–28 s | 10–20 s | Settling | Voltage is 0 and the system comes to rest |

Every processed run starts with the arm at zero and the pendulum hanging still.

## Inputs

| Input | Runs | Settings |
|---|---|---|
| Sine | 17 | 1.75–2.5 Hz at 1–3 V, 3 V at 3 and 4 Hz, 4 V at 1.75 Hz (×3, over the top) |
| Square | 15 | 1.75–2.5 Hz at 0.75–1.75 V, 2 V at 1.75 Hz (×3, over the top) |
| Random | 15 | Random voltage between −1 and 1 V, new value every 0.05 s, seeds 1–15 |
| Impulse | 12 | One pulse at t = 1 s: 10 or 15 V, 10, 20, or 30 ms wide, each done twice |

## Folders

```
data/
├── processed/                ← one CSV per accepted run (start here)
│   ├── sine/  square/  random/  impulse/
├── raw/                      ← one .mat per collected run, as recorded
│   ├── sine/  square/  random/  impulse/
├── run_index.csv             ← settings for every run
├── run_quality_report.csv    ← quality check results for every run
└── splits.csv                ← train / validation / test runs
figures/                      ← phase portraits and an example run
code/                         ← MATLAB/Simulink code
```

Files are named `run_XXXX_<input>`. The run number is the same across every folder and table.

## Files

### Processed CSVs
`data/processed/<input>/run_XXXX_<input>.csv`

- One file per accepted run
- 20001 rows (0–20 s at 1 ms)
- Columns: `t_s, theta_rad, phi_rad, theta_dot_rad_s, phi_dot_rad_s, V_volts`

### run_index.csv
Settings for all 71 collected runs.

| Column | Description |
|---|---|
| `run_id` | Run number |
| `category` | Input type |
| `V_amp` | Amplitude (V). Impulse: pulse height |
| `freq_in` | Sine/square: frequency (Hz). Random: how often the value changes (Hz). Impulse: not used |
| `seed` | Random runs: random seed. Others: not used |
| `pulse_width` | Impulse runs: pulse width (s). Others: not used |
| `T_input`, `T_settle` | Input and settling time (s) |
| `Ts` | Sample time (s) |
| `fc` | Velocity filter cutoff (Hz) |
| `phi_end_deg` | Pendulum angle at the end of the run (deg) |
| `date` | When the run was recorded |

### run_quality_report.csv
Quality check results for all 71 runs. This decides which runs are kept. Checks are 1 = pass, 0 = fail.

| Column | Description |
|---|---|
| `max_arm_deg` | Largest arm angle (deg) |
| `max_pend_deg` | Largest pendulum swing from its starting point (deg). Over 180 = went over the top |
| `rotations` | Net full turns of the pendulum |
| `went_over` | 1 if the pendulum went over the top |
| `..._ok` | Result of each check (see [Quality Checks](#quality-checks)) |
| `start_speed`, `end_speed` | Largest speed at the start and end (rad/s) |
| `qc_status` | `accepted` or `rejected` |
| `qc_reason` | Why the run was rejected |

### splits.csv
Which accepted runs are for training, validation, and testing. Includes the file path to each run.

### Raw .mat files
`data/raw/<input>/run_XXXX_<input>.mat`, one per collected run. Each file has a struct called `data`.

| Field | Description |
|---|---|
| `data.time` | Time (0–28 s) |
| `data.signals.values` | Columns: θ, φ, V, θ̇, φ̇ |
| `data.settings` | Settings for the run |
| `data.arm_offset_rad` | Arm angle at the start of the run (rad) |
| `data.alpha_end_deg` | Pendulum angle at the end (deg), old name |
| `data.status`, `data.reason` | Collection-day check only. Use `run_quality_report.csv` instead |

Differences from the processed files:
- Raw includes the 0–8 s reset.
- θ and θ̇ have the opposite sign.
- θ is measured from where the arm started. True angle = −θ + `arm_offset_rad`.

## Quality Checks

A run is accepted only if it passes all 7 checks.

| Check | Passes if |
|---|---|
| Complete | The run finished |
| No missing data | No NaN or Inf values |
| Arm in range | Arm stayed under 130° |
| No saturation | Voltage stayed within ±15 V |
| Input applied | Voltage reached at least 0.5 V during the input |
| Starts at rest | Arm within 5° of zero and speeds under 0.5 rad/s before the input |
| Ends at rest | Speeds under 0.5 rad/s in the last 1 s |

**Result: 59 accepted, 12 rejected.** Runs 0048–0059 (impulse) were rejected because the pulse never reached the motor. They were rerun as runs 0060–0071.

## Splits

| Split | Train | Validation | Test |
|---|---|---|---|
| Runs | 42 | 8 | 9 |

Each input type is split about 70 / 15 / 15. Two over-the-top runs (0016, 0031) are in the test set.

## Figures

| Pendulum | Arm |
|---|---|
| ![](figures/pendulum_phase_portrait_all.png) | ![](figures/arm_phase_portrait_all.png) |
| ![](figures/pendulum_phase_portrait_sine.png) | ![](figures/arm_phase_portrait_sine.png) |
| ![](figures/pendulum_phase_portrait_square.png) | ![](figures/arm_phase_portrait_square.png) |
| ![](figures/pendulum_phase_portrait_random.png) | ![](figures/arm_phase_portrait_random.png) |
| ![](figures/pendulum_phase_portrait_impulse.png) | ![](figures/arm_phase_portrait_impulse.png) |

Example run (run_0031, square 2 V at 1.75 Hz):

![](figures/example_run_voltage.png)

![](figures/example_run_pendulum_angle.png)

![](figures/example_run_arm_angle.png)

## Notes

- The pendulum passes through upright but is never held there.
- The arm's zero drifted about 15° over the session. Each run is still consistent, and arm angle does not affect the pendulum dynamics.
- The smallest velocity step is about 0.19 rad/s due to encoder resolution.
- Voltage is the command sent to the motor, not a measured value.
- All data is from one QUBE in one session.

## Code

The MATLAB/Simulink code will be added to `code/`.

| File | Description |
|---|---|
| `qube_pendulum_model.slx` | Simulink model |
| `build_run_list.m` | Makes the list of runs |
| `collect_runs.m` | Runs everything on the QUBE and saves raw data |
| `process_runs.m` | Quality checks and processed files |
| `load_run_example.m` | Loads and plots a run |
| `plot_dataset_figures.m` | Makes the figures |

## Authors

Samuel Nuno and Tim Webb, Mechanical Engineering, Cal Poly San Luis Obispo

Advisors: Dr. Siyuan (Simon) Xing and Dr. Brendon Anderson
