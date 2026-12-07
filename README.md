# Global Inflation & Unemployment — Macroeconomic Data Analysis

A cross-sectional econometric and clustering study examining the relationship between **inflation**, **unemployment (Phillips Curve)**, **GDP growth**, and **broad money supply (% of GDP)** across **123 countries** using **2024 World Bank World Development Indicators (WDI)** data.

Full research report with statistical outputs and visualizations: [`docs/DAB_II_Inflation_Unemployment_Report.pdf`](docs/DAB_II_Inflation_Unemployment_Report.pdf).

---

## Research Scope & Methodology

- **Data Source**: World Bank — World Development Indicators (WDI), 2024 cross-sectional dataset (`N = 123` countries for descriptive & OLS models; `N = 105` complete cases for cluster analysis).
- **Dependent Variable**: Consumer Price Inflation (`inflation`, %).
- **Explanatory Variables**:
  - `unemployment` — Labor market slack (% of total labor force)
  - `gdp_growth` — Real economic expansion (%)
  - `broad_money_pct_gdp` — Monetary depth / liquidity relative to GDP (%)
- **Methods**: Descriptive statistics, distribution & scatter visualizations, Ordinary Least Squares (OLS) regression, and K-Means / hierarchical economic clustering in **Stata**.

---

## Key Statistical Findings

### 1. Descriptive Statistics (`N = 123`)

| Variable | Mean | Std. Dev. | Min | Max | Key Interpretation |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Inflation (%)** | 4.86% | 8.24% | -12.30% | 58.51% | Right-skewed global distribution; mean exceeds median (3.27%) due to crisis-hit outliers |
| **Unemployment (%)** | 6.45% | 3.91% | 0.38% | 20.09% | Lowest relative dispersion across nations |
| **GDP Growth (%)** | 3.20% | 4.59% | -13.96% | 43.82% | Healthy global average with sharp contrast between recessions and commodity booms |
| **Broad Money (% GDP)** | 69.95% | 47.98% | 16.37% | 453.87% | Widest variation, separating developing markets from global financial hubs |

### 2. OLS Regression Model

$$\text{Inflation}_i = \beta_0 + \beta_1 \text{Unemployment}_i + \beta_2 \text{GDPGrowth}_i + \beta_3 \text{BroadMoney}_i + u_i$$

| Variable | Coefficient | Std. Error | t-stat | p-value |
| :--- | ---: | ---: | ---: | ---: |
| `unemployment` | -0.1566 | 0.1925 | -0.81 | 0.417 |
| `gdp_growth` | 0.0181 | 0.1646 | 0.11 | 0.913 |
| `broad_money_pct_gdp` | -0.0230 | 0.0157 | -1.46 | 0.146 |
| `_cons` (Intercept) | 7.4221 | 1.9608 | 3.79 | 0.000 |

- **Model Fit**: `R² = 0.0219`, `F(3, 119) = 0.89`, `Prob > F = 0.4494`.
- **Takeaway**: No strong universal cross-country Phillips Curve holds in 2024 alone; extreme inflation episodes are largely driven by country-specific currency crises, interest-rate policy, and supply shocks rather than domestic unemployment alone.

### 3. Macroeconomic Clustering (`N = 105`)

| Cluster | Countries (`n`) | Avg Inflation | Avg Unemployment | Avg GDP Growth | Avg Broad Money (% GDP) | Economic Profile |
| :---: | :---: | ---: | ---: | ---: | ---: | :--- |
| **1** | 2 (1.9%) | 5.99% | 6.13% | 27.06% | 20.49% | Commodity-boom high-growth outliers |
| **2** | 28 (26.7%) | 10.40% | 6.09% | 3.77% | 45.17% | High-inflation developing economies (e.g., currency-pressured markets) |
| **3** | 3 (2.9%) | 1.56% | 3.36% | 2.53% | 316.15% | Highly financialized global hubs (deep monetary liquidity, low inflation) |
| **4** | 72 (68.6%) | 3.26% | 6.80% | 2.52% | 72.63% | Stable mainstream economies with predictable operating conditions |

---

## Project Structure

```text
macroeconomic-inflation-analysis/
├── docs/
│   └── DAB_II_Inflation_Unemployment_Report.pdf   # Complete econometric report & Stata outputs
├── README.md
└── LICENSE
```

---

## Contributors

FAST-NUCES Karachi — Data Analysis for Business (DAB II) Course Project:
- **Sameed Ur Rehman** (`24K-5594`)
- **Faiiz Farhad** (`24K-5605`)
- **Ahmed Farooqi** (`24K-5548`)
- **Ammar Hasan** (`24F-5539`)

## License

This project is licensed under the [MIT License](LICENSE).
