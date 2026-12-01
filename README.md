# Quanser Furuta Pendulum Dataset

Experimental data from a **Quanser QUBE-Servo 3 rotary inverted (Furuta) pendulum**, collected for data-driven modeling and system identification. The motor arm was driven with four types of input (sine, square, random, and impulse) while the arm and pendulum angles were recorded at 1 kHz. The runs cover small swings, large swings, and the pendulum going fully **over the top** (up to 4 net turns).

**Version 1.0 (December 2026)**: 59 accepted runs, 20 s each, 1 kHz.

![Pendulum phase portrait of all 59 runs](figures/pendulum_phase_portrait_all.png)

---

## Contents
1. [At a glance](#at-a-glance)
2. [Quick start](#quick-start)
3. [Notation and conventions (read this first)](#notation-and-conventions-read-this-first)
4. [Hardware](#hardware)
5. [How the data was made: the full flow](#how-the-data-was-made-the-full-flow)
6. [What happens in one run](#what-happens-in-one-run)
7. [Input types](#input-types)
8. [Repository layout](#repository-layout)
9. [Data dictionary (every file and column)](#data-dictionary-every-file-and-column)
10. [Processing and quality checks](#processing-and-quality-checks)
11. [Train / validation / test splits](#train--validation--test-splits)
12. [State-space coverage](#state-space-coverage)
13. [Known limitations](#known-limitations)
14. [Code](#code)
15. [Authors and acknowledgments](#authors-and-acknowledgments)

---

## At a glance

| | |
|---|---|
| System | Quanser QUBE-Servo 3 with the rotary pendulum module (Furuta pendulum) |
| States recorded | Arm angle θ, pendulum angle φ, and their velocities θ̇, φ̇ |
| Input | Motor voltage V (commanded, ±15 V limit) |
| Sample rate | 1 kHz (Ts = 0.001 s) |
| Run length (processed) | 20 s: 10 s of input, then 10 s with 0 V |
| Runs | 71 collected, **59 accepted**, 12 rejected (see [quality checks](#processing-and-quality-checks)) |
| Input types | sine (17), square (15), random (15), impulse (12) |
| Over-the-top runs | 6 (3 sine, 3 square) |
| File format | Processed: CSV, one file per run. Raw: MATLAB `.mat`, one file per run |
| Collected | November 19, 2026, Cal Poly San Luis Obispo |

---

## Quick start

Each processed run is one CSV. In MATLAB:

```matlab
run = readtable("data/processed/square/run_0031_square.csv");

plot(run.t_s, run.phi_rad)
xlabel("Time (s)"); ylabel("\phi, pendulum angle (rad)")
```

To load every run in one split (for example, all training runs):

```matlab
splits = readtable("data/splits.csv", "TextType", "string");
train  = splits(splits.split == "train", :);

train_runs = cell(height(train), 1);
for i = 1:height(train)
    train_runs{i} = readtable(train.processed_file(i));
end
```

---

## Notation and conventions (read this first)

| Symbol | Column name | Meaning | Units |
|---|---|---|---|
| **θ** (theta) | `theta_rad` | **Arm** angle (the motor-driven rotary arm) | rad |
| **φ** (phi) | `phi_rad` | **Pendulum** angle (the free-swinging link on the end of the arm) | rad |
| θ̇ | `theta_dot_rad_s` | Arm angular velocity | rad/s |
| φ̇ | `phi_dot_rad_s` | Pendulum angular velocity | rad/s |
| V | `V_volts` | Motor voltage command | V |
| t | `t_s` | Time since the input started | s |

**Important details:**

- **Pendulum angle φ is continuous, not wrapped.** φ = 0 is hanging straight down. Every full turn adds or subtracts 2π, so **0, ±2π, ±4π, … all mean "hanging down"**, and ±π, ±3π, … mean "straight up". This keeps the number of times the pendulum went around. If you need a wrapped angle, use `mod(phi + pi, 2*pi) - pi`.
- **Sign of θ:** positive motor voltage gives positive θ and positive θ̇ (in the processed data).
- **Zero of θ:** θ = 0 is the arm's zero mark, set by hand at the start of the session. Every processed run starts with the arm within 5° of zero.
- **Older name α:** during development the pendulum angle was called **α (alpha)**. That name still appears in a few places in the **raw** `.mat` files (for example `alpha_end_deg`). In this README and in all processed files, the pendulum angle is **φ**.
- **Voltage V** is the command sent to the motor amplifier, logged in Simulink. It is not a measured voltage.

---

## Hardware

| Item | Detail |
|---|---|
| Plant | Quanser QUBE-Servo 3 (USB) with rotary pendulum module |
| Sensors | Two optical encoders (arm and pendulum), 2048 counts/rev in quadrature, so 1 count = 2π/2048 ≈ **0.00307 rad (0.176°)** |
| Actuator | DC motor, voltage command limited to ±15 V by the board |
| Board options | QUARC defaults, including 0.3 V deadband compensation |
| Software | MATLAB/Simulink with QUARC (external mode), fixed-step solver ode1, step 1 ms |
| Arm travel | About ±135° to the hard stops |

Only the encoders are measured. **Velocities are calculated** from the encoder angles (see [processing](#processing-and-quality-checks)).

---

## How the data was made: the full flow

```mermaid
flowchart LR
    A["build_run_list.m<br/>list of all 59 runs<br/>and their settings"] --> B["collect_runs.m<br/>runs each one on the QUBE<br/>through the Simulink model"]
    B --> C["data/raw/<br/>one .mat per run<br/>+ run_index.csv"]
    C --> D["process_runs.m<br/>quality checks, sign fix,<br/>trimming, rounding"]
    D --> E["data/processed/<br/>one CSV per accepted run"]
    D --> F["run_quality_report.csv<br/>every run, every check,<br/>kept or rejected and why"]
```

1. **Plan the runs.** `build_run_list.m` makes a list of every run with its input type, amplitude, frequency, and so on.
2. **Collect.** `collect_runs.m` goes through the list automatically. For each run it sends the settings to the Simulink model, runs it on the QUBE, waits for it to finish, and saves the raw data as one `.mat` file. It also adds one row to `run_index.csv`. All runs were collected back to back in one session with no one touching the hardware between runs.
3. **Process.** `process_runs.m` loads every raw run, runs 7 quality checks, and writes a clean CSV for each run that passes. It also writes `run_quality_report.csv`, which lists every run (passed or not) and the reason for any rejection. **Raw files are never changed.**

---

## What happens in one run

Each raw run is **28 s** long and has three phases. The processed CSVs keep only the last 20 s.

| Raw time | Processed time | Phase | What happens |
|---|---|---|---|
| 0 – 8 s | *(removed)* | **Reset** | A PID controller drives the arm back to its zero mark and holds it there while the pendulum settles. This gives every run the same starting state: arm at zero, pendulum hanging still. |
| 8 – 18 s | **0 – 10 s** | **Input** | The motor voltage follows the run's input (sine, square, random, or impulse). |
| 18 – 28 s | **10 – 20 s** | **Settling** | Voltage is 0. The system swings freely and comes to rest. This shows the natural (unforced) dynamics. |

**Why the reset is needed:** the encoders reset to 0 every time the model starts, so the collection script keeps track of where the arm really is between runs (`arm_offset_rad` in the raw files) and gives the PID the right target. The PID gains were P = I = D = 1 (filter coefficient N = 100). The reset phase is only in the raw files.

---

## Input types

| Type | Runs | Settings | Purpose |
|---|---|---|---|
| **Sine** | 17 | 1.75, 2, 2.25, 2.5 Hz at 1, 2, 3 V; 3 V at 3 and 4 Hz; **4 V at 1.75 Hz ×3 (over the top)** | Steady forcing near the pendulum's natural frequency (about 1.75–2 Hz), giving large swings |
| **Square** | 15 | 1.75, 2, 2.25, 2.5 Hz at 0.75, 1.25, 1.75 V; **2 V at 1.75 Hz ×3 (over the top)** | Like sine but with sharp switching, which gets big swings with less arm motion |
| **Random** | 15 | Uniform random voltage in [−1, 1] V, new value every 0.05 s (20 Hz), seeds 1–15 | Broad frequency content with small swings (the near-linear region) |
| **Impulse** | 12 | One pulse at t = 1 s (processed time): 10 V and 15 V, each 10, 20, 30 ms wide, each repeated twice | A single kick followed by free response; also shows repeatability |

Settings were chosen from pilot experiments (not included) so that the arm stays inside its limits. The repeated impulse runs agree within a few degrees of each other.

---

## Repository layout

```
quanser-furuta-pendulum-dataset/
├── README.md                     ← this file
├── data/
│   ├── processed/                ← one CSV per accepted run (what most people need)
│   │   ├── sine/                    run_0001_sine.csv ... (17 files)
│   │   ├── square/                  (15 files)
│   │   ├── random/                  (15 files)
│   │   └── impulse/                 (12 files)
│   ├── raw/                      ← one .mat per collected run, exactly as recorded
│   │   ├── sine/  square/  random/  impulse/   (71 files in total)
│   ├── run_index.csv             ← settings of every collected run (71 rows)
│   ├── run_quality_report.csv    ← quality-check results of every run (71 rows)
│   └── splits.csv                ← which accepted runs are train / validation / test (59 rows)
├── figures/                      ← phase portraits and an example run (PNG)
└── code/                         ← MATLAB/Simulink code (coming soon)
```

**File names** follow `run_XXXX_<type>`. The run number is the order of collection and matches across `raw/`, `processed/`, and every table.

---

## Data dictionary (every file and column)

### `data/processed/<type>/run_XXXX_<type>.csv`
One file per **accepted** run. **20001 rows** (0 to 20 s at 1 ms), 6 columns.

| Column | Meaning | Units | Precision |
|---|---|---|---|
| `t_s` | Time. t = 0 is the start of the input | s | 0.001 |
| `theta_rad` | Arm angle θ from the zero mark. Positive V → positive θ | rad | 6 decimals |
| `phi_rad` | Pendulum angle φ, continuous (0, ±2π, … = hanging down) | rad | 6 decimals |
| `theta_dot_rad_s` | Arm velocity θ̇ (calculated, filtered) | rad/s | 4 decimals |
| `phi_dot_rad_s` | Pendulum velocity φ̇ (calculated, filtered) | rad/s | 4 decimals |
| `V_volts` | Motor voltage command | V | 4 decimals |

### `data/run_index.csv`
One row per **collected** run (71 rows), written during collection.

| Column | Meaning |
|---|---|
| `run_id` | Run number, e.g. `run_0031` |
| `category` | Input type: `sine`, `square`, `random`, `impulse` |
| `V_amp` | Input amplitude (V). For impulse: pulse height |
| `freq_in` | Sine/square: frequency (Hz). Random: how often a new random value is picked (Hz). Impulse: not used (always 1) |
| `seed` | Random runs: random number seed. Others: not used (0) |
| `pulse_width` | Impulse runs: pulse width (s). Others: not used (0.01) |
| `T_input` | Input duration (s) |
| `T_settle` | Settling duration after the input (s) |
| `Ts` | Sample time (s) |
| `fc` | Velocity filter cutoff frequency (Hz) |
| `phi_end_deg` | Average pendulum angle φ over the last 1 s (deg). About 0, or a multiple of 360 if the pendulum went around |
| `date` | Date and time the run was saved |

### `data/run_quality_report.csv`
One row per **collected** run (71 rows), written by processing. **This is the final word on whether a run was kept.** For the checks, 1 = passed, 0 = failed.

| Column | Meaning |
|---|---|
| `run_id`, `category`, `V_amp`, `freq_in`, `seed`, `pulse_width` | Same as in `run_index.csv` |
| `max_arm_deg` | Largest \|θ\| during the 20 s (deg) |
| `max_pend_deg` | Largest distance φ got from where it started (deg). Over 180 means the pendulum went over the top |
| `rotations` | Net full turns of the pendulum, from start to end (e.g. −2 = settled two turns away) |
| `went_over` | 1 if the pendulum went over the top at any point, otherwise 0 |
| `complete_ok` | Run lasted its full length |
| `finite_ok` | No missing values |
| `arm_ok` | \|θ\| stayed under 130° |
| `volt_ok` | \|V\| stayed at or under 15 V |
| `input_ok` | The input actually reached the motor (\|V\| reached at least 0.5 V during the input) |
| `start_ok` | At rest at the start: speeds under 0.5 rad/s in the last 0.5 s of the reset, and arm within 5° of zero |
| `end_ok` | At rest at the end: speeds under 0.5 rad/s in the last 1 s |
| `start_speed`, `end_speed` | The largest speed in those windows (rad/s) |
| `qc_status` | `accepted` or `rejected` |
| `qc_reason` | Which checks failed (empty if accepted) |

### `data/splits.csv`
One row per **accepted** run (59 rows).

| Column | Meaning |
|---|---|
| `run_id`, `category` | Same as above |
| `split` | `train`, `validation`, or `test` |
| `over_the_top` | 1 if the pendulum went over the top in this run |
| `processed_file` | Path to the run's CSV from the top of the repository |

### `data/raw/<type>/run_XXXX_<type>.mat`
One file per **collected** run (71 files), exactly as saved by the collection script. Each holds a struct called `data`:

| Field | Meaning |
|---|---|
| `data.time` | Time, 28001 × 1 (0 to 28 s) |
| `data.signals.values` | 28001 × 5 matrix. Columns in order: **1** arm angle θ, **2** pendulum angle φ, **3** motor voltage V, **4** arm velocity θ̇, **5** pendulum velocity φ̇ |
| `data.settings` | All settings for the run (input type, amplitude, frequency, seed, pulse width, pulse time, durations, Ts, filter cutoff) |
| `data.arm_offset_rad` | Where the arm really was (from the zero mark) when the run started (rad) |
| `data.run_id`, `data.name`, `data.waveform`, `data.date` | Run number, descriptive name (e.g. `sine_1V_1.75Hz`), input type, date saved |
| `data.alpha_end_deg` | Pendulum angle φ at the end of the run (deg). Older name |
| `data.status`, `data.reason` | A quick check done on collection day. **Not the final decision.** Use `run_quality_report.csv` |
| `data.signals.dimensions`, `data.signals.label`, `data.blockName` | Simulink bookkeeping, can be ignored |

**How raw differs from processed:**
1. Raw includes the 8 s reset phase. Processed starts at the input (raw t = 8 s becomes processed t = 0).
2. In raw, **θ and θ̇ have the opposite sign** (positive V gives negative θ).
3. In raw, θ is measured from where the arm was when the run started. True θ = −(raw θ) + `arm_offset_rad`.
4. Raw values are full precision. Processed values are rounded.

---

## Processing and quality checks

### Velocity estimation
Velocities are not measured directly. Inside the Simulink model, each encoder angle goes through:
1. A finite difference: (angle now − angle one step ago) / Ts
2. A first-order low-pass filter with cutoff fc = 10 Hz: `(1 − a) / (z − a)`, where a = exp(−2π · fc · Ts) ≈ 0.939

The filter adds a small delay (time constant about 16 ms). Because the encoder counts in steps, the smallest nonzero velocity is about **0.19 rad/s** (one encoder count after the filter), so a value of ±0.19 means effectively still.

### Processing steps (`process_runs.m`)
1. Load each raw run.
2. Flip the sign of θ and θ̇ so positive voltage gives positive θ.
3. Add `arm_offset_rad` so θ is measured from the zero mark.
4. Check the start condition using the reset phase.
5. Keep only the input and settling phases (20 s), with t = 0 at the start of the input.
6. Count pendulum rotations and whether it went over the top.
7. Run the remaining checks.
8. Round the values and save a CSV for every accepted run.

### Quality checks
A run is **accepted only if all 7 checks pass**.

| # | Check | Passes if |
|---|---|---|
| 1 | Complete | The run lasted its full length |
| 2 | No missing data | No NaN or Inf values |
| 3 | Arm in range | \|θ\| < 130° (the hard stops are at about 135°) |
| 4 | No saturation | \|V\| ≤ 15 V |
| 5 | Input applied | \|V\| reached at least 0.5 V during the input |
| 6 | Starts at rest | Arm and pendulum speeds < 0.5 rad/s in the last 0.5 s of the reset, and arm within 5° of zero |
| 7 | Ends at rest | Arm and pendulum speeds < 0.5 rad/s in the last 1 s |

### Result: 59 accepted, 12 rejected
- Every sine, square, and random run passed.
- **Runs 0048–0059 (impulse) were rejected** for "no input reached the motor": the pulse never reached the motor during the input window, so nothing moved. The cause was not found. The 12 impulse runs were repeated as runs 0060–0071, which all passed. The rejected runs are still in `data/raw/` and listed in `run_quality_report.csv` for transparency.

---

## Train / validation / test splits

`splits.csv` divides the 59 accepted runs into **42 train, 8 validation, 9 test**, about 70 / 15 / 15 within each input type, so every input type shows up in every set. A whole run always stays in one set (runs are never cut up).

| Type | Train | Validation | Test |
|---|---|---|---|
| Sine | 12 | 0009, 0014 | 0005, 0012, **0016** |
| Square | 11 | 0025, 0027 | 0023, **0031** |
| Random | 11 | 0040, 0046 | 0036, 0044 |
| Impulse | 8 | 0065, 0067 | 0063, 0071 |

**Bold** = over-the-top run. Two over-the-top runs are in the test set, and four are in training, so a model is tested on the most nonlinear behavior too. Using these splits is optional, but it lets different models be compared on the same test runs.

---

## State-space coverage

Each line is one run, plotted as angle vs. velocity (a phase portrait).

**All runs**

![Pendulum phase portrait, all runs](figures/pendulum_phase_portrait_all.png)
![Arm phase portrait, all runs](figures/arm_phase_portrait_all.png)

- **Pendulum:** angles span about ±27 rad (up to 4 net turns) and velocities up to about ±32 rad/s. The loops around 0, ±2π, ±4π, … are the pendulum swinging around a hanging position; the wavy paths between them are the pendulum going over the top.
- **Arm:** angles span about −1.8 to +2.2 rad, velocities up to about ±21 rad/s.

**By input type (pendulum)**

| | |
|---|---|
| ![sine](figures/pendulum_phase_portrait_sine.png) | ![square](figures/pendulum_phase_portrait_square.png) |
| ![random](figures/pendulum_phase_portrait_random.png) | ![impulse](figures/pendulum_phase_portrait_impulse.png) |

**By input type (arm)**

| | |
|---|---|
| ![sine](figures/arm_phase_portrait_sine.png) | ![square](figures/arm_phase_portrait_square.png) |
| ![random](figures/arm_phase_portrait_random.png) | ![impulse](figures/arm_phase_portrait_impulse.png) |

**Example run** (`run_0031`, square 2 V at 1.75 Hz): the input, the pendulum going over the top six times and settling two turns away, and the arm.

![Example run voltage](figures/example_run_voltage.png)
![Example run pendulum angle](figures/example_run_pendulum_angle.png)
![Example run arm angle](figures/example_run_arm_angle.png)

---

## Known limitations

- **Upright states are only passed through, never held.** The pendulum goes over the top but is never balanced upright; that would need a balancing controller.
- **Arm zero drifted slowly.** Over the session the physical zero mark and the tracked zero drifted apart by about 15° (about 0.3° per run), most likely from small arm motion while the model was stopping or starting. θ in the data is consistent within the session. The arm angle does not appear in the pendulum's equations of motion, so this does not affect the dynamics.
- **Arm angle stays within about ±130°.** The hard stops limit how hard the arm can be driven, so some states (very large arm swings) are not covered.
- **Velocities are calculated, not measured,** with a 10 Hz filter (small delay, about 0.19 rad/s resolution).
- **Voltage is the command,** not a measurement of the motor voltage. The QUBE board adds 0.3 V deadband compensation on top of it.
- **One hardware unit, one session** (November 19, 2026). Unit-to-unit differences are not captured.
- **The raw files use the older name α** for the pendulum angle in `alpha_end_deg`, and their `status`/`reason` fields are from collection day only (see the [data dictionary](#data-dictionary-every-file-and-column)).

---

## Code

*The MATLAB/Simulink code will be added to `code/` in a later version.* It will have these files:

| File | What it does |
|---|---|
| `code/collection/qube_pendulum_model.slx` | Simulink model: inputs, PID reset, encoder reading, velocity filters, logging |
| `code/collection/build_run_list.m` | Makes the list of runs and their settings |
| `code/collection/collect_runs.m` | Runs every run on the QUBE and saves the raw data |
| `code/processing/process_runs.m` | Quality checks, processing, and the quality report |
| `code/examples/load_run_example.m` | Loads and plots one run, and loads a split |
| `code/examples/plot_dataset_figures.m` | Makes every figure in `figures/` |

Collection needs MATLAB, Simulink, QUARC, and a QUBE-Servo 3. Processing and the examples only need MATLAB.

---

## Authors and acknowledgments

**Samuel Nuno** and **Tim Webb**, Mechanical Engineering, California Polytechnic State University, San Luis Obispo.
Advisors: **Dr. Siyuan (Simon) Xing** and **Dr. Brendon Anderson**.

*License and citation information to be added.*
