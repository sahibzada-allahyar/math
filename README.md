# Mathematics

Research papers and expository writing by Sahibzada Allahyar and collaborators, covering gaps between primes and the Riemann hypothesis in analytic number theory, and circuit lower bounds in computational complexity.

[How to cite these papers](#citation) · [All eight BibTeX entries](citations.bib) · [Google Scholar citations](https://scholar.google.com/citations?hl=en&user=czDZApEAAAAJ)

## Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial

*Sahibzada Allahyar · 20 December 2026 · Zenodo · 24 pages*

The paper characterizes the number fields $K$ over which $x^m + y^m = z^m$ has no solution with $xyz \ne 0$ for any integer $m \ge 3$. For $m = 3$, the test asks whether the affine curve $B^2 = A^3 + 16$ has ideal class number three or nine over $K$. For all $m \ge 4$, it asks whether a single integer polynomial has no root in $K$. The paper uses an effective number-field $abc$ inequality to construct the polynomial and finiteness of the $2$-primary Tate–Shafarevich group of an auxiliary elliptic curve to decide the cubic test.

[Read the paper](preprint/generalized-fermat/fermat.pdf) · [Zenodo publication](https://zenodo.org/records/25462163) · [Cite the paper](#citing-the-generalized-fermat-paper)

## Odlyzko Discriminant Bounds, Finite Class Field Towers, and Bach's Class Group Theorem for Totally Real and CM Number Fields

*Sahibzada Allahyar · 30 November 2026 · 6 pages*

From the Extended Riemann Hypothesis for Dedekind zeta functions of totally real and CM fields, the paper derives the sharp Odlyzko–Serre–Poitou root-discriminant lower bounds ($215.3325\dots$ for totally real fields and $44.7632\dots$ for CM fields), proves finiteness of the wide Hilbert class field tower for every totally real field with root discriminant below $215.3325\dots$ (in particular every real quadratic field $\mathbb{Q}(\sqrt{D})$ with $D \le 46{,}368$), and establishes Bach's $12(\log|D_K|)^2$ class group generation bound for every totally real number field together with a sharp parity dichotomy for imaginary quadratic Hilbert class fields. The field-theoretic tower closures, Gaussian Weil asymptotics, tower finiteness theorem, numerical bounds, and dihedral parity criterion are verified in Lean 4.

[Read the paper](preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf) · [Lean proof](lean/lean_proofs_odlyzko_towers.zip) · [Cite the paper](#citing-the-odlyzko-discriminant-bounds-paper)

## No Landau–Siegel Zeros for Dedekind Zeta Functions and the Effective Brauer–Siegel Theorem for Number Fields

*Sahibzada Allahyar · 30 November 2026 · 7 pages*

From the Generalized Riemann Hypothesis for Dirichlet L-functions, the paper eliminates Landau–Siegel zeros for the Dedekind zeta function of every number field (with no restriction to totally real, CM, or abelian fields) and derives an effective Brauer–Siegel theorem with logarithmic residue lower bounds. Heilbronn's character theorem and the deduction of non-existence of Galois simple real zeros in $(1/2, 1)$ are verified in Lean 4.

[Read the paper](preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf) · [Lean proof](lean/lean_proofs_no_siegel_zeros.zip) · [Cite the paper](#citing-the-landausiegel-zeros-paper)

## The Generalized Riemann Hypothesis for Langlands–Tunnell Maass Forms and Their GL(3) and GL(4) Lifts

*Sahibzada Allahyar · 14 December 2026 · Hexagon 2612.01697v1*

The paper deduces the Generalized Riemann Hypothesis for the Maass forms of eigenvalue 1/4 attached to even dihedral, tetrahedral and octahedral Galois representations, for their adjoint lifts to GL(3) and symmetric-cube lifts to GL(4), and for monomial Artin L-functions of totally real and CM fields, from the Extended Riemann Hypothesis for Dedekind zeta functions of totally real and CM fields. It also gives the effective square-root Chebotarev density theorem for every Galois totally real or CM field. The field-theoretic and analytic deductions are verified in Lean 4.

[Hexagon preprint](https://hexagonmath.org/2612.01697v1) · [Earlier PDF](preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Lean proof](lean/lean_proofs_langlands_tunnell_grh.zip) · [Cite the paper](#citing-the-langlandstunnell-grh-paper)

## Infinitely many small prime gaps of 180 or less

*Sahibzada Allahyar and Theodoros Yianni · 4 December 2026 · Hexagon 2612.00427*

The paper shows that infinitely many pairs of consecutive primes differ by at most 180, assuming a recently proposed estimate for exponential sums over finite fields. The previous bound under the same hypothesis was 182, and the best bound known without it is 186. The deduction is verified in the Lean 4 proof assistant from four explicitly stated exponential sum bounds and an explicit list of numerical inequalities.

[Hexagon preprint](https://hexagonmath.org/abs/2612.00427) · [Zenodo v1 PDF](preprint/prime-gaps-180/prime_gaps_at_most_180.pdf) · [Lean proof](lean/lean_proofs_prime_gaps_180.zip) · [Numerical checks](lean/numerical_checks_prime_gaps_180.zip) · [Zenodo publication](https://doi.org/10.5281/zenodo.24430219) · [Cite the paper](#citing-the-prime-gaps-paper)

<a id="a-finite-exceptional-fourier-bound-for-kloosterman-four-cycles"></a>

## A finite-exceptional Fourier bound for four-cycles of rank-three Kloosterman correlations

*Sahibzada Allahyar · 22 November 2026 · Zenodo v1 · 27 pages*

A complete proof, with every external input stated precisely and intended for expert verification, of a Fourier estimate for four-cycles of correlations of rank-three Kloosterman sums over finite fields. For distinct indices, the two-variable Fourier transform is O(p³) except at a bounded number of frequencies. This is the estimate assumed in the prime gaps paper above; the result and the strategy of proof are those of Proposition 3.1 of the companion article to the 182 bound.

[Read the paper](preprint/kloosterman-fourier/finite_exceptional_fourier_bound.pdf) · [Zenodo publication](https://doi.org/10.5281/zenodo.24430590) · [Cite the paper](#citing-the-kloosterman-fourier-paper)

<a id="from-theta-lifts-to-zeta-zeros"></a>

## From theta lifts to zeta zeros: A reconstruction of Levent Alpöge's announced argument

*Exposition by Sahibzada Allahyar · 20 November 2026 · Revision 2 · 51 pages*

This guide to Levent Alpöge’s announced argument for the Riemann hypothesis explains how divisibility of theta periods enters a bound on prime sums. Section 1 introduces the main ideas. Sections 2–4 prove the implication from a bound on a smoothed prime sum to the Riemann hypothesis. Section 11 identifies the arithmetic results the exposition uses from Alpöge’s Lean formalization.

[Read the latest PDF](preprint/alpoge-riemann/reconstruction.pdf) · [Cite this exposition](#citing-this-exposition)

<a id="circuit-lower-bounds-for-3-sat"></a>

## A (17/7-o(1))n Circuit Lower Bound for Binary-Encoded 3-SAT

*Theodoros Yianni and Sahibzada Allahyar (equal first authors) · 23 November 2026 · arXiv:2611.30887*

The paper gives a lower bound of $(17/7-o(1))n$ gates for 3-SAT in the authors’ binary encoding, where $n$ counts the bits describing the formula. The circuits may use arbitrary two-input Boolean gates, unrestricted depth, and shared intermediate results.

[arXiv preprint](https://arxiv.org/abs/2611.30887) · [Zenodo v5 PDF](preprint/3SAT_Circuit_Lower_Bound.pdf) · [Zenodo publication](https://zenodo.org/records/23925452) · [Lean proof packages](#lean-proofs) · [Cite the paper](#citing-the-3-sat-paper)

### Lean proofs

- [7/3 proof package](lean/lean_proofs_7_3.zip)
- [12/5 proof package](lean/lean_proofs_12_5.zip)
- [17/7 proof package](lean/lean_proofs_17_7.zip)

Each archive includes source files, pinned dependencies, and build instructions.

## Citation

Please cite the specific paper you used in your bibliography. Keep the full title, author order, year and publication identifier together. If you used an earlier version or its proof files, use the corresponding version-specific reference below.

[Download all eight BibTeX entries](https://raw.githubusercontent.com/sahibzada-allahyar/math/main/citations.bib) · [View citations on Google Scholar](https://scholar.google.com/citations?hl=en&user=czDZApEAAAAJ)

### Citing the Generalized Fermat paper

Sahibzada Allahyar. *Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial*. [Zenodo](https://doi.org/10.5281/zenodo.25462163), 20 December 2026. DOI 10.5281/zenodo.25462163. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[BibTeX](preprint/generalized-fermat/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:W7OEmFMy1HYC)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_2026_generalized_fermat,
  author       = {Allahyar, Sahibzada},
  title        = {{Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial}},
  year         = {2026},
  month        = dec,
  howpublished = {Zenodo preprint},
  doi          = {10.5281/zenodo.25462163},
  url          = {https://doi.org/10.5281/zenodo.25462163}
}
```

</details>

### Citing the Odlyzko discriminant bounds paper

Sahibzada Allahyar. *Odlyzko Discriminant Bounds, Finite Class Field Towers, and Bach's Class Group Theorem for Totally Real and CM Number Fields*. Preprint, version 1, 30 November 2026, 6 pp.

[BibTeX](preprint/odlyzko-towers/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:qjMakFHDy7sC) · [Permanent link to v1](https://github.com/sahibzada-allahyar/math/blob/odlyzko-towers-2026-11-30-v1/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_2026_odlyzko_towers,
  author       = {Allahyar, Sahibzada},
  title        = {{Odlyzko Discriminant Bounds, Finite Class Field Towers, and Bach's Class Group Theorem for Totally Real and CM Number Fields}},
  year         = {2026},
  month        = nov,
  howpublished = {Preprint},
  note         = {Version 1, 30 November 2026, 6 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/odlyzko-towers-2026-11-30-v1/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf}
}
```

</details>

### Citing the Landau–Siegel zeros paper

Sahibzada Allahyar. *No Landau–Siegel Zeros for Dedekind Zeta Functions and the Effective Brauer–Siegel Theorem for Number Fields*. Preprint, version 1, 30 November 2026, 7 pp.

[BibTeX](preprint/no-siegel-zeros/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:UeHWp8X0CEIC) · [Permanent link to v1](https://github.com/sahibzada-allahyar/math/blob/no-siegel-zeros-2026-11-30-v1/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_2026_no_siegel_zeros,
  author       = {Allahyar, Sahibzada},
  title        = {{No Landau--Siegel Zeros for Dedekind Zeta Functions and the Effective Brauer--Siegel Theorem for Number Fields}},
  year         = {2026},
  month        = nov,
  howpublished = {Preprint},
  note         = {Version 1, 30 November 2026, 7 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/no-siegel-zeros-2026-11-30-v1/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf}
}
```

</details>

### Citing the Langlands–Tunnell GRH paper

Sahibzada Allahyar. *The Generalized Riemann Hypothesis for Langlands–Tunnell Maass Forms and Their GL(3) and GL(4) Lifts*. [Hexagon 2612.01697v1](https://hexagonmath.org/2612.01697v1), 14 December 2026.

[BibTeX](preprint/langlands-tunnell-grh/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:IjCSPb-OGe4C)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_2026_langlands_tunnell_grh,
  author       = {Allahyar, Sahibzada},
  title        = {{The Generalized Riemann Hypothesis for Langlands--Tunnell Maass Forms and Their GL(3) and GL(4) Lifts}},
  year         = {2026},
  month        = dec,
  howpublished = {Hexagon preprint 2612.01697v1},
  url          = {https://hexagonmath.org/2612.01697v1}
}
```

</details>

<details>
<summary>GitHub v2, 1 December 2026</summary>

Allahyar, S. (2026). *The Generalized Riemann Hypothesis for Langlands–Tunnell Maass Forms and Their GL(3) and GL(4) Lifts* (Version 2, 1 December 2026, 8 pp.). [Permanent link to v2](https://github.com/sahibzada-allahyar/math/blob/langlands-tunnell-grh-2026-12-01-v2/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Earlier v1](https://github.com/sahibzada-allahyar/math/blob/langlands-tunnell-grh-2026-11-30-v1/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [BibTeX](preprint/langlands-tunnell-grh/citation-github-v2.bib).

</details>

### Citing the prime gaps paper

Sahibzada Allahyar and Theodoros Yianni. *Infinitely many small prime gaps of 180 or less*. [Hexagon 2612.00427](https://hexagonmath.org/abs/2612.00427), 4 December 2026.

[BibTeX](preprint/prime-gaps-180/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:d1gkVwhDpl0C)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_yianni_2026_primegaps180,
  author       = {Allahyar, Sahibzada and Yianni, Theodoros},
  title        = {{Infinitely many small prime gaps of 180 or less}},
  year         = {2026},
  month        = dec,
  howpublished = {Hexagon preprint 2612.00427},
  url          = {https://hexagonmath.org/abs/2612.00427}
}
```

</details>

<details>
<summary>Zenodo v1 and proof files</summary>

Allahyar, S., & Yianni, T. (2026). *Infinitely many small prime gaps of 180 or less* (Version 1). Zenodo. [DOI 10.5281/zenodo.24430219](https://doi.org/10.5281/zenodo.24430219) · [BibTeX](preprint/prime-gaps-180/citation-zenodo-v1.bib) · [All versions](https://doi.org/10.5281/zenodo.24430218)

</details>

### Citing the Kloosterman Fourier paper

Sahibzada Allahyar. *A finite-exceptional Fourier bound for four-cycles of rank-three Kloosterman correlations*. [Zenodo](https://doi.org/10.5281/zenodo.24430590), version 1, 22 November 2026. DOI 10.5281/zenodo.24430590.

[BibTeX](preprint/kloosterman-fourier/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:Tyk-4Ss8FVUC) · [All versions](https://doi.org/10.5281/zenodo.24430589)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar_2026_kloostermanfourier,
  author       = {Allahyar, Sahibzada},
  title        = {{A finite-exceptional Fourier bound for four-cycles of rank-three Kloosterman correlations}},
  year         = {2026},
  month        = nov,
  howpublished = {Zenodo preprint},
  version      = {v1},
  doi          = {10.5281/zenodo.24430590},
  url          = {https://doi.org/10.5281/zenodo.24430590}
}
```

</details>

### Citing this exposition

For the announced argument and Lean formalization, cite [Levent Alpöge’s original announcement](https://alpo.ge/remark.pdf). If you use this exposition, cite the manuscript below.

Sahibzada Allahyar. *From theta lifts to zeta zeros: A reconstruction of Levent Alpöge's announced argument*. Expository manuscript, revision 2, 20 November 2026, 51 pp.

[BibTeX](preprint/alpoge-riemann/citation.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:zYLM7Y9cAGgC) · [Permanent link to this revision](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf) · [Earlier 46-page edition](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20/preprint/alpoge-riemann/reconstruction.pdf)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{allahyar2026theta,
  author       = {Allahyar, Sahibzada},
  title        = {{From theta lifts to zeta zeros: A reconstruction of Levent Alp{\"o}ge's announced argument}},
  year         = {2026},
  month        = nov,
  howpublished = {Expository manuscript},
  note         = {Revision 2, 20 November 2026, 51 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf}
}
```

</details>

### Citing the 3-SAT paper

Theodoros Yianni and Sahibzada Allahyar. *A (17/7-o(1))n Circuit Lower Bound for Binary-Encoded 3-SAT*. [arXiv:2611.30887](https://arxiv.org/abs/2611.30887), 23 November 2026. [DOI 10.48550/arXiv.2611.30887](https://doi.org/10.48550/arXiv.2611.30887).

[BibTeX](preprint/3SAT_Circuit_Lower_Bound.bib) · [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=czDZApEAAAAJ&citation_for_view=czDZApEAAAAJ:2osOgNQ5qMEC)

<details>
<summary>Copy BibTeX</summary>

```bibtex
@misc{yianni_allahyar_2026_3sat,
  author       = {Yianni, Theodoros and Allahyar, Sahibzada},
  title        = {{A $(17/7-o(1))n$ Circuit Lower Bound for Binary-Encoded 3-SAT}},
  year         = {2026},
  month        = nov,
  howpublished = {arXiv:2611.30887},
  archivePrefix = {arXiv},
  eprint       = {2611.30887},
  doi          = {10.48550/arXiv.2611.30887},
  url          = {https://arxiv.org/abs/2611.30887}
}
```

</details>

<details>
<summary>Zenodo v5 and proof files</summary>

Yianni, T., & Allahyar, S. (2026). *The first lower bound improvement on the unrestricted circuit complexity of 3-SAT. A step towards P ≠ NP.* (Version 5). Zenodo. [DOI 10.5281/zenodo.23925452](https://doi.org/10.5281/zenodo.23925452) · [BibTeX](preprint/3SAT_Circuit_Lower_Bound-zenodo-v5.bib) · [All versions](https://doi.org/10.5281/zenodo.23892861)

</details>
