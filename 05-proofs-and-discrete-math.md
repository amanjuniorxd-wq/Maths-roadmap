# 05 · Proofs & Discrete Mathematics

[⬅ 04 Calculus](04-calculus.md) · [Roadmap](README.md) · [Next: 06 Linear Algebra ➡](06-linear-algebra.md)

**Level:** First-year undergraduate · **Time:** 3–4 months

> 🚪 **This is the most important turning point in the roadmap.** Up to now you've been *computing*. From here on, mathematics is about *proving*. Spend real time here, because everything after it depends on this stage.

---

## 🎯 Goal

1. Read and write rigorous proofs: direct, contrapositive, contradiction, induction, cases.
2. Use logic, sets, functions and relations precisely.
3. Learn discrete mathematics (counting, graphs, recurrences, number theory basics), which is also the core maths of computer science.

---

## ✅ Prerequisites

- Comfortable with algebra and functions (Stages 02–03). Calculus is **not** required, so you can run this stage in parallel with Stage 04.

### Self-check: can you prove these?
1. The sum of two odd integers is even.
2. If n² is even, then n is even.
3. √2 is irrational.
4. For every n ≥ 1, 1 + 3 + 5 + … + (2n − 1) = n².
5. There are infinitely many primes.

If you can write clean proofs of all five, skim Part A and focus on Part B.

---

## 📋 Topics

### Part A: Proofs and Foundations
- [ ] Propositional logic: connectives, truth tables, implication, equivalence
- [ ] Predicate logic: quantifiers (∀, ∃), negating quantified statements
- [ ] Proof techniques: direct, contrapositive, contradiction, cases, counterexample
- [ ] Mathematical induction (weak and strong); well-ordering
- [ ] Sets: operations, power set, Cartesian product, set identities
- [ ] Functions: injective, surjective, bijective, inverses, composition
- [ ] Relations: equivalence relations and classes, partial orders
- [ ] Cardinality: countable vs uncountable; Cantor's diagonal argument
- [ ] Writing proofs well: structure, clarity, LaTeX basics

### Part B: Discrete Mathematics
- [ ] Counting: product and sum rules, permutations, combinations, binomial coefficients
- [ ] Pigeonhole principle
- [ ] Inclusion–exclusion
- [ ] Recurrence relations; solving linear recurrences
- [ ] Generating functions (intro)
- [ ] Elementary number theory: divisibility, gcd, Euclidean algorithm, Bézout, primes, modular arithmetic, congruences, Fermat's little theorem, RSA (application)
- [ ] Graph theory: graphs, degrees, paths, cycles, trees, connectivity, Euler and Hamilton paths, bipartite graphs, planar graphs, colouring
- [ ] Discrete probability: events, conditional probability, independence, expectation, linearity of expectation
- [ ] Asymptotic notation: Big-O, Θ, Ω
- [ ] Boolean algebra (useful for BCA/CS)

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Main (proofs) | **Book of Proof**, Richard Hammack 🆓 | Free from the [author's site](https://richardhammack.github.io/BookOfProof/). The best first book on proofs |
| ⭐ Main (proofs, alt.) | **How to Prove It: A Structured Approach**, Daniel J. Velleman | A classic. Very systematic about logic |
| ⭐ Main (discrete) | **Mathematics for Computer Science**, Eric Lehman, F. Thomson Leighton & Albert R. Meyer 🆓 | MIT's free textbook for 6.042J. Proofs plus discrete maths for CS |
| Standard | **Discrete Mathematics and Its Applications**, Kenneth H. Rosen | Huge and comprehensive. Common in Indian BCA/B.Tech courses |
| Alternative | **Discrete Mathematics with Applications**, Susanna S. Epp | Gentler than Rosen, with great explanations of logic |
| Free | **An Infinite Descent into Pure Mathematics**, Clive Newstead 🆓 | Modern, free, bridges proofs and pure maths |
| Advanced | **Concrete Mathematics**, Ronald Graham, Donald Knuth & Oren Patashnik | Sums, recurrences, generating functions. Hard but rewarding |
| Problem solving | **The Art and Craft of Problem Solving**, Paul Zeitz | Strategies and tactics for hard problems |

**Suggested path:** *Book of Proof* (all of it) → *Mathematics for Computer Science* (Parts I–IV), or Rosen for your BCA syllabus.

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| [Dr. Trefor Bazett](https://www.youtube.com/@DrTrefor) | **Discrete Math** full playlist: logic, sets, proofs, induction, counting, graphs |
| [MIT OpenCourseWare](https://www.youtube.com/@mitocw) | **6.042J Mathematics for Computer Science** lectures |
| [Michael Penn](https://www.youtube.com/michaelpennmath) | Proofs and number theory worked carefully on a chalkboard |
| [Numberphile](https://www.youtube.com/@numberphile) | Motivation: primes, infinity, graph puzzles |
| [Socratica](https://www.youtube.com/@Socratica) | Short, clear videos; its Abstract Algebra series starts with sets and operations (useful for Stage 10) |
| [Khan Academy](https://www.youtube.com/@khanacademy) | Computing → Cryptography unit: modular arithmetic and RSA |

---

## ✍️ Practice

- Every exercise in *Book of Proof*. The odd-numbered solutions are in the book.
- **Write every proof in full sentences.** Then check it: does every step follow? Did you use every hypothesis?
- Post your proofs on [Math Stack Exchange](https://math.stackexchange.com/) using the `proof-verification` / `solution-verification` tags to get feedback.
- Start typing proofs in LaTeX on [Overleaf](https://www.overleaf.com/).

---

## 🏁 Milestone

- [ ] Can prove the 5 self-check statements cleanly from memory
- [ ] Can prove that ℝ is uncountable (Cantor's diagonal argument)
- [ ] Can prove a statement about graphs or trees by induction (e.g. a tree with n vertices has n − 1 edges)
- [ ] Can solve a linear recurrence like aₙ = 5aₙ₋₁ − 6aₙ₋₂
- [ ] Have typed at least 10 proofs in LaTeX

---

## ⚠️ Common Traps

- **Proof by example.** Checking cases is not a proof of a "for all" statement.
- **Assuming what you want to prove** (circular reasoning).
- **Confusing "if P then Q" with "if Q then P".**
- **Skipping this stage.** Real analysis and abstract algebra will be impossible without it.

[⬅ 04 Calculus](04-calculus.md) · [Roadmap](README.md) · [Next: 06 Linear Algebra ➡](06-linear-algebra.md)
