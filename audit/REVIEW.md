# Independent review of PC-91159

Independent step-by-step audit of `PROOF.md` against OpenPhysics Commons PC-91159 (Issue #10321) and [Zhang and Cui's note](https://github.com/DelicateNorman/thin-torsion-ends/blob/839b5afdc85dd17cdf47a2fe633599a5f6f7648a/proof.md) (commit `839b5afdc85dd17cdf47a2fe633599a5f6f7648a`). I checked the parts of the proposal used by the new proof (§§3–14). The separate numerical estimates in §§15–18 have no role in this derivation. I did not recheck them.

## 1. Optimal half-strip

The extension identity is exact because the outer part contributes \(12\int_{\rm outer} y^2=1-w^3\). On bounded pieces, weak lower semicontinuity applies to the gradient norm and the subtracted area is continuous under local convergence and dominated convergence. Convexity of the domain gives the zero trace locally. On an exhausting sequence the missing-area bound excludes a zero limit. A bounded concave limit on the positive axis must be nondecreasing. If it were below one at infinity its missing area would diverge. A nonnegative concave function with these properties is strictly positive for every positive abscissa.

To justify positivity in the unbounded domain, it suffices to use local negative-part tests cut off axially. Both \(U_-\) and \(U_x\) are globally square integrable by the bound on \(U-v\). The cutoff error is their product on a unit strip tending to infinity. If one wants \(U_-\) in global \(H^1\) directly, the missing gradient term \(\int_{\{U<0\}} |v'|^2\) is bounded by \(4\int |U-v|^2/\operatorname{dist}(y,\partial I)^2\), finite by the one-dimensional Hardy inequality. Testing the translated difference is easier since the terms \(v\) cancel. The proposed boundary barrier has Laplacian \(-1\), dominates \(v\) on the circular arc and is nonnegative in the half-disk.

The inverse coordinates range over the same open set for every minimizing pair. Interior convergence to \(v\), boundary continuity, and strict monotonicity from harmonic \(U_x\) justify the inverse. For \(a=g_t,\ b=g_y\) the transformed density without the factor 12 is
\[
 (1+b^2)/a-2yb+y^2a.
\]
Its Hessian has determinant \(4/a^4\) and positive \(bb\) diagonal. The boundary term is linear. The averaged graph has the correct zero value at the center and an admissible inverse. The field defined by the averaged inverse has square integrable gradient locally by this convexity. The trace follows by comparison with fixed positive levels for interior heights and with \(v\) at the sides. Zero extension is therefore allowed. Equality forces a constant difference between the inverses. Taking \(t\downarrow0\) at \(y=0\) removes it. This also fixes the missing area \(B\).

## 2. Interior and moving cuts

The proposal's §§7–14 estimates suffice without any rate of convergence of optimal ends. A compactly supported axial envelope gives the stated upper expansion uniformly on its support. After subtraction of the known lower bound, the coefficient of \(L^{-1}\) gives \(b\ge J_0\) in the limit. Since equality holds after weighted integration, the limit is constant. The chord of the convex deficit joining its zero and \(s=1/2\) forces this constant to vanish, even if its zero tends to an endpoint.

Tightness follows by first taking a subsequence limiting at both ends, then truncating those two limiting ends at fixed \(R\). Each carries at least \(\sigma\), so the upper limit of middle energy is at most the sum of missing tails. For large \(R\), \(w-w^3\) controls the middle missing area. This proves \(K\to 2B\). The improved slopes follow by integrating the support-line inequality and using convex difference quotients.

The normalization at the tangent gives powers \(-5,-5,-3\) for width, transverse and axial terms. The correction to the axial derivative costs \(O(r^{-3/2})\) since \(\|V_Y\|_2+\|V\|_2=O(\sqrt r)\) and \(l'=O(r^{-2})\). Under the stated cut density, the two tail errors are bounded by constants times
\[
 L^{-2}\int_{r_0}^{L/4}D_{r/4}\,dr,\qquad
 L^{-2}\int_0^L d(x)e^*(x)\,dx .
\]
Both are \(o(1/L)\). For a hinge with \(s<L/4\), integration against \(2\pi^2 x^2/L^2\) gives a ratio at most \(\pi^2s^2/(3L^2)\). Retention has probability at least \(16s^2/L^2-O(L^{-2})\). The affine part integrates equally on both sides and the remaining ordinary mass is at most \(K\). This proves the improved estimate (9).

## 3. Tilt and second coefficient

Concavity of the upper graph and convexity of the lower bound the change in midpoint slope by half the change in width slope. For the normalized transverse cosine, the translation contribution to the squared derivative norm is exactly \(\pi^2 m'^2/w^2\), and the translation-dilation product integrates to zero. The integrated tilt cross error in this norm after weighting by the cut sine is \(O(L^{-3/2})\), by the product of \(O(L^{-1/2})\) and \(O(L^{-1})\) norms. Dividing by the envelope mass yields \(o(L^{-2})\). The quadratic width term is \(o(L^{-2})\) after division, using the tightness estimate. This gives (10).

The contraction in (11) applies to slices after arbitrary relative translations because each slice has zero extension. Integrating difference quotients on interior intervals and then using rational \(b\) gives a common full-measure set. The transverse cross term from the entire square is \(24\int (y-m)U_y=-24\int U\). Its invariance, together with transverse rearrangement, gives the slice comparison. Tightness of the rearranged loss implies tightness of the original since their nonnegative difference tends to zero in integral. In (12) the endpoint terms vanish by closeness to the centered parabola and its vanishing first centered moment. The sign follows directly from differentiating \(\int(y-m)U\). Thus
\[
 -24b\int U_xU_y-12b^2\int U_y^2
 =\alpha^2(1-2\eta)/L+o_\eta(1/L)
\]
on the selected middle segment. This exactly cancels the frequency tilt. No symmetry of the original sections is used.

Finally \(A^{-1}=q+2Kq^2+O(q^3)\), so the coefficient is \(1-8\sigma B\). For the reflected trial the diameter can differ from horizontal extent, but its square differs by at most one. The inverse-area change from this source is \(O(q^3)\). The first difference in the question returns precisely this coefficient.
