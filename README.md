# K-Means: Olist Seller Segmentation

Coursework for Knowledge Discovery & Data Mining, using the Olist Brazilian e-commerce dataset.

## What's in this repo

| Path | Contents |
|---|---|
| `notebooks/K_Means_Seller_Segmentation.ipynb` | K-Means clustering of sellers by delivery performance |
| `docs/Ecommerce_Use_Case.pdf` | Use case: late-delivery risk prediction |
| `data/raw/` | The 5 Olist CSV files (customers, orders, order items, products, sellers) |
| `pyproject.toml` | Python version and dependencies (for uv) |
| `requirements.txt` | Same dependencies, for plain pip |

## K-Means notebook in short

Sellers with at least 10 delivered orders are grouped on five delivery measures: late rate, missed shipping deadlines, handover days, delivery days and share of out-of-state orders. Four groups come out: Fast & local, Reliable long-distance, Late in transit and Slow dispatchers. The two weak groups handle 43% of orders but cause 63% of late deliveries, and for different reasons (slow sellers vs. slow delivery after handover).

## Setup

Requires [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
cd K_means
uv sync              # installs Python 3.14 and all dependencies into .venv
uv run jupyter lab   # then open notebooks/K_Means_Seller_Segmentation.ipynb
```

Without uv:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

The notebook finds the data in `data/raw/` automatically. In Google Colab it mounts Google Drive instead.

## Push to GitHub

```bash
git init
git add .
git commit -m "K-Means seller segmentation"
gh repo create K_means --private --source=. --push
```
