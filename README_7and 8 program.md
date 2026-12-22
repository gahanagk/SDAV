# SDAV Lab Programs 7 and 8

This repository contains two Python Jupyter Notebook programs for
Statistical Data Analysis and Visualization (SDAV).

## Program 7: Hypothesis Testing

**Notebook:** `sdavlabprogram7(1).ipynb`

This program demonstrates statistical hypothesis tests using NumPy,
SciPy, and Matplotlib.

### Topics covered

-   One-sample t-test: compares a sample mean with a specified
    population mean.
-   Two-sample t-test: compares the means of two independent groups.
-   Paired t-test: compares measurements taken from the same subjects
    before and after.
-   Chi-square goodness-of-fit test: checks whether observed frequencies
    match expected frequencies.
-   Chi-square test of independence: checks whether two categorical
    variables are associated.
-   Visualizations: compares t and normal distributions, plots paired
    measurements, and compares observed and expected dice-roll
    frequencies.

The program uses sample datasets defined directly in the notebook and
prints test statistics, p-values, and decisions using a significance
level of 0.05.

## Program 8: Time Series Analysis and Forecasting

**Notebook:** `sdavlabprogram8(1).ipynb`

This program creates a monthly sample time series and demonstrates
common time-series analysis and forecasting methods.

### Topics covered

-   Additive seasonal decomposition into trend, seasonal, and residual
    components.
-   Moving averages with windows of 3, 6, and 12 periods.
-   Holt-Winters additive exponential smoothing.
-   Augmented Dickey-Fuller (ADF) stationarity tests on the original and
    first-differenced series.
-   Autocorrelation (ACF) and partial autocorrelation (PACF) plots.
-   ARIMA model fitting with seasonal terms.
-   Forecast evaluation using RMSE and MAPE.
-   A plot comparing training data, actual test data, and forecast
    values.

The notebook generates a synthetic monthly series with trend,
seasonality, and random noise. It uses the final 12 observations as the
test set and forecasts those 12 periods.

## Requirements

Install Python 3 and the required libraries:

``` bash
pip install numpy pandas matplotlib scipy statsmodels jupyter
```

## How to Run

1.  Download or clone the repository.

2.  Open a terminal in the project folder.

3.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

4.  Open either notebook:

    -   `sdavlabprogram7(1).ipynb`
    -   `sdavlabprogram8(1).ipynb`

5.  Run the cells from top to bottom.

You can also open the notebooks in JupyterLab or Visual Studio Code with
the Jupyter extension.

## Notes

-   Both programs use sample data included in the notebooks; no external
    dataset is required.
-   Program 7 uses a fixed random seed for reproducibility, although its
    displayed test datasets are explicitly defined.
-   Program 8 generates synthetic monthly observations using a fixed
    random seed.
-   Statistical results and forecasts may depend on the data and model
    settings.

## Author

Add your name, class, department, and institution details here.
