# 09 · Real Analysis

[⬅ 08 Probability & Statistics](08-probability-and-statistics.md) · [Roadmap](README.md) · [Next: 10 Abstract Algebra & Number Theory ➡](10-abstract-algebra-and-number-theory.md)

**Level:** Undergraduate years 2–3 · **Time:** 4–6 months

> Real analysis is **calculus done properly**: why limits, continuity, derivatives and integrals actually work. For most people it's the first time maths feels truly *rigorous*. It's hard, it's normal to find it hard, and it's worth it.

---

## 🎯 Goal

Prove the theorems of calculus from the axioms of the real numbers. Be fluent with ε–δ arguments, sequences, series, continuity, differentiability, Riemann integration, and uniform convergence.

---

## ✅ Prerequisites

- **Stage 05 (proofs): essential.** If quantifiers like "∀ε > 0 ∃δ > 0" still feel slippery, go back.
- Stage 04 (calculus) for computational background.

### Self-check
Write the negation of: "for every ε > 0 there exists N such that for all n ≥ N, |aₙ − L| < ε."
<details><summary>Answer</summary>There exists ε > 0 such that for every N there is some n ≥ N with |aₙ − L| ≥ ε.</details>

---

## 📋 Topics

### Part A: The Real Numbers
- [ ] Ordered fields; the **Axiom of Completeness** (least upper bound property)
- [ ] Supremum and infimum
- [ ] Archimedean property; density of ℚ in ℝ
- [ ] Countable and uncountable sets (review from Stage 05)

### Part B: Sequences and Series
- [ ] Convergence of sequences; ε–N definition
- [ ] Algebraic and order limit theorems
- [ ] Monotone Convergence Theorem
- [ ] Subsequences; **Bolzano–Weierstrass Theorem**
- [ ] Cauchy sequences; completeness
- [ ] limsup and liminf
- [ ] Series: Cauchy criterion, convergence tests (proved this time), absolute convergence, rearrangements

### Part C: Topology of ℝ
- [ ] Open and closed sets; limit points; closure
- [ ] Compact sets; **Heine–Borel Theorem**
- [ ] Connected sets
- [ ] (Optional) The Cantor set

### Part D: Continuity
- [ ] ε–δ definition; sequential characterisation
- [ ] Continuous functions on compact sets: Extreme Value Theorem
- [ ] Intermediate Value Theorem (proved)
- [ ] Uniform continuity
- [ ] Discontinuities; monotone functions

### Part E: Differentiation
- [ ] Derivative as a limit; differentiability implies continuity
- [ ] Mean Value Theorem (proved); Rolle's theorem
- [ ] L'Hôpital's rule (proved)
- [ ] Taylor's theorem with remainder
- [ ] Continuous but nowhere-differentiable functions (example)

### Part F: Integration
- [ ] Riemann (or Darboux) integral: upper and lower sums
- [ ] Integrability criteria; integrability of continuous and monotone functions
- [ ] Fundamental Theorem of Calculus (proved)
- [ ] Improper integrals

### Part G: Sequences and Series of Functions
- [ ] Pointwise vs **uniform convergence**
- [ ] Weierstrass M-test
- [ ] Interchanging limits with continuity, differentiation and integration
- [ ] Power series; Taylor series revisited
- [ ] (Optional) Weierstrass Approximation Theorem

### Part H: Metric Spaces (bridge to Stage 11)
- [ ] Metric spaces; open and closed sets; convergence
- [ ] Completeness; compactness; continuity in metric spaces
- [ ] Contraction mapping theorem

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Main | **Understanding Analysis** (2nd ed.), Stephen Abbott | The best first analysis book: motivated, readable, rigorous |
| Alternative main | **Introduction to Real Analysis**, Robert G. Bartle & Donald R. Sherbert | Clear and thorough, with many exercises |
| Build from scratch | **Analysis I & II**, Terence Tao | Builds ℕ → ℤ → ℚ → ℝ from axioms. Deep and rewarding |
| Bridge | **Calculus**, Michael Spivak | Proof-based calculus. Great as a warm-up before Abbott |
| India | **Mathematical Analysis**, S. C. Malik & Savita Arora | Widely used in Indian B.Sc/M.Sc courses and for IIT JAM |
| Classic (2nd pass) | **Principles of Mathematical Analysis**, Walter Rudin ("Baby Rudin") | Terse and elegant. Better as a second book |
| Alternative 2nd pass | **Real Mathematical Analysis**, Charles C. Pugh | Geometric, lots of pictures, excellent problems |
| Problems | **Problems in Mathematical Analysis**, B. P. Demidovich | Huge problem collection |

**Suggested path:** Abbott (whole book) → Rudin or Pugh chapters 1–7 as a second pass (optional but recommended before grad school).

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| [The Bright Side of Mathematics](https://www.youtube.com/channel/UCdwo4k1RQHTcq_-WS7Cazqg) | **Real Analysis** series (60+ short videos), formal and well organised |
| [Francis Su – Real Analysis (Harvey Mudd)](https://math.hmc.edu/su/real-analysis-youtube/) | 26 full lectures of a celebrated analysis course |
| [Michael Penn](https://www.youtube.com/michaelpennmath) | Real analysis and proof-writing on the chalkboard |
| [NPTEL](https://www.youtube.com/@iit) | IIT courses, e.g. *Real Analysis* by Prof. P. D. Srivastava (IIT Kharagpur) |
| [Dr. Gajendra Purohit](https://www.youtube.com/@gajendrapurohit) | Real analysis for IIT JAM / CSIR NET |
| [Richard E. Borcherds](https://www.youtube.com/channel/UCIyDqfi_cbkp-RU20aBF-MQ) | Fields Medallist's lecture courses, including analysis and topology |

---

## ✍️ Practice

- **Do the exercises. This matters more here than anywhere else.** Abbott's exercises are well chosen. Aim for 5–8 per section.
- Write every proof in full. Type your best ones in LaTeX.
- For every theorem, find a **counterexample** showing why each hypothesis is needed (e.g. why does the EVT need a *closed* interval?).
- Get feedback: Math Stack Exchange, study groups, or online communities like r/learnmath.

---

## 🏁 Milestone

- [ ] Can prove Bolzano–Weierstrass and Heine–Borel from scratch
- [ ] Can prove that a continuous function on [a, b] is uniformly continuous
- [ ] Can give an example of a sequence of continuous functions converging pointwise to a discontinuous function, and explain why uniform convergence prevents this
- [ ] Can prove the Fundamental Theorem of Calculus rigorously
- [ ] Finished all of Abbott Chapters 1–7

---

## ⚠️ Common Traps

- **Starting with Rudin.** Most self-learners give up. Start with Abbott.
- **Reading proofs without writing them.** You can't learn analysis by reading alone.
- **Getting discouraged.** Everyone struggles here. Slow progress is still progress.

[⬅ 08 Probability & Statistics](08-probability-and-statistics.md) · [Roadmap](README.md) · [Next: 10 Abstract Algebra & Number Theory ➡](10-abstract-algebra-and-number-theory.md)
