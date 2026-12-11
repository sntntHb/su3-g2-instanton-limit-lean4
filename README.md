# Resolution of Open Problem 3.3(d) on $\mathrm{SU}(3)$ $G_2$ Instanton Limits (`arXiv:1812.11867v1`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4728](https://img.shields.io/badge/unsolved--science-PR%20%234728-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4728)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990800.svg)](https://doi.org/10.5281/zenodo.24990800)
[![Verify Lean 4](https://github.com/sntntHb/su3-g2-instanton-limit-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/su3-g2-instanton-limit-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization resolving **Section 3.3, Open Problem (d)** (`source/main.tex`, line 1147) of J. D. Lotay and G. Oliveira, *G2-instantons on noncompact G2-manifolds: results and open problems* (`arXiv:1812.11867v1`; Fields Institute Communications, Springer).

> **Open Problem 3.3(d).** What is the limit as $c \to +\infty$ of the $G_2$ instantons in Theorem 3?

Setting $R = \sqrt{1+s^2} \ge 1$, the profile $u_c(s)$ simplifies identically to the Möbius transformation $u_c(R) = \frac{(1-c)R + (1+c)}{(1+c)R + (1-c)}$ with $u_c(R)^2 - 1 = \frac{-4c(R^2 - 1)}{((1+c)R + (1-c))^2}$. We prove three complementary theorems completely resolving Open Problem 3.3(d):

1. **Exact Domain & Sign Obstruction (Theorem A):** The algebraic constraint $F_A \wedge \frac{1}{2}\omega^2 = 0$ forces $s^2 |z_1|^2 = s^2 |z_3|^2 = u^2 - 1 \ge 0$. For $c > 0$ and all $R > 1$, $u_c(R)^2 - 1 < 0$, so **no real $\mathrm{SU}(3)$ $G_2$ instantons exist in Theorem 3 for $c > 0$** (the stated range $c \ge 0$ in line 862 is a sign error); for $c < -1$, solutions blow up at the finite radius $R_{\ast}(c) = \frac{1-c}{-(1+c)}$. The complete smooth global $\mathrm{SU}(3)$ moduli space is $c \in [-1, 0]$ (equivalently $k = -c \in [0, 1]$ or $\tilde{c} = \frac{-c}{1+c} \in [0, +\infty]$).
2. **Complete Limit at the True Moduli Boundary $c \to -1^+$ / $\tilde{c} \to +\infty$ (Theorem B):** On compact subsets of $\Lambda^2_-(\mathbb{CP}^2)$, $A_k \to A_{\mathrm{flat}}$ smoothly with no bubbling at $\mathbb{CP}^2$; under radial rescaling $R = \frac{\rho}{1-k}$, $A_k$ converges smoothly to the exact non-trivial irreducible conical $\mathrm{SU}(3)$ $G_2$ instanton $A_{\mathrm{cone}}(\rho)$ on $C(\mathbb{F}_2)$; and the relative Yang–Mills energy vanishes identically for all $k \in [0, 1)$ via an explicit closed-form algebraic antiderivative $G_k(R)$.
3. **Non-Compact $\mathrm{SU}(2,1)$ Analytic Continuation for $c \to +\infty$ (Theorem C):** In $\mathfrak{su}(2,1)$, $c > 0$ gives real instantons converging away from $\mathbb{CP}^2$ to the opposite-sign reducible $\mathrm{SO}(3)$ instanton while developing the transverse $\mathbb{R}^3$ bubble $\frac{4 - \rho^2}{4 + \rho^2}$ at scale $s = \rho / \sqrt{c}$.

## Repository Contents

- [`SU3G2InstantonLimit.lean`](SU3G2InstantonLimit.lean) — Standalone pure Lean `4.36.0` formalization (667 lines, 26 exported theorems, standard axioms `[propext, Classical.choice, Quot.sound]` only).
- [`REPORT.md`](REPORT.md) — Complete mathematical proof, prior-art audit, and theorem inventory.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (hygiene, Lean 4 compilation and `#print axioms` audit, and independent exact-rational and numerical checks).

## Quick Verification

```bash
python verify_all.py
```

Expected result: exit code `0`, zero warnings, all 26 exported theorems verified with standard axioms only.
