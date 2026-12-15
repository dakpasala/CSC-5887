# Predicting a Powerlifter's Deadlift

CSC 5887 final project by Dakshesh Pasala, Kevin Beltran, and Dhanvi Ganti.

At a powerlifting meet, lifters squat, then bench, then deadlift. By the time someone walks up to the bar for their deadlift, their squat and bench are already on the scoresheet. We wanted to know how well you can predict that deadlift from what's already known: the squat and bench from the same meet, the lifter's bodyweight, age, sex, and equipment, and their results from earlier meets.

We used the public [OpenPowerlifting](https://openpowerlifting.gitlab.io/opl-csv/bulk-csv.html) dataset. After cleaning, that's 2.59 million full-power results from 788,075 lifters.

## What we did

We kept the evaluation strict. Lifters are split so nobody shows up in both training and testing, and history features only ever look at meets on earlier dates. Every model is compared on exactly the same test rows.

Our main model is a tabular ResNet (an MLP with skip connections) built in PyTorch. We train two versions: one for lifters at their first full-power meet, and one for returning lifters who have a competition history. Each prediction is routed to whichever one fits. We compared it against a squat-ratio baseline, ridge regression, LightGBM, CatBoost, a plain MLP, an MLP with numeric embeddings, and a GRU and Transformer that read a lifter's past meets as a sequence.

What we found:

- From same-meet inputs alone, the ResNet gets within 14.3 kg on average (mean absolute error), about a third better than just multiplying the squat by a ratio.
- Lifter history is by far the biggest help. For returning lifters, error drops from 14.4 kg to 8.1 kg.
- The full two-specialist system reaches 9.59 kg on lifters it has never seen. Blending all the models gets 9.54 kg.
- Every model family ended up within about 0.1 kg of each other, and bigger models or more tuning barely moved the needle. What the model sees matters much more than which model you use.
- It holds up on meets two years after the training data (9.09 kg) and on federations it never trained on, but it struggles when an entire equipment category is missing from training.
- Each prediction also comes with an 80% range, and on the test set the real deadlift landed inside it 80.2% of the time.

These predictions are a reference for how similar lifters usually perform. They aren't a forecast of future strength, a max-lift estimate, or advice on which attempts to take.

## Running it

```bash
python3.13 -m venv .venv
.venv/bin/pip install -r requirements.lock
.venv/bin/pip install -e ".[dev]" --no-deps
```

To check that everything works without downloading anything, run the pipeline on a small fake dataset (its scores mean nothing):

```bash
deadlift smoke
pytest -q
```

The full run, in order:

```bash
deadlift download     # fetch the OpenPowerlifting snapshot once and record its checksum
deadlift prepare      # clean the data, build history features, freeze the splits
deadlift train        # train every model
deadlift hpo          # small hyperparameter search (validation data only)
deadlift train        # again, to refit the tuned models
deadlift ensemble     # seed averages, blends, and the routed two-specialist systems
deadlift evaluate --final
deadlift summarize --final
```

Each command takes `--config`; the default is `configs/default.yaml`. `configs/subset.yaml` runs on 10% of lifters if you want a faster try. The full run took about 10–14 hours on an 8-core laptop, with no GPU. LightGBM and PyTorch don't get along in one process on macOS, so training runs them in separate processes automatically.

## What's in the repo

**`configs/`**
- `default.yaml`: settings for the full run (splits, date boundaries, model settings, which groups to hold out).
- `subset.yaml`: same thing on 10% of lifters.
- `smoke.yaml`: the tiny fake-data run.

**`src/deadlift_prediction/`**
- `cli.py`: the `deadlift` command and its subcommands.
- `config.py`: loads the YAML configs and records run details (config hash, package versions).
- `data.py`: downloads the snapshot, saves its checksum, and does the cleaning (full-power only, successful lifts, duplicates).
- `identity.py`: decides who counts as the same lifter (full name, including OpenPowerlifting's `#2`-style suffixes) and audits for problems.
- `prepare.py`: runs cleaning, identity checks, history features, and split creation, then saves everything to Parquet.
- `features.py`: the list of allowed inputs, the preprocessing (filling missing values, scaling, one-hot categories, all fit on training data only), and the history features built from earlier meets.
- `splits.py`: the three evaluation setups: unseen lifters, later meets, and held-out federations or equipment.
- `models.py`: every model: squat ratio, last deadlift, ridge, LightGBM, CatBoost, plain MLP, embedding MLP, ResNet MLP, GRU, and Transformer. Each one saves together with its preprocessing.
- `train.py`: the list of experiments and the training loop. Every run saves its predictions so they can be scored later.
- `hpo.py`: the small random hyperparameter search, scored on validation data only.
- `ensemble.py`: averages seeds, picks blend weights on validation data, and builds the first-time/returning routed systems.
- `intervals.py`: builds the 80% prediction ranges and calibrates them on validation data.
- `evaluate.py`: scores saved predictions: overall metrics, paired comparisons on identical rows, bootstrap confidence intervals, and subgroup breakdowns.
- `metrics.py`: MAE, MAPE, R², and the lifter-level bootstrap.
- `reporting.py`: writes the data audit, results tables, and figures.
- `synthetic.py`: generates the fake dataset used by `smoke` and the tests.

**`tests/`** holds checks for the things that could quietly ruin the results: the deadlift or totals leaking into the inputs, the same lifter landing in train and test, history using same-day or future meets, preprocessing fit on test data, unseen categories breaking a model, the metric formulas, and models giving the same predictions after saving and reloading. `test_smoke.py` runs the whole pipeline end to end on fake data.

**`reports/`**
- `full/tables_final/`: the final test-set numbers from the full run. `metrics.csv` has every model and experiment, `transfer_costs.csv` the held-out group results, and `intervals_final_resnet.csv` the prediction ranges.
- `full/data_audit.md`: cleaning counts, missing data, and the identity audit.
- `REPORT.md`, `full/results_test.md`, `full/figures/`: an earlier write-up. They come from before the ResNet became the main model, so for the final numbers use `tables_final/`.
- `subset10/`: the early 10% dry run.

Raw data, processed data, and trained models (`data/`, `artifacts/`) aren't in the repo because of their size. `deadlift download` and `deadlift prepare` rebuild them.
