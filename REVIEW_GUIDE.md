# Review guide: Every Flat Rectangular Numerical Semigroup Algebra Is Non-Singular and a Complete Intersection

This guide is for human readers auditing the formalization on GitHub without installing Lean. The accompanying mathematical exposition is in [`NOTE.pdf`](NOTE.pdf).

- **Permanent archive (Zenodo Concept DOI):** [https://doi.org/10.5281/zenodo.24614510](https://doi.org/10.5281/zenodo.24614510)
- **Source problem:** [arXiv:1808.10616](https://arxiv.org/abs/1808.10616)
- **Pinned toolchain:** `leanprover/lean4:v4.33.1`, Mathlib `0df444a360ea`

## 1. The trusted specification

This repository uses a single-project Lean 4 layout without a separate `Challenge.lean` split. Audit the top-level theorem statements in the module map below against the paper.

## 2. Dictionary to the paper and mechanization boundary

- **Statement divergences from source paper:** None; formalizes the exact statement from the source paper.

## 3. Proof architecture and module map

Total Lean source: **3 modules** (**1,112 lines**).

| module | lines | key declarations / role |
|---|---:|---|
| [`HuangJafari/FlatRectangle.lean`](HuangJafari/FlatRectangle.lean) | 1027 | Machine-Checked Well-Posedness & Scaling Equivalence Theorems — `FlatRectangleNonSingularNat` (L8), `two_le_beta_of_isRectangle` (L14), `existsUnique_rectangleFactorization` (L79), `flatRectangleNonSingular_iff_nat` (L323), `huang_jafari_flat_rectangle_nonsingular` (L1024) |
| [`HuangJafari/Statement.lean`](HuangJafari/Statement.lean) | 77 | Problem Statement: Questions 4.13 (Q2) of Huang and Jafari (2019) — `IsNumericalSemigroup` (L17), `IsApery` (L22), `aperySet` (L25), `IsMinimalApery` (L29), `minimalAperySet` (L32), `IsFlatAlg` (L36), +7 more |
| [`HuangJafari.lean`](HuangJafari.lean) | 8 | `huang_jafari_question_4_13_Q2` (L5) |

## 4. Verification checks and anti-cheating scan

- **Static forbidden-token scan:** `files=3 violations=0` (strips Lean comments and string literals, then rejects `sorry`, `admit`, `axiom`, `native_decide`, `implemented_by`, `extern`, `unsafe`, `opaque`, `partial def`, `csimp`, `skipKernelTC`, `Lean.Elab`, `Lean.Meta`, `IO.`, and `unsafeCast`; `Challenge.lean` target stubs exempt from `sorry` only).
- **Kernel check:** Verified with `lake build` on the pinned toolchain and Mathlib revision.
- **CI mechanical preflight:** [`.github/workflows/palomar-preflight.yml`](.github/workflows/palomar-preflight.yml) runs Palomar's independent verification workflow on pushes to `main`.
- **Pinned Lake packages (`lake-manifest.json`):** `mathlib` (`0df444a360`), `plausible` (`b7eb3304ae`), `LeanSearchClient` (`5f4d51b81c`), `importGraph` (`16f02aa764`), `proofwidgets` (`4be2e3d508`), `aesop` (`3448c0bcc5`), `Qq` (`92c15be17b`), `batteries` (`4488d40d07`), `Cli` (`6130a47896`)

## 5. Trust base and axioms

**Trusted:**
- The Lean `v4.33.1` kernel.
- Mathlib `0df444a360eaa60ab8c11dca51a86af692955474` and its dependencies pinned in `lake-manifest.json`.
- The top-level theorem statements and the Mathlib definitions they reference.

**Not trusted:** All proof modules (`Solution.lean` and helper modules) are compiled from source and checked by Lean's kernel.

Every verified theorem depends only on Lean's three standard axioms: `propext` (propositional extensionality), `Classical.choice` (axiom of choice), and `Quot.sound` (soundness of quotient types). There is no `sorry`, no `native_decide`, and no custom axiom in any proof module.
