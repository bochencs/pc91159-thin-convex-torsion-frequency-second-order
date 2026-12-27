# Certified approximation of the second coefficient

This gives a finite rational calculation for every refinement level.
The bounds converge without a prior modulus of convergence. The
procedure is for certification and may require large finite searches.
Use (1)–(3) of [PROOF](PROOF.md) and write \(S_R=(0,R)\times I\).
Here and below all upper and lower operations can use exact rationals.

## 1. Upper bounds by admissible trials

Enumerate all nondecreasing concave rational polygonal widths on
\(x\ge0\) that reach one at a finite rational abscissa and stay
there. Allow positive initial width and require positive width for
\(x>0\). Choose an integer \(R\) at least two past that abscissa.
Start with the field \(\chi(x)v(y)\), where \(\chi\) is zero
through \(R-2\), linear up to one at \(R-1\), and one thereafter.
Add any continuous rational piecewise affine field on a rational
triangulation of the finite end through \(R\), zero on its boundary.
Extend the added field by zero. Every cost is rational by polynomial
integration and (2). Dovetail all the choices, for instance by bounding
the lengths of finite binary descriptions, and retain the best upper
bound \(U_n\) among the first \(n\) stages and \(11/20\).

These bounds decrease to \(\sigma\). Indeed, approximate the optimal
width from above by minima of the constant one and finitely many
rational affine majorants of positive slope. Such majorants are
obtained by raising the intercept and slope of supporting lines
by arbitrarily small amounts. The intercept is nonnegative and
can be chosen positive. Taking successive finite minima gives
pointwise convergence by support at dense interior points and
continuity. The missing areas increase to \(B\). The optimal field
extended by zero is admissible on the enlarged domain, and its cost
changes just by the difference of the missing areas in (2).
After fixing the polygonal width, one may cut the field over
\([R-2,R-1]\) to \(v\), with error tending to zero since
\(U-v\in H^1\) on the half-strip. Subtracting the starting field
leaves an \(H^1_0\) function on the bounded polygon. Approximate
by compactly supported smooth functions and then by piecewise
affine interpolation on rational triangular refinements. Rounding
the finitely many interior nodal values gives the stated trial class.

## 2. Lower tests on finite strips

Let \(D_R=\{0<x<R,\ |y|<w(x)/2\}\) with nondecreasing concave
width \(w>0\) on \(0<x<R\), extending continuously to the
endpoints. Its right edge is free. Fields are zero on the other
edges and extended by zero to \(S_R\). Put \(B_R=\int_0^R(1-w)\).
For any outer region \(D_R\subset O\subset S_R\) up to null sets,
define
\[
 F=\begin{cases}
       (\partial_y\psi,-\partial_x\psi)&\text{in }O,\\
       -\nabla v&\text{outside }O.
    \end{cases}
\]
Use any continuous rational piecewise affine \(\psi\) on a rational
triangulation of the whole strip \(S_R\), zero at \(x=R\).
Then \(\int_{S_R}\nabla U\cdot F=0\). Indeed outside \(O\)
the gradient vanishes, so one may use the rotated gradient on the
whole rectangle. Its divergence vanishes and the normal component
on the right edge is the tangential derivative of the zero trace.
Integration by parts on triangles gives the same identity, since
the tangential derivative matches on their common edge. Thus
\[
 12\int_{S_R}|\nabla(U-v)|^2\ \ge\
 Q_R(O,\psi):=12\int_{S_R}(-2\nabla v\cdot F-|F|^2).            \tag{A}
\]
For stepwise rectangular outer regions with rational edges this
quantity is rational.

For the exact region \(O=D_R\), the supremum of these tests equals
the minimum of the left side with free right edge. To verify this,
minimize by Hilbert space projection, using transverse Poincaré.
On \(D_R\) the residual \(F_0=\nabla(U-v)\) has zero divergence
and zero normal component on the open right edge by stationarity.
It is a rotated gradient of a function \(\psi_0\) with \(H^1\)
regularity there. Indeed it is smooth in the interior by harmonicity,
and the primitive exists by convexity. Its gradient is square
integrable. To see square integrability of the primitive itself,
fix its average on an interior ball and apply Poincaré on homothetic
inner copies increasing to the region, keeping that ball inside.
Their Poincaré constants are uniformly bounded by scaling.
Along the open right edge the trace of \(\psi_0\) is constant,
since its tangential derivative is the normal flux. This can also
be seen locally by even reflection of the harmonic residual potential
across its free edge. Subtract the constant.

