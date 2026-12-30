<div align="center">
  <img src="elementos/cabecalho_transp.png" alt="Cabeçalho" width="100%">
</div>

<div align="center">

# Probability and Statistics 

</div>

## About the repository

This repository stores all of the Jupyter Notebooks for the assignments and projects of this course, taken during the 2nd semester of the Bachelor's Degree in Science and Technology at Ilum Escola de Ciência. 

The directories for the assignments are numbered in the order they were due, so expect the first ones to cover more basic concepts, while they progressively get more complex as they go. Also, the text in the notebooks was written in Portuguese, as that is the language the course was taught in.


## Assignments

*Click on ▲ for a brief description of each assignment*


<details>
<summary><b>01 — <a href="./01_descriptive_statistics">Descriptive Statistics</a></b></summary>
<br>
Introduces descriptive statistics and the four data types (nominal, ordinal, discrete, and continuous) by exploring the 2026 Ilum Census dataset (137 responses). Cleans anomalous values and uses visualizations to analyze relationships such as sleep hours vs. olive preference, height vs. shoe size (highlighting how outliers affect mean vs. median), and favorite colors via the mode. Compares students' birth months against Brazilian demographic data from IBGE (2003–2008) to illustrate the Law of Small Numbers and avoid drawing hasty conclusions from small samples.
</details>

