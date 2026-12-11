# Every Flat Rectangular Numerical Semigroup Algebra Is Non-Singular and a Complete Intersection

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.24614510](https://doi.org/10.5281/zenodo.24614510)  
**Source Problem:** [arXiv:1808.10616](https://arxiv.org/abs/1808.10616)  
**Read:** [Research Note](NOTE.pdf) · [Review Guide](REVIEW_GUIDE.md)

In *J.\ Pure Appl.\ Algebra* 223(5) (2019), 2258–2272 (arXiv:1808.10616), Huang and Jafari asked in Questions 4.13 whether every flat rectangular numerical semigroup algebra is a complete intersection and whether every rectangle of Apéry monomials of a flat numerical semigroup algebra is non-singular. We resolve both questions affirmatively for every number $n \ge 0$ of minimal monomials over an arbitrary field $\kappa$: a relative cyclic Hajós character-sum argument on the Apéry residue bijection $\BoxSet(\beta) \xrightarrow{\sim} \mathbb{Z}/d\mathbb{Z}$ produces a simultaneous row and column permutation making $\log_{\bY}\bZ$ lower triangular with determinant $\prod_{i=1}^n \beta_i = [G(S'):G(S)] \ge 2^n$, proving non-singularity and the complete-intersection property.

- **Axioms.** Every verified theorem depends only on Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`). There is no `sorry`, no `native_decide`, and no custom axiom in any proof module.
- **Versions.** Lean `v4.33.1` (`leanprover/lean4:v4.33.1`) and Mathlib `0df444a360eaa60ab8c11dca51a86af692955474`.
- **Size.** 3 Lean modules (1,112 lines total).

## What is proved

See [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) for the verbatim specification, module map, and full trust-base audit.

## Verification status

| check | result |
|---|---|
| Lean kernel build | PASS — verified with `lake build` (`0` `sorry` in proof modules; axioms: `propext`, `Classical.choice`, `Quot.sound`). |
| Static anti-cheating scan | PASS (`files=3 violations=0`) — comment-stripped scan for `sorry`, `admit`, `axiom`, `native_decide`, `implemented_by`, `extern`, `unsafe`, `opaque`, `partial def`, and metaprogramming (`Challenge.lean` target stubs exempt from `sorry` only). |
| GitHub Actions preflight | [`.github/workflows/palomar-preflight.yml`](.github/workflows/palomar-preflight.yml) runs Palomar Mechanical Preflight on `main`. |

## How to verify

**Prerequisites:**
- **Lean / elan:** Install [elan](https://github.com/leanprover/elan) (automatically selects `leanprover/lean4:v4.33.1` from `lean-toolchain`). Allow ~7 GB of disk space for the prebuilt Mathlib `.olean` cache.

```bash
git clone https://github.com/linh-math-proofs/huang-jafari-semigroup-algebras
cd huang-jafari-semigroup-algebras
lake exe cache get   # fetch prebuilt Mathlib .olean files
lake build
```

## Repository layout

| path | what |
|---|---|
| [`NOTE.pdf`](NOTE.pdf) / [`NOTE.tex`](NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`HuangJafari/FlatRectangle.lean`](HuangJafari/FlatRectangle.lean), [`HuangJafari/Statement.lean`](HuangJafari/Statement.lean), [`HuangJafari.lean`](HuangJafari.lean) | Supporting Lean 4 proof modules |
| `lean-toolchain`, `lakefile.toml`, `lake-manifest.json` | Pinned Lean toolchain and Mathlib dependency versions |
| [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) | Human review guide: verbatim specification, module map, anti-cheating scan, and trust base |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Trust base

You trust:
- the Lean `v4.33.1` kernel;
- Mathlib (`0df444a360ea`) and its pinned dependencies in `lake-manifest.json`;
- [`Challenge.lean`](Challenge.lean) (or the top-level theorem statements) and the Mathlib definitions it uses.

All proof modules are compiled from source and checked by Lean's kernel.

## Notes

- **AI assistance.** The proof search, computational verification, Lean formalization, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_huang_jafari_semigroup_algebras,
  author       = {Linh V. H. Le},
  title        = {Every Flat Rectangular Numerical Semigroup Algebra Is Non-Singular and a Complete Intersection},
  year         = {2026},
  doi          = {10.5281/zenodo.24614510},
  url          = {https://doi.org/10.5281/zenodo.24614510}
}
```