This primitive can be approximated in \(H^1(D_R)\) by restrictions
of the tests in (A). First cut off within \(2\eta\) of \(x=R\).
Every horizontal line through the region extends to the right edge
by monotonicity of \(w\). On the last \(2\eta\) of such a line,
Cauchy–Schwarz from its zero trace gives
\(\int|\psi_0|^2\le4\eta^2\int|\partial_x\psi_0|^2\).
This controls the derivative of the cutoff with a vanishing error.
The bounded convex domain is Lipschitz. Extend to the rectangle,
multiply by a second cutoff still zero near the right edge, and
approximate by smoothing and rational affine interpolation.
Outside \(D_R\) the field in (A) is already the exact residual.
The gap in (A) is twelve times the squared distance to that residual.
This proves the assertion for each positive integer \(R\).

## 3. Finite bounds and convergence

At stage \(n\ge4\) take the grid \(x_j=j/n\) from zero to \(n\).
Enumerate all closed bins of length \(1/n\) in \([0,1]\) for
each \(w(x_j)\), as well as a bin \([b_-,b_+]\) of length \(1/n\)
in \([0,2]\) for \(B\). The optimal end satisfies \(B\le11/10\)
by (2). Keep only arrays whose width bins admit nondecreasing
concave values on the grid. This is finite rational linear feasibility.
If \(\ell_j,u_j\) are the width bin endpoints, then on each cell
\([x_j,x_{j+1}]\) use \(\ell_j\le w\le u_{j+1}\).
Integrating these bounds gives \(B_R^-\le B_R\le B_R^+\)
for all integers \(1\le R\le n\), with gap at most
\((1+2R)/n\) by telescoping. Reject if \(B_n^->b_+\).
For each \(R\) let \(O_R\) be the union of the cell rectangles
of width \(u_{j+1}\) through \(R\), centered at height zero.

For \(4\le R\le n\), test (A) with the first \(n\) rational
piecewise affine tests for that \(R\), using a fixed exhaustive
enumeration. Take the largest of zero and the resulting numbers
\[
           Q_R(O_R,\psi)-B_R^+
                  +\tfrac12\max(0,b_--B_R^+)                 \tag{B}
\]
over these \(R,\psi\). Call it \(L_{\rm box}\).
It is a lower bound for the optimal cost whenever this box
contains its width data and missing area. For \(x\ge R\ge4\)
one has \(1-w(x)\le B/x\le1/2\) from monotonicity.
Thus \(w-w^3\ge (1-w)/2\) there, which supplies the last term
of (B). Reject if \(L_{\rm box}>U_n\).
There is at least one retained box. Put
\[
 l_n=\min L_{\rm box},\qquad
 d_n=\min b_-,\qquad D_n=\max b_+
\]
over retained boxes. Then the requested coefficient belongs to
\[
                 [1-8 U_n D_n,\ 1-8 l_n d_n].                 \tag{C}
\]
One may intersect with all earlier enclosures.

To prove convergence take any sequence of retained boxes and
choose feasible grid widths, interpolated linearly. Pass to a
subsequence with a locally uniform limit \(w\) on \(x>0\),
\(b_\pm\to b\), and \(L_{\rm box}\to l\le\sigma\).
The grid integral comparisons on fixed strips imply
\(B(w)\le b\). The limit is nondecreasing, concave and tends to
one. It is positive for every positive \(x\). For each fixed
\(R\), the outer step regions converge in measure to \(D_R\)
by the same telescoping estimate. Every fixed rational test
eventually appears and is bounded, so (B) passes to the limit.
By §2,
\[
                 l\ge E_R(w)+\tfrac12(b-B_R(w)),               \tag{D}
\]
where \(E_R\) is the minimum finite slice loss with a free
right edge. These minima increase to the infinite-end minimum
for the fixed width. Restriction gives monotonicity by nonnegative
slice loss. Conversely bounded finite minima give a field on the
whole end by weak compactness on each initial segment and lower
semicontinuity, exactly as in §1 of PROOF. In (D) let \(R\to\infty\).
Then \(l\ge \sigma+(b-B(w))/2\), with equality in the minimum
required for this width. Since \(l\le\sigma\), uniqueness forces
\(w\) to be the optimal width, \(b=B\), \(l=\sigma\).
This holds along subsequences of every choice of retained boxes.
In particular both endpoints of (C) converge to (1). A requested
rational tolerance is reached by stopping when their gap is below it.
