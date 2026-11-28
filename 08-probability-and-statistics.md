# 08 · Probability & Statistics

[⬅ 07 Multivariable & DEs](07-multivariable-and-differential-equations.md) · [Roadmap](README.md) · [Next: 09 Real Analysis ➡](09-real-analysis.md)

**Level:** Undergraduate year 2 · **Time:** 3–4 months (about 2 months probability, 1.5 months statistics)

---

## 🎯 Goal

- Reason about uncertainty with probability: random variables, distributions, expectation, conditioning, limit theorems.
- Draw conclusions from data with statistics: estimation, confidence intervals, hypothesis tests, regression, and the Bayesian view.

---

## ✅ Prerequisites

- Stage 04 (calculus, including integration and series) is essential.
- Stage 05 (counting) and Stage 06 Pass 1 (matrices) are helpful.
- Multivariable calculus (Stage 07) is needed for joint continuous distributions, but you can learn it alongside.

---

## 📋 Topics

### Part A: Probability
- [ ] Sample spaces, events, axioms of probability
- [ ] Counting-based probability; the naive definition and its limits
- [ ] Conditional probability; Bayes' theorem; independence
- [ ] Random variables: discrete and continuous; PMF, PDF, CDF
- [ ] Expectation, variance, linearity of expectation, indicator variables
- [ ] Key discrete distributions: Bernoulli, Binomial, Geometric, Negative Binomial, Hypergeometric, Poisson
- [ ] Key continuous distributions: Uniform, Exponential, Normal, Gamma, Beta
- [ ] Moment generating functions
- [ ] Joint distributions, marginals, conditional distributions
- [ ] Covariance and correlation
- [ ] Transformations of random variables
- [ ] Conditional expectation; law of total expectation and variance
- [ ] Inequalities: Markov, Chebyshev, Jensen
- [ ] Law of Large Numbers; **Central Limit Theorem**
- [ ] Multivariate normal (intro)
- [ ] Markov chains (intro)

### Part B: Statistics
- [ ] Descriptive statistics; exploratory data analysis; visualisation
- [ ] Sampling distributions
- [ ] Point estimation: method of moments, **maximum likelihood**
- [ ] Bias, variance, mean squared error; consistency
- [ ] Confidence intervals
- [ ] Hypothesis testing: null/alternative, p-values, Type I/II errors, power
- [ ] t-tests, chi-square tests, ANOVA (intro)
- [ ] Simple and multiple linear regression; least squares (links to Stage 06)
- [ ] Bayesian inference: priors, posteriors, conjugate families
- [ ] Bootstrap and resampling (intro)

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Main (probability) | **Introduction to Probability** (2nd ed.), Joseph K. Blitzstein & Jessica Hwang 🆓 | Free online edition, linked from the [Stat 110 site](https://stat110.hsites.harvard.edu/). Story-based, excellent problems |
| Alternative | **A First Course in Probability**, Sheldon Ross | The classic standard text |
| Alternative | **Introduction to Probability**, Dimitri P. Bertsekas & John N. Tsitsiklis | Used for MIT 6.041. Very clear |
| ⭐ Main (statistics, intro) | **OpenIntro Statistics**, David Diez, Mine Çetinkaya-Rundel & Christopher Barr 🆓 | Free at [openintro.org](https://www.openintro.org/) |
| Concise survey | **All of Statistics**, Larry Wasserman | Fast, mathematical tour of statistics. Great for ML people |
| Rigorous | **Statistical Inference**, George Casella & Roger L. Berger | The standard graduate-level inference text |
| Intuition | **Statistics**, David Freedman, Robert Pisani & Roger Purves | Concept-first, minimal formulas. Builds statistical thinking |
| Classic | **An Introduction to Probability Theory and Its Applications, Vol. 1**, William Feller | Deep classic for later |

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| **[Harvard Stat 110 (Joe Blitzstein)](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo)** | **The best probability course online.** Pairs with the Blitzstein & Hwang book. Handouts and practice problems at [stat110.hsites.harvard.edu](https://stat110.hsites.harvard.edu/) |
| [MIT OpenCourseWare](https://www.youtube.com/@mitocw) | 6.041 Probabilistic Systems Analysis (Tsitsiklis); 18.650 Statistics for Applications |
| [Professor Leonard](https://www.youtube.com/@ProfessorLeonard) | **Statistics** full lecture playlist: introductory statistics |
| [3Blue1Brown](https://www.youtube.com/@3blue1brown) | Bayes' theorem, Central Limit Theorem, convolutions: visual intuition |
| [Khan Academy](https://www.youtube.com/@khanacademy) | Statistics and Probability course with practice |
| [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor) | Some probability and statistics videos alongside his calculus playlists |

---

## ✍️ Practice

- Stat 110 problem sets and practice exams (with solutions) on the course site.
- Blitzstein & Hwang end-of-chapter exercises (selected solutions online).
- **Simulate everything:** use Python (NumPy, pandas, matplotlib) to simulate dice, the birthday problem, and the CLT, then check your answers against the simulation.
- Do one real data analysis: download a public dataset (e.g. from [data.gov.in](https://data.gov.in/)) and run summary statistics, a confidence interval and a regression.

---

## 🏁 Milestone

- [ ] Can solve the Monty Hall and birthday problems and explain them rigorously
- [ ] Can derive the mean and variance of the Binomial and Poisson distributions
- [ ] Can state the CLT precisely and show it with a simulation
- [ ] Can derive the MLE for the mean of a normal distribution
- [ ] Can explain what a p-value is and **is not**

---

## ⚠️ Common Traps

- **Over-trusting intuition.** Probability is famously counterintuitive. Always define the sample space.
- **Confusing P(A|B) with P(B|A).** This is the base-rate fallacy.
- **Running statistical tests without checking assumptions.**
- **Treating "not significant" as "no effect".**

[⬅ 07 Multivariable & DEs](07-multivariable-and-differential-equations.md) · [Roadmap](README.md) · [Next: 09 Real Analysis ➡](09-real-analysis.md)
