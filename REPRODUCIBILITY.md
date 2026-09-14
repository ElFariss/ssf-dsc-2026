# Reproducibility

## Required data

The notebook reads only the original SSF competition `train.csv` and `test.csv`. It supports either:

1. Kaggle's mounted directory at `/kaggle/input/sebelas-maret-statistics-data-science-2026/`; or
2. the original archive named `sebelas-maret-statistics-data-science-2026.zip` in the notebook's current working directory, `/mnt/data`, or `/content`.

The `datasets/` directory is reserved for a local copy of the original data and is intentionally empty in version control. Do not use generated predictions, previous submissions, hidden labels, or substituted CSV files as inputs.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `notebook/Tembok_Ratapan_Solo_SSF_2026_Technical_Report.ipynb`. Configure the kernel's working directory to the location of the canonical ZIP if you are not running on Kaggle.

## Outputs

The executed notebook writes its submission CSV, submission ZIP, and reproducibility summary to `/kaggle/working` on Kaggle or to the current working directory elsewhere. These generated outputs are not committed to this repository.
