# Mathematics

Research papers and expository writing by Sahibzada Allahyar and collaborators, covering gaps between primes and the Riemann hypothesis in analytic number theory, and circuit lower bounds in computational complexity.

## Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial

*Sahibzada Allahyar · 20 December 2026 · Zenodo · 24 pages*

The paper characterizes the number fields $K$ over which $x^m + y^m = z^m$ has no solution with $xyz \ne 0$ for any integer $m \ge 3$. For $m = 3$, the test asks whether the affine curve $B^2 = A^3 + 16$ has ideal class number three or nine over $K$. For all $m \ge 4$, it asks whether a single integer polynomial has no root in $K$. The paper uses an effective number-field $abc$ inequality to construct the polynomial and finiteness of the $2$-primary Tate–Shafarevich group of an auxiliary elliptic curve to decide the cubic test.

[Read the paper](preprint/generalized-fermat/fermat.pdf) · [Zenodo publication](https://zenodo.org/records/25462163) · [Cite the paper](#citing-the-generalized-fermat-paper)

## Odlyzko discriminant bounds, finite class field towers, and Bach's class group theorem for totally real and CM number fields

*Sahibzada Allahyar · 30 November 2026 · 6 pages*

From the Extended Riemann Hypothesis for Dedekind zeta functions of totally real and CM fields, the paper derives the sharp Odlyzko–Serre–Poitou root-discriminant lower bounds ($215.3325\dots$ for totally real fields and $44.7632\dots$ for CM fields), proves finiteness of the wide Hilbert class field tower for every totally real field with root discriminant below $215.3325\dots$ (in particular every real quadratic field $\mathbb{Q}(\sqrt{D})$ with $D \le 46{,}368$), and establishes Bach's $12(\log|D_K|)^2$ class group generation bound for every totally real number field together with a sharp parity dichotomy for imaginary quadratic Hilbert class fields. The field-theoretic tower closures, Gaussian Weil asymptotics, tower finiteness theorem, numerical bounds, and dihedral parity criterion are verified in Lean 4.

[Read the paper](preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf) · [Lean proof](lean/lean_proofs_odlyzko_towers.zip) · [Cite the paper](#citing-the-odlyzko-discriminant-bounds-paper)

## No Landau–Siegel zeros for Dedekind zeta functions and the effective Brauer–Siegel theorem for number fields

*Sahibzada Allahyar · 30 November 2026 · 7 pages*

From the Generalized Riemann Hypothesis for Dirichlet L-functions, the paper eliminates Landau–Siegel zeros for the Dedekind zeta function of every number field (with no restriction to totally real, CM, or abelian fields) and derives an effective Brauer–Siegel theorem with logarithmic residue lower bounds. Heilbronn's character theorem and the deduction of non-existence of Galois simple real zeros in $(1/2, 1)$ are verified in Lean 4.

[Read the paper](preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf) · [Lean proof](lean/lean_proofs_no_siegel_zeros.zip) · [Cite the paper](#citing-the-landausiegel-zeros-paper)

## The Generalized Riemann Hypothesis for Langlands–Tunnell Maass forms and their GL(3) and GL(4) lifts

*Sahibzada Allahyar · 30 November 2026 · 8 pages*

The paper deduces the Generalized Riemann Hypothesis for the Maass forms of eigenvalue 1/4 attached to even dihedral, tetrahedral and octahedral Galois representations, for their adjoint lifts to GL(3) and symmetric-cube lifts to GL(4), and for monomial Artin L-functions of totally real and CM fields, from the Extended Riemann Hypothesis for Dedekind zeta functions of totally real and CM fields. It also gives the effective square-root Chebotarev density theorem for every Galois totally real or CM field. The field-theoretic and analytic deductions are verified in Lean 4.

[Read the paper](preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Lean proof](lean/lean_proofs_langlands_tunnell_grh.zip) · [Cite the paper](#citing-the-langlandstunnell-grh-paper)

## Infinitely many small prime gaps of 180 or less

*Sahibzada Allahyar and Theodoros Yianni · 22 November 2026 · Zenodo v1 · 34 pages*

The paper shows that infinitely many pairs of consecutive primes differ by at most 180, assuming a recently proposed estimate for exponential sums over finite fields. The previous bound under the same hypothesis was 182, and the best bound known without it is 186. The deduction is verified in the Lean 4 proof assistant from four explicitly stated exponential sum bounds and an explicit list of numerical inequalities.

[Read the paper](preprint/prime-gaps-180/prime_gaps_at_most_180.pdf) · [Lean proof](lean/lean_proofs_prime_gaps_180.zip) · [Numerical checks](lean/numerical_checks_prime_gaps_180.zip) · [Zenodo publication](https://doi.org/10.5281/zenodo.24430219) · [Cite the paper](#citing-the-prime-gaps-paper)

## A finite-exceptional Fourier bound for Kloosterman four-cycles

*Sahibzada Allahyar · 22 November 2026 · Zenodo v1 · 27 pages*

A complete proof, with every external input stated precisely and intended for expert verification, of a Fourier estimate for four-cycles of correlations of rank-three Kloosterman sums over finite fields. For distinct indices, the two-variable Fourier transform is O(p³) except at a bounded number of frequencies. This is the estimate assumed in the prime gaps paper above; the result and the strategy of proof are those of Proposition 3.1 of the companion article to the 182 bound.

[Read the paper](preprint/kloosterman-fourier/finite_exceptional_fourier_bound.pdf) · [Zenodo publication](https://doi.org/10.5281/zenodo.24430590) · [Cite the paper](#citing-the-kloosterman-fourier-paper)

## From theta lifts to zeta zeros

*Exposition by Sahibzada Allahyar · 20 November 2026 · Revision 2 · 51 pages*

This guide to Levent Alpöge’s announced argument for the Riemann hypothesis explains how divisibility of theta periods enters a bound on prime sums. Section 1 introduces the main ideas. Sections 2–4 prove the implication from a bound on a smoothed prime sum to the Riemann hypothesis. Section 11 identifies the arithmetic results the exposition uses from Alpöge’s Lean formalization.

[Read the latest PDF](preprint/alpoge-riemann/reconstruction.pdf) · [Cite this exposition](#citing-this-exposition)

## Circuit lower bounds for 3-SAT

*Theodoros Yianni and Sahibzada Allahyar (equal first authors) · 3 November 2026 · Zenodo v5*

The paper gives a lower bound of $(17/7-o(1))n$ gates for 3-SAT in the authors’ binary encoding, where $n$ counts the bits describing the formula. The circuits may use arbitrary two-input Boolean gates, unrestricted depth, and shared intermediate results.

[Read the 3-SAT paper](preprint/3SAT_Circuit_Lower_Bound.pdf) · [Zenodo publication](https://zenodo.org/records/23925452) · [Lean proof packages](#lean-proofs) · [Cite the paper](#citing-the-3-sat-paper)

### Lean proofs

- [7/3 proof package](lean/lean_proofs_7_3.zip)
- [12/5 proof package](lean/lean_proofs_12_5.zip)
- [17/7 proof package](lean/lean_proofs_17_7.zip)

Each archive includes source files, pinned dependencies, and build instructions.

## Citation

### Citing the Generalized Fermat paper

Allahyar, Sahibzada. (2026). *Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial*. Zenodo. [DOI 10.5281/zenodo.25462163](https://doi.org/10.5281/zenodo.25462163) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_2026_generalized_fermat,
  author       = {Allahyar, Sahibzada},
  title        = {{Generalized Fermat's Last Theorem over Number Fields: An Unconditional Criterion via a Class Group and an Obstruction Polynomial}},
  year         = {2026},
  month        = dec,
  howpublished = {Zenodo preprint},
  doi          = {10.5281/zenodo.25462163},
  url          = {https://zenodo.org/records/25462163}
}
```

</details>

### Citing the Odlyzko discriminant bounds paper

Allahyar, S. (2026). *Odlyzko Discriminant Bounds, Finite Class Field Towers, and Bach's Class Group Theorem for Totally Real and CM Number Fields* (Version 1, 30 November 2026, 6 pp.). [Permanent link to v1](https://github.com/sahibzada-allahyar/math/blob/odlyzko-towers-2026-11-30-v1/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf) · [BibTeX](preprint/odlyzko-towers/citation.bib).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_2026_odlyzko_towers,
  author       = {Allahyar, Sahibzada},
  title        = {{Odlyzko} Discriminant Bounds, Finite Class Field Towers, and {Bach}'s Class Group Theorem for Totally Real and {CM} Number Fields},
  year         = {2026},
  month        = nov,
  howpublished = {Preprint},
  note         = {Version 1, 30 November 2026, 6 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/odlyzko-towers-2026-11-30-v1/preprint/odlyzko-towers/odlyzko_discriminant_bounds_class_field_towers.pdf}
}
```

</details>

### Citing the Landau–Siegel zeros paper

Allahyar, S. (2026). *No Landau–Siegel Zeros for Dedekind Zeta Functions and the Effective Brauer–Siegel Theorem for Number Fields* (Version 1, 30 November 2026, 7 pp.). [Permanent link to v1](https://github.com/sahibzada-allahyar/math/blob/no-siegel-zeros-2026-11-30-v1/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf) · [BibTeX](preprint/no-siegel-zeros/citation.bib).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_2026_no_siegel_zeros,
  author       = {Allahyar, Sahibzada},
  title        = {No {Landau}--{Siegel} Zeros for {Dedekind} Zeta Functions and the Effective {Brauer}--{Siegel} Theorem for Number Fields},
  year         = {2026},
  month        = nov,
  howpublished = {Preprint},
  note         = {Version 1, 30 November 2026, 7 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/no-siegel-zeros-2026-11-30-v1/preprint/no-siegel-zeros/no_siegel_zeros_effective_brauer_siegel.pdf}
}
```

</details>

### Citing the Langlands–Tunnell GRH paper

Allahyar, S. (2026). *The Generalized Riemann Hypothesis for Langlands–Tunnell Maass Forms and Their GL(3) and GL(4) Lifts* (Version 2, 1 December 2026, 8 pp.). [Permanent link to v2](https://github.com/sahibzada-allahyar/math/blob/langlands-tunnell-grh-2026-12-01-v2/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Earlier v1](https://github.com/sahibzada-allahyar/math/blob/langlands-tunnell-grh-2026-11-30-v1/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [Latest version](https://github.com/sahibzada-allahyar/math/blob/main/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf) · [BibTeX](preprint/langlands-tunnell-grh/citation.bib).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_2026_langlands_tunnell_grh,
  author       = {Allahyar, Sahibzada},
  title        = {The Generalized {Riemann} Hypothesis for {Langlands}--{Tunnell} {Maass} Forms and Their {$\mathrm{GL}(3)$} and {$\mathrm{GL}(4)$} Lifts},
  year         = {2026},
  month        = dec,
  howpublished = {Preprint},
  note         = {Version 2, 1 December 2026, 8 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/langlands-tunnell-grh-2026-12-01-v2/preprint/langlands-tunnell-grh/grh_langlands_tunnell_maass_forms.pdf}
}
```

</details>

### Citing the prime gaps paper

Allahyar, S., & Yianni, T. (2026). *Infinitely many small prime gaps of 180 or less* (Version v1). Zenodo. [DOI 10.5281/zenodo.24430219](https://doi.org/10.5281/zenodo.24430219).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_yianni_2026_primegaps180,
  author       = {Allahyar, Sahibzada and Yianni, Theodoros},
  title        = {Infinitely many small prime gaps of 180 or less},
  year         = {2026},
  month        = nov,
  howpublished = {Zenodo preprint},
  version      = {v1},
  doi          = {10.5281/zenodo.24430219},
  url          = {https://doi.org/10.5281/zenodo.24430219}
}
```

</details>

The DOI above identifies the version containing the paper, the Lean proof and the numerical checks. The [all-versions DOI](https://doi.org/10.5281/zenodo.24430218) resolves to the latest published version.

### Citing the Kloosterman Fourier paper

Allahyar, S. (2026). *A finite-exceptional Fourier bound for four-cycles of rank-three Kloosterman correlations* (Version v1). Zenodo. [DOI 10.5281/zenodo.24430590](https://doi.org/10.5281/zenodo.24430590).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar_2026_kloostermanfourier,
  author       = {Allahyar, Sahibzada},
  title        = {A finite-exceptional {Fourier} bound for four-cycles of rank-three {Kloosterman} correlations},
  year         = {2026},
  month        = nov,
  howpublished = {Zenodo preprint},
  version      = {v1},
  doi          = {10.5281/zenodo.24430590},
  url          = {https://doi.org/10.5281/zenodo.24430590}
}
```

</details>

The [all-versions DOI](https://doi.org/10.5281/zenodo.24430589) resolves to the latest published version.

### Citing this exposition

For the announced argument and its Lean formalization, cite [Levent Alpöge’s original announcement](https://alpo.ge/remark.pdf). It describes his collaboration with Claude and links the Lean release in the first footnote.

If you draw on the presentation in this manuscript, you can cite the exposition as follows.

Allahyar, Sahibzada. *From theta lifts to zeta zeros: A reconstruction of Levent Alpöge’s announced argument.* Expository manuscript, revision 2, 20 November 2026, 51 pp. [Permanent link to this revision](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf).

[BibTeX for this revision](https://raw.githubusercontent.com/sahibzada-allahyar/math/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/citation.bib) · [Earlier 46-page edition](https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20/preprint/alpoge-riemann/reconstruction.pdf)

<details>
<summary>BibTeX</summary>

```bibtex
@misc{allahyar2026theta,
  author       = {Allahyar, Sahibzada},
  title        = {From theta lifts to zeta zeros: A reconstruction of {Levent Alpöge}'s announced argument},
  year         = {2026},
  month        = nov,
  howpublished = {Expository manuscript},
  note         = {Revision 2, 20 November 2026, 51 pages},
  url          = {https://github.com/sahibzada-allahyar/math/blob/rh-exposition-2026-11-20-r2/preprint/alpoge-riemann/reconstruction.pdf}
}
```

</details>

### Citing the 3-SAT paper

Yianni, T., & Allahyar, S. (2026). *The first lower bound improvement on the unrestricted circuit complexity of 3-SAT. A step towards P ≠ NP.* (Version v5). Zenodo. [DOI 10.5281/zenodo.23925452](https://doi.org/10.5281/zenodo.23925452).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{yianni_allahyar_2026_3sat,
  author       = {Yianni, Theodoros and Allahyar, Sahibzada},
  title        = {The first lower bound improvement on the unrestricted circuit complexity of {3-SAT}. A step towards {$P \neq NP$}.},
  year         = {2026},
  month        = nov,
  howpublished = {Zenodo preprint},
  version      = {v5},
  doi          = {10.5281/zenodo.23925452},
  url          = {https://doi.org/10.5281/zenodo.23925452}
}
```

</details>

The DOI above identifies the version containing the paper and all three Lean proof packages. The [all-versions DOI](https://doi.org/10.5281/zenodo.23892861) resolves to the latest published version.
