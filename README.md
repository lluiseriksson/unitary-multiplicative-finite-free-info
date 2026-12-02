# Unitary and Multiplicative Finite Free Information Theory

[![Verification CI](https://github.com/lluiseriksson/unitary-multiplicative-finite-free-info/actions/workflows/ci.yml/badge.svg)](https://github.com/lluiseriksson/unitary-multiplicative-finite-free-info/actions/workflows/ci.yml)

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript CC-BY-4.0; Code and Lean 4 formalization MIT.

## Summary of Main Results

Extending the additive finite free information theory of Garza-Vargas, Srivastava, and Stier (`arXiv:2602.15822`, 2026) from real-rooted additive convolution $\boxplus_n$ to the **unitary convolution $\boxtimes_n^{\mathbb{T}}$ on $S^1$-rooted polynomials $\mathcal{P}_n^{\mathbb{T}}$** and the **multiplicative convolution $\boxtimes_n$ on positive real-rooted polynomials $\mathcal{P}_n^+$**, we establish:

1. **Exact Heat Semigroups, Calogero–Sutherland Root Dynamics, and De Bruijn Identities (all $n \ge 2$):**
   The unitary heat semigroup $h_t^{\mathbb{T}}(z) = \sum_{k=0}^n (-1)^k \binom{n}{k} e^{-\frac{t}{2}k(n-k)} z^{n-k} \in \mathcal{P}_n^{\mathbb{T}}$ and multiplicative heat semigroup $h_t^+(x) = \sum_{k=0}^n (-1)^k \binom{n}{k} e^{+\frac{t}{2}k(n-k)} x^{n-k} \in \mathcal{P}_n^+$ satisfy exact De Bruijn identities along Calogero–Sutherland root flows, with exact Calogero–Moser Fisher informations:
   $$\Phi_n^{\mathbb{T}}(p) = \frac{1}{2}\sum_{i<j}\csc^2\!\left(\frac{\theta_i-\theta_j}{2}\right) - \frac{n(n^2-1)}{12} \ge 0, \qquad \Psi_n^{\boxtimes}(p) = \Phi_n^{\coth}(p) - \frac{n(n^2-1)}{12} = 2\sum_{i<j}\frac{\lambda_i \lambda_j}{(\lambda_i-\lambda_j)^2} > 0.$$
2. **Exact Score–Jacobian Intertwining and Universal Monotonicity (all $n \ge 2$):**
   Doubly stochastic root-map Jacobians $J_\theta, J_\phi$ (on $S^1$) and $J_y, J_z$ (on $\mathcal{P}_n^+$) satisfy $S^{\cot}(\psi) = J_\theta S^{\cot}(\theta) = J_\phi S^{\cot}(\phi)$ and $S^{\coth}(w) = J_y S^{\coth}(y) = J_z S^{\coth}(z)$, immediately proving universal Fisher information monotonicity $\Phi_n^{\mathbb{T}}(p \boxtimes_n^{\mathbb{T}} q) \le \min(\Phi_n^{\mathbb{T}}(p), \Phi_n^{\mathbb{T}}(q))$, $\Psi_n^{\boxtimes}(p \boxtimes_n q) \le \min(\Psi_n^{\boxtimes}(p), \Psi_n^{\boxtimes}(q))$, and unitary entropy monotonicity $\chi_n^{\mathbb{T}}(p \boxtimes_n^{\mathbb{T}} q) \ge \max(\chi_n^{\mathbb{T}}(p), \chi_n^{\mathbb{T}}(q))$.
3. **Sharp Unitary and Multiplicative Finite Free Cramér–Rao Inequalities (all $n \ge 2$):**
   $$\Phi_n^{\mathbb{T}}(p) \ge \frac{n(n-1)^2}{4}\frac{|a_1(p)|^2}{1-|a_1(p)|^2}, \qquad \Phi_n^{\coth}(p) \ge \frac{n(n-1)^2}{4}\frac{\bar{\lambda}^2}{\operatorname{Var}(\lambda)}.$$
4. **The Schur–Cohn–Bézoutian Bridge Theorem & Exact Unitary Finite Free Stam for $n \in \{2, 3, 4\}$ (plus Universal Rank-2 Kernel $U_n$ for all $n \ge 3$):**
   The root-map covariance Bézoutian satisfies $K_p := C_u P C_u^* = n\,B(p'/n) \succeq 0$ (where $B(p'/n)$ is the $(n-1)\times(n-1)$ Schur–Cohn matrix of $p'/n$), and Jacobian contraction $P(J_\theta J_\theta^\top + J_\phi J_\phi^\top)P \preceq P$ is equivalent to Schur–Cohn superadditivity $\Delta_n(p, q) := B((p \boxtimes_n^{\mathbb{T}} q)'/n) - D_b B(p'/n) D_b^* - D_a B(q'/n) D_a^* \succeq 0$. Using the Schur Product Theorem (1911), the universal rank-2 positive semidefinite kernel $U_n$, and an exact degree-4 unit-circle sum-of-squares identity $1 - 4|a_1|^2 + 3|a_2|^2 = \frac{1}{24}\sum_{\text{3 pairings}}|(u_i-u_j)(u_k-u_l)|^2$, we prove $\Delta_n \succeq 0$ — and hence **Unitary Finite Free Stam** $\Phi_n^{\mathbb{T}}(p \boxtimes_n^{\mathbb{T}} q)^{-1} \ge \Phi_n^{\mathbb{T}}(p)^{-1} + \Phi_n^{\mathbb{T}}(q)^{-1}$ — unconditionally for $n \in \{2, 3, 4\}$, and prove exact boundary annihilation of $R_n = \Delta_K - U_n \circ K_p \circ K_q$ for all $n \ge 3$.
5. **The Curvature Trichotomy and Universal Breakdown of Jacobian Contraction on $\mathcal{P}_n^+$ (all $n \ge 2$):**
   For *every* $n \ge 2$ and *every* non-degenerate pair $(p, q) \in \mathcal{P}_n^+ \times \mathcal{P}_n^+$, the centered-root witness $v = w - \bar{w}\mathbf{1} \in \mathbf{1}^\perp$ satisfies $\|v\|_2^2 - \|J_y^\top v\|_2^2 - \|J_z^\top v\|_2^2 = -n(n-1)(a_1^2 - a_2)(b_1^2 - b_2) < 0$, proving $\lambda_{\max}(P(J_y J_y^\top + J_z J_z^\top)P) > 1$ universally on $\mathcal{P}_n^+$ (contrasting with $+n(1-|a_1|^2)(1-|b_1|^2) > 0$ on $S^1$ and $0$ on $\mathbb{R}$). Yet the shifted Calogero–Moser Fisher information $\Psi_2^{\boxtimes}$ still obeys an exact super-additive Stam identity at $n=2$ and exhibits zero violations in 50-digit adversarial checks for $n \in \{3, 4, 5\}$.
6. **Exact Cayley Real-Stability of Unitary Convolution (all $n \ge 2$):**
   By Szegő's Composition Theorem, the $(2n+1)$-variable Cayley-lifted unitary convolution polynomial $\widetilde{H}(\tau, x, y)$ is strictly real-stable (zero-free on $\mathbb{H}_+^{2n+1}$).

## Reproducibility & Formal Verification

- **Lean 4.36.0 (`lean/UnitaryMultiplicativeFiniteFree.lean` + `lean/AuditAxioms.lean`):** 20/20 theorems compiled with `-DwarningAsError=true`, zero Mathlib dependencies, `0 sorryAx`, `0 Classical.choice`, `0 Lean.ofReduceBool`, `0 Lean.trustCompiler` (`1` `[propext]`-only, `19` `[propext, Quot.sound]`; exact audit log in [`data/lean_axioms_audit.txt`](data/lean_axioms_audit.txt)).
- **Zero-Float Python/SymPy Suite (`scripts/verify_unitary_mult_finite_free.py`):** Self-audited `ZERO_FLOAT_AST_CLEAN`, `5/5` pytest tests passing, certificate SHA-256 `be0de1b3784a0d0c72045ab5b2ad4835fac51cbebbc21e5a6054b54851838fdc` in [`data/verification_certificate.json`](data/verification_certificate.json).

```bash
python scripts/verify_unitary_mult_finite_free.py
pytest -v tests/test_unitary_mult_finite_free.py
cd lean && lean -DwarningAsError=true -o UnitaryMultiplicativeFiniteFree.olean UnitaryMultiplicativeFiniteFree.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
```
