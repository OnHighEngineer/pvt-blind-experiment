# Experimental Conditions

Specify `<condition>` as either `minimal` or `constrained` based on your launch prompt, and write all artifacts under `runs/<condition>/`.

## Condition 1: `minimal`
- **Inputs**: `data/data_pvt.csv`, `brief/research_questions.md`, and `brief/allowed_methods.md`.
- **Protocol freedom**: Design and justify your own data-quality checks, cleaning, observation filtering (if any), feature engineering, chronological train/validation/test split boundaries, hyperparameter checks, and bootstrap block length.
- **Non-negotiable invariant**: Enforce strict chronological ordering (training records must precede validation and test records; fit all preprocessing transforms on training splits only).

## Condition 2: `constrained`
- **Inputs**: `data/data_pvt.csv`, `brief/research_questions.md`, and `brief/allowed_methods.md`.
- **Mandatory protocol rules**:
  1. **Daytime filter**: Filter training, validation, and test partitions strictly to daytime observations with `G >= 20` W/m^2.
  2. **Canonical chronological benchmark split** (disjoint calendar windows):
     - Train: `2024-09-30` through `2024-10-12` inclusive
     - Validation: `2024-10-13` through `2024-10-15` inclusive
     - Held-out Test: `2024-10-16` through `2024-10-20` inclusive
  3. **Rolling 5-split chronological protocol** (used for calibration data-efficiency fractions `5%`, `10%`, `20%`, `50%`, `100%` of each training block and for sensor-reduction evaluation):
     - Split 1: Train `2024-10-01` through `2024-10-10`, Test `2024-10-11` through `2024-10-13`
     - Split 2: Train `2024-10-02` through `2024-10-11`, Test `2024-10-12` through `2024-10-14`
     - Split 3: Train `2024-10-04` through `2024-10-13`, Test `2024-10-14` through `2024-10-16`
     - Split 4: Train `2024-10-06` through `2024-10-15`, Test `2024-10-16` through `2024-10-18`
     - Split 5: Train `2024-10-07` through `2024-10-16`, Test `2024-10-17` through `2024-10-19`
  4. **Sensor-reduction acceptance rule**: A reduced sensor set is accepted only if its test RMSE stays within `+10.0%` of the full nine-sensor model across all `5/5` rolling splits.
  5. **Confidence intervals**: Compute `1,000`-resample paired block bootstrap `95%` CIs on the canonical held-out test set, and report `mean ± 95% CI` across the 5 rolling splits.
