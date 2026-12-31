# S&P 500 Momentum Backtesting

**A historical simulation comparing a 12-month stock momentum signal with an S&P 500 benchmark.**

This research exercise covers financial data preparation, rolling signals, monthly return calculations, and visual evaluation using Python, pandas, NumPy and Matplotlib.

## Strategy design

At each month-end, the strategy ranks stocks by their average monthly return over the previous 12 observations. Stocks whose descending rank is at most 20 are flagged. The evaluation multiplies the signal by the subsequent monthly return, equivalent to a nominal $1 position per flagged stock. The benchmark computes $20 times each monthly S&P 500 index return.

~~~mermaid
flowchart LR
  A[Stock prices and index CSV] --> B[Data loading and downcasting]
  B --> C[Month-end resampling and returns]
  C --> D[Rolling 12-month average]
  D --> E[Monthly rank and signal]
  E --> F[Next-period stock PnL]
  C --> G[Benchmark PnL]
  F --> H[Reports and comparison plot]
  G --> H
~~~

## Recorded results

The repository's [results report](results/results.txt) contains these historical simulation outputs for the original experiment (the previous README recorded 2001–2014). The input CSVs are not committed, so these figures have not been reproduced from this checkout.

| Simulation | Total PnL | PnL / nominal amount invested |
| --- | ---: | ---: |
| Top-20 momentum signal | $68.53 | 2.18% |
| S&P 500 benchmark | $11.59 | 0.32% |

![Recorded cumulative performance](results/plots/performance.png)

This is an additive PnL plot, not compounded portfolio performance or an annualized return. It does not establish investable alpha.

## Getting started

From the repository root:

```bash
git clone https://github.com/oldvibe/backtesting-sp500.git
cd backtesting-sp500
python3 -m venv .local-venv
source .local-venv/bin/activate
pip install -r requirements.txt
mkdir -p data results/plots
```

Supply the original or equivalent data files:

| File | Required CSV schema |
| --- | --- |
| `data/stock_prices.csv` | `Date`, one numeric price column per ticker |
| `data/sp500.csv` | `Date`, `Adjusted Close` |

The original source of those files is not documented in this repository. Do not assume a replacement dataset is equivalent.

```bash
python scripts/main.py
jupyter notebook notebook/analysis.ipynb
```

## Implementation

| Module | Responsibility |
| --- | --- |
| [memory_reducer.py](scripts/memory_reducer.py) | Load CSVs, attempt date parsing and cast numeric columns to smaller dtypes |
| [preprocessing.py](scripts/preprocessing.py) | Reshape wide prices, resample month-end, filter extreme prices and returns, forward-fill missing returns |
| [create_signal.py](scripts/create_signal.py) | Rolling monthly mean by ticker and cross-sectional ranking |
| [backtester.py](scripts/backtester.py) | Compute nominal strategy and benchmark PnL, write report and plot |
| [main.py](scripts/main.py) | Orchestrate the pipeline |
| [analysis.ipynb](notebook/analysis.ipynb) | Exploration and experiment notebook |

Prices outside $0.10–$10,000 are filtered. Monthly return values above 100% or below −50% are flagged outside 2008–2009. Floating-point downcasting to float32 reduces memory use but may reduce precision.

## Research limitations

- Input provenance and point-in-time S&P 500 membership are not established, so survivorship and corporate-action effects remain possible.
- Forward-filling returns, including future returns, and removing price observations may distort the simulated PnL; the historical data has known quality issues.
- The stock series uses future returns aligned to signal dates, whereas the benchmark uses past returns; a rigorous comparison would align holding periods and capital allocation.
- Ranking ties or insufficient historical observations can yield fewer or different selections than a strict twenty-stock portfolio.
- The calculation does not model trading costs, slippage, compounding, dividends or risk-adjusted statistics.
- There is no checked-in automated test suite or independent out-of-sample validation.

Educational historical experiment only; not financial advice or evidence of future returns.
