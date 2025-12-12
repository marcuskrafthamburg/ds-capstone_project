# NetInflows Forecasting

A forecasting solution for monthly NetInflows in financial services, demonstrating why traditional approaches fail and how problem redefinition leads to success.

## The Challenge

Predicting monthly NetInflows with MAPE < 15% seemed straightforward - until we discovered that **22.7% of days account for 76% of total volume**. These "whale transactions" (>50k EUR) make traditional forecasting impossible.

## The Solution

Instead of predicting total NetInflows, we:
1. **Separate** whale transactions from normal flow
2. **Predict** normal flow with ARIMA (23.4% MAPE)
3. **Model** whale flow probabilistically

## Results

| Approach | MAPE |
|----------|------|
| ARIMA on Total | 130% ❌ |
| ML on Total | 100%+ ❌ |
| **ARIMA on Normal** | **23%** ✅ |

## Project Structure

```
├── NetInflows_Forecasting_Journey.ipynb  # Complete analysis notebook
├── daily_netinflows.csv                   # Input data (you provide)
├── requirements.txt                       # Python dependencies
└── README.md                              # This file
```

## Data Requirements

The notebook expects a CSV file `daily_netinflows.csv` with:

| Column | Type | Description |
|--------|------|-------------|
| Date | datetime | Transaction date (YYYY-MM-DD) |
| NetInflows | float | Daily net inflows in EUR |

Example:
```csv
Date,NetInflows
2021-01-04,12543.50
2021-01-05,-8721.00
2021-01-06,156000.00
...
```

## Installation

```bash
# Create virtual environment
python -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

1. Place your `daily_netinflows.csv` in the same directory as the notebook
2. Open the notebook:
   ```bash
   jupyter notebook NetInflows_Forecasting_Journey.ipynb
   ```
3. Run all cells

## Key Findings

### Whale Statistics
- **Threshold:** 50,000 EUR (daily absolute value)
- **Frequency:** 22.7% of days
- **Impact:** 76% of total volume
- **Volatility:** 9x higher than normal flow

### Feature Correlations
All engineered features showed weak correlation with target (max |r| = 0.31):
- IsYearEnd: -0.31
- Quarter: -0.29
- Month: -0.25
- Lag_6m: -0.24

This explains why ML models failed to outperform ARIMA.

### Whale Component Formula
```
Whale_Expected = (50% × Median + 30% × Regime + 20% × Seasonal) + ½ × Q-Boost
```

Components:
- **Median:** Historical baseline
- **Regime:** Markov Chain transition probabilities (HIGH/LOW)
- **Seasonal:** Monthly factors (Jun/Nov high, Aug/Oct negative)
- **Q-Boost:** Quarter-end effect (+141k EUR)

## Lessons Learned

1. **More data ≠ better predictions** - Daily was worse than monthly
2. **ML isn't always better** - ARIMA outperformed RandomForest for time series
3. **Separate the unpredictable** - Whale transactions can't be forecast
4. **Redefine the problem** - Forecast what's forecastable, quantify the rest

## License

Internal use only.
