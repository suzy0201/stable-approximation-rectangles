# Sharp high-dimensional stable approximation on rectangles

[**Read the manuscript (PDF)**](Stable_Rectangles_v1.1.pdf) · Version 1.1 · December 2026 · 217 pages

> **Statement on AI use.** I proposed the main mathematical ideas and guided the development of the proofs. Generative AI carried out the detailed derivations and drafted the manuscript.

This anonymous draft is shared for independent verification. A revised version may later be submitted to a journal.

The manuscript studies how accurately a symmetric $\alpha$-stable law approximates a normalized sum of independent random vectors on axis-parallel rectangles. Both the dimension $d$ and the number of summands $n$ may grow.

## How much does the average law tell us about a sum?

Choose one summand uniformly at random. Its distribution is the average law. Suppose two arrays have the same average law and all $2n$ summands share the same joint distribution of absolute coordinates. How much can changing only the signs affect the largest coordinate of the normalized sum?

The opening example takes a symmetric stable target of index $\alpha=1/2$. In the first array, the signs are independent and fair. In the second, selected pairs receive fixed opposite signs. The manuscript gives a construction in which the Kolmogorov distance between the two maxima is of order

$$
\frac{1+\log\min\{n,\log(ed)\}}{n}.
$$

For fixed $d$ the distance is of order $1/n$. For $d=2^n$ it is of order $(\log n)/n$. The lower bound is in Lemma 5.3. The upper bound follows by comparing both sums with the same stable target using Corollary 1.

## Main results

**Theorem 1** bounds the probability gained by enlarging a rectangle in terms of the probability of missing it. The constant depends only on the stable index, even for singular target laws with unit marginal scales.

**Theorem 2** gives matching upper and lower bounds for the worst error over axis-parallel rectangles. The supremum ranges jointly over admissible arrays and symmetric stable targets. The theorem makes no claim of sharpness for each fixed target.

| Topic | Where to look |
| --- | --- |
| Anti-concentration | Theorem 1, p. 2 · Proof in §3, pp. 20–27 |
| Tail assumptions and centering | §1.2, pp. 2–3, equations (1.4)–(1.7) |
| Sharp rate and dimension dependence | Theorem 2, p. 5 · Corollary 1, p. 6 |
| Guide to the proofs and the Cauchy case | §1.7 and §2, pp. 16–19 |
| The sign construction | §1.4.4, p. 9 · Lemma 5.3, pp. 44–45 |

## Corrections and questions

Please open a GitHub issue with the version, page number and equation or lemma involved. For a possible gap, identify the first step that needs justification and the assumptions in force there. Counterexamples and references to earlier results are welcome.

## Version verification

```text
Manuscript SHA-256: d7c3c309c1b33786dda5813e04836f78738c2a8d6798b7ab4a370162b95b339e
Private record SHA-256: 96f73c2b66a554b55b50e8739287e6e8b970b89c93d343de36eab55867a043e8
```
