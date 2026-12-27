# PC-91159: Exact Second-Order Correction to the Optimal Torsion–Frequency Product of Thin Convex Sections

Complete solution to OpenPhysics Commons problem **PC-91159** (*Is there a second-order correction to the optimal torsion–frequency product of thin convex sections?*).

## Main Results

For a bounded open convex planar domain $\Omega$ of area $A > 0$, diameter $D > 0$, torsional rigidity $T = \int_\Omega u$ ($-\Delta u = 1$ in $\Omega$, $u \in H^1_0(\Omega)$), and lowest Dirichlet eigenvalue $\lambda$, define
$$M(q) = \sup_{\Omega:\ A/D^2 = q} \frac{12 \lambda T}{\pi^2 A}, \qquad 0 < q < \frac{1}{2}.$$

1. **Existence and exact variational characterization of the limit (`PROOF.md`, Part I of `paper.pdf`)**:
   - The finite second-order limit exists and equals
     $$\lim_{q \downarrow 0} \frac{2}{q^2}\big[M(q) - 2M(q/2) + 1\big] = \kappa = 1 - 8\sigma B,$$
     where $\sigma$ is the single-end variational infimum in Zhang and Cui's note (Issue #10321, §5) and $B = \int_0^\infty (1 - w_*)\,dx$ is the missing area of the **unique** optimal centered half-strip end $(w_*, U_*)$ normalized with leftmost abscissa at zero.
   - `PROOF.md` §1 proves existence and strict uniqueness of the optimal half-strip end by transforming the energy into the inverse coordinate $x = g(t, y)$ of $t = U(x, y)$, whose integrand $(1 + (g_y - y g_t)^2)/g_t$ is strictly convex in $(g_t, g_y)$!
   - `PROOF.md` §§2–4 establish tightness of near-optimal sections (proving the total missing area $K \to 2B$), sharpen the movable tangent-cut error to $o(1/L)$, and prove exact cancellation of midline tilt between the eigenvalue and torsion functionals without assuming symmetry.
2. **Certified converging rational enclosures (`ENCLOSURES.md`, Part II of `paper.pdf`)**:
   - Constructs an explicit finite rational scheme producing certified upper bounds $U_n \downarrow \sigma$ via rational polygonal widths and piecewise-affine finite elements, and certified dual lower bounds $Q_R(O, \psi)$ via divergence-free rotated gradients, yielding explicit converging rational intervals enclosing $\sigma$, $B$, and $\kappa = 1 - 8\sigma B$ without any regularity or shape conjecture on the optimal boundary.

## Repository Contents

- `paper.pdf` / `paper/main.tex` — Complete compiled manuscript (Parts I–II).
- `PROOF.md` — Existence and uniqueness of the optimal end, tightness, tilt cancellation, and exact formula $\kappa = 1 - 8\sigma B$.
- `ENCLOSURES.md` — Converging certified rational primal/dual enclosures for $\sigma$, $B$, and $\kappa$.
- `audit/REVIEW.md` — Independent step-by-step audit of `PROOF.md`.
- `AI_TRAJECTORY.md` & `trace/session_trace.jsonl` — Sanitized AI derivation and verification trace.
- `CITATION.cff`, `SHA256SUMS` — Citation metadata and SHA-256 manifest.
