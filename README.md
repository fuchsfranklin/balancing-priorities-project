# Pure Indexing, Flirting with Factor Tilts, and Finding Intermediaries

A blog post exploring index fund inefficiencies and DFA/Avantis alternatives to the traditional three-fund portfolio.

## Read the post

[blog/index.md](blog/index.md) has the full post, with the code and charts.

## Overview

This post examines whether Dimensional Fund Advisors (DFA) ETFs can serve as improved replacements for traditional index funds like VTI and VXUS, without fully committing to factor investing.

## Method and main result

`blog/factor_regression_analysis.py` regresses each fund's monthly excess return on the Fama-French five factors (market, size, value, profitability, investment), using US factors for VTI and DFUS and a developed plus emerging composite for VXUS and DFAX. The overlap window is October 2021 to December 2024, which is only 39 months, so none of the alphas is significant (every |t| is below 2).

| Fund | Market | Size (SMB) | Value (HML) | Profitability (RMW) | R² |
|---|---|---|---|---|---|
| VTI | 1.00 | 0.01 | -0.01 | 0.03 | 0.999 |
| DFUS | 1.00 | -0.01 | 0.00 | 0.05 | 0.999 |
| VXUS | 1.01 | -0.39 | -0.10 | -0.19 | 0.992 |
| DFAX | 1.04 | -0.21 | 0.11 | 0.01 | 0.989 |

On the US side, DFUS is close to a drop-in for VTI: the loadings are nearly identical. Internationally DFAX isn't. Next to VXUS it leans toward smaller and cheaper stocks (size +0.17, value +0.21), so swapping one for the other is a factor tilt, not a like-for-like replacement. I re-ran the script on 28 Nov 2026 and got the numbers above.

## Repository structure

```
├── blog/
│   ├── index.md                      # Main blog post
│   ├── vti_vxus_mix_comparison.py    # US vs International mix analysis
│   ├── vti_dfus_comparison.py        # VTI vs DFUS comparison
│   ├── vxus_dfax_comparison.py       # VXUS vs DFAX comparison
│   ├── factor_regression_analysis.py # Fama-French 5-factor regressions
│   └── *.png                         # Generated visualizations
├── data/
│   ├── prices_data.csv               # ETF price data (from Tiingo API)
│   ├── F-F_Research_Data_5_Factors_2x3.csv    # US factors
│   ├── Developed_ex_US_5_Factors.csv          # Developed ex-US factors
│   └── Emerging_5_Factors.csv                 # Emerging market factors
├── deprecated/                       # Original portfolio dashboard project
├── .env                              # your TIINGO_API_KEY (not committed; see .gitignore)
├── requirements.txt                  # Python dependencies
└── README.md
```

## Data sources

- ETF prices: end-of-day history from the [Tiingo API](https://www.tiingo.com/)
- Factor returns: Fama-French five-factor files from the [Ken French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

## Disclaimer

This analysis is for educational purposes only. Not financial advice. Past performance does not guarantee future results.
