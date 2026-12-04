# Metric Markov Cotype Two of $\ell_1$ — Complete Lean 4 Formalization & Sharpened Constants

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24811658.svg)](https://doi.org/10.5281/zenodo.24811658)

A self-contained, zero-`sorry`, dual-kernel-verified (**Lean 4.34.1 + Rust `nanoda_bin`** via `comparator`) formalization of **Metric Markov Cotype Two of $\ell_1$** (resolving Mendel–Naor 2013 Question 1.15, based on `openai/math` October 2026), together with strict mathematical sharpenings and generalizations:

| Result | Preprint (`openai/math`) | Verified in This Repository |
|---|---|---|
| Real $\ell_1$ constant $C^2$ ($C$) | $3024$ ($12\sqrt{21}$) | **$1944$ ($18\sqrt{6}$, 35.7% smaller $C^2$)** |
| Complex $\ell_1$ constant $C^2$ ($C$) | $6048$ ($12\sqrt{42}$) | **$3888$ ($36\sqrt{3}$, 35.7% smaller $C^2$)** |
| Index set | $\mathbb{N}$ (`lp (fun _ : ℕ => ℝ) 1`) | **Arbitrary type $\iota$** (`lp (fun _ : ι => ℝ) 1`, `ℂ`) |
| Markov chain assumption | Reversible ($\pi_i A_{ij} = \pi_j A_{ji}$) | **Arbitrary stationary** ($\pi A = \pi$) |
| Witness representation | Remarked (`eq:median`) | **Proved coordinatewise**: expected 3-sample median |

## Repository Structure

- `Challenge.lean` — **Pure-Mathlib statement file** (imports **only `Mathlib`**, zero custom definitions in the Trusted Computing Base), stating:
  1. `Solution.theorem_1_2_l1_real` (verbatim Theorem 1.2, $C = 12\sqrt{21}$)
  2. `Solution.corollary_5_1_l1_complex` (verbatim Corollary 5.1, $C = 12\sqrt{42}$)
  3. `Solution.metric_markov_cotype_two_l1_real_sharp` ($C^2 = 1944$, arbitrary $\iota$, stationary chains, expected 3-sample median)
  4. `Solution.metric_markov_cotype_two_l1_complex_sharp` ($C^2 = 3888$, arbitrary $\iota$, stationary chains)
- `Solution.lean` — Thin delegation to `MarkovCotype.Main`.
- `MarkovCotype/` — 4-module zero-`sorry` proof library (~2,150 LOC):
  - `FlatPotential.lean` — Zero-integral quartic potential bound with sharpened constant `81` (vs `108`).
  - `Comparison.lean` — Stationary chain invariants + sharpened geometric-to-Cesàro comparison `24·W` (vs `28·W`).
  - `Cuts.lean` — Exact finite cut decomposition on `lp (fun _ : ι => ℝ) 1`, contraction, and expected-median identity.
  - `Main.lean` — Measure-free algebraic martingale telescoping + complex $\ell_1$ transfer.
- `EXPOSITION.md` — Human-readable mathematical exposition of the proof and sharpened constants.
- `AUDIT.md`, `palomar_audit.json`, `formalization.yaml`, `comparator.json` — PalomarPolicy v10 audit artifacts.
- `scripts/probe_l1_markov_cotype.py` — Independent numerical verification script over random reversible & non-reversible chains.

## Verification

```bash
# 1. Fetch Mathlib v4.34.1 cache and build
lake exe cache get
lake build MarkovCotype Solution

# 2. Optional: Palomar dual-kernel check (comparator + lean4export + nanoda_bin)
lake env comparator comparator.json

# 3. Optional: Numerical sanity check
python3 scripts/probe_l1_markov_cotype.py
```

All 4 theorems in `Challenge.lean` / `Solution.lean` depend only on standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`) and pass both the Lean 4.34.1 kernel and the independent Rust `nanoda_bin` kernel (`Your solution is okay!`).

## Disclosure

This formalization (including the sharpened `81`/`24` constants and measure-free algebraic telescoping reformulation) was developed with AI assistance and mechanically checked end-to-end by both Lean 4.34.1 and `nanoda_bin`. See `EXPOSITION.md` and `AUDIT.md` for complete details and scope boundaries.
