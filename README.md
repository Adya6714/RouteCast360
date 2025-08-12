### RouteCast360

Forecast final seat counts for intercity routes using transactional booking/search signals, calendar context, and gradient boosting.

### What this project does
- **Trains** a CatBoost regression model with target encodings and calendar features
- **Evaluates** via 5-fold GroupKFold (grouped by day-of-year) and prints OOF RMSE
- **Predicts** final seat counts for `test.csv` and writes `submission.csv`
- **Shows** a preview of predictions vs. actuals and error summary (added in notebook)

## Data
Place the following CSVs in the project root (already present in this repo snapshot):
- `train.csv` — columns: `doj` (date), `srcid` (int), `destid` (int), `final_seatcount` (float)
- `transactions.csv` — required columns used by the notebook:
  - `doj` (date), `doi` (date), `srcid`, `destid`, `dbd` (days before departure)
  - `cumsum_seatcount`, `cumsum_searchcount`
  - `srcid_tier`, `destid_tier`
- `test.csv` — columns: `route_key`, `doj` (date), `srcid`, `destid`
- `holiday_calendar.csv` — optional (not used in the default notebook flow yet)

## Environment setup
- Requires Python 3.10
- Install dependencies:
```bash
python3.10 -m venv .venv310
source .venv310/bin/activate
pip install -r requirements.txt
```

## Running the notebook
1) Create the expected `submission_file.csv` (route list template) from `test.csv`:
```bash
(printf "route_key\n"; tail -n +2 test.csv | cut -d, -f1) > submission_file.csv
```

2) Open and run `evaluate.ipynb` in Jupyter Lab/Notebook. It will:
- Build features from `transactions.csv`
- Train CatBoost with 5-fold GroupKFold
- Print fold RMSE and overall OOF RMSE
- Print 10-row sample of predictions vs actuals and an absolute error summary
- Train a final model on all training data
- Predict on test and write `submission.csv`

### Headless execution (optional)
If you prefer non-interactive execution:
```bash
# Ensure sufficient free space and a writable temp directory
export TMPDIR=$(pwd)/.tmp; mkdir -p "$TMPDIR"
# Execute in-place; increase timeout if needed
jupyter nbconvert --to notebook --inplace --execute evaluate.ipynb --ExecutePreprocessor.timeout=36000
```
If you see a tempdir error, set `TMPDIR` as above or free disk space (see Troubleshooting).

## Outputs
- `submission.csv` — same row order as `submission_file.csv`, includes the predicted `final_seatcount`
- Console output includes:
  - Fold RMSEs and **Overall OOF RMSE**
  - A 10-row sample table: `doj`, `srcid`, `destid`, `actual`, `pred_rounded`, `abs_error`
  - Absolute error descriptive stats
  - Top feature importances (from the final model)

## Modeling details
- **Algorithm**: CatBoostRegressor (RMSE loss)
- **CV**: 5-fold GroupKFold, grouping by `doj.dayofyear`
- **Key features**:
  - Pivoted cumulative seats and searches for `dbd` in `[1,2,3,5,7,10,14,21,30]`
  - Momentum deltas between day pairs `(21→14, 14→7, 7→3, 5→2, 3→1)`
  - Seat-to-search ratios and recent activity aggregates
  - Calendar features: DOW, month, weekend, Monday, Friday, peak-month flags
  - Route-tiers: `srcid_tier`, `destid_tier` (ordinal-encoded)
  - Target encodings with smoothing for: `srcid+destid`, `srcid`, `destid`, `srcid_tier+destid_tier`, `dow`, `month`
- **Reproducibility**: Random seeds set; encodings fit with proper CV to avoid leakage

## Reproducibility and performance tips
- CatBoost categorical indices (`srcid_tier`, `destid_tier`, `dow`, etc.) are ensured to be integer-typed
- `allow_writing_files=False` is used to avoid CatBoost writing logs/artifacts when disk space is constrained
- You can lower `iterations` in `cb_params` for faster runs at the cost of a small accuracy drop

## Troubleshooting
- **FileNotFoundError: submission_file.csv**
  - Create it from `test.csv` as shown above (only `route_key` column is required)
- **CatBoostError: Invalid type for cat_feature**
  - Ensure categorical columns are encoded as integers (already handled in the notebook)
- **No usable temporary directory found / No space left on device**
  - Free disk space (remove large folders), and/or set a local temp dir:
```bash
export TMPDIR=$(pwd)/.tmp; mkdir -p "$TMPDIR"
```
- **Long runtimes**
  - Reduce `iterations` and/or increase `od_wait`/use early stopping with `use_best_model=True`

## Project structure
- `evaluate.ipynb` — end-to-end training, evaluation, and prediction
- `requirements.txt` — pinned dependencies
- `train.csv`, `transactions.csv`, `test.csv` — data inputs
- `submission_file.csv` — template with `route_key` (created from test)
- `submission.csv` — model predictions

---
Questions or issues? Open an issue or ping the maintainers. 