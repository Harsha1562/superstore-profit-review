# Superstore Profit Review

## Contents
- `assignment.ipynb`: completed analysis notebook, including six chart-generation cells and a memo-generation cell
- `data/superstore.csv`: original input data (unchanged)
- `figures/`: six generated PNG charts
- `memo.md`: one-page management findings memo
- `requirements.txt`: Python dependency constraints
- `.gitignore`: excludes local environment and cache files

## Setup
From this directory:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab assignment.ipynb
```

Run notebook cells from top to bottom. The notebook writes `memo.md` and saves the six figures under `figures/`.

## Reproducibility note
The requirements file specifies compatible version ranges, not exact locked versions. To record the versions installed in a verified environment, run:

```bash
python -m pip freeze > environment_freeze.txt
```

The discount-cap result is a static sensitivity estimate assuming unchanged volume, unit costs, and customer mix; it is not a demand forecast.
