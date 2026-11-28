# 11 · Advanced Undergraduate Topics

[⬅ 10 Abstract Algebra & Number Theory](10-abstract-algebra-and-number-theory.md) · [Roadmap](README.md) · [Next: 12 Graduate Core ➡](12-graduate-core.md)

**Level:** Undergraduate year 3 (final-year B.Sc / B.Math) · **Time:** 6–9 months total

This stage has **five modules**. Do **11A and 11B** (they're core for any graduate path). Then pick at least two of 11C–11E depending on your interests.

| Module | Subject | Time | Required? |
|--------|---------|------|-----------|
| 11A | Complex Analysis | 2–3 months | ✅ Core |
| 11B | Point-Set Topology | 2 months | ✅ Core |
| 11C | Numerical Analysis | 1.5–2 months | Pick 2+ |
| 11D | Differential Geometry of Curves & Surfaces | 2 months | Pick 2+ |
| 11E | Graph Theory, Combinatorics & Optimisation | 2 months | Pick 2+ |

---

## 11A · Complex Analysis

**Prerequisites:** Stage 09 (real analysis), Stage 07 (multivariable calculus).

### Topics
- [ ] Complex numbers, the complex plane, polar form, roots of unity
- [ ] Complex functions; limits; continuity
- [ ] Holomorphic functions; **Cauchy–Riemann equations**
- [ ] Exponential, logarithm, branch cuts
- [ ] Contour integrals; **Cauchy's theorem** and **Cauchy's integral formula**
- [ ] Liouville's theorem; Fundamental Theorem of Algebra
- [ ] Power series and Taylor series; analytic continuation (intro)
- [ ] Laurent series; singularities; poles
- [ ] **Residue theorem**; evaluating real integrals with residues
- [ ] Argument principle; Rouché's theorem
- [ ] Maximum modulus principle
- [ ] Conformal maps; Möbius transformations
- [ ] (Optional) Riemann mapping theorem (statement)

### Books
| Role | Book |
|------|------|
| ⭐ Intuition | **Visual Complex Analysis**, Tristan Needham. Geometric and beautiful |
| ⭐ Main | **Complex Analysis**, Elias M. Stein & Rami Shakarchi (Princeton Lectures in Analysis II) |
| Applied/standard | **Complex Variables and Applications**, James Ward Brown & Ruel V. Churchill |
| Classic | **Complex Analysis**, Lars Ahlfors |

### YouTube
- [Richard E. Borcherds – Complex Analysis course](https://www.youtube.com/playlist?list=PL8yHsr3EFj537_iYA5QrvwhvMlpkJ1yGN): a full undergraduate course
- [3Blue1Brown](https://www.youtube.com/@3blue1brown): videos on complex functions, *e^(iπ)*, and the Riemann zeta function, for visual intuition
- [Dr. Gajendra Purohit](https://www.youtube.com/@gajendrapurohit): exam-focused complex analysis

### Milestone
- [ ] Can compute ∫ from −∞ to ∞ of dx/(1 + x²) and of cos x/(1 + x²) dx using residues
- [ ] Can prove the Fundamental Theorem of Algebra using Liouville's theorem

---

## 11B · Point-Set Topology

**Prerequisites:** Stage 05 (sets, functions), Stage 09 (metric spaces).

### Topics
- [ ] Topological spaces; open and closed sets; bases
- [ ] Subspace, product and quotient topologies
- [ ] Continuous maps; homeomorphisms
- [ ] Metric spaces and metrisability
- [ ] Connectedness; path-connectedness
- [ ] Compactness; Tychonoff's theorem (statement and finite case)
- [ ] Countability and separation axioms (Hausdorff, regular, normal)
- [ ] Urysohn's lemma (statement and idea)
- [ ] (Bridge to Stage 12) Fundamental group; covering spaces: the circle

### Books
| Role | Book |
|------|------|
| ⭐ Main | **Topology** (2nd ed.), James R. Munkres. The standard; Part I is point-set, Part II starts algebraic topology |
| Free | **Topology Without Tears**, Sidney A. Morris 🆓, free from the author's website |
| Alternative | **Basic Topology**, M. A. Armstrong. More geometric, includes some algebraic topology |

### YouTube
- [Richard E. Borcherds](https://www.youtube.com/channel/UCIyDqfi_cbkp-RU20aBF-MQ): topology lectures among his playlists
- [The Bright Side of Mathematics](https://www.youtube.com/channel/UCdwo4k1RQHTcq_-WS7Cazqg): short videos on topology and metric spaces
- [NPTEL](https://www.youtube.com/@iit): IIT topology courses

### Milestone
- [ ] Can prove that a continuous image of a compact space is compact
- [ ] Can prove that [0, 1] is connected and use it to prove the Intermediate Value Theorem topologically

---

## 11C · Numerical Analysis

**Prerequisites:** Stages 04, 06, 07. Python.

### Topics
- [ ] Floating-point arithmetic and error; conditioning and stability
- [ ] Root finding: bisection, Newton's method, secant; convergence rates
- [ ] Interpolation: Lagrange, Newton, splines
- [ ] Numerical differentiation and integration: trapezoidal, Simpson's, Gaussian quadrature
- [ ] Numerical linear algebra: LU, QR, iterative methods (Jacobi, Gauss–Seidel), eigenvalue algorithms
- [ ] Numerical ODEs: Euler, Runge–Kutta; stability
- [ ] Least squares and the SVD in practice

### Books
| Role | Book |
|------|------|
| ⭐ Main | **Numerical Analysis**, Richard L. Burden & J. Douglas Faires |
| Linear algebra | **Numerical Linear Algebra**, Lloyd N. Trefethen & David Bau III |
| India | **Introductory Methods of Numerical Analysis**, S. S. Sastry |

### YouTube
- [Steve Brunton](https://www.youtube.com/@Eigensteve): scientific computing, numerical methods, data-driven science
- [MIT OpenCourseWare](https://www.youtube.com/@mitocw): computational science and engineering (Strang), numerical methods

### Milestone
- [ ] Have implemented Newton's method, Simpson's rule and RK4 in Python and checked their convergence rates

---

## 11D · Differential Geometry of Curves & Surfaces

**Prerequisites:** Stages 06, 07, 09.

### Topics
- [ ] Parametrised curves; arc length; curvature and torsion; Frenet–Serret frame
- [ ] Regular surfaces; tangent planes; first fundamental form
- [ ] Gauss map; second fundamental form; principal, Gaussian and mean curvature
- [ ] Geodesics
- [ ] Gauss's *Theorema Egregium*
- [ ] Gauss–Bonnet theorem

### Books
| Role | Book |
|------|------|
| ⭐ Main | **Differential Geometry of Curves and Surfaces**, Manfredo P. do Carmo |
| Gentler | **Elementary Differential Geometry**, Andrew Pressley |

### Milestone
- [ ] Can compute the Gaussian curvature of a sphere, a cylinder and a torus, and explain why you can't flatten a sphere without distortion

---

## 11E · Graph Theory, Combinatorics & Optimisation

**Prerequisites:** Stages 05, 06. Especially useful for BCA / CS students.

### Topics
- [ ] Graph theory: connectivity, matchings (Hall's theorem), network flows (max-flow min-cut), colouring, planarity, Ramsey theory (intro)
- [ ] Advanced counting: generating functions, Pólya counting (intro)
- [ ] Linear programming: simplex method, duality
- [ ] Convex sets and functions; convex optimisation basics; gradient descent

### Books
| Role | Book |
|------|------|
| ⭐ Graph theory | **Introduction to Graph Theory**, Douglas B. West |
| Graph theory (free) | **Graph Theory**, Reinhard Diestel 🆓 (free electronic edition from the author) |
| Optimisation | **Convex Optimization**, Stephen Boyd & Lieven Vandenberghe 🆓, free at [stanford.edu/~boyd/cvxbook](https://web.stanford.edu/~boyd/cvxbook/) |

### YouTube
- [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor): graph theory in his Discrete Math playlist
- [MIT OpenCourseWare](https://www.youtube.com/@mitocw): algorithms and optimisation courses

### Milestone
- [ ] Can prove Euler's formula V − E + F = 2 for connected planar graphs
- [ ] Can solve a small LP by hand with the simplex method and write its dual

---

## ⚠️ Common Traps (all of Stage 11)

- **Trying to do all five modules at once.** Do two at a time at most.
- **Complex analysis as a bag of integration tricks.** Read Needham for meaning.
- **Topology without pictures.** Draw. Always.

[⬅ 10 Abstract Algebra & Number Theory](10-abstract-algebra-and-number-theory.md) · [Roadmap](README.md) · [Next: 12 Graduate Core ➡](12-graduate-core.md)
