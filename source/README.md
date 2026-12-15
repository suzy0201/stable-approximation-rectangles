# Sharp high-dimensional stable approximation on rectangles

[Full manuscript](../Stable_Rectangles_v1.1.pdf) · [Main LaTeX file](main.tex) · [Selected results](../selected-results.tex) · [BibTeX](../CITATION.bib)

**Version 1.1 · December 2026 · Anonymous research draft**

> **Statement on AI use.** I proposed the main mathematical ideas and guided the development of the proofs. Generative AI carried out the detailed derivations and drafted the manuscript.

## Where to start

- [Theorem 1](sections/01-problem-and-results.tex#L57) gives an anti-concentration bound for symmetric stable laws on axis-parallel rectangles. Its proof is in [Section 3](sections/03-anti-concentration.tex).
- [Theorem 2](sections/01-problem-and-results.tex#L274) compares upper and lower bounds for the worst rectangle distance over admissible arrays and targets. [Section 2](sections/02-rate-proof.tex) shows how the estimates fit together.
- [Corollary 1](sections/01-problem-and-results.tex#L299) describes the dependence on dimension for exact average tails and minimal spectral mass. [Lemma 5.3](sections/05-lower-bounds.tex#L434) gives the sign construction at stable index $\alpha=1/2$.

## Build the manuscript

From this directory, run pdfLaTeX on [main.tex](main.tex) until the cross-references settle. A clean build took three passes with TeX Live 2025.

~~~sh
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
~~~

The manuscript uses Latin Modern, the AMS packages, bm, geometry, xcolor and hyperref. [references.tex](references.tex) contains the 52 bibliography entries. No BibTeX pass is needed. The repository's BibTeX file is for citing the draft.

The PDF linked above is the reference copy of this draft. The first-page disclosure is typeset directly in LaTeX here. Local builds can differ in fonts, spacing, metadata and file hash. Use the distributed PDF for checksum verification.

## Source index

Page numbers refer to the first page of each section in the distributed PDF.

| Section | Source | Page |
| ---: | --- | ---: |
| 1 | [The rectangle approximation problem](sections/01-problem-and-results.tex) | 1 |
| 2 | [Proof of the rate theorem](sections/02-rate-proof.tex) | 17 |
| 3 | [Proof of Theorem 1](sections/03-anti-concentration.tex) | 20 |
| 4 | [Coupling the summands](sections/04-coupling.tex) | 27 |
| 5 | [Lower bounds for independent sums](sections/05-lower-bounds.tex) | 33 |
| 6 | [Lower bounds at the Cauchy index](sections/06-cauchy-lower-bounds.tex) | 45 |
| 7 | [Upper bounds for uncentered sums](sections/07-uncentered-sums.tex) | 54 |
| 8 | [Smoothing a truncated stable law](sections/08-truncated-smoothing.tex) | 61 |
| 9 | [Replacement on dyadic annuli](sections/09-dyadic-replacement.tex) | 72 |
| 10 | [Centered sums and the stable point process](sections/10-centered-point-process.tex) | 83 |
| 11 | [Weighted bounds for large jumps](sections/11-large-jump-weights.tex) | 94 |
| 12 | [Comparison and recovery of the centered sum](sections/12-centered-comparison.tex) | 104 |
| 13 | [Cauchy approximation near the minimum spectral mass](sections/13-cauchy-minimal-mass.tex) | 118 |
| 14 | [Large and small Cauchy jumps](sections/14-cauchy-jumps.tex) | 135 |
| 15 | [Boundary counts for mixtures of points and rows](sections/15-boundary-counts.tex) | 146 |
| 16 | [From large jumps to the original summands](sections/16-return-to-summands.tex) | 158 |
| 17 | [Local truncation and joint insertion estimates](sections/17-local-truncation.tex) | 177 |
| 18 | [The low-dimensional Cauchy comparison](sections/18-low-dimensional-cauchy.tex) | 190 |
| 19 | [Overlapping jumps and the sharp Cauchy bound](sections/19-sharp-cauchy-bound.tex) | 203 |
| – | [References](references.tex) | 215 |
