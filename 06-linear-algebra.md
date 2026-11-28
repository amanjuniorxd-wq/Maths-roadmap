# 06 · Linear Algebra

[⬅ 05 Proofs & Discrete](05-proofs-and-discrete-math.md) · [Roadmap](README.md) · [Next: 07 Multivariable & DEs ➡](07-multivariable-and-differential-equations.md)

**Level:** Undergraduate years 1–2 · **Time:** 3–4 months (two passes: computational, then theoretical)

> Linear algebra is arguably the **most useful subject in all of applied mathematics**: machine learning, graphics, quantum mechanics, statistics, optimisation and engineering all run on it.

---

## 🎯 Goal

- **Pass 1 (computational, about 2 months):** solve linear systems, work with matrices, compute determinants, eigenvalues, projections and the SVD, and *see* what they mean geometrically.
- **Pass 2 (theoretical, about 2 months):** understand abstract vector spaces and linear maps, and prove the main theorems.

---

## ✅ Prerequisites

- Stage 03 (functions, basic coordinate geometry) is enough for Pass 1.
- Stage 05 (proofs) is needed for Pass 2.

---

## 📋 Topics

### Pass 1: Matrices and Geometry
- [ ] Vectors in ℝⁿ: addition, scaling, dot product, length, angle
- [ ] Systems of linear equations; Gaussian elimination; row echelon form
- [ ] Matrix operations; matrix multiplication as composition of transformations
- [ ] Inverse matrices; LU decomposition
- [ ] Linear independence, span, basis, dimension
- [ ] The four fundamental subspaces: column space, null space, row space, left null space
- [ ] Rank–nullity theorem
- [ ] Determinants: geometric meaning (volume scaling), cofactor expansion, properties
- [ ] Orthogonality; projections; least squares
- [ ] Gram–Schmidt; QR decomposition
- [ ] Eigenvalues and eigenvectors; diagonalisation
- [ ] Symmetric matrices; spectral theorem (real symmetric case)
- [ ] Positive definite matrices
- [ ] **Singular Value Decomposition (SVD)** and its applications (PCA, image compression)
- [ ] Linear transformations and change of basis
- [ ] Applications: Markov chains, graphs and networks, Fourier (intro)

### Pass 2: Abstract Linear Algebra
- [ ] Vector spaces over a field; subspaces
- [ ] Linear maps; kernel and image; isomorphisms
- [ ] Matrix of a linear map; similarity
- [ ] Polynomials and eigenvalues; invariant subspaces
- [ ] Upper-triangular form; minimal polynomial
- [ ] Inner product spaces; orthonormal bases; adjoints
- [ ] Spectral theorem (real and complex); normal operators
- [ ] Generalised eigenvectors; Jordan form
- [ ] Trace and determinant (from the abstract point of view)
- [ ] Dual spaces; bilinear forms (intro)

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Pass 1 main | **Introduction to Linear Algebra**, Gilbert Strang | Goes with the famous MIT 18.06 lectures |
| ⭐ Pass 2 main | **Linear Algebra Done Right** (4th ed.), Sheldon Axler 🆓 | Now **open access**: free at [linear.axler.net](https://linear.axler.net/). Determinant-free, proof-based |
| Free alternative (Pass 1) | **Linear Algebra**, Jim Hefferon 🆓 | Free, with full answers to exercises. Bridges computation and proof |
| Alternative (Pass 1) | **Linear Algebra for Everyone**, Gilbert Strang | A lighter introduction by Strang |
| Standard (Pass 2) | **Linear Algebra**, Stephen H. Friedberg, Arnold J. Insel & Lawrence E. Spence | Thorough, common in maths departments |
| Classic | **Linear Algebra**, Kenneth Hoffman & Ray Kunze | Rigorous classic, used for IIT JAM / CSIR NET |
| Applied / ML | **Mathematics for Machine Learning**, M. P. Deisenroth, A. A. Faisal & C. S. Ong 🆓 | Free at [mml-book.com](https://mml-book.com). Chapters 2–4 are linear algebra for ML |

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| **3Blue1Brown – [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)** | **Watch first.** Builds geometric intuition for every core idea |
| **Gilbert Strang – [MIT 18.06 Linear Algebra](https://www.youtube.com/playlist?list=PLE7DDD91010BC51F8)** | Legendary full course. Course page with problem sets: [MIT OCW 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) |
| [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor) | Linear Algebra playlist with short, clear videos |
| [Sheldon Axler's videos](https://linear.axler.net/) | Videos for each section of *Linear Algebra Done Right*, linked from his site |
| [Steve Brunton](https://www.youtube.com/@Eigensteve) | SVD and data-driven applications |
| [Dr. Gajendra Purohit](https://www.youtube.com/@gajendrapurohit) | Exam-oriented linear algebra (IIT JAM / CSIR NET / GATE) |

---

## ✍️ Practice

- Strang's problem sets on [MIT OCW 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) (solutions included).
- Hefferon's exercises (full solutions are free).
- **Code it:** use Python/NumPy to row-reduce, find eigenvalues, compute an SVD and compress an image. Linear algebra sticks better once you've coded it.
- Axler: do the exercises at the end of every section in Pass 2.

---

## 🏁 Milestone

- [ ] Can explain what a determinant *means* geometrically, without formulas
- [ ] Can state and prove the rank–nullity theorem
- [ ] Can compute an SVD by hand for a 2×2 matrix and explain what it does geometrically
- [ ] Can prove that eigenvectors for distinct eigenvalues are linearly independent
- [ ] Have built a small least-squares line fit or PCA in NumPy

---

## ⚠️ Common Traps

- **Only doing Pass 1.** Matrix computation alone isn't enough for analysis, algebra or advanced ML theory.
- **Only doing Pass 2.** Axler without geometric intuition feels like a game of symbols. Watch 3Blue1Brown first.
- **Ignoring the SVD.** It's the most important factorisation in applied maths.

[⬅ 05 Proofs & Discrete](05-proofs-and-discrete-math.md) · [Roadmap](README.md) · [Next: 07 Multivariable & DEs ➡](07-multivariable-and-differential-equations.md)
