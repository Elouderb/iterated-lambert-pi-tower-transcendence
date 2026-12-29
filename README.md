# Functional and Numeric Transcendence of Iterated Lambert Functions, Construction A, and the pi-Tower

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25768196.svg)](https://doi.org/10.5281/zenodo.25768196)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--2902--7856-A6CE39?logo=orcid)](https://orcid.org/0009-0003-2902-7856)
[![Paper License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey.svg)](LICENSE-PAPER.txt)
[![Code License: GPL v3](https://img.shields.io/badge/Code-GPLv3-blue.svg)](LICENSE)

**Author:** Ethan Louderback ([ORCID: 0009-0003-2902-7856](https://orcid.org/0009-0003-2902-7856))  
**Zenodo DOI:** [10.5281/zenodo.25768196](https://doi.org/10.5281/zenodo.25768196) ([Zenodo Record](https://zenodo.org/records/25768196))  
**MSC (2020):** Primary 12H05, 11J81; Secondary 11J85, 11J86, 33B30, 34M15, 68V20  
**Manuscript PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Parent Research Archive:** [`Elouderb/operator_theory` (`65939e6`)](https://github.com/Elouderb/operator_theory/tree/65939e6)

---

## Abstract

This monograph develops a unified functional and numeric transcendence theory for iterated Lambert functions W_n, the Construction A hyperoperation deformation, and the pi-tower pi_0 = 1, pi_k+1 = pi^pi_k. In Part I (Functional and Differential Transcendence), using an E_k-1^-1-adic differential valuation, Ax's differential Schanuel theorem (1971), and Rosenlicht's theorems (1969, 1972), we prove unconditionally: (i) exact minimal differential order n for W_n over C(x); (ii) an all-or-nothing non-Liouvillian dichotomy embedding P(Z_>=1) order-isomorphically into differential fields; (iii) Liouville antiderivative descent barring elementary/W_S antiderivatives of x^^n, N_n, W_n, and M_q(x,x); and (iv) functional Ax-Schanuel independence of {x, ln x, x^x, M_q<sub>1</sub>(x,x), ..., M_q<sub>m</sub>(x,x)}.

In Part II (Numeric Transcendence), maintaining strict separation between unconditional theorems and conditional consequences (with transcendence of pi^pi remaining open), we prove unconditionally a sharp Universal Two-Point Algebraicity Bound via Hermite-Lindemann and Baker (implying at least one of {pi_k+1, M_q<sub>1</sub>(pi,pi_k), M_q<sub>2</sub>(pi,pi_k)} is transcendental), four 3-term Roy Strong Six Exponentials disjunctions around {pi^pi, pi^pi<sup>pi</sup>}, and full Nesterenko transcendence degree 3 for CM elliptic half-periods. Conditional Schanuel consequences, 95-digit PSLQ diagnostics, and machine-checked Lean 4 certificates conclude the paper.

---

## Repository Structure

```text
iterated-lambert-pi-tower-transcendence/
├── paper/             # Compiled PDF (paper/main.pdf) and complete LaTeX sources

├── lean/              # Backing Lean 4 / Mathlib modules (zero sorry, zero custom axioms)
├── LICENSE            # GNU GPL v3.0 (repository and verification scripts)
└── LICENSE-PAPER.txt  # CC-BY-4.0 (manuscript PDF and LaTeX source)
```

### Building the Paper from LaTeX

```bash
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Formal Verification

All core algebraic, analytic, and structural theorems in this paper are
machine-checked in Lean 4 / Mathlib (see `lean/`).

## Backing Lean 4 Modules

- `lean/Hyperops/Groups/GSRoute.lean`
- `lean/Hyperops/Groups/PiTower.lean`
- `lean/Hyperops/Groups/PiTowerTwoPoint.lean`
- `lean/Hyperops/Groups/SchanuelRoute.lean`
- `lean/Hyperops/Groups/Transcendence.lean`

See [`lean/README.md`](lean/README.md) for instructions on building the complete
Lean 4 / Mathlib project at pinned commit `65939e6`.

---

## Licensing

- **Manuscript (`paper/main.pdf` and LaTeX sources):** Licensed under **CC-BY-4.0** (see [`LICENSE-PAPER.txt`](LICENSE-PAPER.txt)).
- **Companion Repository & Verification Code (`verification/`):** Licensed under **GNU GPL v3.0** (see [`LICENSE`](LICENSE)).
- **Lean 4 Modules (`lean/`):** Preserve upstream **Apache-2.0** headers for Mathlib4 compatibility (compatible with GPL-3.0).

---

## Citation

```bibtex
@misc{louderback2026_iterated_lambert_pi_tower_transcendence,
  author = {Louderback, Ethan},
  title  = {Functional and Numeric Transcendence of Iterated Lambert Functions, Construction A, and the pi-Tower},
  year   = {2026},
  month  = {dec},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.25768196},
  url    = {https://github.com/Elouderb/iterated-lambert-pi-tower-transcendence},
  note   = {Zenodo Preprint (DOI: 10.5281/zenodo.25768196); ORCID: 0009-0003-2902-7856}
}
```
