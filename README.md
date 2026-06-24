# 📈 Retail Store Sales Forecasting — SARIMA

An end-to-end time-series forecasting project using classical statistical models (ARIMA/SARIMA) to predict daily retail sales for a German drug store chain. Built on the real Rossmann Store Sales dataset with 1M+ rows of historical data, the project covers the complete forecasting workflow — from stationarity testing and decomposition through to model selection, forecasting, and evaluation.

---

## 📊 Dataset

**Source:** [Rossmann Store Sales](https://www.kaggle.com/datasets/pratyushakar/rossmann-store-sales) — Kaggle

Real sales data from 1,115 Rossmann drug stores across Germany, covering daily sales from January 2013 to July 2015.

| File | Rows | Description |
|---|---|---|
| train.csv | 1,017,209 | Daily sales per store |
| store.csv | 1,115 | Store metadata |

**Focus:** Store 1 — 781 days of clean daily sales data after filtering closed days.

---

## 🔍 Project Workflow

### 1. Exploratory Data Analysis
- Visualized raw daily sales and monthly averages
- Identified recurring seasonal spikes in January and April each year
- Confirmed store revenue growing steadily from 2013 to 2015

### 2. Time Series Decomposition
- Decomposed the series into **Trend**, **Seasonality**, and **Residual** components using `seasonal_decompose`
- Confirmed clear weekly seasonality (period=7) and upward trend
- Identified January spikes as likely Christmas/New Year promotion effects

### 3. Stationarity Testing (ADF Test)
- Applied the **Augmented Dickey-Fuller test** to check for stationarity
- Result: p-value = 0.0000 → series is stationary → no differencing required (d=0)

### 4. Parameter Selection (ACF & PACF)
- Plotted **Autocorrelation Function (ACF)** and **Partial Autocorrelation Function (PACF)**
- Used plot cutoffs to estimate initial ARIMA parameters
- ACF spikes at lags 7, 14, 21 confirmed weekly seasonal pattern

### 5. Automated Model Selection (auto_arima)
- Used `pmdarima.auto_arima` to search across parameter combinations
- Evaluated 23 candidate models using **AIC (Akaike Information Criterion)**
- Best model selected: **SARIMA(1,0,1)(2,1,1,7)** with AIC = 12,494

### 6. Forecasting
- Trained on 751 days, tested on final 30 days
- Generated 30-day forecast with **95% confidence intervals**
- Visualized forecast against actual sales

### 7. Model Evaluation
- Measured accuracy using MAE, RMSE, and MAPE
- Analyzed residuals for patterns and bias

---

## 📉 Results

| Metric | Value |
|---|---|
| MAE (Mean Absolute Error) | 635.69 EUR |
| RMSE (Root Mean Squared Error) | 774.65 EUR |
| MAPE (Mean Absolute % Error) | 14.73% |
| Average Actual Sales | 4,540.57 EUR/day |
| Average Forecast | 4,633.59 EUR/day |

**✅ Good forecast — MAPE under 20%** for real-world retail data with promotions and holidays affecting sales patterns.

---

## 🔑 Key Findings

- **Strong weekly seasonality** — sales follow a highly consistent 7-day cycle throughout the entire dataset
- **January spikes** in 2014 and 2015 represent outlier promotional events not captured by the base model
- **Upward trend** — Store 1 revenue grew consistently over the 2.5-year period
- **SARIMA outperforms ARIMA** significantly by capturing the weekly seasonal component
- **Model bias is minimal** — average forecast (4,633 EUR) vs average actual (4,540 EUR), a difference of just 93 EUR/day

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| pandas | Data loading and manipulation |
| numpy | Numerical computations |
| statsmodels | SARIMAX model, ADF test, decomposition |
| pmdarima | Automated ARIMA parameter selection |
| matplotlib | All visualizations |
| VS Code | Development environment |

---

## 📁 Project Structure

```
rossmann-sales-forecasting/
│
├── data/
│   ├── train.csv                  # Raw training data (download from Kaggle)
│   └── store.csv                  # Store metadata
│
├── notebooks/
│   └── sales_forecasting.ipynb    # Main analysis and modelling notebook
│
├── visualizations/
│   ├── 01_raw_sales.png           # Daily and monthly sales trend
│   ├── 02_decomposition.png       # Trend, seasonality, residual breakdown
│   ├── 03_acf_pacf.png            # ACF and PACF parameter selection plots
│   ├── 04_forecast.png            # SARIMA forecast vs actual sales
│   └── 05_model_evaluation.png    # Actual vs predicted scatter + residuals
│
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

**1. Clone the repository**
```bash
git clone https://github.com/artimistic-afk/rossmann-sales-forecasting.git
cd rossmann-sales-forecasting
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib statsmodels pmdarima
```

**3. Download the dataset**

Download from [Kaggle](https://www.kaggle.com/datasets/pratyushakar/rossmann-store-sales), extract, and place `train.csv` and `store.csv` inside the `data/` folder.

**4. Run the notebook**

Open `notebooks/sales_forecasting.ipynb` in VS Code and run all cells top to bottom.

---

## 💡 Concepts Demonstrated

- **Time Series Decomposition** — separating trend, seasonality, and noise
- **Stationarity Testing** — Augmented Dickey-Fuller (ADF) test
- **ACF & PACF Analysis** — parameter estimation for ARIMA models
- **ARIMA/SARIMA Modelling** — classical statistical forecasting
- **Automated Parameter Selection** — pmdarima auto_arima with AIC optimization
- **Forecast Evaluation** — MAE, RMSE, MAPE metrics
- **Confidence Intervals** — probabilistic forecasting with 95% CI

---

## 📬 Contact

**Abdurrahman Tahir**
- GitHub: [artimistic-afk](https://github.com/artimistic-afk)
- LinkedIn: [abdurrahmantahir79](https://www.linkedin.com/in/abdurrahmantahir79/)
- Email: abdurrahmantahirwork@gmail.com