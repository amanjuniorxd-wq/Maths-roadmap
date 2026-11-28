# 10 · Abstract Algebra & Number Theory

[⬅ 09 Real Analysis](09-real-analysis.md) · [Roadmap](README.md) · [Next: 11 Advanced Undergraduate ➡](11-advanced-undergraduate.md)

**Level:** Undergraduate years 2–3 · **Time:** 4–6 months (can run in parallel with Stage 09)

> Abstract algebra studies **structure**: what stays the same when you strip numbers down to their rules. Groups describe symmetry, rings generalise integers, fields generalise fractions. Number theory is where these tools meet the oldest questions in mathematics.

---

## 🎯 Goal

Understand groups, rings and fields well enough to prove the main structure theorems, and use them to understand number theory, polynomial equations and cryptography.

---

## ✅ Prerequisites

- **Stage 05 (proofs, equivalence relations, modular arithmetic): essential.**
- Stage 06 (linear algebra) is helpful: vector spaces are an algebraic structure too.

---

## 📋 Topics

### Part A: Group Theory
- [ ] Binary operations; definition of a group; examples (ℤ, ℤₙ, symmetries, matrices, permutations)
- [ ] Subgroups; cyclic groups; order of an element
- [ ] Permutation groups; Sₙ and Aₙ; cycle notation
- [ ] Dihedral groups
- [ ] Cosets; **Lagrange's theorem**
- [ ] Normal subgroups; quotient groups
- [ ] Homomorphisms and isomorphisms; **First Isomorphism Theorem** (and the second and third)
- [ ] Direct products; Fundamental Theorem of Finite Abelian Groups
- [ ] Group actions; orbit–stabiliser theorem; Burnside's lemma
- [ ] Sylow theorems
- [ ] (Optional) Simple groups; solvable groups

### Part B: Rings and Fields
- [ ] Rings, subrings, integral domains, fields
- [ ] Ideals; quotient rings
- [ ] Ring homomorphisms; isomorphism theorems for rings
- [ ] Prime and maximal ideals
- [ ] Polynomial rings; division algorithm; irreducibility (Eisenstein's criterion)
- [ ] Euclidean domains, PIDs, UFDs
- [ ] Field extensions; algebraic elements; degree of an extension
- [ ] Finite fields
- [ ] (Bridge to Stage 12) Introduction to Galois theory: why there's no general quintic formula

### Part C: Number Theory
- [ ] Divisibility, gcd, Euclidean algorithm, Bézout's identity (review)
- [ ] Fundamental Theorem of Arithmetic (proof)
- [ ] Congruences; linear congruences; Chinese Remainder Theorem
- [ ] Fermat's little theorem; Euler's theorem; Euler's φ function
- [ ] Wilson's theorem
- [ ] Primitive roots
- [ ] Quadratic residues; Legendre symbol; **quadratic reciprocity**
- [ ] Arithmetic functions; Möbius inversion
- [ ] Diophantine equations; Pythagorean triples; sums of two squares
- [ ] Continued fractions; Pell's equation
- [ ] Applications: RSA, Diffie–Hellman, primality testing
- [ ] (Optional) Distribution of primes; the Prime Number Theorem (statement)

---

## 📖 Books

| Role | Book | Notes |
|------|------|-------|
| ⭐ Main (algebra, gentle) | **A Book of Abstract Algebra**, Charles C. Pinter (Dover) | Friendly, cheap, superb exercises. The best first algebra book for self-study |
| ⭐ Main (algebra, standard) | **Contemporary Abstract Algebra**, Joseph A. Gallian | Many examples and applications. Very popular |
| Intuition | **Visual Group Theory**, Nathan Carter | Pictures of groups. Great companion for Part A |
| Classic | **Topics in Algebra**, I. N. Herstein | Elegant classic. Hard exercises. Common in Indian M.Sc courses |
| Comprehensive | **Abstract Algebra**, David S. Dummit & Richard M. Foote | The encyclopaedia. Use as a reference and for a second pass |
| Classic | **Algebra**, Michael Artin | Geometric, linear-algebra-driven approach |
| India | **A Course in Abstract Algebra**, V. K. Khanna & S. K. Bhambri | Widely used in Indian universities and for IIT JAM / NET |
| ⭐ Main (number theory) | **Elementary Number Theory**, David M. Burton | Clear, with history and good exercises |
| Friendly | **A Friendly Introduction to Number Theory**, Joseph H. Silverman | Very readable, great for self-study |
| Standard | **An Introduction to the Theory of Numbers**, Ivan Niven, Herbert S. Zuckerman & Hugh L. Montgomery | Thorough standard text |
| Classic | **An Introduction to the Theory of Numbers**, G. H. Hardy & E. M. Wright | The famous classic |
| Advanced | **A Classical Introduction to Modern Number Theory**, Kenneth Ireland & Michael Rosen | Bridge to algebraic number theory (Stage 12) |

---

## ▶️ YouTube

| Channel / Series | Why |
|------------------|-----|
| [Socratica](https://www.youtube.com/@Socratica) | **Abstract Algebra** series: short, beautifully produced intros to groups and rings |
| [Richard E. Borcherds](https://www.youtube.com/channel/UCIyDqfi_cbkp-RU20aBF-MQ) | Berkeley lecture courses by a Fields Medallist: group theory, commutative algebra, number theory and more (browse the channel's playlists) |
| [Michael Penn](https://www.youtube.com/michaelpennmath) | Number theory and abstract algebra courses; elegant problem solving |
| [Dr. Gajendra Purohit](https://www.youtube.com/@gajendrapurohit) | Group and ring theory for IIT JAM / CSIR NET / GATE |
| [NPTEL](https://www.youtube.com/@iit) | IIT courses on abstract algebra and number theory |
| [Mathologer](https://www.youtube.com/@Mathologer) | Motivation: beautiful number-theory and algebra stories |
| [Numberphile](https://www.youtube.com/@numberphile) | Primes, modular arithmetic, famous conjectures |

---

## ✍️ Practice

- Pinter: do the exercise sets at the end of each chapter. They're designed to teach.
- Gallian: computational exercises plus proofs.
- **Make a "zoo" of examples:** for every new definition, keep a list of 3 examples and 2 non-examples.
- Number theory: code the Euclidean algorithm, fast modular exponentiation, the CRT and RSA in Python.
- Try [Project Euler](https://projecteuler.net/) problems. Many are number theory in disguise.

---

## 🏁 Milestone

- [ ] Can prove Lagrange's theorem and the First Isomorphism Theorem
- [ ] Can classify all groups of order ≤ 8 (up to isomorphism)
- [ ] Can prove that ℤ[x]/(x² + 1) ≅ ℤ[i] and that ℤ_p is a field when p is prime
- [ ] Can prove Fermat's little theorem in two ways (counting and group theory)
- [ ] Have implemented RSA end to end in Python

---

## ⚠️ Common Traps

- **Abstraction with no examples.** Always test a definition on ℤₙ, Sₙ, the dihedral groups and matrices.
- **Skipping quotient groups.** They're the heart of the subject. Go slowly.
- **Starting with Dummit & Foote.** It's a reference, not a first book.

[⬅ 09 Real Analysis](09-real-analysis.md) · [Roadmap](README.md) · [Next: 11 Advanced Undergraduate ➡](11-advanced-undergraduate.md)
