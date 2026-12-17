# 🎵 K-Pop "Big Four" Stock Market Analysis (2020–2026)

An exploratory financial data analysis of South Korea's four major entertainment agencies: **SM Entertainment**, **HYBE**, **JYP Entertainment**, and **YG Entertainment**. 

This project examines daily return volatility, extreme market swings (outliers), and inter-agency return correlations from October 2020 through December 2026.

##  Project Objectives
- Compare daily stock volatility and risk dispersion across the "Big Four" agencies.
- Identify extreme single-day gains and losses (outliers).
- Evaluate whether the four agencies move together as a unified sector or respond to independent corporate catalysts.

##  Tools & Libraries
- **Python 3**
- **Pandas** (data manipulation, return calculation, correlation matrix)
- **Matplotlib** (custom visualizations built from scratch without high-level wrappers)
- **Jupyter Notebook**

## 📊 Visualizations & Key Findings

### 1. Daily Stock Volatility (Boxplot)
![Daily Stock Volatility](BigFourKpop_StockVolatility.png)

- **Normal trading days (Interquartile Range):** Across all four agencies, 50% of daily returns fluctuate narrowly between roughly **-1.5% and +1.8%**.
- **Lowest daily risk:** **JYP Entertainment** displays the tightest box and smallest dispersion, indicating the most stable day-to-day behavior.
- **Extreme outliers:** While **YG** experienced the largest single-day positive spike (+25.6%), **SM** (-23.5%) and **HYBE** (-24.9%) recorded the deepest single-day drops.

### 2. Return Correlation Matrix (Heatmap)
![Stock Correlation Heatmap](BigFourKpop_StockCorrelation.png)

- **The Traditional "Big Three" Move Together:** **JYP & YG (0.63)**, **SM & JYP (0.63)**, and **SM & YG (0.61)** show a moderate-to-high positive correlation, reflecting shared sensitivity to broader K-Pop industry news in South Korea.
- **HYBE's Independence:** **HYBE** holds the lowest correlation with all peers (notably **0.49** with SM), driven by its broader global revenue diversification (international acquisitions, platform ecosystem, and global artist roster).

##  Conclusions
For portfolio diversification within the entertainment sector, combining one of the traditional "Big Three" agencies (SM, JYP, YG) with **HYBE** offers slightly lower co-movement than pairing traditional peers together.
For portfolio diversification within the entertainment sector, combining one of the traditional "Big Three" agencies (SM, JYP, YG) with **HYBE** offers slightly lower co-movement than pairing traditional peers together.
