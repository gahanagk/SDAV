# Program 1 – SMS Spam Detection and Text Analysis

## Objective
To explore an SMS message dataset and examine the differences between spam and ham (non-spam) messages.

## Dataset
The program downloads the SMS Spam Collection dataset from the UCI Machine Learning Repository and reads the `SMSSpamCollection` file. The data contains message labels and message text.

## Python Libraries Used
- `pandas` – loading and working with the dataset
- `numpy` – numerical operations
- `matplotlib` – plotting charts
- `urllib.request`, `zipfile`, `ssl`, `certifi` – downloading and extracting the dataset
- `scikit-learn` (`CountVectorizer`) – counting words in messages
- `wordcloud` – generating word clouds

## Implementation
1. Creates a dataset folder and downloads/extracts the dataset if the data file is not already present.
2. Loads the messages with the columns `label` and `message`.
3. Displays the dataset shape, sample records, and missing-value counts.
4. Calculates the number and percentage of ham and spam messages and plots their distribution.
5. Extracts the most frequent words separately from spam and ham messages using `CountVectorizer`.
6. Displays bar charts and word clouds for the two message categories.
7. Demonstrates document-term matrix creation using sample messages.

## Outputs
The notebook displays dataset information, missing-value counts, class counts and percentages, a ham/spam distribution chart, frequent-word tables and charts, word clouds, and a sample document-term matrix.

## Note
The README describes the operations present in the notebook. It does not claim that a machine-learning classifier is trained or evaluated.

---

# Program 2 – Manufacturing Quality Control

## Objective
To study manufacturing quality measurements using simulated defect counts and component dimensions, and to apply probability distributions and statistical tests.

## Data
The notebook generates synthetic teaching data:
- Daily defect counts using a Poisson distribution.
- Component dimensions using a Normal distribution.

## Python Libraries Used
- `numpy` – generating numerical data
- `pandas` – organizing and summarizing data
- `matplotlib` and `seaborn` – visualizations
- `scipy.stats` – probability distributions and statistical tests
- `pathlib` and `urllib.request` – imported in the notebook

## Implementation
1. Sets a random seed and visualization settings.
2. Simulates daily defect counts with a Poisson distribution.
3. Calculates the sample mean and variance and compares observed counts with expected Poisson counts.
4. Performs a chi-square goodness-of-fit test for the defect-count data and displays the statistic, p-value, and decision at the stated significance level.
5. Simulates component dimensions from a Normal distribution using a target mean and process standard deviation.
6. Displays descriptive statistics and plots the measurements with the generating Normal density.
7. Calculates the proportions of measurements within one, two, and three standard deviations.
8. Performs a Normal-distribution goodness-of-fit analysis on the simulated dimensions.

## Outputs
The notebook displays simulated data, summary statistics, observed-versus-expected defect counts, the chi-square test result, a component-dimension histogram with a Normal density curve, standard-deviation proportions, and the Normal goodness-of-fit analysis.

---

# Program 3 – House Price Analysis

## Objective
To explore housing data, examine relationships between selected variables and sale price, and perform simple linear regression.

## Dataset
The notebook checks for the Google Colab California housing training dataset at `sample_data/california_housing_train.csv`. It renames selected California housing columns to the names expected by the analysis, such as `SalePrice` and `Gr Liv Area`. These are mapped column names in the notebook; they do not change the original meaning of the California housing measurements.

## Python Libraries Used
- `pandas` – data loading and manipulation
- `numpy` – numerical calculations
- `matplotlib` – plots
- `seaborn` – correlation heatmap
- `pathlib` and `os` – path handling

## Implementation
1. Checks for the Colab sample dataset and loads it; otherwise, the notebook raises a `FileNotFoundError`.
2. Renames selected columns and reports the dataset dimensions.
3. Selects the variables used for analysis and checks data types, missing values, and descriptive statistics.
4. Plots the relationship between the mapped living-area variable and sale price.
5. Calculates Pearson and Spearman correlations and displays correlation matrices.
6. Creates a Pearson correlation heatmap.
7. Calculates the slope and intercept of a simple least-squares regression manually.
8. Calculates predicted prices, residuals, and the sum of squared errors, and plots the regression line with the observations.

## Outputs
The notebook displays dataset details, descriptive statistics, missing-value information, scatter plots, correlation values and matrices, a heatmap, regression coefficients, predictions, residuals, sum of squared errors, and a regression plot.

---

# Program 4 – Student Performance Analysis

## Objective
To analyze students' final mathematics grades and compare the grade distributions between female and male students using descriptive and inferential statistics.

