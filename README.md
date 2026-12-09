# Quanser Furuta Pendulum Dataset
 
Experimental data from a Quanser QUBE-Servo 3 rotary pendulum. The motor arm was driven with sine, square, random, and impulse voltage inputs (positive and negative) while the arm and pendulum angles were recorded at 1 kHz. The runs include small swings, large swings, and the pendulum going fully over the top in both directions.
 
![Pendulum phase portrait, all runs](figures/pendulum_phase_portrait_all.png)
 
## Overview
 
| Item | Details |
|---|---|
| System | Quanser QUBE-Servo 3 with rotary pendulum (Furuta pendulum) |
| Runs | 187 accepted (197 collected) |
| Sessions | 2026-12-04 (49 accepted) and 2026-12-08 (138 accepted) |
| Run length | 20 s per run: 10 s input, 10 s settling at 0 V |
| Sample rate | 1 kHz |
| Inputs | Sine (64), square (59), random (30), impulse (34) |
| Motor current | Measured in the 2026-12-08 session only |
| Format | Processed: CSV. Raw: MATLAB `.mat` |
 
## Variables
 
| Symbol | Column | Description | Units |
|---|---|---|---|
| θ | `theta_rad` | Arm angle | rad |
| φ | `phi_rad` | Pendulum angle | rad |
| θ̇ | `theta_dot_rad_s` | Arm velocity | rad/s |
| φ̇ | `phi_dot_rad_s` | Pendulum velocity | rad/s |
| V | `V_volts` | Motor voltage command | V |
| I | `I_amps` | Motor current, measured (blank for 2026-12-04) | A |
| t | `t_s` | Time from the start of the input | s |
 
- **φ is not wrapped.** φ = 0 is hanging down. Each full turn adds or subtracts 2π, so 0, ±2π, ±4π, ... all mean hanging down.
- **φ = 0 at the start of every run** (the pendulum is hanging still when the input starts).
- **θ = 0** is the arm's zero mark. Positive voltage gives positive θ.
- The pendulum angle was called **α** during development. That name may still show up in older notes.
- Velocities are not measured. They are calculated from the encoder angles (finite difference + 10 Hz low-pass filter).
 
## How a Run Works
 
Each run on the QUBE has three phases. The processed files keep only the input and settling.
 
| Raw time | Processed time | Phase | What happens |
|---|---|---|---|
| 0–10 s (0–8 s on 2026-12-04) | (removed) | Reset | A PI controller returns the arm to zero and holds it while the pendulum settles |
| next 10 s | 0–10 s | Input | The input voltage is applied |
| last 10 s | 10–20 s | Settling | Voltage is 0 and the system comes to rest |
 
**How the arm's zero is set:** at the start of a session the arm is placed on the zero mark and the QUBE is power-cycled. The encoders then keep counting across runs, so the controller can return the arm to the same zero every run.
 
## Inputs
 
Each sine, square, and impulse setting was run with both positive and negative voltage on 2026-12-08 (positive only on 2026-12-04).
 
| Input | Runs | Settings |
|---|---|---|
| Sine | 64 | 1.75–2.5 Hz at 1–3 V, 3 V at 3 and 4 Hz, plus over-the-top runs near 1.75 Hz |
| Square | 59 | 1.75–2.5 Hz at 0.75–1.75 V, plus over-the-top runs at 2–2.25 V, 1.75 Hz |
| Random | 30 | Random voltage between −1 and 1 V, new value every 0.05 s, different seed each run |
| Impulse | 34 | One pulse at t = 1 s: 5–15 V, 10–30 ms wide, each done at least twice |
 
## Folders
 
```
data/
├── raw/                          ← one .mat per collected run, as recorded
│   ├── 2026-12-04/
│   │   ├── run_index.csv         ← settings for every run in this session
│   │   └── sine/  square/  random/  impulse/
│   └── 2026-12-08/
│       ├── run_index.csv
│       └── sine/  square/  random/  impulse/
├── processed/                    ← one CSV per accepted run (start here)
│   └── sine/  square/  random/  impulse/
├── run_quality_report.csv        ← quality check results for every run
└── splits.csv                    ← train / validation / test runs
figures/                          ← phase portraits and an example run
code/                             ← MATLAB/Simulink code
```
 
Processed files are named `<session>_run_XXXX_<input>.csv`, for example `2026-12-08_run_0031_square.csv`. Run numbers restart each session, so the session date keeps every name unique.
 
## Files
 
### Processed CSVs
`data/processed/<input>/<session>_run_XXXX_<input>.csv`
 
- One file per accepted run
- 20001 rows (0–20 s at 1 ms)
- Columns: `t_s, theta_rad, phi_rad, theta_dot_rad_s, phi_dot_rad_s, V_volts, I_amps`
- `I_amps` is blank (NaN) for the 2026-12-04 session
 
### run_index.csv
`data/raw/<session>/run_index.csv`, settings for every run in that session.
 
