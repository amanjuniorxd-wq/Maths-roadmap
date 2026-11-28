# 🤖 Track: Mathematics for Computer Science, Data Science & AI

[⬅ Back to Roadmap](../README.md)

A **shorter, focused route** through the main roadmap for people whose goal is programming, algorithms, data science, machine learning or AI. It also covers the maths in a typical **BCA / MCA / B.Tech CS** syllabus.

**Time:** about 12–15 months at 1.5–2 hours/day (after you're comfortable with Class 12 maths).

---

## 🗺️ Route

```mermaid
flowchart LR
    A[Algebra & Functions<br/>Stages 02–03 review] --> B[Discrete Maths & Proofs<br/>Stage 05]
    A --> C[Calculus<br/>Stage 04]
    B --> D[Linear Algebra<br/>Stage 06 Pass 1]
    C --> D
    C --> E[Multivariable Calculus<br/>Stage 07 Part A only]
    D --> F[Probability & Statistics<br/>Stage 08]
    E --> G[Optimisation<br/>Stage 11E]
    F --> H[Maths of ML<br/>MML book]
    G --> H
    D --> H
```

| Step | What | From the main roadmap | Time |
|------|------|-----------------------|------|
| 1 | Algebra, functions, logs, sequences, counting | [Stage 03](../03-precalculus.md) (review) | 1 month |
| 2 | **Discrete maths**: logic, proofs, sets, counting, graphs, number theory, Big-O | [Stage 05](../05-proofs-and-discrete-math.md) | 3 months |
| 3 | **Calculus**: derivatives, integrals, series, Taylor | [Stage 04](../04-calculus.md) | 3 months |
| 4 | **Linear algebra**: vectors, matrices, eigen, SVD | [Stage 06](../06-linear-algebra.md), Pass 1 | 2–3 months |
| 5 | **Multivariable calculus**: partial derivatives, gradients, chain rule, Jacobians, Hessians | [Stage 07](../07-multivariable-and-differential-equations.md), Part A (first half) | 1 month |
| 6 | **Probability & statistics**: distributions, Bayes, MLE, CLT, regression | [Stage 08](../08-probability-and-statistics.md) | 3 months |
| 7 | **Optimisation**: convexity, gradient descent, Lagrange multipliers, LP | [Stage 11E](../11-advanced-undergraduate.md#11e--graph-theory-combinatorics--optimisation) | 1 month |
| 8 | **Bring it together**: maths of ML | Books below | 2 months |

---

## 📖 Core Books for This Track

| Book | Why |
|------|-----|
| **Mathematics for Computer Science**, Lehman, Leighton & Meyer 🆓 | Discrete maths and proofs for CS (MIT 6.042J) |
| **Discrete Mathematics and Its Applications**, Kenneth H. Rosen | The standard BCA/B.Tech discrete maths text |
| **Introduction to Linear Algebra**, Gilbert Strang | Linear algebra with applications |
| **Introduction to Probability**, Blitzstein & Hwang 🆓 | Probability (Harvard Stat 110) |
| ⭐ **Mathematics for Machine Learning**, Deisenroth, Faisal & Ong 🆓 | Free at [mml-book.com](https://mml-book.com). *The* bridge from maths to ML: linear algebra, analytic geometry, matrix decompositions, vector calculus, probability, optimisation, then PCA, regression, GMMs and SVMs |
| **All of Statistics**, Larry Wasserman | Fast, rigorous statistics for ML people |
| **Convex Optimization**, Boyd & Vandenberghe 🆓 | Optimisation theory: [web.stanford.edu/~boyd/cvxbook](https://web.stanford.edu/~boyd/cvxbook/) |
| **Concrete Mathematics**, Graham, Knuth & Patashnik | Maths for analysing algorithms (advanced) |

### After the track (ML theory)
- **Pattern Recognition and Machine Learning**, Christopher M. Bishop
- **Deep Learning**, Ian Goodfellow, Yoshua Bengio & Aaron Courville 🆓 (free online at [deeplearningbook.org](https://www.deeplearningbook.org/)). Part I is a maths review
- **Understanding Machine Learning: From Theory to Algorithms**, Shai Shalev-Shwartz & Shai Ben-David 🆓
- **Elements of Information Theory**, Thomas M. Cover & Joy A. Thomas

---

## ▶️ YouTube for This Track

| Series | Covers |
|--------|--------|
| [3Blue1Brown – Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | Geometric linear algebra |
| [3Blue1Brown – Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) | Calculus intuition |
| [3Blue1Brown](https://www.youtube.com/@3blue1brown) – Neural Networks series | How backpropagation is just the chain rule |
| [Gilbert Strang – MIT 18.06](https://www.youtube.com/playlist?list=PLE7DDD91010BC51F8) | Full linear algebra course |
| [MIT OpenCourseWare](https://www.youtube.com/@mitocw) | 6.042J Maths for CS; 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning (Strang) |
| [Harvard Stat 110](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo) | Probability |
| [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor) | Discrete maths, linear algebra, multivariable calculus |
| [Steve Brunton](https://www.youtube.com/@Eigensteve) | SVD, PCA, data-driven science, optimisation |

---

## 💻 Learn Maths by Coding (do one per step)

| Step | Mini-project |
|------|--------------|
| Discrete | Implement gcd, modular exponentiation, the sieve of Eratosthenes and RSA; BFS/DFS on a graph |
| Calculus | Numerical derivative and integral; Newton's method for √2 |
| Linear algebra | Gaussian elimination from scratch; image compression with the SVD (NumPy) |
| Multivariable | Gradient descent on f(x, y) = (x − 3)² + (y + 1)²; visualise the path |
| Probability | Simulate the CLT; Monte Carlo estimate of π; naive Bayes spam filter |
| Statistics | Linear regression with the normal equations vs scikit-learn |
| Optimisation | Logistic regression trained with your own gradient descent |
| Capstone | A 2-layer neural network in NumPy with **hand-derived** backpropagation |

---

## 🏁 Track Milestone

- [ ] Can derive the gradient of mean squared error loss for linear regression by hand
- [ ] Can explain PCA as an eigenvalue/SVD problem
- [ ] Can derive backpropagation for a 2-layer network using the chain rule
- [ ] Can explain MLE and why minimising cross-entropy is MLE for classification
- [ ] Can read the maths in a standard ML paper's "Method" section without getting lost

[⬅ Back to Roadmap](../README.md)