## Dataset
The notebook loads `student-mat.csv` from the UCI Student Performance dataset ZIP file. If downloading fails, it attempts to read the file from `../datasets/student-performance/student-mat.csv`.

## Python Libraries Used
- `numpy` and `pandas` – numerical operations and data handling
- `matplotlib` and `seaborn` – visualizations
- `scipy.stats` – statistical tests
- `statsmodels` – statistical modeling
- `scikit-learn` – train/test split, linear regression, and evaluation metrics (imported in the notebook)
- `urllib.request`, `zipfile`, and `io` – dataset download and extraction

## Implementation
1. Imports the required libraries and sets reproducibility and visualization options.
2. Downloads and extracts `student-mat.csv`, with a local-file fallback.
3. Displays the first records, dataset dimensions, column information, missing-value count, and duplicate-row count.
4. Summarizes the final mathematics grade column `G3`.
5. Plots the distribution of final grades and compares grades by gender using a box plot.
6. Separates the female and male grade values.
7. Performs Welch's independent two-sample t-test and makes a decision using the notebook's significance level.
8. Calculates the mean difference, pooled standard deviation, and Cohen's d, and obtains a 95% confidence interval for the Welch test.

## Outputs
The notebook displays dataset information, descriptive statistics, a grade histogram, a gender-wise summary, a box plot, t-test statistic and p-value, hypothesis-test decision, mean difference, pooled standard deviation, Cohen's d, and confidence interval.

---

# Program 5 – Stock Market Analysis and Forecasting

## Objective
To analyze historical Infosys stock data, calculate and study returns, and apply time-series analysis and forecasting methods.

## Dataset
The notebook downloads three years of daily adjusted stock data for the ticker `INFY.NS` using `yfinance`. It saves the downloaded data as `INFY_NS_3y.csv` in `../datasets/raw/oe5_stock_market/`.

## Python Libraries Used
- `pandas` and `numpy` – data handling and numerical calculations
- `matplotlib` – charts
- `yfinance` – downloading stock data
- `scipy.stats` – statistical calculations and tests
- `statsmodels` – stationarity tests, seasonal decomposition, autocorrelation analysis, ARIMA, and diagnostic testing
- `scikit-learn.metrics` – forecast error metrics
- `pathlib` and `pandas.tseries.offsets.BDay` – file paths and business-day dates

## Implementation
1. Downloads daily `INFY.NS` data for a three-year period.
2. Saves the dataset and displays sample records, dimensions, date range, missing values, and duplicate dates.
3. Plots the historical closing price.
4. Calculates simple returns and log returns.
5. Summarizes return statistics and plots the distribution of log returns with a Normal curve.
6. Calculates statistical measures and performs normality tests.
7. The notebook also imports and uses time-series methods including the Augmented Dickey-Fuller test, seasonal decomposition, ACF/PACF plots, ARIMA, Exponential Smoothing, and Ljung–Box diagnostics, along with forecast error metrics.

## Outputs
The notebook displays downloaded stock records, data inspection results, closing-price and return charts, return summaries, statistical measures, normality-test results, and time-series analysis/forecast outputs generated by its later cells.

---

# Program 6 – COVID-19 Data Analysis

## Objective
To analyze reported COVID-19 cases and deaths for India over time, using descriptive analysis, visualizations, and linear regression.

## Dataset
The notebook attempts to read the Our World in Data COVID-19 dataset from its online CSV source. If the remote data cannot be fetched, it generates mock demonstration data for India covering the dates created in the notebook. The fallback data is synthetic and should not be interpreted as actual reported COVID-19 figures.

## Python Libraries Used
- `pandas` and `numpy` – data handling and numerical operations
- `matplotlib` and `seaborn` – visualizations
- `scikit-learn` – linear regression and evaluation metrics
- `urllib.error` – handling URL-related download errors

## Implementation
1. Sets visualization and pandas display options.
2. Attempts to load the online COVID-19 dataset and creates mock data if the download fails.
3. Displays dataset shape, date range, number of locations, and sample records.
4. Checks whether the required columns are present.
5. Filters the data for India, converts dates, sorts records, and removes invalid dates and duplicate dates.
6. Checks missing values, duplicate dates, and negative daily case or death values.
7. Displays descriptive statistics for daily new cases and deaths.
8. Plots cumulative reported cases and daily new cases.
9. Calculates and plots a seven-day moving average of daily new cases.
10. The notebook continues with analysis using the prepared COVID-19 time series and the imported regression tools.

## Outputs
The notebook displays dataset information, data-quality checks, descriptive statistics, a cumulative-cases chart, a daily-cases chart, and a daily-cases chart with the seven-day moving average, followed by the later analysis outputs in the notebook.