| Column | Description |
|---|---|
| `run_id` | Run number |
| `category` | Input type |
| `V_amp` | Amplitude (V), negative for negative runs. Impulse: pulse height |
| `freq_in` | Sine/square: frequency (Hz). Random: how often the value changes (Hz). Impulse: not used |
| `seed` | Random runs: random seed. Others: not used |
| `pulse_width` | Impulse runs: pulse width (s). Others: not used |
| `T_reset`, `T_input`, `T_settle` | Reset, input, and settling time (s) |
| `Ts` | Sample time (s) |
| `fc` | Velocity filter cutoff (Hz) |
| `date` | When the run was recorded |
 
### run_quality_report.csv
Quality check results for all 197 runs. This decides which runs are kept. Checks are 1 = pass, 0 = fail.
 
| Column | Description |
|---|---|
| `session` | Collection date |
| `has_current` | 1 if motor current was measured |
| `max_arm_deg` | Largest arm angle (deg) |
| `max_pend_deg` | Largest pendulum swing from its starting point (deg). Over 180 = went over the top |
| `rotations` | Net full turns of the pendulum |
| `went_over` | 1 if the pendulum went over the top |
| `..._ok` | Result of each check (see [Quality Checks](#quality-checks)) |
| `start_speed`, `end_speed` | Largest speed at the start and end (rad/s) |
| `qc_status` | `accepted` or `rejected` |
| `qc_reason` | Why the run was rejected |
 
### splits.csv
Which accepted runs are for training, validation, and testing, with the session and the file path to each run.
 
### Raw .mat files
`data/raw/<session>/<input>/run_XXXX_<input>.mat`, one per collected run. Each file has a struct called `data`.
 
| Field | Description |
|---|---|
| `data.time` | Time (full run, including the reset) |
| `data.signals.values` | Columns: θ, φ, V, θ̇, φ̇, and I (2026-12-08 only) |
| `data.settings` | Settings for the run |
| `data.run_id`, `data.name`, `data.date` | Run number, descriptive name, date saved |
 
Differences from the processed files:
- Raw includes the reset phase.
- θ and θ̇ have the opposite sign.
- φ is not set to 0 at the start of the input.
 
## Quality Checks
 
A run is accepted only if it passes all 7 checks.
 
| Check | Passes if |
|---|---|
| Complete | The run finished |
| No missing data | No NaN or Inf values (current is allowed to be blank) |
| Arm in range | Arm stayed under 130° |
| No saturation | Voltage stayed within ±15 V |
| Input applied | Voltage reached at least 0.5 V during the input |
| Starts at rest | Arm within 5° of zero and speeds under 0.5 rad/s before the input |
| Ends at rest | Speeds under 0.5 rad/s in the last 1 s |
 
**Result: 187 accepted, 10 rejected.**
- 5 runs from 2026-12-04 (4 V sine and 15 V × 30 ms impulse) pushed the arm past 130°.
- 5 random runs from 2026-12-04 (run_0033 to run_0037) have no raw file and are listed as "raw file missing".
 
## Splits
 
| Split | Train | Validation | Test |
|---|---|---|---|
| Runs | 129 | 29 | 29 |
 
Each input type is split about 70 / 15 / 15, and the over-the-top runs are split separately so every set includes some.
 
## Figures
 
| Pendulum | Arm |
|---|---|
| ![](figures/pendulum_phase_portrait_all.png) | ![](figures/arm_phase_portrait_all.png) |
| ![](figures/pendulum_phase_portrait_sine.png) | ![](figures/arm_phase_portrait_sine.png) |
| ![](figures/pendulum_phase_portrait_square.png) | ![](figures/arm_phase_portrait_square.png) |
| ![](figures/pendulum_phase_portrait_random.png) | ![](figures/arm_phase_portrait_random.png) |
| ![](figures/pendulum_phase_portrait_impulse.png) | ![](figures/arm_phase_portrait_impulse.png) |
 
Example run (2026-12-04 run_0003, sine 3 V at 1.75 Hz):
 
![](figures/example_run_voltage.png)
 
![](figures/example_run_pendulum_angle.png)
 
![](figures/example_run_arm_angle.png)
 
## Notes
 
- The pendulum passes through upright but is never held there.
- The arm module and pendulum link are held on magnetically and slipped a few degrees over each session. Each run still starts at rest, and processing sets φ = 0 at the start of every run.
- Motor current was only measured in the 2026-12-08 session.
- The smallest velocity step is about 0.19 rad/s due to encoder resolution.
- Voltage is the command sent to the motor, not a measured value.
- All data is from one QUBE.
 
## Code
 
| File | Description |
|---|---|
| `code/collection/qube_pendulum_model.slx` | Simulink model |
| `code/collection/build_run_list.m` | Makes the list of runs |
| `code/collection/collect_runs.m` | Runs everything on the QUBE and saves raw data |
| `code/collection/test_run.m` | One test run for checking the setup |
| `code/processing/process_runs.m` | Quality checks and processed files |
| `code/examples/load_run_example.m` | Loads and plots a run |
| `code/examples/plot_dataset_figures.m` | Makes the figures |
 
Collecting needs MATLAB, Simulink, QUARC, and a QUBE-Servo 3. Processing and the examples only need MATLAB.
 
## Authors
 
Samuel Nuno and Tim Webb, Mechanical Engineering, Cal Poly San Luis Obispo
 
Advisors: Dr. Siyuan (Simon) Xing and Dr. Brendon Anderson
