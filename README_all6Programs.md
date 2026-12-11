# Statistical Data Analysis and Visualization (SDAV) – 6 Programs

This repository contains six Python/Jupyter Notebook programs covering probability, probability distributions, curve fitting, correlation, regression, sampling distributions, confidence intervals, and hypothesis testing.

## Requirements

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- SciPy
- Seaborn
- Pandas
- Statsmodels

Install the required packages:

```bash
pip install numpy matplotlib scipy seaborn pandas statsmodels jupyter
```

> You can also run the notebooks in Google Colab. Upload the `.ipynb` files and execute the cells from top to bottom.

## Programs Overview

| Program | Notebook | Main topic |
|---|---|---|
| 1 | `sdavlabprogram1.ipynb` | Basic probability, empirical probability and Bayes' theorem |
| 2 | `sdavlabprogram2(1).ipynb` | Discrete probability distributions |
| 3 | `sdavlabprogram3.ipynb` | Continuous distributions and Central Limit Theorem |
| 4 | `sdavlabprogram4.ipynb` | Curve fitting |
| 5 | `sdavlabprogram5.ipynb` | Correlation and regression |
| 6 | `sdavlabprogram6(2).ipynb` | Sampling distributions, confidence intervals and Z-tests |

---

## Program 1 – Basic Probability and Bayes' Theorem

**Objective:** To study basic probability concepts, verify empirical probability through simulation, apply Bayes' theorem, and visualize the convergence of empirical probability.

### Topics covered

1. **Classical probability:** Generates the sample space for tossing two coins and calculates the probability of getting two heads.
2. **Addition rule:** Uses a die to calculate the probability of the union of two events:
   \[
   P(A \cup B)=P(A)+P(B)-P(A \cap B)
   \]
3. **Empirical probability:** Simulates coin tosses for different numbers of trials (10, 100, 1,000 and 10,000) and compares the observed probability of heads.
4. **Bayes' theorem:** Calculates the probability of having a disease given a positive test result, using the disease probability, test sensitivity and false-positive rate.
5. **Visualization:** Plots empirical probability against the number of trials and shows its convergence towards the theoretical probability of 0.5.

### Libraries used

- NumPy – sample generation and numerical calculations
- Matplotlib – plotting
- itertools – generating the sample space

### Expected result

The notebook prints probability calculations and displays a convergence graph illustrating the Law of Large Numbers.

---

## Program 2 – Discrete Probability Distributions

**Objective:** To study and visualize Binomial, Poisson and Geometric probability distributions and calculate their important properties.

### Topics covered

1. **Binomial distribution:**
   - Uses \(n=20\) trials and success probability \(p=0.35\).
   - Calculates mean, variance, second moment, skewness, cumulative probability and probability mass.
   - Plots the Binomial PMF and marks its mean.

2. **Poisson distribution:**
   - Studies different average event rates \(\lambda=1,3,5,10\).
   - Calculates theoretical means and compares them with simulated sample means.
   - Plots Poisson PMFs for the selected values of \(\lambda\).

3. **Geometric distribution:**
   - Uses success probability \(p=0.3\).
   - Calculates the mean, probability of success on the first trial, and probability that the first success takes more than five trials.
   - Plots the Geometric PMF.

### Libraries used

- NumPy
- Matplotlib
- SciPy (`scipy.stats`)

### Expected result

The notebook displays numerical properties and probability calculations for all three discrete distributions, along with their PMF graphs.

---

## Program 3 – Continuous Distributions and Central Limit Theorem

**Objective:** To study Normal and Exponential distributions, verify important probability properties, demonstrate the Central Limit Theorem, and analyze moments.

### Topics covered

1. **Normal distribution:**
   - Examines Normal distributions with different means and standard deviations.
   - Calculates mean, variance, skewness and kurtosis.
   - Verifies the 68–95–99.7 rule for the standard Normal distribution.
   - Calculates Z-scores and percentiles for example examination scores.
   - Shows an application of Normal distributions in Xavier weight initialization.

2. **Exponential distribution:**
   - Studies different rate parameters \(\lambda\).
   - Calculates mean, variance and standard deviation.
   - Simulates exponential observations.
   - Demonstrates the memoryless property.

3. **Central Limit Theorem (CLT):**
   - Uses Uniform, Exponential and Binomial populations.
   - Compares sample means for sample sizes 1, 5, 30 and 100.
   - Demonstrates how the distribution of sample means becomes more concentrated and approximately Normal as sample size increases.

4. **Moments analysis:**
   - Calculates raw moments of the standard Normal distribution.
   - Calculates central moments from simulated Normal data.

5. **Visualization:**
   - Produces plots for the Normal and Exponential distributions and CLT-related results.

### Libraries used

- NumPy
- Matplotlib
- Seaborn
- SciPy
- Pandas

### Expected result

The notebook prints distribution properties, probability values, sample-mean summaries and moment calculations, and generates visualizations.

---

## Program 4 – Curve Fitting