<details>
<summary><b>02 — <a href="./02_variable_samples">Variable Samples</a></b></summary>
<br>
Explores population vs. sample concepts, variance, standard deviation (with Bessel's correction), Standard Error of the Mean (SEM), and Relative Standard Error (RSE) on the critical temperature (critical_temp) of roughly 21,000 superconducting materials. Runs a custom bootstrap function with 50 samples with replacement across 5%–90% population fractions while tracking empirical dispersion and execution time. Uses polynomial and linear regressions to visualize the uncertainty–optimization trade-off, finding that a 47% sample keeps RSE at or below 1%.
</details>

<details>
<summary><b>03 — <a href="./03_monte_carlo">Monte Carlo</a></b></summary>
<br>
Applies the Monte Carlo Method across 10 million simulated spins of *Cassar Níquel*, a fictional three-reel slot machine with five weighted symbols. Solves eight probability problems—ranging from complementary and positional events to sequences of 20 consecutive spins—by comparing empirical estimates against exact analytical calculations. Demonstrates the method's reliability through the Law of Large Numbers, achieving over 99% accuracy on most scenarios (and 97.68% in the worst case).
</details>

<details>
<summary><b>04 — <a href="./04_probabilities">Probabilities</a></b></summary>
<br>

Solves three classic analytical probability problems involving dependent events without replacement and combinatorics. Computes the exact probabilities of drawing two red cards (24.51%) and five cards of the same suit (0.19%) from a standard 52-card deck, emphasizing the role of conditional sampling and factorial notation. Uses combinations ($C^{6}_{60}$) to determine the sample space of Brazil's lottery, finding a 1-in-50,063,860 chance of winning with a single six-number ticket.

</details>

<details>
<summary><b>05 — <a href="./05_std_test_paradox">Standard Test Paradox</a></b></summary>
<br>

Applies Bayes' theorem and the law of total probability to analyze the false-positive paradox in diagnostic testing for rare diseases. Calculates the posterior probability $P(D\vert{}T)$ across different prevalence, sensitivity, and specificity scenarios—showing it drops to 50% (for $p=1\%$) and 1.94% (for $p=0.1\%$) despite high-accuracy tests—and derives the minimum specificity (~99.90%) needed to exceed a 50% posterior probability. Visualizes how posterior probability decays with disease rarity on a log-log scale for three test tiers ($s = e = 0.99$, $0.9999$, and $0.999999$).

</details>

<details>
<summary><b>06 — <a href="./06_binomial_distribution">Binomial Distributions</a></b></summary>
<br>

Explores the binomial distribution and its probability mass function (PMF) using `scipy.stats.binom` to visualize how parameters shape discrete outcomes. Fixes $p = 0.4$ while varying the number of trials ($n$ from 3 to 110) to show how peak probabilities decrease, distributions grow more symmetric, and mass concentrates around $k = np$. Then fixes $n = 40$ while varying $p$ from 0.1 to 0.9, plotting both individual 3×3 grids and overlaid peak-comparison charts to highlight the shifting peak and U-shaped curve of maximum probabilities.

</details>

<details>
<summary><b>07 — <a href="./07_continuous_prob_dist">Continuous Probability Distributions</a></b></summary>
<br>

Validates the continuous probability density function $f(x) = x e^{-x}$ ($x > 0$) numerically via `scipy.integrate.quad` and computes its first four raw moments, connecting them to the Gamma function and recognizing the distribution as $\text{Gamma}(\alpha=2, \beta=1)$. Derives the expected value ($E[X]=2$), variance ($\text{Var}(X)=2$), and positive skewness ($\sqrt{2}$), proving unimodality analytically through first and second derivatives. Plots the distribution with `scipy.stats.gamma` to confirm the right-skewed tail, the $\text{Mode} < \text{Median} < \text{Mean}$ ordering, and the probability mass split above and below the mean.

</details>

<details>
<summary><b>08 — <a href="./08_hypothesis_test">Hypothesis Tests</a></b></summary>
<br>

Runs a two-tailed Monte Carlo hypothesis test ($\alpha = 0.05$, 10 million simulations) evaluating Einstein's general relativity prediction against the 1919 solar eclipse deflection measurement (1.98 arcsec vs. $\mathcal{N}(1.75, 0.02)$). Computes the simulated two-sided p-value and fails to reject $H_0$, visualizing tail regions with a customized histogram function. Includes an appendix confirming the same conclusion via z-score standardization ($z \approx 1.63$) and two-tailed critical values ($\pm 1.96$).

</details>

<details>
<summary><b>09 — <a href="./09_central_limit_theorem">Central Limit Theorem</a></b></summary>
<br>

Introduces the normal distribution and demonstrates the Central Limit Theorem (CLT) through repeated sampling experiments across distinct population distributions: fair and biased six-sided dice, Poisson ($\lambda = 4$), and exponential ($\text{scale} = 0.75$). Runs 10,000 samples of 10,000 simulations each to compare the empirical standard deviation of the sample means against theoretical predictions ($\sigma / \sqrt{n}$). Visualizes how the distribution of sample means progressively converges to a normal bell curve as the sample size $N$ grows from 1 to 250–500.    

</details>

<details>
<summary><b>10 — <a href="./10_bultin_hypo_test">Built-in Hypothesis Tests</a></b></summary>
<br>

Applies built-in `scipy.stats` hypothesis tests ($\alpha = 0.05$) to three claims using the Ilum Census dataset, pairing inference with assumption checks such as Shapiro-Wilk normality, Levene, and Bartlett variance tests. Evaluates annual reading against a hypothesized mean of 10 via the Wilcoxon test, compares sleep hours by random-number group with an independent $t$-test, and tests mean height across five favorite-color groups via one-way ANOVA. Fails to reject the null hypothesis across all three cases due to insufficient statistical evidence.

</details>

<details>
<summary><b>11 — <a href="./11_drunkards_walk">The Drunkard's Walk</a></b></summary>
<br>

Simulates a 2D random walk of 1,000 steps from the origin with equiprobable cardinal movements, tracking trajectories and coordinate histories over time. Shows that expected squared displacement grows linearly with time ($\mathbb{E}[d^2(t)] = t$) while Euclidean distance follows the Rayleigh scaling $\sqrt{\pi t}/2$, and confirms coordinate normality via Shapiro-Wilk tests as a consequence of the Central Limit Theorem.

</details>

# Professor

<table>
  <td align="center">
      <a href="https://github.com/drcassar">
        <img src="https://avatars.githubusercontent.com/u/9871905?v=4" width="100px;" alt="Foto do docente Daniel Cassar no Github"/><br>
        <b>Prof. Dr. Daniel R. Cassar</b>
      </a>
    </td>
</table>


# Author

<table>
  <td align="center">
      <a href="https://github.com/cg-oc">
        <img src="https://avatars.githubusercontent.com/u/166063037?v=4" width="100px;" alt="Foto do autor Carlos Gabriel"/><br>
        <b>Carlos Gabriel</b>
      </a>
    </td>
  <td>
</table>
