# NSE Stock Market Analysis (College Project)

A college data analysis project that explores historical price data for five major NSE-listed stocks (**RELIANCE**, **TCS**, **INFOSYS**, **HDFCBANK**, and **WIPRO**) from **January 2022 to June 2026** using **Python** and **Power BI**.

It focuses on cleaning data, calculating helpful metrics, making charts, and building an interactive dashboard—without using machine learning or future price predictions[cite: 1, 2].

## What This Project Covers

- **Data Collection & Cleaning:** Downloaded daily stock data from Yahoo Finance (`yfinance`) and checked for missing or duplicate rows[cite: 1, 2, 4].
- **New Columns Added:** Calculated daily return %, cumulative return, 20-day moving average (`ma20`), intraday price range, and date parts (year, month, quarter, month name)[cite: 1, 4].
- **Charts & Analysis:** Generated 13 charts in Python (`pandas`, `NumPy`, `Matplotlib`) covering price trends, returns, volatility (risk), trading volume, correlations, yearly performance, and sector comparisons[cite: 1, 2, 4].
- **Power BI Dashboard:** Created a 3-page dashboard with filters, KPI cards, MACD and RSI visuals, a performance table, and an annual return heatmap[cite: 1, 4].

## Main Takeaways

- **RELIANCE** had the best overall return over the period[cite: 1, 2, 4].
- **HDFCBANK** stayed steadier with lower risk[cite: 1, 2, 4].
- **WIPRO** saw higher risk and sharper ups and downs, especially in 2022[cite: 1, 2, 4].
- **IT stocks** moved closely together and went through clear ups and downs across years[cite: 1, 2, 4].
- **High trading volume** did not automatically mean higher returns[cite: 1, 2, 4].

## Folder Structure

- `DATA/raw/` — Original CSV files for each stock
- `DATA/processed/` — Cleaned CSV files with added columns (created by Notebook 02)[cite: 2, 4]
- `NOTEBOOKS/` — Five Jupyter notebooks (`01_Introduction.ipynb` through `05_Summary_Insights.ipynb`)[cite: 2, 4]
- `OUTPUT/CHARTS/` — 13 saved chart images[cite: 2, 4]

## How to Run

1. Install the required Python packages:
   ```bash
   pip install pandas numpy matplotlib jupyter yfinance