**Objective:** To fit Linear, Quadratic, Exponential and Power curves to generated datasets and evaluate the fitted models using the coefficient of determination (\(R^2\)).

### Topics covered

1. **R-squared function:** Defines a function to calculate the coefficient of determination:
   \[
   R^2=1-\frac{SS_{\text{res}}}{SS_{\text{tot}}}
   \]
2. **Linear fitting:** Generates sample data and estimates the slope and intercept using the normal-equation formulas.
3. **Quadratic fitting:** Fits a second-degree polynomial using `numpy.polyfit`.
4. **Exponential fitting:** Linearizes the model using logarithms and fits the transformed data.
5. **Power fitting:** Uses logarithmic transformation to estimate the parameters of a power model.
6. **Visualization:** Displays observed data and fitted curves in four plots.

### Libraries used

- NumPy
- Matplotlib

### Expected result

The notebook prints the fitted equation and \(R^2\) value for each model and displays a 2-by-2 set of comparison plots.

---

## Program 5 – Correlation and Regression

**Objective:** To measure relationships between variables using Pearson and Spearman correlation and to calculate regression equations for prediction.

### Topics covered

1. **Pearson correlation:**
   - Uses study hours and examination marks as sample data.
   - Calculates Pearson's correlation coefficient manually.
   - Checks the result using `scipy.stats.pearsonr` and reports the p-value.

2. **Regression coefficients:**
   - Calculates the regression coefficients for Y on X and X on Y.
   - Checks the relationship between the product of the regression coefficients and the square of the correlation coefficient.

3. **Regression equations:**
   - Derives the two regression lines: Y on X and X on Y.

4. **Prediction:**
   - Predicts examination marks for a study time of 7.5 hours using the Y-on-X regression equation.

5. **Spearman rank correlation:**
   - Compares two judges' rankings.
   - Calculates Spearman's rank correlation manually and verifies it using SciPy.

6. **Visualization:**
   - Plots both regression lines and their intersection.
   - Displays a residual plot.
   - Displays a rank-correlation plot.

### Libraries used

- NumPy
- Matplotlib
- SciPy
- Statsmodels

### Expected result

The notebook prints correlation coefficients, p-values, regression coefficients, regression equations and a predicted mark, followed by three visualizations.

---

## Program 6 – Sampling Distributions, Confidence Intervals and Z-Tests

**Objective:** To understand sampling distributions, compare theoretical and simulated standard errors, construct confidence intervals, and perform Z-tests.

### Topics covered

1. **Population generation:** Creates a Normal population with mean 50 and standard deviation 10.
2. **Sampling distribution:**
   - Draws repeated samples of sizes 5, 10, 30, 50 and 100.
   - Calculates sample means.
   - Compares theoretical standard error \(\sigma/\sqrt{n}\) with simulated standard error.

3. **Confidence intervals:**
   - Draws a sample of 100 observations.
   - Calculates the sample mean and standard error.
   - Constructs 90%, 95% and 99% confidence intervals using the corresponding Z critical values.

4. **One-sample Z-test:**
   - Tests a sample mean against a hypothesized population mean of 50.
   - Calculates the Z statistic and two-tailed p-value.
   - Makes a decision at the 0.05 significance level.

5. **Z-test for proportion:**
   - Uses 90 successes out of 200 observations and a hypothesized proportion of 0.40.
   - Calculates the sample proportion, Z statistic and two-tailed p-value.

6. **Visualization:**
   - Plots sampling distributions for different sample sizes.
   - Shows the two-tailed Z-test rejection region.
   - Plots standard error against sample size.

### Libraries used

- NumPy
- Matplotlib
- SciPy

### Expected result

The notebook prints theoretical and simulated standard errors, confidence intervals, Z statistics, p-values and the one-sample Z-test decision. It also generates three plots.

---

## How to Run the Programs

1. Download or copy all six `.ipynb` files into one folder.
2. Install Python and the required libraries listed above.
3. Open a terminal in that folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open a program notebook, for example `sdavlabprogram1.ipynb`.
6. Select **Kernel → Restart & Run All** (or use **Run All**).
7. Repeat for the remaining notebooks.

## Notes

- Run the notebook cells in order, from top to bottom.
- The programs use generated or predefined example data; they do not require an external dataset.
- Random simulations use `np.random.seed(42)` in the notebooks where specified, helping make results reproducible.
- Graphs are displayed when the relevant visualization cells are executed.
- Program 2 uses SciPy's statistical distribution functions; Program 3 also imports Seaborn and Pandas; Program 5 imports Statsmodels.

## Learning Outcomes

After completing these six programs, students should be able to:

- Calculate classical and empirical probabilities and apply Bayes' theorem.
- Work with Binomial, Poisson, Geometric, Normal and Exponential distributions.
- Explain the Central Limit Theorem and analyze statistical moments.
- Fit mathematical curves to data and evaluate model fit using \(R^2\).
- Measure correlation and derive regression equations for prediction.
- Understand sampling distributions and standard error.
- Construct confidence intervals and perform basic Z-tests.
- Use Python libraries to perform statistical calculations and create graphs.
