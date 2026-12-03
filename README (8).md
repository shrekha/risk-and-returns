# Risk and Returns: The Sharpe Ratio

A Python notebook that compares two stocks, Amazon and Facebook, against the S&P 500 using the **Sharpe ratio**, a risk-adjusted measure of return introduced by William Sharpe in 1966. It uses daily 2016 price data and shows which stock gave more return per unit of risk.

## What Is the Sharpe Ratio?

The Sharpe ratio compares the average difference in returns between an investment and a benchmark to the standard deviation of that difference:

```
Sharpe ratio = mean(excess return) / std(excess return)
```

A higher value means more reward for a given amount of risk. Here, the S&P 500 is the benchmark instead of the risk-free rate, and the ratio is annualized by multiplying the daily value by the square root of 252 trading days.

## Dataset

| File | Contents |
|------|----------|
| `datasets/stock_data.csv` | Daily prices for Amazon and Facebook, 252 trading days (2016-01-04 to 2016-12-30) |
| `datasets/benchmark_data.csv` | Daily S&P 500 index values for the same period |

## Project Structure

```
.
├── Project_Risk_and_Returns_The_Sharpe_Ratio.ipynb
├── datasets/
│   ├── stock_data.csv
│   └── benchmark_data.csv
└── README.md
```

## Requirements

- Python 3.6+
- pandas
- numpy
- matplotlib
- jupyter

```bash
pip install pandas numpy matplotlib jupyter
```

## Methodology

1. **Load data**: read both CSVs with a `Date` index and drop missing values.
2. **Explore**: inspect structure and summary statistics; plot the daily prices and the S&P 500.
3. **Daily returns**: `pct_change()` on the stock prices and on the S&P 500 (as a `Series`).
4. **Excess returns**: daily stock return minus daily S&P 500 return.
5. **Average excess return** (the reward) and **standard deviation of excess return** (the risk).
6. **Sharpe ratio**: average divided by standard deviation, then multiplied by `np.sqrt(252)` to annualize.

## Key Statistics

From the notebook's summary tables (daily excess returns vs. S&P 500):

| | Amazon | Facebook |
|---|--------|----------|
| Mean | 0.000360 | 0.000168 |
| Standard deviation | 0.016126 | 0.015439 |
| Daily Sharpe ratio (mean / std) | ≈ 0.022 | ≈ 0.011 |
| Annualized Sharpe ratio (× √252) | ≈ 0.35 | ≈ 0.17 |

The Sharpe ratio values are computed from the printed means and standard deviations. The notebook plots them as a bar chart but does not print them.

## Conclusion

In 2016, Amazon's Sharpe ratio was about twice Facebook's. Amazon delivered more return relative to the S&P 500 for each unit of risk taken. The gap came mostly from Amazon's higher average daily return, since the two stocks' risk was similar. The notebook's final cell chooses Amazon (`buy_amazon = True`).

## Usage

```bash
jupyter notebook Project_Risk_and_Returns_The_Sharpe_Ratio.ipynb
```

Place the two CSV files in a `datasets/` folder next to the notebook and run the cells in order.

## Notes

- The notebook uses the `fivethirtyeight` matplotlib style.
- Results cover a single year (2016) and two stocks, so they illustrate the method rather than support an investment decision.
- The notebook's saved output includes verbose matplotlib font `DEBUG` logs, which are harmless.
