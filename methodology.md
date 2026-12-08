# Analytical Methodology

## 1. Data Collection

Historical market data was collected for Bitcoin (BTC/USD), Gold (XAU/USD) and the S&P 500 Index.

- Data period: December 2020 – December 2025
- Performance measurement period: January 2021 – December 2025
- Baseline date: December 31, 2020
- Analytical tool: Google Sheets

## 2. Data Cleaning and Preparation

The datasets were assessed for:

- Missing values
- Duplicate dates
- Invalid numerical observations
- Non-positive prices
- Chronological consistency
- OHLC price consistency for Gold

Spreadsheet functions used included COUNT, COUNTA, COUNTUNIQUE, COUNTIF, FILTER and ISNUMBER.

Missing S&P 500 observations were excluded before calculating trading-day returns.

## 3. Descriptive Statistics

The following statistical measures were calculated:

- Maximum closing price
- Minimum closing price
- Average closing price
- Price range
- Dates of highest and lowest closing prices

Functions used: MAX, MIN, AVERAGE, XLOOKUP, INDEX and MATCH.

## 4. Daily Return Calculation

Daily returns measure the percentage change between consecutive available closing prices.

Formula:

`Daily Return = (Current Price - Previous Price) / Previous Price`

Google Sheets example:

`=(B3-B2)/B2`

## 5. Monthly Return Calculation

Monthly closing prices were obtained using the last available observation for each calendar month.

EOMONTH and XLOOKUP were used to construct and align the monthly datasets.

`Monthly Return = (Current Month Close - Previous Month Close) / Previous Month Close`

The comparative analysis contained 60 monthly returns for each asset.

## 6. Cumulative Return

Cumulative return measures total price appreciation over the study period.

`Cumulative Return = (Ending Price / Starting Price) - 1`

An independent calculation using compounded monthly returns was performed for internal validation.

## 7. Compound Annual Growth Rate (CAGR)

CAGR measures the equivalent annual compounded growth rate over the five-year performance period.

`CAGR = (Ending Price / Starting Price)^(1/5) - 1`

## 8. Volatility Analysis

Volatility was measured using the sample standard deviation of returns.

Daily volatility:

`=STDEV.S(Return_Range)`

Annualized daily volatility:

- Bitcoin: Daily Volatility × SQRT(365)
- Gold and S&P 500: Daily Volatility × SQRT(252)

For consistent cross-asset comparison, annualized monthly volatility was used.

`=STDEV.S(Monthly_Return_Range)*SQRT(12)`

## 9. Correlation Analysis

Pearson correlation coefficients were calculated using aligned monthly returns.

Google Sheets function:

`=CORREL(Asset1_Returns,Asset2_Returns)`

A correlation matrix and conditional formatting heatmap were developed to visualize relationships between the assets.

## 10. Base-100 Normalization

Asset prices were normalized to a common starting value of 100 to compare relative growth despite differences in original price levels.

`Indexed Value = (Current Price / Baseline Price) × 100`

## 11. Risk-Return Analysis

A simplified return-to-risk ratio was calculated by dividing CAGR by annualized monthly volatility.

`Return-to-Risk Ratio = CAGR / Annualized Volatility`

This measure is not the Sharpe ratio because no risk-free rate was deducted.

## 12. Diagnostic Analysis

The dates of significant positive and negative daily returns were identified and compared with contemporaneous financial news.

This approach provided historical context for major market movements without assuming that correlation establishes causation.

## 13. Dashboard Development

The analytical dashboard incorporated:

- Cumulative return KPI cards
- Comparative growth visualization
- Annualized volatility chart
- Risk-return scatter chart
- Key findings and insights
- Conclusion and analytical limitations

## 14. Data Validation

Internal validation checks included:

- Monthly return counts
- Starting indexed values
- Ending indexed values
- Recalculated cumulative returns
- Recalculated annualized volatility
- Differences between alternative return calculations

IF, AND and ROUND functions were used to create automated PASS/FAIL indicators.

These checks assessed internal consistency rather than independently verifying the original market data.

## 15. Data Governance

Third-party datasets were retained privately. Public redistribution of original datasets and detailed historical series remains subject to the respective providers' usage permissions.

## 16. Analytical Limitations

The analysis excludes transaction costs, taxes, inflation and dividends. Annualized volatility is an estimate based on historical observations. The S&P 500 results represent price returns rather than total returns.

Historical performance does not guarantee future results.
