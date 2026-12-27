# The second coefficient for thin convex sections

The answer to PC-091159 is
\[
                    \boxed{\ \kappa=1-8\sigma B\ } .             \tag{1}
\]
Here \(\sigma\) is the single-end infimum in §5 of
[Zhang and Cui's note for #10321](https://github.com/DelicateNorman/thin-torsion-ends/blob/839b5afdc85dd17cdf47a2fe633599a5f6f7648a/proof.md),
and \(B\) is the missing area of its unique optimal end, with the
leftmost abscissa fixed at zero. The companion [ENCLOSURES](ENCLOSURES.md)
gives rational upper and lower bounds converging to (1). It requires
no conjecture about the shape or the regularity of the optimal boundary.

I use the note at revision 839b5afdc85dd17cdf47a2fe633599a5f6f7648a.
In particular, I use its first-order comparison with bounded second
remainder, its diameter normalization and its movable tangent cuts.
The new estimates below identify the optimal end, make the cut
error negligible at second order, and retain the effect of the
midline slope in both observables.

## 1. The single minimizer

Write \(I=(-1/2,1/2)\), \(v(y)=1/8-y^2/2\).
The width \(w\) of a centered end is nondecreasing and concave on
\(x>0\), with limit one. Its domain is \(x>0,\ |y|<w(x)/2\).
Use the zero extension of \(U\) in the half-strip, with zero trace
on the left and lateral boundaries. The end cost is
\[
 E(w,U)=\int_0^\infty e(x)\,dx,\qquad
 e=w-w^3+12\int_{-w/2}^{w/2}\big(U_x^2+(U_y+y)^2\big)\,dy.
\]
With \(B(w)=\int_0^\infty(1-w)\), the identity and inequality
of §§4–5 of the note are
\[
 B(w)\le2E(w,U),\qquad E(w,U)=12\int|\nabla(U-v)|^2-B(w),      \tag{2}
\]
where the second identity uses the whole half-strip and finite
energy. The width-one trial \(U=(1-e^{-x})v\) gives \(E=11/20\).

Take a minimizing sequence. The widths converge along a subsequence
locally uniformly off zero by concavity. The bound on missing area
gives limit one at infinity and hence positivity at every positive
abscissa. The fields have weak \(H^1\) limits on bounded substrips,
using (2) and transverse Poincaré. The limit vanishes outside the
limiting chords and has the required traces. On each bounded
initial substrip the second formula in (2) gives lower
semicontinuity by convergence of the missing areas there. The
nonnegative slice expression then gives a minimizer by exhaustion.
This argument also works on longer and longer initial pieces when
the far endpoint is free and the total missing area is bounded.

For a minimizing pair, optimization in \(U\) gives \(-\Delta U=1\)
inside the end. For a fixed width the minimizing field is unique
by strict convexity of the gradient energy and the zero traces.
We record the properties that justify using \(U\) as a coordinate.
The field is positive in the domain, bounded above by \(v\), and
strictly increasing in \(x\) at each height \(y\). In fact its
negative part and \((U-v)_+\) are locally \(H^1\) up to the
boundary and globally \(L^2\), since both are bounded by \(|U-v|\)
and \(U-v\) is globally \(H^1\) by (2) and Poincaré.
Testing with these functions times axial cutoffs and letting their support grow
gives \(0\le U\le v\). For the negative part the source has favorable
sign. The strong maximum principle gives positivity. Similarly,
on the end \(U(x+d,y)-U(x,y)\) is harmonic for \(d>0\), has
nonnegative boundary values, and has finite \(H^1\) norm by (2).
Testing with its negative part shows it is nonnegative. These
cutoff arguments use cutoffs equal to one through \(R\), zero from
\(R+1\), with uniformly bounded derivative. The error is bounded by
the product of the \(L^2\) norms of the axial derivative and the test on that last strip. Since \(U_x\) is nonnegative harmonic and cannot vanish
identically, \(U_x>0\). The difference \(U-v\) is harmonic inside
and square integrable, so interior ball estimates give convergence
to zero as \(x\to\infty\) at each \(y\in I\). Boundary continuity
with value zero follows locally from convexity. Explicitly, at any
boundary point a supporting half-plane contains the domain. With
normal distance \(d\ge0\) and tangential coordinate \(s\) from that
point, the function \(3d+s^2-3d^2/2\) is a supersolution on the
unit half-disk. It is nonnegative there and dominates \(v\) on the
circular arc. Comparison gives continuity at the point.

The boundary is a graph \(x=f(y)\) on \(I\) with \(f\) convex,
even and \(f(0)=0\). The missing area is \(\int_I f\).
Use \(x=g(t,y)\) as the inverse of \(t=U(x,y)\) on the fixed set
\(\mathcal D=\{y\in I,\ 0<t<v(y)\}\). It is smooth there,
\(g_t>0\), with limits \(f(y)\) at zero and \(+\infty\) at the
other endpoint. Transforming the two squares and integrating the
width term on the excluded region gives
\[
 E=\int_I(12y^2-1) f(y)\,dy+
    12\int_{\mathcal D}
        \frac{1+(g_y-yg_t)^2}{g_t}\,dt\,dy .                  \tag{3}
\]
Indeed \(U_x=1/g_t,\ U_y=-g_y/g_t\). On each slice the integral
of \(12y^2-1\) outside the chord equals \(w-w^3\).

Given two minimizers average their inverse coordinates and their
boundary functions. The averaged \(f\) defines an admissible end,
since it is convex, even and finite on \(I\), with minimum zero.
The averaged \(g\) gives a field by inversion, with the same
endpoint limits. It tends to zero at its finite boundary. For
interior heights this follows by comparing \(x\) to \(g(t,y)\)
at any fixed sufficiently small \(t>0\), and at the horizontal
sides it follows from \(0\le U\le v\). Its gradient has finite
squared norm on each bounded piece by convexity in (3).
Thus the field belongs to \(H^1\) there, has zero lateral trace,
and extends by zero as required. The integrand
\((1+(b-ya)^2)/a\) is strictly convex in \((a,b)\) for \(a>0\):
\(1/a\) is strictly convex in \(a\), and the other term is the
perspective of a square. Equality forces the two gradients of \(g\)
to agree. Their difference is constant on \(\mathcal D\), and the
boundary values at \(y=0\) fix it to zero. This proves uniqueness.
Denote the optimal missing area by \(B\).

## 2. The lower bound and near-optimal sequences

Reflect the optimal end after cutting it at \(R\), as in §6 of
the note. Its horizontal extent is \(l=2R\), its area is
\(l-2B_R\), where \(B_R=\int_0^R(1-w)\to B\), and its squared
diameter lies in \([l^2,l^2+1]\). The continuity argument there
chooses \(R\) giving any prescribed sufficiently small \(q\).
Containment in the \(l\) by one rectangle gives
\(\lambda/\pi^2\ge1+l^{-2}\). The reflected trial field gives
\(A-12T\le2\sigma\). Hence
\[
 \liminf_{q\downarrow0}\frac{M(q)-1+2\sigma q}{q^2}
       \ge1-8\sigma B .                                      \tag{4}
\]

For the upper bound take any sequence \(q\downarrow0\) and sections
within \(o(q^2)\) of \(M(q)\). Use the diameter coordinates of
§3 of the note. Write \(L=D\) in this scale, so that the maximum
width is one, \(A=L-K\), \(q=A/L^2\). Write
\(\delta=1-w\), \(K=\int\delta\), \(d(x)=\min(x,L-x)\),
\(m(x)\) for the chord midpoint and
\[
 J=\int_0^L\delta(x)H_L(x)\,dx,\qquad H_L=2\sin^2(\pi x/L).
\]
Write \(E=A-12T\) and let \(E^*\) be the corresponding loss after
centering the chords, computed with the centered torsion function.
The same letters for a single-end energy in §1 will no longer be
needed. The estimates of §§7–14 of the note give
\[
 K=O(1),\quad E\ge E^*\ge2\sigma+2J-O(1/L),\quad
 \lambda/\pi^2\le1+2J/L+O(L^{-2}).                            \tag{5}
\]
They also give \(\delta\le C/d,\ |\delta'|\le C/d^2,\ |m'|\le C/d\).
We use these bounds only at this preliminary precision.

Set \(b_L(s)=L\delta(Ls)\) on \(0<s<1\).
After a subsequence these convex functions converge locally uniformly
to a nonnegative convex \(b\), by the bounds just quoted.
The weighted integral \(J\) tends to
\(J_0=\int_0^1 b(s)2\sin^2(\pi s)\,ds\), by dominated convergence.
For each nonzero smooth compactly supported \(\varphi\) in \((0,1)\),
test with the normalized transverse cosine of §7 of the note and
envelope \(\varphi(x/L)\). The graph slopes are \(O(1/L)\) on
its support. Expanding \(w^{-2}\) gives
\[
 \lambda/\pi^2\le 1+\frac2L
 \frac{\int_0^1 b_L\varphi^2}{\int_0^1\varphi^2}+O_\varphi(L^{-2}).
\]
Multiplication by \(1-E/A\), using (4)–(5), implies
\(\int b\varphi^2\ge J_0\int\varphi^2\).
So \(b\ge J_0\) pointwise. Its weighted mean is \(J_0\), hence
it is constant. It must vanish. To see this, let \(s_L\) be a
point of zero deficit. On a subsequence \(s_L\to s_0\in[0,1]\).
Convexity at \((s_L+1/2)/2\) gives
\(b((s_0+1/2)/2)\le b(1/2)/2\). Therefore
\[
 J=o(1),\qquad E\to2\sigma,\qquad E^*\to2\sigma .              \tag{6}
\]
The upper bound for \(E\) here uses (4) and the frequency bound
in (5). This reasoning applies to every convergent subsequence.

At either end the centered widths and fields now have convergent
subsequences on fixed initial pieces, as in §1. The limit width
on the half-line is nondecreasing by concavity and boundedness,
and tends to one by \(K=O(1)\). Both limiting end energies are at
least \(\sigma\). By (6) each equals \(\sigma\), so both limiting
widths are the unique optimal one. Nonnegativity and exhaustion
show that the centered loss is tight at the two ends. More explicitly,
writing \(e^*\) for the centered slice loss,
\[
 \lim_{R\to\infty}\limsup_{L\to\infty}\int_{d\ge R} e^* =0 .
\]
For \(d\ge R\) large, \(w-w^3\ge c\delta\) by the preliminary
width bound. Thus the same tightness holds for \(\delta\), and
\[
                          K\longrightarrow2B .               \tag{7}
\]
In particular, putting \(D_R=\int_{d\ge R}\delta\), convexity on an
interval about \(x\) gives
\[
 \delta(x)\le C D_{d(x)/2}/d(x),\qquad
 |\delta'(x)|\le C D_{d(x)/4}/d(x)^2 .                         \tag{8}
\]
For the first estimate use the midpoint inequality and integrate
over an interval of length \(d(x)\). For the second use difference
quotients to points at distance \(d(x)/2\). Derivatives are taken
at points of differentiability.

## 3. The refined tangent estimate

I claim
\[
                         E^*\ge2\sigma+2J-o(1/L).             \tag{9}
\]
Here are the changes needed in the proof of §§10–13 of the note.
For a regular cut at \(r\in[r_0,L/4]\) from the left, use the
tangent \(l(x)=w(r)+(x-r)w'(r)\) on \(0\le x\le r\).
Then
\[
                 \|1-l\|_\infty+r|l'|\le C D_{r/4}/r
\]
by (8). In the tangent normalization
\(z' = l^{-2},\ Y=y/l,\ W=w/l,\ U=l^2 V(z,Y)\)
with \(U\) the centered field, the width term after subtraction of
\((1-l^2)w\) and the transverse square acquire factor \(l^{-5}\).
The axial square before correcting the derivative acquires
\(l^{-3}\). These factors differ from one by \(O(D_{r/4}/r)\).
The integrals they multiply are bounded by (5)–(6), since
\(\int_0^r|1-l^2|w=O(1)\). The axial derivative correction
\(ll'(2V-YV_Y)\) still costs \(O(r^{-3/2})\) in norm as in
§11 of the note. In replacing \(\int_0^r(1-l^2)w\) by
\(2\int_0^r (1-l)\), the error is at most
\(C\|1-l\|_\infty(K+r\|1-l\|_\infty)=O(D_{r/4}/r)\).
The normalized end is admissible after constant continuation of its
width and interpolation of the field at cost \(Ce^*(r)\), as in §11.
Indeed \(dW/dz=lw'-wl'\) is nonincreasing and vanishes at the
cut. The terminal transverse square controls the \(H^1_0\) distance
squared of the trace from \(v\).

Do the same from the right and let \(\delta_r\) be the central
deficit extended by the two tangents. On \(d\ge r\) one has
\(\int\delta^2\le C D_{r/4}/r\), by (8) and \(K=O(1)\).
Together the estimates yield
\[
 E^*\ge 2\sigma+2\int_0^L\delta_r-
 C\left[D_{r/4}/r+r^{-3/2}+e^*(r)+e^*(L-r)\right].
\]
Average with density proportional to \(r\) on \([r_0,L/4]\).
The expected error is \(o(1/L)\). Indeed
\(\int_{r_0}^{L/4}D_{r/4}\,dr=o(L)\) by tightness, and
\(\int_0^L d(x)e^*(x)\,dx=o(L)\) for the same reason.
The term \(r^{-3/2}\) averages to \(O(L^{-3/2})\).
The hinge comparison in §13 of the note gives
\(\mathbb E\int\delta_r\ge J-O(L^{-2})\).
For clarity, its error is uniform here because the unweighted mass
after removing the supporting affine function is bounded by \(K\).
Each left hinge at \(s\le L/4\) has weighted-to-ordinary integral
ratio at most \(\pi^2s^2/(3L^2)\), whereas its probability of
retention is at least \(16s^2/L^2-O(L^{-2})\).
More central hinges are always retained and have weighted ratio at
most one. The reflected hinges obey the same estimates. The affine
part gives equality. This proves (9).

## 4. The first mode and the common tilt

Choose a common differentiability point \(x_0\in[L/3,2L/3]\)
of the two graphs and put \(\alpha=Lm'(x_0)=O(1)\).
The upper graph is concave and the lower one convex, hence
\[
 |m'(x)-m'(x_0)|\le \tfrac12|w'(x)-w'(x_0)|\le C/d(x)^2 .
\]
Take the sine envelope \(a=\sin(\pi x/L)\) cut off at a fixed
distance from each end, as in §8 of the note. The normalized
transverse cosine has squared derivative norm in \(x\) equal to
\[
              \pi^2 m'^2/w^2+C_0 w'^2/w^2
\]
for a fixed \(C_0\). This follows by translation and dilation of
the normalized mode. Their cross term vanishes by oddness.
The inner product of the mode with its \(x\) derivative vanishes.
The axial quotient \(\int |a'|^2/\int a^2\) is
\(\pi^2/L^2+O(L^{-3})\), because the fixed cutoff regions change
both integrals by \(O(L^{-2})\) and \(\int a^2=L/2+O(L^{-2})\).
On its support \(w\ge1/2\). By (8),
\[
  \int a^2\delta^2=o(1/L),\qquad
  \int a^2(w'^2+|m'-\alpha/L|^2)=O(L^{-2}).
\]
For the first estimate use \(|a|\le C d/L\) and
\(\int_0^L D_{d(x)/2}^2\,dx=o(L)\). For the second integrate
\(C/(L^2d^2)\) on the support. The linear width term on the
discarded ends has integral \(O(L^{-2})\). Expanding \(1/w^2\)
and using Cauchy–Schwarz for the tilt error therefore gives
\[
          \lambda/\pi^2\le
            1+2J/L+(1+\alpha^2)/L^2+o(L^{-2}).                \tag{10}
\]

## 5. Torsion recovers the tilt term

Write \(U\) now for the **original** torsion function, extended
by zero on each vertical line. Let \(U^\#\) denote the decreasing
symmetric rearrangement of these nonnegative slices. At almost
every \(x\), for every real \(b\),
\[
        \int |U^\#_x|^2\,dy\le\int |U_x+b U_y|^2\,dy .         \tag{11}
\]
Indeed the \(L^2\) distance of the rearrangements of two slices
is at most the distance of the slices after any relative translation.
Apply this to \(U(x+h,y+bh)\) and \(U(x,y)\). Dividing by
\(|h|\) and using Sobolev difference quotients gives (11), first
integrated on arbitrary interior intervals for fixed rational \(b\),
then pointwise by differentiation and continuity in \(b\).
The transverse Dirichlet energy also decreases on each slice.
The cross term \(24\int(y-m)U_y\) is \(-24\int U\), unchanged by
rearrangement, and the other width terms do not change. Thus with
\(e\) denoting the original slice loss, the rearranged field's
centered slice loss \(e^\#\) satisfies \(e^\#\le e\) almost
everywhere. Its total lies between \(E^*\) and \(E\).
By (6) this total tends to \(2\sigma\). Applying the same end
compactness as in §2 to the rearranged fields gives tightness
of \(e^\#\). Since \(\int(e-e^\#)=o(1)\), the original loss is
tight as well.

Fix \(0<\eta<1/4\). On the central interval
\([\eta L,(1-\eta)L]\) the integrals of \(U_x^2\) and
\((U_y+y-m)^2\) over the chords are \(o(1)\).
Choose endpoints \(x_-\in[\eta L,\eta L+1]\) and
\(x_+\in[(1-\eta)L-1,(1-\eta)L]\) where the transverse square
on the slice is \(o(1)\). Write \(I_L=[x_-,x_+]\).
On any central slice put \(v_x=w^2/8-(y-m)^2/2\) inside the chord.
By Poincaré, \(U-v_x\) has squared norm \(o(1)\) on the central
region and on the two selected slices. Hence
\[
 \begin{split}
 \int_{I_L}\!\int U_xU_y
 &= -\int_{I_L}\!\int (y-m)U_x+o(1)\\
 &= -\left[\int(y-m)U\,dy\right]_{x_-}^{x_+}
                 -\int_{I_L}m'\int U\,dy\,dx+o(1)\\
 &= -\alpha(1-2\eta)/12+o(1).
 \end{split}                                                  \tag{12}
\]
The first error is the product of two vanishing \(L^2\) norms.
The endpoint terms vanish by symmetry of \(v_x\) and the slice
bounds. In the remaining term use \(m'=\alpha/L+O_\eta(L^{-2})\),
\(\int v_x\,dy=w^3/12\), and \(K=O(1)\). Similarly
\(\int_{I_L}\int U_y^2=(1-2\eta)L/12+o(L)\).
All integrations by parts here use the zero extension, so they need
no differentiability of the moving boundary.

Apply (11) with \(b=\alpha/L\) on \(I_L\), and with zero elsewhere.
The total centered minimum is no larger than the rearranged trial
loss. Therefore
\[
 E-E^*\ge -24 b\int_{I_L}\!\int U_xU_y
            -12 b^2\int_{I_L}\!\int U_y^2
   =\alpha^2(1-2\eta)/L+o_\eta(1/L).
\]
Since \(\alpha\) is bounded, first taking a lower limit after
multiplication by \(L\) and then letting \(\eta\downarrow0\)
gives \(E\ge E^*+\alpha^2/L-o(1/L)\).

## 6. The coefficient

Combining (9)–(12) and using \(J=o(1)\), \(A=L-K\), we obtain
\[
 \begin{split}
 F&=\frac{\lambda}{\pi^2}(1-E/A)\\
 &\le (1+2J/L+(1+\alpha^2)/L^2+o(L^{-2}))
     (1-(2\sigma+2J+\alpha^2/L)/A+o(L^{-2}))\\
 &=1-2\sigma/A+L^{-2}+o(L^{-2}).
 \end{split}
\]
In particular the entire second-order tilt term cancels.
As \(q=A/L^2\), one has \(A^{-1}=q+2K q^2+O(q^3)\).
By (7) the upper second coefficient is at most \(1-8\sigma B\).
The lower bound (4) proves the expansion with that coefficient.
Substitution at \(q\) and \(q/2\) gives exactly (1) for the limit
in the question.
