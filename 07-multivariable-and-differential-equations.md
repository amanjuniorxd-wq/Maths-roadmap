# 07 · Multivariable Calculus & Differential Equations

[⬅ 06 Linear Algebra](06-linear-algebra.md) · [Roadmap](README.md) · [Next: 08 Probability & Statistics ➡](08-probability-and-statistics.md)

**Level:** Undergraduate year 2 · **Time:** 4–5 months (about 2.5 months multivariable, 2 months ODEs)

---

## 🎯 Goal

- Extend calculus to functions of several variables and to vector fields (the language of physics, optimisation and machine learning).
- Solve and *understand* ordinary differential equations, the language of models that change over time.

---

## ✅ Prerequisites

- Stage 04 (single-variable calculus) is essential.
- Stage 06 Pass 1 (matrices, eigenvalues) is strongly recommended. Systems of ODEs use eigenvalues heavily.

---

## 📋 Topics

### Part A: Multivariable and Vector Calculus
- [ ] Vectors in 3D; dot and cross products; lines and planes
- [ ] Vector-valued functions; curves; arc length; curvature
- [ ] Functions of several variables; level curves; limits and continuity
- [ ] Partial derivatives; tangent planes; linear approximation
- [ ] The multivariable chain rule
- [ ] Directional derivatives and the **gradient**
- [ ] Optimisation: critical points, the second-derivative (Hessian) test
- [ ] Lagrange multipliers
- [ ] Double and triple integrals; changing the order of integration
- [ ] Polar, cylindrical and spherical coordinates; the Jacobian
- [ ] Vector fields; line integrals; conservative fields
- [ ] Green's theorem
- [ ] Surface integrals; flux
- [ ] Divergence and curl
- [ ] Stokes' theorem and the Divergence (Gauss) theorem

### Part B: Ordinary Differential Equations
- [ ] Modelling with differential equations
- [ ] First-order equations: separable, linear (integrating factor), exact, Bernoulli
- [ ] Existence and uniqueness (statement)
- [ ] Slope fields; Euler's method
- [ ] Second-order linear equations: homogeneous with constant coefficients
- [ ] Non-homogeneous equations: undetermined coefficients, variation of parameters
- [ ] Oscillations: mass–spring systems, resonance
- [ ] Laplace transforms
- [ ] Systems of linear ODEs; eigenvalue method; phase portraits
- [ ] Nonlinear systems: equilibria, linearisation, stability
- [ ] Series solutions (intro)
- [ ] Fourier series and intro to PDEs: heat, wave and Laplace equations (separation of variables)

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Main (multivariable) | **Calculus: Early Transcendentals**, James Stewart (Chapters 12–16) | Continues straight from Stage 04 |
| ⭐ Free (multivariable) | **Calculus, Volume 3**, OpenStax 🆓 | Free at [openstax.org](https://openstax.org/subjects/math) |
| Intuition | **Div, Grad, Curl, and All That**, H. M. Schey | Short, informal, *the* book for vector-calculus intuition |
| Deeper | **Vector Calculus**, Jerrold E. Marsden & Anthony Tromba | More rigorous and geometric |
| Unified | **Vector Calculus, Linear Algebra, and Differential Forms**, John H. Hubbard & Barbara Burke Hubbard | Proof-based, unifies Stages 06 and 07 |
| ⭐ Main (ODEs) | **Elementary Differential Equations and Boundary Value Problems**, William E. Boyce & Richard C. DiPrima | The standard ODE textbook |
| Budget classic | **Ordinary Differential Equations**, Morris Tenenbaum & Harry Pollard (Dover) | Huge, cheap, very clear |
| Classic | **Differential Equations with Applications and Historical Notes**, George F. Simmons | Beautifully written |
| Dynamics | **Nonlinear Dynamics and Chaos**, Steven H. Strogatz | Read after the basics. Wonderful |
| Engineering (India) | **Higher Engineering Mathematics**, B. S. Grewal | Very common in Indian universities. Good for drill |
| Engineering | **Advanced Engineering Mathematics**, Erwin Kreyszig | Comprehensive applied reference |

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| [Professor Leonard](https://www.youtube.com/@ProfessorLeonard) | **Calculus 3** and **Differential Equations** full lecture playlists |
| [MIT OpenCourseWare](https://www.youtube.com/@mitocw) | 18.02 Multivariable Calculus and 18.03 Differential Equations |
| [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor) | Multivariable (Calc III), Vector Calculus (Calc IV), Differential Equations, Laplace Transform playlists |
| [3Blue1Brown](https://www.youtube.com/@3blue1brown) | Differential equations series, divergence and curl, Fourier series: visual intuition |
| [Steve Brunton](https://www.youtube.com/@Eigensteve) | Engineering maths: ODEs, Fourier, Laplace, dynamical systems |
| [Khan Academy](https://www.youtube.com/@khanacademy) | Multivariable calculus (taught by Grant Sanderson of 3Blue1Brown) |
| [Dr. Gajendra Purohit](https://www.youtube.com/@gajendrapurohit) | Engineering maths and ODEs for Indian university exams |

---

## ✍️ Practice

- Stewart / OpenStax odd-numbered exercises.
- [Paul's Online Math Notes](https://tutorial.math.lamar.edu/) 🆓: Calculus III and Differential Equations, with full solutions.
- MIT OCW 18.02SC and 18.03SC problem sets with solutions.
- Plot vector fields and phase portraits in Python (matplotlib `quiver` / `streamplot`) or GeoGebra 3D.

---

## 🏁 Milestone

- [ ] Can explain why the gradient points in the direction of steepest ascent
- [ ] Can solve a constrained optimisation problem with Lagrange multipliers
- [ ] Can state Green's, Stokes' and the Divergence theorems and explain them as the same idea in different dimensions
- [ ] Can solve y″ + 4y = sin 2t (resonance) and explain the result physically
- [ ] Can classify the equilibria of a 2D linear system from its eigenvalues

---

## ⚠️ Common Traps

- **Memorising Stokes'/Gauss' without the picture.** Schey's book and 3Blue1Brown fix this.
- **Treating ODEs as a bag of tricks.** Learn the structure: linearity, superposition, eigenvalues.
- **Weak linear algebra.** Systems of ODEs *are* linear algebra.

[⬅ 06 Linear Algebra](06-linear-algebra.md) · [Roadmap](README.md) · [Next: 08 Probability & Statistics ➡](08-probability-and-statistics.md)
