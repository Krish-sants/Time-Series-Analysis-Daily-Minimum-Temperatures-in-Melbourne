# 📈 Time Series Analysis — Daily Minimum Temperatures in Melbourne

> **Assignment 4 | Python Time Series Analysis**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Project Overview

This project performs a complete **time series analysis** on daily minimum temperature recordings from Melbourne, Australia spanning **1981 to 1990** (3,649 daily records). The analysis covers data preparation, custom Python functions, trend visualisation, and data-driven insights.

---

## 📂 Repository Structure

```
📦 time-series-melbourne-temps/
├── 📓 Assignment_4_Time_Series.ipynb   ← Main Jupyter Notebook (fully executed)
├── 📄 daily-min-temperatures.csv       ← Source dataset
└── 📄 README.md                        ← This file
```

---

## 📊 Dataset

| Property | Detail |
|---|---|
| **Source** | [Jason Brownlee / Datasets on GitHub](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv) |
| **Period** | 1 Jan 1981 — 31 Dec 1990 |
| **Records** | 3,649 daily observations |
| **Columns** | `Date` (datetime), `Temp` (°C) |
| **Location** | Melbourne, Australia |

---

## ✅ Tasks Completed

### 1. Data Preparation
- Loaded dataset using `pandas`
- Converted `Date` column to `datetime` format
- Extracted `Year` and `Month` into separate columns
- Validated data types and checked for nulls

### 2. Custom Python Function
```python
def monthly_avg_temp(df: pd.DataFrame, year: int) -> pd.DataFrame:
    """Returns the average daily minimum temperature for each month in a given year."""
```
- Applied to **1988** → returns a clean 12-row summary table
- Identifies hottest month: **January (17.15°C)** and coldest: **July (6.69°C)**

### 3. Visualisations

| Chart | Description |
|---|---|
| 📉 Full time series | Daily temps 1981–1990 with 90-day rolling average trend line |
| 📊 1988 monthly bar chart | Avg min temp per month, hottest/coldest colour-coded |
| 🌡️ Decade heatmap | Year × Month grid of average temperatures across all 10 years |

### 4. Key Insights

- **Southern Hemisphere seasonality** — temperatures peak Jan–Feb (~17°C) and dip Jun–Jul (~7°C), the opposite of the Northern Hemisphere
- **~10°C annual range** — characteristic of Melbourne's moderate maritime climate
- **Stable decade** — no significant warming or cooling trend observed across 1981–1990
- **Daily variability** — standard deviation of ~4°C; individual days can swing well above or below the monthly average

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading, datetime handling, groupby aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Time series and bar chart plotting |
| `seaborn` | Heatmap visualisation |

---

## 🚀 How to Run

```bash
# 1. Clone this repository
git clone https://github.com/Krish-sants/time-series-melbourne-temps.git
cd time-series-melbourne-temps

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook Assignment_4_Time_Series.ipynb

# 4. Github Profile
Github link : https://github.com/Krish-sants
```

> **Note:** The dataset CSV is included in the repo. No external downloads needed.

---

Author

Krishanu Santra

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT) — free to use and adapt with attribution.
