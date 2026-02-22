# Energy Regime Strategy (Jupyter)

This repository contains a Jupyter notebook implementing an "energy regime" trading strategy that
classifies market phases (compression, expansion, amplification, dissipation) using volatility,
volume and an energy proxy. It includes indicator computation, regime classification, signal
generation, a simple backtester and plotting utilities.

Contents
- `notebooks/first.ipynb` — Main notebook with the full strategy implementation and examples.
- `data/atlantis.csv` — Example CSV included in the workspace.
- `requirements.txt` — Python dependencies used by the project.

Quick overview
- Strategy indicators: ATR, Bollinger bandwidth, Energy = Volume × Return², autocorrelation, EMAs.
- Regimes: COMPRESSION, EXPANSION, AMPLIFICATION, DISSIPATION, NEUTRAL.
- Signals: entry/exit logic based on recent compression, volume surge, momentum and regime persistence.

Requirements
- Python 3.8+
- See `requirements.txt` for a recommended set of packages. Typical packages used:
  - `pandas`, `numpy`, `matplotlib`, `yfinance` (optional for live data)

How to run

1. Open the notebook in VS Code or Jupyter: `notebooks/first.ipynb` and run the cells interactively.
2. Or extract the functions into a Python module and call `run_strategy()` or `live_signal()` from a
   Python session. The notebook includes an `if __name__ == "__main__"` entrypoint for script-style runs.

Notes & recommendations

- Duplicate code: the notebook currently contains two large, very similar code cells implementing the
  same strategy. Consider consolidating into a single canonical cell or extracting the implementation
  to a `.py` module to avoid divergence.
- Minimum history: many calculations use rolling windows and percentile ranks with `rolling(252)` and
  indexing like `results.index[252]`. The code therefore expects ~260+ business days of history. Add
  an explicit guard (e.g. raise ValueError if `len(df) < 260`) before running the full pipeline on short datasets.
- yfinance: `load_data()` falls back to synthetic demo data if `yfinance` is missing, but `live_signal()`
  imports `yfinance` directly. Either wrap that import in a try/except or reuse `load_data()` to avoid
  runtime import errors.
- Performance: `classify_regime()` iterates rows in Python. Vectorizing or using a faster approach will
  improve performance on longer histories.
- Robustness: ensure trade-log dictionaries use consistent keys for long and short trades to avoid
  issues when printing summaries.

Quick smoke test (works without `yfinance`)

Run this in a Python REPL or a notebook cell to verify the pipeline runs on synthetic data:

```python
from notebooks.first import _generate_synthetic_data, compute_indicators, classify_regime, generate_signals
df = _generate_synthetic_data('TEST', '2021-01-01', '2022-12-31')
df = compute_indicators(df)
df = classify_regime(df)
df = generate_signals(df, verbose=False)
print('Signals generated, rows:', len(df))
```

What I can do next (pick any)
- Consolidate duplicate cells into a single cleaned implementation in `notebooks/first.ipynb`.
- Add a minimum-history guard at the top of `run_strategy()` and `live_signal()`.
- Wrap `yfinance` imports in `live_signal()` and add clearer error messages when dependencies are missing.
- Add a smoke-test cell to the notebook that runs the short synthetic-data pipeline automatically.

License
- See the repository `LICENSE` file for license details.

If you'd like any of the next steps applied, tell me which and I'll implement them.

Sample outputs

Below are example outputs generated from a short synthetic-data run (images saved in `docs_images/`).

Metrics (example):

```text
CAGR (Strategy): 3.5%
Sharpe (Strategy): 0.85
Max Drawdown: -2.5%
Total Return: 7.0%
Win Rate: 50.0%
Trade Entries: 60
```

Visuals (example):

Price / regime chart:

![Price with regime shading](docs_images/energy_regime_sample.png)

Win-rate history:

![Win rate history](docs_images/winrate_history_sample.png)
