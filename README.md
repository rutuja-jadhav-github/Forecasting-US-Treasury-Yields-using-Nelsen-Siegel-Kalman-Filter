# Do Macro Variables Improve Yield Curve Forecasts?

Final capstone project for the MS in Data Science, NYU Center for Data Science, Fall 2026.

## Poster
[Final poster (PDF)](https://rutuja-jadhav-github.github.io/Forecasting-US-Treasury-Yields-using-Nelsen-Siegel-Kalman-Filter/Dec10_Group16_Bluebell_Poster.pdf)


## About
We revisit Diebold, Rudebusch and Aruoba (2006), who describe the US Treasury yield curve with three Nelson-Siegel factors (level, slope, curvature), tracked by a Kalman filter. Instead of letting macro variables evolve inside the model, we treat them as outside inputs that push the factors, and ask whether this improves one-month-ahead yield curve forecasts.

**Data:** 336 monthly US Treasury curves (60 maturities), Jan 1998 to Dec 2025, with Jan to Sep 2026 held out for testing. Macro inputs: capacity utilization, the fed funds rate and PCE inflation.

**Main finding:** macro significantly improves the in-sample fit (likelihood-ratio test) but does not improve out-of-sample forecasts (walk-forward test, Jan 2010 to Sep 2026: 21.8 bp with macro vs 21.2 bp without).


## Analysis and Modelling
- `yield_curve_kalman.ipynb`: the full analysis (Nelson-Siegel + VAR, Kalman filter, maximum-likelihood fits, walk-forward backtest)
